# Workflows and validation

## Video review

Use recorded footage to inspect detections, follow track IDs and replay a scene. The local
dashboard displays processed frames, inference timing, track counts and frame freshness.
Annotated video exports preserve a visual record for review. Typical workflows include
reviewing pedestrian movement in a fixed scene, comparing detector settings and auditing
recordings from an offline workstation. Track IDs are temporary and scene-specific.

## Models and evaluation

The local CPU path was exercised with YOLO/PyTorch and ONNX Runtime on an Apple M4.
Each backend processed 795 frames with zero drops and zero inference restarts. The YOLO
run selected the person class, while the ONNX run evaluated all configured classes.
These are functional runs with different configurations and cannot establish relative
accuracy or speed at a matched workload.

The project includes dataset checks, training from a small architecture, fine-tuning,
model evaluation, ONNX export and promotion checks. Small-model runs exercised this
workflow locally. Comparing a new model requires independent labels and an acceptance
threshold. Exploratory tracking runs on KITTI-13 and TUD-Campus did not establish a
consistent identity-accuracy gain for the tested alternative tracker.

## Recorded thermal and radar

* **Thermal.** Ingest radiometric measurements, join them to RGB by timestamp, apply
  calibration, inspect heat regions and capture event evidence. The demo displays
  12 aligned samples from the IGNITE prescribed-fire dataset. This workflow can help
  prepare inspections of thermal recordings and compare alignment or thresholds.
* **Radar.** Project radar detections into camera coordinates and replay paired streams.
  In the Astyx smoke run, the dashboard received 10 pairs with zero unmatched inputs.
  A separate ZF recording exercised 33 updates on one stationary reflector. These
  runs do not establish moving-object range accuracy. A small Astyx fusion experiment
  returned the same occupancy accuracy for camera-only and camera-plus-radar.

## Automation, recovery and audit

A local operator can replay clips, inspect tracking outputs, verify job backups and
restore a new job database. Recovery was tested on a recorded-data job, including
rejection of a truncated backup and rejection of a restore over an existing database.
The project also includes workflow components for evidence export, review queues,
human adjudication and recorded multi-stream processing.

## Deployment scope

This showcase covers the Mac local recorded-data build, v0.206.0. Hardware acceptance
for physical radar and thermal sensors, sustained physical multi-stream operation and
recovery from remote storage are site-specific. Human review requires independent
reviewers. The package, source code, raw datasets and model weights are outside this
public repository.
