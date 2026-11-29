![Autonomous Vision Enterprise](banner.jpg)

# Autonomous Vision Enterprise

**Local video perception for detection, tracking and sensor replay.**

Autonomous Vision Enterprise processes recorded video on a workstation, assigns track IDs across frames, and exposes annotated output in a browser. The project also includes pipelines for reviewing inference results, evaluating model candidates and replaying recorded radar and thermal inputs.

## See it in action

[![Pedestrian detections and track IDs on a recorded street scene](tracking.jpg)](tracking-demo.mp4)

[Watch the 12-second tracking demo](tracking-demo.mp4) · [Live panel screenshot](dashboard.jpg) · [Demo footage credit](THIRD_PARTY_NOTICES.md)

The tracking clip was rendered by AVE v0.206.0 using YOLO on an Apple M4. The dashboard screenshot shows playback of the same public test footage.

[![Aligned RGB and radiometric thermal frames from a recorded IGNITE sequence](thermal.jpg)](thermal-demo.mp4)

[Watch the RGB–thermal replay](thermal-demo.mp4). Twelve recorded samples are displayed with a fixed Celsius color scale. [Dataset and credit](THIRD_PARTY_NOTICES.md)

## What the build demonstrates

| Workflow | Evidence from the local build |
| --- | --- |
| RGB detection and tracking | YOLO and ONNX Runtime each processed all 795 frames of a separate recorded-video test. |
| Local monitoring | The browser panel served a real annotated MJPEG stream with both backends. |
| Radar and RGB replay | Ten synchronized camera–radar pairs played through the local dashboard. |
| Thermal processing | Published blackbody reference measurements were used to fit a calibration and evaluate three held-out readings. |
| Model development | Small training and fine-tuning runs produced weights and supported local evaluation and ONNX export. |
| Recovery | Local job backup, verification and restore were exercised with recorded data. |

The v0.206.0 Mac validation run passed **2,368 automated tests**. Sensor results shown here come from recorded data and published measurements. Live physical sensors and site deployment require their own acceptance runs.

## Project access

This repository presents the project through public demonstrations and technical summaries. The application source, installation packages and model weights are distributed separately. For inquiries, use the [maintainer’s GitHub profile](https://github.com/kaandevs-ops).

[Showcase notice](LICENSE) · [Media attribution](THIRD_PARTY_NOTICES.md)

## Where it fits

- **Offline video review** for inspecting detections and track continuity across recorded footage.
- **Edge AI prototyping** for testing a local video pipeline and comparing deployment backends.
- **Thermal and radar research** for checking time alignment, calibration and recorded sensor replay.
- **Model and operational QA** for checking dataset inputs, model exports, failure cases and local recovery.

[Detailed workflows and validation limits](WORKFLOWS.md)

## Engineering walkthroughs

These short visual summaries use measured local results. The dashboard image above
is a screenshot from the running application.

| Recorded workflow | Preview | Walkthrough |
| --- | --- | --- |
| Radar replay and 3D filter | [Result card](radar.jpg) | [9-second walkthrough](radar-demo.mp4) |
| Model training and ONNX export | [Result card](models.jpg) | [9-second walkthrough](models-demo.mp4) |
| Verified local backup and restore | [Result card](recovery.jpg) | [9-second walkthrough](recovery-demo.mp4) |
