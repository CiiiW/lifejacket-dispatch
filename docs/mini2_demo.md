# Mini 2 demo and field retest

Goal: a reviewed preset flight, video sampled on the laptop, an animal-shaped
candidate and image/time/location evidence for human review. Toy detections are
not injury diagnoses. No real rescue messages or case creation in this path.

## Planned Litchi capture retest

The short draft has three waypoints and about 25 m of route length. The
60 m survey in the presentation is an illustrative monitoring scenario.
Record field settings only after the pilot has reviewed the approved site.

| Setting | What to configure or record |
| --- | --- |
| Route | Save the reviewed Litchi mission and record the actual route length. Place the staged plush target beside the filming pass and record its horizontal offset from the route. |
| Flight height and speed | Record the waypoint altitudes, their reference (relative to takeoff or above ground), and the filming speed. Confirm these with the pilot for the actual site. |
| Heading and tilt | Set Heading Mode to **Waypoint Defined** (**Custom** on iOS). Assign the plush's ground pin as the point of interest on the filming waypoints and select **Focus POI** for gimbal pitch. Verify the framing in the preflight review. |
| Recording | Confirm **4K at 30 fps** in the capture app and record to the aircraft's microSD. Verify recording starts before the filming pass. |
| Flight evidence | Save the Litchi mission, the flight log from the device that flew it, and the original onboard MP4 together. Record any pilot intervention, interruption, or change from the plan. |

The retest is complete when the pilot confirms that the aircraft followed the
planned filming waypoints under Litchi control and the flight log confirms the
track. Check the video separately for framing, motion blur, and whether the
target stayed visible. If the team repeats the pass, use the same detector and
report detection rate and target size in pixels for each pass.

[Litchi waypoint controls and flight logs](https://flylitchi.com/help) ·
[DJI Mini 2 video specifications](https://www.dji.com/support/product/mini-2)

## What works now

A local CLI copies and hashes the original recorded video, extracts a bounded
JPEG sample with source presentation-time offsets, and generates `review.html`.
Optional detection uses the existing animal DetectionAgent (same downstream
identification/taxonomy path as photos); it does not introduce a separate species
list. Results and per-frame failures are saved in the bundle. Toy/synthetic bundles can
also be imported into a separate demo review table; they never become incidents.
The existing detector is trained/prompted for real animals; recognition of a
particular toy must be tested and may fail. No recognition accuracy is claimed.

Limits: local MP4/MOV/MKV only, 1 GB, 10 minutes, up to 8192 pixels per axis and
40 million pixels per frame, output max edge 1280 pixels, 1–60 sampled frames,
interval 0.5–60 seconds. Default: first 12 samples about 2 seconds apart.
Reaching the sample cap does not mean the whole clip was inspected. Sparse
sampling can miss short appearances. Evidence bundles cannot be overwritten.

## Run on your laptop

Install Python 3.11+ and FFmpeg (`ffmpeg` and `ffprobe` on PATH). For macOS with
Homebrew, `brew install ffmpeg`. From the repository root:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements-staging.txt
mkdir -p var/mini2
cp config/examples/mini2_video_metadata.json var/mini2/metadata.json
```

Edit the copied JSON to record actual ownership/permission and source. If known,
set `recording_started_at` to the recording START time with timezone, for example
`2026-10-31T14:00:00-05:00`. Otherwise leave null: only clip-relative times will
be shown. Do not substitute the upload time. This value is operator supplied,
not verified from the aircraft or guaranteed to be synchronized with telemetry.

```bash
PYTHONPATH=backend python scripts/drone_video.py prepare /absolute/path/clip.mp4 \
  --metadata var/mini2/metadata.json --output var/mini2/clip-001 \
  --interval 2 --max-frames 12
```

Open `var/mini2/clip-001/review.html` in a browser. It needs no server, database,
model credentials or drone. `manifest.json` records SHA-256 hashes, extraction
settings, decoder version, timestamps, provenance and unknown location fields.
Original video and all private outputs belong under Git-ignored `var/`.

After reviewing frame count and evidence, optionally run the real detector:

```bash
# Uses existing Google ADC/project access and consumes Vertex model quota.
PYTHONPATH=backend python scripts/drone_video.py detect var/mini2/clip-001
```

This sends sampled images to the existing configured Vertex model. It never
uploads the entire video. Review the refreshed HTML and `detections.json`.
An empty detection list is distinct from model failure and does not establish
that no animal was present. The command exits nonzero if a frame failed.
The detection output fingerprints its source manifest. Prepare a new bundle
if rerunning; do not alter old evidence or mix different attempts silently.

## Validation and next work

1. Test photos/phone recordings of the actual toy, including empty-scene clips,
   different viewing angles and a target small in the frame.
2. Run a permitted real clip through preparation and, when credentials are
   available, detection. Review misses and false positives manually.
3. Add repeated-sighting grouping with uncertainty; frames are not distinct
   animals and candidate counts must not be summed as animal counts.
4. Use the implemented Demo review tab for toy/synthetic frames. Real wildlife
   video review remains future work; existing observation contracts are
   California-scoped. Do not fabricate coordinates or mark toys as real.
5. Test Mini 2 + controller + iPhone/Litchi connection and live RTMP reception.
   This importer is recorded-file-only, not an implemented RTMP receiver.
6. Export aircraft GPS logs, verify their format/time basis, and measure video
   delay before aligning positions. Until then both position fields remain null.
   Aircraft position is not animal position. No invented uncertainty radius.
7. Physical flight only after independent operator/site readiness, route review
   and link/failsafe checks. Existing SITL endpoints remain simulator-only.

Litchi routes/video streaming are the proposed hardware path, not verified on
our devices. This path has no external AI-to-Litchi flight-control integration.
No Pi is required for the proposed Mini 2 camera path.

## Check the implementation offline

```bash
pip install pytest
PYTHONPATH=backend pytest backend/tests/test_drone_video.py
```

Tests decode generated video, verify actual timestamps/hashes, bound sampling,
reject damaged media, preserve timezone/unknown time, escape review text and
exercise the detection agent with scripted responses, including failures and
integrity rejection. These are workflow checks, not animal-detection evaluation.
A real aerial/toy clip and live model run are still outstanding.

## GCP working environment (2026-10-31)

Checkout: `/home/jupyter/lifejacket-mini2`, branch `charlotte-mini2-demo`.
Python 3.11 environment: `.venv`. FFmpeg 6.1.2 is isolated under ignored
`var/ffmpeg-env` because the system Debian mirror returned package 404s.
Before preparing video or running decoder tests in a new terminal:

```bash
cd /home/jupyter/lifejacket-mini2
export PATH="$PWD/var/ffmpeg-env/bin:$PATH"
```

Generated check bundle: `var/mini2/synthetic-camera-check`.
This is a six-second test pattern, not animal or drone evidence.
Review server is bound to 127.0.0.1:8914 and reachable through the authenticated
Jupyter proxy at `/proxy/8914/review.html` while the server/instance is running.
It serves only the generated bundle; it does not expose other repository files.

GCP validation: 375 backend tests passed with 13 decoder tests initially skipped;
the 13 decoder tests subsequently passed separately after installing FFmpeg.
No live model evaluation or actual toy/aerial video has been run.

## Demo-only app review

Set `DRONE_DEMO_ENABLED=true` only in a private demo environment. It defaults to
false. The importer accepts only `toy_demo` and `synthetic_test` bundles, validates
the entire bundle and hashes before uploading, and uses a loopback HTTP API.
Do not edit immutable bundle metadata; import a new preparation when it changes.
Identical imports preserve existing reviews; conflicting metadata returns 409.
A network failure can leave a partial import: rerun the same command to resume.

For a private combined console/demo API preview, build from the repository root:

```bash
cd clients/responder_console
npm ci
EXPO_PUBLIC_API_URL=./api npx expo export --platform web --clear
cd ../..
DRONE_DEMO_ENABLED=true \
DATABASE_URL=sqlite:///./var/mini2/demo-review.db \
DRONE_DEMO_DIR=var/mini2/queue-evidence \
PYTHONPATH=backend python scripts/serve_drone_demo.py --port 8915
```

In another terminal:

```bash
PYTHONPATH=backend python scripts/import_drone_demo.py var/mini2/clip-001 \
  --api-url http://127.0.0.1:8915/api
```

Open `/proxy/8915/` on the authenticated GCP notebook, then **Demo review**.
The preview exposes only the demo API; other console tabs require the full
backend and are not served by this preview. Select a frame, enter reviewer/name
and a note, then keep or reject it. Reviews retain history and reject stale edits.
Capture time can be unknown; aircraft/animal coordinates are always unknown in
this demo contract. Frames and candidates are not counts of distinct animals.

This preview binds to loopback and relies on the notebook proxy for access;
there is no app-level authentication. Do not expose it publicly. It uses a
separate database and evidence directory and cannot create rescue cases or send
notifications. Uploaded files are bounded JPEG frames, not whole videos.

## Provisional grouping and fixture

Generate scripted rectangle footage (FFmpeg required, no model calls), then import:

```bash
PYTHONPATH=backend python scripts/make_drone_grouping_fixture.py \
  --output var/mini2/grouping-rectangles
PYTHONPATH=backend python scripts/import_drone_demo.py var/mini2/grouping-rectangles \
  --api-url http://127.0.0.1:8915/api
```

Use a fresh output path if the fixture already exists. Six sampled frames yield
2 expected suggestions with 5 and 2 candidate references. Candidate boxes are
scripted and labeled `scripted-fixture-not-ai`; this is not detector performance.

In Demo review, refresh, select a rectangle frame and choose **Suggest groups for
selected clip**. Each suggestion links to its source frame/candidate. Reviews
remain per-frame; no saved group decision exists. Refresh/review clears suggestions.

`box-overlap-v1` matches the same candidate kind within the same source/evidence
kind using IoU >= 0.5 and a maximum 3-second gap since the last match. Only mutually
unique matches join; ambiguous matches split. Long gaps, camera/target motion
and kind changes can split one animal; crowded scenes can merge regions wrongly.
Thresholds are uncalibrated. Failed/unprocessed frames and invalid boxes generate
warnings; rejected frames are excluded. All imported source frames are included,
with >60 rejected rather than silently truncated. A partial import still means
partial evidence. No appearance model, camera compensation, GPS or re-identification.

GCP browser validation and 420 backend tests pass for this increment. Real-wildlife
identity tracking is not established by synthetic tests. [NOAA pilot record](noaa_video_pilot.md)
reports the first real wildlife inference: 12 frames, 0 model failures, with group
region outputs rather than individual animal identities. Keep real video marked
`wildlife_recording`; the app's toy/synthetic demo contract intentionally rejects it.

## Inspect boxes and record provisional reviews

Refresh an existing bundle's static page without running the model again:

```bash
PYTHONPATH=backend python scripts/drone_video.py review var/mini2/noaa-sealion-opening-credited
```

This verifies the original/frame hashes and detection-to-manifest identity, then
regenerates `review.html` and `review.js`. It does not alter the manifest, images
or predictions. The page works from a local file or the private notebook proxy.
Numbered SVG boxes follow the detector's `[ymin,xmin,ymax,xmax]` 0–1000 coordinates
and scale with the image. Invalid geometry is flagged instead of drawn. Original
images remain available for closer inspection.

For each frame, choose a scene type and whether animals are visible; mark each
candidate as a possible individual, group/colony, not-animal, or uncertain. Add
a note. Leave missed-animal counts blank when unknown; only nonnegative whole
numbers are accepted. A group box does not establish an individual count.

Edits are stored only in the current browser when storage is available. Export
review JSON before changing browsers or clearing browser data. The JSON preview
is available even if downloads are restricted. Browser-only edits are not server
records. Saved edits are scoped to the manifest and prediction fingerprints, so
new predictions do not silently inherit old reviews. Exported rows distinguish
unreviewed, draft and reviewed; blank missed counts remain null rather than zero.

The worksheet explicitly records `model_visible=true` and
`independent_ground_truth=false`. These project reviews are not independent
expert injury labels and do not produce an accuracy score or open rescue cases.
Keep downloaded private reviews under ignored `var/`, unless deliberately adding
a non-sensitive reproducibility example to research. No upload/import of saved
review JSON is implemented; existing-browser restore and download are available.
