![Autonomous Vision Enterprise](banner.jpg)

# Autonomous Vision Enterprise

**Local video analysis, multi-object tracking and recorded sensor workflows.**

Autonomous Vision Enterprise (AVE) turns recorded RGB video and sensor measurements into detections, temporary track IDs, browser previews and reviewable evidence. The Mac build runs inference locally using YOLO/PyTorch or ONNX Runtime. Separate workflows handle model evaluation, calibrated thermal data, radar replay and local job recovery.

[Demo gallery](#demo-gallery) · [Capabilities](#capabilities) · [Use cases](#use-cases) · [All 213 commands](FEATURES.md) · [Validation and limits](WORKFLOWS.md)

## Demo gallery

[![YOLO pedestrian detection and tracking in a recorded street scene](tracking.jpg)](tracking-demo.mp4)

| Workflow | Image | Video | What you’ll see |
| --- | --- | --- | --- |
| YOLO detection and tracking | [Frame capture](tracking.jpg) | [12-second demo](tracking-demo.mp4) | Actual inference, bounding boxes, temporary track IDs and trails on CC0 test footage. |
| ONNX Runtime CPU inference | [Frame capture](onnx.jpg) | [6-second demo](onnx-demo.mp4) | A separate run of the exported ONNX model on the same recorded scene. |
| Browser monitoring | [Application screenshot](dashboard.jpg) | [Annotated playback](tracking-demo.mp4) | The browser captures frame freshness, track counts and timing. The clip shows the annotated pipeline output. |
| Radiometric thermal replay | [RGB–thermal view](thermal.jpg) | [12-second replay](thermal-demo.mp4) | Twelve aligned IGNITE samples rendered with a fixed Celsius color scale. |
| Radar replay and 3D tracking | [Result card](radar.jpg) | [9-second walkthrough](radar-demo.mp4) | Measured pairing and filter results from two recorded radar experiments. |
| Training, evaluation and export | [Result card](models.jpg) | [9-second walkthrough](models-demo.mp4) | Measured results from the local training and ONNX export workflow. |
| Verified backup and recovery | [Result card](recovery.jpg) | [9-second walkthrough](recovery-demo.mp4) | The recorded job backup, new-path restore and rejection checks. |

Result cards summarize measured runs. The RGB clips are direct application renders, and the thermal clip presents recorded measurements. [Dataset and media credits](THIRD_PARTY_NOTICES.md)

## Capabilities

| Area | What the application does |
| --- | --- |
| **Input and replay** | Reads local videos and recorded sensor streams. Associates data with source IDs and timestamps for replay, ordering and source-level diagnostics. Includes camera and network video adapters whose acceptance depends on the installation. |
| **Detection and tracking** | Runs configured detectors, filters classes, links detections across frames, maintains temporary track IDs and renders annotated video. Evaluates identity continuity and detection quality against labels when available. |
| **Monitoring** | Serves a local browser panel and annotated MJPEG streams. Reports source readiness, age of the most recent frame, track counts and inference timing. |
| **Thermal processing** | Reads radiometric measurements, applies temperature calibration, aligns them with recorded RGB and supports thermal regions, threshold events and evidence export. |
| **Radar and fusion** | Reads recorded radar measurements, pairs them with camera frames, projects points into camera coordinates and evaluates sensor support and temporal 3D estimates. Fusion candidates have a separate quality gate. |
| **Records and review** | Indexes local recording segments, replays inference, exports selected evidence and builds model error review queues. Human decisions and dataset approval follow separate workflows. |
| **Model lifecycle** | Checks datasets, runs training from a small architecture or fine-tuning, evaluates model candidates, exports artifacts for ONNX Runtime and tracks promotion decisions. |
| **Operations and reliability** | Checks readiness, storage and runtime metrics, verifies SQLite backups, restores jobs into new databases, and evaluates evidence integrity and sustained-operation logs. |

[Full feature reference with all 213 command descriptions and execution status](FEATURES.md)

## Use cases

- **Edge AI and offline video review.** Inspect detections and track continuity on a workstation. Export an annotated clip for review.
- **Sensor research.** Reproduce RGB–radar pairing and thermal alignment from recorded datasets before connecting deployment hardware.
- **Model QA.** Compare a detector or tracker candidate on labeled data and review errors before promotion.
- **Operational QA.** Verify local recovery, output checksums and service health as part of a deployment rehearsal.

## Verified scope

On Apple M4, YOLO and ONNX Runtime each processed all **795 frames** of a separate real-video run with **zero drops** and **zero inference restarts**. The full regression suite passed **2,368 tests**. The broader CLI inventory records real-input execution for **209 commands** and identifies four review commands awaiting independent decisions. The recorded radar fusion test did not show an accuracy gain, and physical site deployments require separate validation. [Detailed verification and limits](WORKFLOWS.md)

This public repository contains documentation and demonstration media. Application source, model weights and installation packages are distributed separately. [Maintainer](https://github.com/kaandevs-ops) · [Rights notice](LICENSE) · [Third-party credits](THIRD_PARTY_NOTICES.md)
