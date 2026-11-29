# Feature and command reference

This technical index covers all 213 CLI entry points in v0.206.0. The showcase documents capabilities of the separately distributed application.

The status column records observed execution coverage. A recorded run can include an expected rejection or an unmet quality threshold. Four human-review commands await decisions from independent reviewers.

## Models and datasets

| Entry point | Function | Evidence status |
| --- | --- | --- |
| `avp coco-mask-export` | Export verified offline COCO RLE with optional compressed masks. | Real-input execution recorded |
| `avp coco-mask-import` | Import bounded COCO masks back to AV-RLE ground truth, no network or model inference. | Real-input execution recorded |
| `avp dataset-embed-export` | Produce bounded, model-bound RGB embeddings offline (CPU, trusted model only). | Real-input execution recorded |
| `avp dataset-embedding-audit` | Find cross-split embedding-similar candidates; preserve exact audit and originals. | Real-input execution recorded |
| `avp dataset-embedding-drift` | Screen encoder distribution shift per camera; no model deployment actions. | Real-input execution recorded |
| `avp dataset-embedding-evaluate` | Gate exact embedding retrieval with externally labeled recall@K and mAP@K. | Real-input execution recorded |
| `avp dataset-embedding-review` | Build a diversity-aware, camera-balanced queue; never approve labels automatically. | Real-input execution recorded |
| `avp dataset-embedding-search` | Offline, verified exact cosine top-K image retrieval (not approximate ANN). | Real-input execution recorded |
| `avp dataset-split-audit` | Find exact duplicate image bytes/sequence IDs across verified local splits. | Real-input execution recorded |
| `avp dataset-visual-audit` | Offline visual near-duplicate candidates and data quality, preserving source files. | Real-input execution recorded |
| `avp model active` |  | Real-input execution recorded |
| `avp model capabilities` |  | Real-input execution recorded |
| `avp model classify` | Classify one image with a local tiny-conv-v1 checkpoint. | Real-input execution recorded |
| `avp model dataset-check` |  | Real-input execution recorded |
| `avp model dataset-release` | Publish an immutable validated dataset-release identity manifest. | Real-input execution recorded |
| `avp model dataset-release-verify` | Recompute a dataset and verify its immutable release manifest. | Real-input execution recorded |
| `avp model deployment-evaluate` | Gate paired shadow/canary evidence for quality, errors, regressions and p95 latency. | Real-input execution recorded |
| `avp model detection-evaluate` | Evaluate a Torchvision checkpoint on its immutable val/test split. | Real-input execution recorded |
| `avp model drift-evaluate` | Evaluate bounded data/prediction histograms and optional labeled quality decline. | Real-input execution recorded |
| `avp model evaluate` |  | Real-input execution recorded |
| `avp model evaluate-classifier` | Evaluate classifier accuracy and per-class metrics on labeled folders. | Real-input execution recorded |
| `avp model experiment-lock` | Seal replay-critical training inputs into a deterministic experiment identity. | Real-input execution recorded |
| `avp model export` |  | Real-input execution recorded |
| `avp model fetch` | Download a catalog model and record its checksum and origin. | Real-input execution recorded |
| `avp model import` | Register a trusted local trained checkpoint for later checksum verification. | Real-input execution recorded |
| `avp model lifecycle-promote` | Verify a signed candidate and atomically approve + activate it. | Real-input execution recorded |
| `avp model lifecycle-register` | Register a candidate bound to immutable dataset and passed evaluation evidence. | Real-input execution recorded |
| `avp model lifecycle-resolve-active` | Resolve the active model only after lifecycle and Ed25519 trust verification. | Real-input execution recorded |
| `avp model lifecycle-retire` | Retire a non-active candidate/approved model while retaining its ledger history. | Real-input execution recorded |
| `avp model lifecycle-rollback` | Atomically roll back to the previous signed approved model. | Real-input execution recorded |
| `avp model lifecycle-status` | Verify and print model lifecycle, active pointer and hash-chain head. | Real-input execution recorded |
| `avp model promote` |  | Real-input execution recorded |
| `avp model resume-verify` | Fail closed unless a checkpoint exactly matches the locked experiment identity. | Real-input execution recorded |
| `avp model rollback` |  | Real-input execution recorded |
| `avp model train` | Validate or train using a selected backend's local configuration. | Real-input execution recorded |
| `avp model trainers` | List installed training backends without importing their implementations. | Real-input execution recorded |
| `avp model verify` | Verify an already registered model without downloading. | Real-input execution recorded |

## Radar, thermal and calibration

| Entry point | Function | Evidence status |
| --- | --- | --- |
| `avp calibration-lifecycle-evaluate` | Gate calibration age/provenance and regression against an approved baseline. | Real-input execution recorded |
| `avp calibration-quality-evaluate` | Gate thermal/clock/sensor-clock/spatial calibration fit quality. | Real-input execution recorded |
| `avp fusion-candidate-evaluate` | Gate a learned/early multimodal fusion candidate against a baseline. | Real-input execution recorded |
| `avp radar-enqueue` | Validate and enqueue a radar configuration with a durable request key. | Real-input execution recorded |
| `avp radar-inspect` | Validate a radar recording and report bounded provenance/statistics. | Real-input execution recorded |
| `avp radar-live-demo` | Show a paired radar/RGB recording or the built-in simulated scene. | Real-input execution recorded |
| `avp radar-live-web` | Run configured RGB/radar replay, detector and tracking in the local dashboard. | Real-input execution recorded |
| `avp radar-project` | Project a radar replay into a calibrated camera image plane. | Real-input execution recorded |
| `avp radar-retry` | Queue an explicit retry linked to an unsuccessful previous job. | Real-input execution recorded |
| `avp radar-serve` | Serve authenticated local job submit/cancel/retry for config ID 'default'. | Real-input execution recorded |
| `avp radar-work` | Drain up to max-jobs queued radar sessions without opening a web listener. | Real-input execution recorded |
| `avp sensor-capability-evaluate` | Resolve nominal/degraded/unavailable mode from sensor declarations and health. | Real-input execution recorded |
| `avp sensor-clock-calibrate` | Fit a named sensor clock into a target clock domain. | Real-input execution recorded |
| `avp sensor-health-evaluate` | Evaluate frame/drop/reconnect/timeout/queue health for every runtime source. | Real-input execution recorded |
| `avp sensor-quality-evaluate` | Evaluate payload-free rolling RGB/thermal/radar quality telemetry. | Real-input execution recorded |
| `avp spatial-calibrate` | Fit a thermal-to-RGB homography and report reprojection error. | Real-input execution recorded |
| `avp thermal-calibrate` | Fit an affine thermal profile from explicit paired reference samples. | Real-input execution recorded |
| `avp thermal-event-evidence` | Export exact numeric and heatmap evidence for a committed thermal event. | Real-input execution recorded |
| `avp thermal-event-query` | Query committed thermal events from a read-only snapshot. | Real-input execution recorded |
| `avp thermal-events-run` | Replay calibrated thermal frames and commit profile-bound events. | Real-input execution recorded |
| `avp thermal-import` | Import Celsius NPY frames and original device timestamps for thermal replay. | Real-input execution recorded |
| `avp track3d-evaluate` | Evaluate a temporal radar-supported 3D track sequence and uncertainty gate. | Real-input execution recorded |

## Detection, tracking and video

| Entry point | Function | Evidence status |
| --- | --- | --- |
| `avp detect` | Detect configured frames with optional motion admission and tiled RGB inference. | Real-input execution recorded |
| `avp detection-review-clips` | Export offline AI-triggered silent review clips. Not a continuous recorder. | Real-input execution recorded |
| `avp detection-review-verify` | Verify local review clips, frame counts and optional original file checksums. | Real-input execution recorded |
| `avp detectors` | List installed detector names without importing third-party plugins. | Real-input execution recorded |
| `avp live` | Show detection and tracking over configured sources in native live windows. | Real-input execution recorded |
| `avp live-web` | Serve a local browser dashboard backed by the real perception pipeline. | Real-input execution recorded |
| `avp mot-benchmark` | Evaluate immutable MOT predictions and write a provenance-bound slice report. | Real-input execution recorded |
| `avp mot-compare` | Apply an evidence-bound quality/resource gate to two MOT benchmark reports. | Real-input execution recorded |
| `avp mot-dataset-seal` | Seal a local MOT annotation JSONL file into an immutable dataset manifest. | Real-input execution recorded |
| `avp mot-predictions-seal` | Seal tracker predictions with producer, config, model and resource provenance. | Real-input execution recorded |
| `avp mot-suite` | Aggregate per-sequence MOT reports into one micro-averaged suite report. | Real-input execution recorded |
| `avp motchallenge-estimate-appearance` | Create sealed spatial HSV descriptors in exact MOT detection order. | Real-input execution recorded |
| `avp motchallenge-estimate-camera-motion` | Create a sealed ORB/RANSAC camera-motion sidecar for a MOT sequence. | Real-input execution recorded |
| `avp motchallenge-import-dataset` | Convert one MOTChallenge sequence into a sealed benchmark dataset. | Real-input execution recorded |
| `avp motchallenge-import-predictions` | Convert MOTChallenge tracker results into a sealed prediction artifact. | Real-input execution recorded |
| `avp motchallenge-run-tracker` | Run the built-in greedy or Kalman tracker on MOTChallenge detections. | Real-input execution recorded |
| `avp onvif-metadata-inspect` | Inspect a bounded, offline ONVIF analytics XML subset; no device or network IO. | Real-input execution recorded |
| `avp render` | Create an offline annotated video and preview from matching track JSONL. | Real-input execution recorded |
| `avp render-mask-video` | Render an offline mask+track-ID diagnostic AVI without overwriting evidence. | Real-input execution recorded |
| `avp track` | Detect and track objects; output source-scoped IDs and observed histories. | Real-input execution recorded |
| `avp video-mask-evaluate` | Offline mask J and ID switches, not official DAVIS J&F. | Real-input execution recorded |
| `avp video-mask-regression-gate` | Reject degraded video mask quality or track identity on ANY camera. | Real-input execution recorded |

## Operations, recovery and observability

| Entry point | Function | Evidence status |
| --- | --- | --- |
| `avp job-backup` | Back up a job DB with a SHA-256 manifest. | Real-input execution recorded |
| `avp job-backup-restore` | Restore a verified backup only into a new database path. | Real-input execution recorded |
| `avp job-backup-verify` | Verify backup checksum, manifest identity and SQLite integrity. | Real-input execution recorded |
| `avp jobs` | Inspect stored jobs after the local server stops; recover abandoned runs. | Real-input execution recorded |
| `avp resource-budget-evaluate` | Evaluate captured process-resource samples against explicit leak budgets. | Real-input execution recorded |
| `avp runtime-slo-evaluate` | Evaluate a captured active-runtime snapshot against per-source SLO targets. | Real-input execution recorded |
| `avp service-preflight` | Validate service configs, credentials, ports and writable storage before startup. | Real-input execution recorded |
| `avp service-slo-evaluate` | Evaluate a captured /service-status snapshot against explicit SLO targets. | Real-input execution recorded |
| `avp service-token` | Create a private local service token file without overwriting an existing key. | Real-input execution recorded |
| `avp soak-evaluate` | Evaluate periodic service/resource snapshots against a named endurance profile. | Real-input execution recorded |
| `avp soak-evidence-evaluate` | Verify a hash-linked soak evidence chain and apply the named endurance gate. | Real-input execution recorded |
| `avp soak-evidence-seal` | Seal periodic soak samples into a private SHA-256 hash-linked JSONL chain. | Real-input execution recorded |
| `avp storage-health` | Evaluate durable-storage free-space pressure against an explicit readiness policy. | Real-input execution recorded |

## Recording, evidence and release

| Entry point | Function | Evidence status |
| --- | --- | --- |
| `avp artifact-sign` | Create a detached Ed25519 signature bound to artifact hash, name and purpose. | Real-input execution recorded |
| `avp artifact-verify` | Verify a detached artifact signature using an explicit public-key allowlist. | Real-input execution recorded |
| `avp camera-adaptive-inference` | Sample real decoded frames with motion gate and periodic AI refresh. | Real-input execution recorded |
| `avp camera-adaptive-recall-audit` | One-pass full-rate AI versus safely sampled inference with complete GT labels. | Real-input execution recorded |
| `avp camera-adaptive-recall-verify` | Recompute video, predictions, sampling and independent-label recall; not timings. | Real-input execution recorded |
| `avp camera-adaptive-verify` | Re-decode original local videos and re-run selected isolated AI frames. | Real-input execution recorded |
| `avp camera-inference-smoke` | Finite camera + isolated model smoke, per-camera failure isolation, no raw pixels. | Real-input execution recorded |
| `avp camera-shadow-compare` | Evaluate two isolated detectors on each identical acquired camera frame. | Real-input execution recorded |
| `avp camera-shadow-labeled` | Compare two isolated models with *independent* GT on each identical decoded frame. | Real-input execution recorded |
| `avp camera-shadow-labeled-verify` | Re-run same-frame inference and independent GT; timing not reproducibly verified. | Real-input execution recorded |
| `avp camera-shadow-verify` | Re-decode and re-run both detectors to verify local shadow evidence. | Real-input execution recorded |
| `avp clock-calibrate` | Fit thermal-to-RGB clock offset and drift from paired timestamps. | Real-input execution recorded |
| `avp clock-drift-evaluate` | Evaluate a bounded timestamp-pair window for online clock drift alarms. | Real-input execution recorded |
| `avp error-budget-evaluate` | Evaluate cumulative request/error counters against an explicit SRE error budget. | Real-input execution recorded |
| `avp evaluate-detections` | Score detector outputs against held-out labels; fail closed on unlabeled frames. | Real-input execution recorded |
| `avp event-evidence` | Extract the exact frame of a persisted event from a hash-matched local video. | Real-input execution recorded |
| `avp evidence-verify` | Verify an exported selected-frame bundle without extracting files. | Real-input execution recorded |
| `avp fault-matrix-evaluate` | Gate deployment fault evidence for recovery time, readiness and data integrity. | Real-input execution recorded |
| `avp local-doctor` | Check local demo setup without opening cameras or loading a model. | Real-input execution recorded |
| `avp memory` | Inspect recorded sessions, observations and lifecycle events without mutation. | Real-input execution recorded |
| `avp model-regression-gate` | Compare models on the same GT with global AND source-level fail-closed gates. Exit 0 accepted, exit 3 rejected with a saved report, exit 1 evaluation error. This is offline evidence, NOT a production, safety or regulatory sign-off. | Real-input execution recorded |
| `avp offline-error-evidence` | Opt-in raw-scene annotated FP/FN frames; handle outputs as sensitive data. | Real-input execution recorded |
| `avp offline-error-evidence-verify` | Re-run inference and reproduce actual annotated image bytes and checksums. | Real-input execution recorded |
| `avp offline-inference-compare` | Compare matched replay workloads with conservative latency/FPS budgets. | Real-input execution recorded |
| `avp offline-inference-replay` | Replay 1-2 finite local videos through isolated real detectors. | Real-input execution recorded |
| `avp offline-inference-replay-verify` | Rerun detector on source videos to verify outputs (not repeat exact timings). | Real-input execution recorded |
| `avp offline-labeled-compare` | Conservative, advisory joint model accuracy and performance gate. | Real-input execution recorded |
| `avp offline-labeled-replay` | Measure inference and held-out labels in one isolated local video pass. | Real-input execution recorded |
| `avp offline-labeled-replay-verify` | Re-run source detector and check exact quality and output lineage. | Real-input execution recorded |
| `avp offline-tile-quality` | Advisory same-frame full vs isolated-tiled detection, independent label quality. | Real-input execution recorded |
| `avp offline-tile-quality-verify` | Recompute source/prediction/quality lineage; timing verification not claimed. | Real-input execution recorded |
| `avp offline-visual-slices` | Same-pass independent-label model quality by heuristic image-condition slices. | Real-input execution recorded |
| `avp offline-visual-slices-compare` | Compare same-video same-label condition slices; no automatic model promotion. | Real-input execution recorded |
| `avp offline-visual-slices-verify` | Re-run inference, labels and sampled-frame visual condition accounting. | Real-input execution recorded |
| `avp onnx-preflight` | Check a pinned, trusted ONNX model and optional real inference before deployment. Local model execution is potentially unsafe for untrusted graphs; only load trusted model files. Does not download, train, authorize or deploy anything. | Real-input execution recorded |
| `avp privacy-sanitize` | Create a bounded redacted JSON export without mutating the source artifact. | Real-input execution recorded |
| `avp record-ai-capture` | Capture video and infer from the same bounded source session. | Real-input execution recorded |
| `avp record-ai-capture-adaptive` | Record all frames; selectively infer and mark unevaluated frames explicitly. | Real-input execution recorded |
| `avp record-ai-capture-adaptive-fleet` | Read-only multi-camera per-source quality gate for bounded sessions. | Real-input execution recorded |
| `avp record-ai-capture-adaptive-slo` | Offline bounded-session inference cadence/coverage acceptance gate. | Real-input execution recorded |
| `avp record-ai-capture-adaptive-verify` | Validate full recorded-frame coverage and explicitly sampled inference ledger. | Real-input execution recorded |
| `avp record-ai-capture-queued` | Record every acquired frame; use a bounded round-robin asynchronous AI queue. | Real-input execution recorded |
| `avp record-ai-capture-queued-slo` | Reject any camera with excessive inference latency or unevaluated frames. | Real-input execution recorded |
| `avp record-ai-capture-queued-verify` | Read-only verification of every video, AI decision and queue record. | Real-input execution recorded |
| `avp record-ai-capture-slo` | Read-only bounded host-session throughput and detector timing gate. | Real-input execution recorded |
| `avp record-ai-capture-verify` | Independently re-hash and decode recording and AI evidence. | Real-input execution recorded |
| `avp record-ai-replay` | Offline AI replay of every verified recording frame; no silent skips. | Real-input execution recorded |
| `avp record-ai-slo` | Accept/reject a complete offline replay by detector-only timing thresholds. | Real-input execution recorded |
| `avp record-ai-verify` | Read-only verify every AI output row and original recording hash lineage. | Real-input execution recorded |
| `avp record-events-export` | Create review clips directly from verified recording segments and AI detections. | Real-input execution recorded |
| `avp record-events-verify` | Independently verify clips, detections and recorded segment lineage. | Real-input execution recorded |
| `avp record-fleet-camera-motion` | Conservative global-translation hints on verified selected AVI frames. | Real-input execution recorded |
| `avp record-fleet-camera-motion-verify` | Re-decode source AVI to verify the bounded camera-translation report. | Real-input execution recorded |
| `avp record-fleet-hold-export` | Copy held raw AVI and AI results into a bounded HMAC evidence ZIP; no deletion. | Real-input execution recorded |
| `avp record-fleet-hold-verify` | Verify standalone HMAC held archive and copied AI/video without original sources. | Real-input execution recorded |
| `avp record-fleet-model-compare` | Fail closed on changed video, source quality regression, missing labels or model timing. | Real-input execution recorded |
| `avp record-fleet-model-curation-gate` | Human-only AI curation actions from verified reviewers and AVI metrics. | Independent review pending |
| `avp record-fleet-model-curation-gate-verify` | Re-check all original evidence and reproduce human curation actions. | Independent review pending |
| `avp record-fleet-model-errors` | Audit model FP, FN, confusion and unevaluated frames; preview export is opt-in. | Real-input execution recorded |
| `avp record-fleet-model-errors-verify` | Recompute model errors and check review report and JPEG hashes read-only. | Real-input execution recorded |
| `avp record-fleet-model-quality` | Check independently labeled AP, recall, precision and timing for each camera. | Real-input execution recorded |
| `avp record-fleet-model-review-decisions` | Audit claimed independent reviewers; disagreement never promotes labels. | Independent review pending |
| `avp record-fleet-model-review-decisions-verify` | Verify adjudication against exact queue, original labels, and decision bytes. | Independent review pending |
| `avp record-fleet-model-review-queue` | Build temporal-diverse, per-camera fair human-review queue (no image copies). | Real-input execution recorded |
| `avp record-fleet-model-review-queue-verify` | Independently re-create and verify human-review selection/provenance. | Real-input execution recorded |
| `avp record-fleet-model-visual-similarity` | Bounded AVI pixel/dHash scan; advisory only, does not remove review cases. | Real-input execution recorded |
| `avp record-fleet-model-visual-similarity-verify` | Independently re-decode verified AVI evidence and compare fingerprints. | Real-input execution recorded |
| `avp record-fleet-motion-error-links` | Candidate sampled object-error links, gated by verified AVI translation. | Real-input execution recorded |
| `avp record-fleet-motion-error-links-verify` | Verify motion-adjusted sampled error links from the original AVI. | Real-input execution recorded |
| `avp record-fleet-object-diagnostics` | Diagnose verified AVI object regions; manual review only; no media export. | Real-input execution recorded |
| `avp record-fleet-object-diagnostics-verify` | Re-decode each original AVI and reproduce every ROI diagnostic and hash. | Real-input execution recorded |
| `avp record-fleet-retention-plan` | Read-only AI-aware retention *planning*; no deletions or authorization. | Real-input execution recorded |
| `avp record-fleet-review` | Record a separate-person HMAC review; never authorize footage deletion. | Real-input execution recorded |
| `avp record-fleet-review-verify` | Authenticate review ledger and re-verify source footage; no deletion. | Real-input execution recorded |
| `avp record-fleet-spatial-error-map` | Create coarse per-camera spatial map of selected verified error crops. | Real-input execution recorded |
| `avp record-fleet-spatial-error-map-verify` | Re-validate ROI evidence and reproduce coarse spatial error grid. | Real-input execution recorded |
| `avp record-fleet-split-leakage-audit` | Offline train/validation/test overlap risk screen, not leakage certification. | Real-input execution recorded |
| `avp record-fleet-split-leakage-audit-verify` | Recheck original AVI and reproduce the exact manual split-risk report. | Real-input execution recorded |
| `avp record-fleet-storage-audit` | Read-only fleet inventory; never recover, delete or trust staged recordings. | Real-input execution recorded |
| `avp record-fleet-temporal-error-episodes` | Build sampled spatial-temporal object-error hints, never identity tracks. | Real-input execution recorded |
| `avp record-fleet-temporal-error-episodes-verify` | Re-decode original AVI and reproduce sampled object episode analysis. | Real-input execution recorded |
| `avp record-fleet-visual-shift` | Screen selected error-frame quality cohorts, NOT population/model drift. | Real-input execution recorded |
| `avp record-fleet-visual-shift-verify` | Independently re-decode AVI and reproduce selected-frame shift screen. | Real-input execution recorded |
| `avp record-retention-plan` | Read-only verified recording retention preview; never delete media. | Real-input execution recorded |
| `avp record-segments` | Write bounded MJPG AVI segments from established isolated VideoSource. | Real-input execution recorded |
| `avp record-segments-query` | Read-only timeline search over hash-verified recording chunks. | Real-input execution recorded |
| `avp record-segments-verify` | Independently verify segment checksums, timeline and optional frame decoding. | Real-input execution recorded |
| `avp record-storage-audit` | Read-only disk headroom and interrupted-recording review; NEVER prune. | Real-input execution recorded |
| `avp region-events` | Extract enter/exit/dwell events from track JSONL using one TOML region rule. | Real-input execution recorded |
| `avp region-query` | Read persisted region events without modifying the database. | Real-input execution recorded |
| `avp reid-evaluate` | Gate a learned ReID candidate on retrieval quality, provenance and p95 latency. | Real-input execution recorded |
| `avp reid-open-set-calibrate` | Calibrate a bounded ReID verification threshold under a false-accept ceiling. | Real-input execution recorded |
| `avp release-build` | Build a deterministic, secret-aware ZIP with optional Ed25519 manifest signature. | Real-input execution recorded |
| `avp release-verify` | Verify release paths, manifest hashes and optional Ed25519 signature. | Real-input execution recorded |
| `avp retention-enforce` | Delete expired terminal sessions transactionally and append a retention audit record. | Real-input execution recorded |
| `avp retention-plan` | Preview expired terminal sessions without deleting data. | Real-input execution recorded |
| `avp retention-verify` | Verify the hash-linked retention deletion ledger. | Real-input execution recorded |
| `avp review-case-export` | Package verified local AI clips and previews for offline case review. | Real-input execution recorded |
| `avp review-case-verify` | Verify offline ZIP members and source clip hashes without a database. | Real-input execution recorded |
| `avp review-catalog-decide` | Append human review decision; rejects stale revisions and altered video. | Real-input execution recorded |
| `avp review-catalog-ingest` | Index original, hash-verified review clips without copying the media. | Real-input execution recorded |
| `avp review-catalog-init` | Create a bounded local offline clip review catalog. | Real-input execution recorded |
| `avp review-catalog-search` | Read-only event timeline search with camera, class, status and confidence filters. | Real-input execution recorded |
| `avp review-catalog-verify` | Check local catalog decision chain, stored metadata, and source clips. | Real-input execution recorded |
| `avp review-console-serve` | Run a local-only read-only video review console with token/camera scopes. | Real-input execution recorded |
| `avp review-sample` | Select deterministic, privacy-minimised human annotation review candidates. | Real-input execution recorded |
| `avp review-session` | Render a finished SQLite session with lifecycle event images and timeline. | Real-input execution recorded |
| `avp run` | Run configured sources up to their frame limit. | Real-input execution recorded |
| `avp segment-evaluate` | Evaluate offline polygon segmentation with per-camera IoU/Dice and coverage checks. | Real-input execution recorded |
| `avp segment-image` | Opt-in local SAM2 image masks; no class prediction or temporal video memory. | Real-input execution recorded |
| `avp segment-video` | Opt-in SAM2 prompted video propagation; model not bundled; offline clip only. | Real-input execution recorded |
| `avp segment-video-multi` | Native Meta SAM2 multi-object clip, no network/model download, opt-in only. | Real-input execution recorded |
| `avp segmentation-regression-gate` | Block mask-model regressions, including minority-camera failures (exit 3). | Real-input execution recorded |
| `avp session-export` | Reconcile region events and rule provenance from a read-only DB snapshot. | Real-input execution recorded |
| `avp signing-keygen` | Create an Ed25519 signing keypair without overwriting either destination. | Real-input execution recorded |
| `avp sync` | Pair one RGB and one thermal source by timestamp; no spatial fusion. | Real-input execution recorded |
| `avp validate` | Validate configuration without opening a source. | Real-input execution recorded |
| `avp view-review` | Open a local interactive session event viewer (requires OpenCV GUI). | Real-input execution recorded |
| `avp vision-health` | Run finite source capture, report image freeze diagnostics and quality metrics. | Real-input execution recorded |
