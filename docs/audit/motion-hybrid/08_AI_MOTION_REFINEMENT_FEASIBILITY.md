# 08 — AI-Driven Motion Refinement: tính khả thi cho VeilTalk

Ngày nghiên cứu: **2026-12-11 (Asia/Bangkok)**. Source baseline: `40cf251d0321b0fdd99c055217e3f10936450f72`. Đây là phần bổ sung cho audit 00–07, không sửa các báo cáo trước. **Chỉ nghiên cứu và thiết kế thử nghiệm; chưa sửa code, cài dependencies, tải weights/dataset, export ONNX, huấn luyện hoặc chạy model.**

## 1. Khuyến nghị trực tiếp

**Đáng thử đầu tiên: SmoothNet pretrained cửa sổ ngắn 8 samples, ở nhánh derived body landmarks trước arm solver, chạy local; giữ nguyên face, Hand Landmarker, wrist/twist/finger solvers, rig retargeting và contact validation.** Trước hết đánh giá bằng replay/shadow; chỉ thử đưa vào pose hiển thị nếu không làm giảm fidelity hoặc tăng latency vượt budget đã chốt. Đây là khuyến nghị thử nghiệm, chưa phải kết luận SmoothNet cải thiện VeilTalk.

Căn cứ: implementation SmoothNet là temporal MLP dùng cùng phép biến đổi theo từng kênh, input `[N,C,T]`, không bắt buộc `C=17×3`; có thể thử một subset body mà không tạo chân giả. README cung cấp checkpoint windows 8/16/32/64. Tuy nhiên chưa biết transfer từ noise của các estimator nghiên cứu sang MediaPipe/upper-body webcam ra sao; pretrained không đồng nghĩa phù hợp ngón tay. [SN-model], [SN-readme].

Ba điều kiện quyết định: **đúng checkpoint/config/normalization; evaluation không nhìn tương lai; terms của weights rõ ràng**. SmoothNet `LICENSE` là Apache-2.0 nhưng README vẫn ghi chỉ nghiên cứu khoa học phi thương mại; không coi license badge là bằng chứng đã cho phép phân phối weights trong sản phẩm. Có thể tiếp tục nghiên cứu thiết kế này mà chưa tải hay tích hợp model. [SN-license], [SN-readme].

Giữ phương án thuật toán hiện tại làm baseline và fallback. Motion Matching/learned priors hữu ích cho fallback/activity thiếu quan sát; chúng không tự đo lại động tác thật. AvatarPoser không phải giải pháp webcam thay thế trực tiếp. MotionBERT phù hợp làm comparator 2D→3D về sau, nhưng input topology, whole-body context và temporal policy làm chi phí tích hợp cao hơn. Phân tích dưới tách **FACT** từ source/tài liệu chính thức, **INFERENCE** về VeilTalk, và **NOT MEASURED / NOT VERIFIED**.

## 2. VeilTalk có dữ liệu gì, tại đâu?

### 2.1 Evidence index của source thực tế

| Mã | File, symbol, dòng | Điều kiểm tra |
|---|---|---|
| V1 | [rawTrackingTypes.ts:4](../../../frontend/src/lib/tracking/rawTrackingTypes.ts#L4), `RawNormalizedLandmarkV1`; [rawTrackingMapper.ts:32](../../../frontend/src/lib/tracking/rawTrackingMapper.ts#L32), `mapLandmark`, `mapRawTrackingFrame` 143 | Hợp đồng landmark, visibility, sample timestamps, raw candidates |
| V2 | [trackingPipeline.ts:219](../../../frontend/src/lib/tracking/trackingPipeline.ts#L219), `TrackingPipeline.processFrame`, inference 293–340, worker join 346–378, mapping/publish 381–396 | Cùng snapshot, cadence, blocking, worker acceptance; `sampledAtMs` khác video mediaTime |
| V3 | [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `AvatarMotionProcessor.process`; `processUpperBody` 649, `prepareArmPoseEvidence` 1390, `computeHandMotion` 1273 | Data conversion và các seam trong processor |
| V4 | [avatarMotionProcessor.ts:870](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L870), `solveAnatomicalArmFrames` call; temporal 1041–1047, `applyHandTwist` 1058, wrist 1091–1106, fingers/contact 1215–1238 | Thứ tự arm geometry → temporal → twist/wrist → fingers/contact → packet |
| V5 | [avatarPoseTypes.ts:118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), `AvatarPosePacketV1/V2`, local contact goals 163 | Rest-relative parent-local quaternion; face/gaze khác skeletal rotation |
| V6 | [armTemporalState.ts:169](../../../frontend/src/lib/avatar-motion/armTemporalState.ts#L169), `updateSegmentTemporalOutput`; [upperBodyTemporal.ts:39](../../../frontend/src/lib/avatar-motion/upperBodyTemporal.ts#L39), `UpperBodyQuaternionTemporal.update`; [continuousFingerSolver.ts:233](../../../frontend/src/lib/avatar-motion/continuousFingerSolver.ts#L233), `solve` | History, smoothing, hold/return/reacquire, finger prediction |
| V7 | [handTwistConfidence.ts:86](../../../frontend/src/lib/avatar-motion/handTwistConfidence.ts#L86), `computeHandTwistConfidence`; [handPoseMatching.ts:109](../../../frontend/src/lib/avatar-motion/handPoseMatching.ts#L109), `assignmentCost`; [rawTrackingMapper.ts:67](../../../frontend/src/lib/tracking/rawTrackingMapper.ts#L67), `mapHands`, `mapRawHandCandidates` 106 | Confidence không đồng nghĩa handedness; Hand/Pose matching |
| V8 | [modelLoader.ts:250](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L250), `AvatarModelLoader.load`; [jointSolver.ts:97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97), `solveParentLocalArmRotations`; [coordinateAdapter.ts:6](../../../frontend/src/lib/avatar-motion/coordinateAdapter.ts#L6), `subtract` | Rig/rest/axes, raw↔normalized, conversion Y/Z |
| V9 | [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`; `getFinalArmSnapshot` 608, `applyTarget` 645, corrections 716/794/851 | Packet khác final normalized/raw/skinned pose; renderer còn sửa contact |
| V10 | [motionReplay.ts:6](../../../frontend/src/lib/avatar-motion/motionReplay.ts#L6), `MotionRecordingV1`, `MotionRecorder.record` 64, `rebaseTrackingFrame` 76; [motionBenchmark.ts:18](../../../frontend/src/lib/avatar-motion/motionBenchmark.ts#L18), `benchmarkMotionRecording` | Replay raw/packet/diagnostics/finalPose; comparator không tự đại diện integrated runtime |
| V11 | [package.json:23](../../../frontend/package.json#L23), `onnxruntime-web:1.29.0`; [package-lock.json:2948](../../../frontend/package-lock.json#L2948); [audioQualification.worker.ts:48](../../../frontend/src/lib/audio-lipsync/audioQualification.worker.ts#L48), `runBenchmark` | Có ORT dependency và audio qualification worker WASM/WebGPU; chưa motion inference |
| V12 | [integratedMotionProfile.ts:4](../../../frontend/src/lib/avatar-motion/integratedMotionProfile.ts#L4), `INTEGRATED_MOTION_PROFILE`; [AvatarMotionPreview.tsx:44](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L44), `onFrame`; [avatarTrackingConfig.ts:4](../../../frontend/src/lib/tracking/avatarTrackingConfig.ts#L4) | Baseline đã bật nhiều bộ lọc/constraints, main/hand worker GPU; process gọi theo tracking publish |

### 2.2 Inventory dữ liệu và ý nghĩa

| Dữ liệu | Đang có trong runtime | Space/độ tin cậy/history | Dùng cho AI được đến đâu? |
|---|---|---|---|
| MediaPipe raw landmarks | Face image landmarks/blendshapes/matrix; Pose 33 image + world; Hand tối đa 2 candidates, mỗi tay 21 image + world; V1/V2 | Frame là local-only; typed contract dùng chung kiểu landmark cho image và world, không chứng minh cùng đơn vị | Có thể tạo tensors local; cần space/schema tag rõ, không đưa chung các nguồn vào tensor như cùng frame 3D |
| 2D joint positions | `landmarks[i].x/y` normalized; kích thước video lưu trong frame; pixel `(xW,yH)` có thể tính, chưa có một 2D skeleton H36M17 canonical lưu sẵn; V1/V3 | Aspect correction trong hand matching/arm evidence. CSS mirror không phải data transform | MotionBERT/VideoPose3D cần mapping/normalization; confidence score input không được lấy tùy tiện từ z |
| 3D world landmarks | `pose.worldLandmarks`, `rawHands[].worldLandmarks`; V1/V3 | Pose/Hand có origin/scale riêng; không phải scene-global room coordinates. Depth là ước lượng RGB, không ground truth | Body temporal denoising dùng được qua adapter; không cộng Hand world vào Pose world trực tiếp |
| Geometry trước rotations | Prepared world/image evidence, torso basis, arm directions/pole/elbow branch, wrist source/reconstruction; V3/V4 | Computed trong process, không public pose-source API hoàn chỉnh | Seam tốt để thay một measurement conditioner hoặc thử body-lifter mà giữ solver/retarget |
| Bone rotations / quaternion | `jointRotations`, `headRotation`; V4/V5 | Quaternion delta local so rest normalized rig. V1 head legacy khác V2 đã calibration. Một model AI output SMPL rotation chưa cùng semantic | Cần representation conversion và current parent context; không gán output rotation “world” thẳng vào packet |
| Tracking confidence | Pose visibility; Hand handedness score; matched side quality, palm geometry, freshness, observability/diagnostics; V1/V7 | `mapLandmark` chỉ giữ x/y/z/visibility, không full presence/covariance. Face blendshape score là activation, không confidence pose. Hand label confidence không phải certainty vị trí ngón | Phải giữ observed mask và derived/predicted flag riêng; không tăng confidence chỉ vì AI tạo pose đẹp |
| Temporal history | Arm prior poles/length/branch, target/output quaternions/timestamps; upperbody filters; Hand matching/twist state; finger memory; V3/V6 | State chuyên biệt, không một dense `[T,J,D]` ring buffer chung; duplicate sample không phải observation mới | AI cần buffer riêng theo timestamps/actor/rig generation; không tái dùng state đã lọc làm raw observation mà không ghi provenance |
| Final VRM pose | `applyTarget` baseline, VRM transfer, shoulder raw position, collision/fingertip/final mesh refinements; V9 | `getFinalArmSnapshot` có normalized và raw arm world FK sau draw, sequence có thể cũ hơn packet mới. Chưa canonical full-body final-pose tensor | Đánh giá cả packet và final skin. Không coi packet output là kết quả cuối cùng người dùng nhìn thấy |
| Replay/ground truth | Recording hỗ trợ raw, packet, diagnostics, `finalPose?:unknown`; V10 | Optional snapshot không phải mocap truth; số frame/bytes giới hạn; calibration lúc bắt đầu quan trọng | Đủ làm paired replay; chưa đủ để chứng minh absolute 3D accuracy |

### 2.3 Các điểm chèn AI mà không viết lại engine

```mermaid
flowchart TD
  MP[MediaPipe observations local] --> Raw[RawTrackingFrame giữ nguyên]
  Raw --> S1[Seam 1 derived body landmarks AI hoặc math conditioner]
  S1 --> Solver[Existing body geometry và parent local solver]
  Solver --> S2[Seam 2 optional pose residual trước contact]
  S2 --> Rest[Existing temporal twist wrist finger processing]
  Rest --> Contact[Existing constraints contact ownership]
  Contact --> Packet[Pose packet]
  Packet --> Render[Renderer VRM và final contact corrections]
  Render --> QA[Final normalized raw skin diagnostics]
  Raw --> Replay[Replay và shadow comparison]
  QA --> Replay
```

Sơ đồ là **đề xuất seam**, không implementation mới. Thứ tự thật có filters xen trong solver; V3/V4/V9 là call chain hiện hành.

| Seam | Phương án | Độ thay đổi dự kiến / rủi ro |
|---|---|---|
| 1: sau mapRawTrackingFrame, trước `process` hoặc thay `PoseDepthConditioner` đầu process | AI body landmark refinement; ưu tiên thử SmoothNet body positions | Có thể bọc ở preview/harness bằng derived-frame adapter, không sửa solver math. Không mutate raw recording; không tự reset sample age. Phải kiểm tra world/image consistency; tránh chồng thêm cùng loại smoothing |
| 1b: trong prepared arm evidence trước `solveAnatomicalArmFrames` | Refine wrist depth/endpoint hoặc elbow evidence theo confidence | Cô lập arm hơn; cần interface nhỏ trong processor, không có public hook sẵn. Phải preserve raw visibility/identity/branch evidence |
| 2: sau geometry solve, trước temporal/twist/contact | AI rotation/geometry residual | Giữ current parent/rest semantics, clamp rồi recompute downstream wrist/palm/IK context. Không thể chỉ sửa một quaternion mà giữ cached targetWorldRotation cũ |
| 3: trước packet xuất ra | Post-solver rotation refinement | Ranh giới API dễ bọc nhưng contact đã chạy và local anchors/ownership có thể mất nhất quán. Chỉ dùng shadow hoặc recompute constraints/contact; không phải ưu tiên integration |
| 4: sau final VRM update/render corrections | Không đề xuất AI bone writer ở đây | Viết sau validation phá single-owner/contact guarantees, raw/normalized sync. Final pose nên là điểm đo chất lượng, không một nguồn tự ghi bone nữa |

**Runtime local dự kiến:** một refinement worker có queue bounded/latest-only và sequence/rig-generation tags; không đưa AI thành synchronous block trong `onFrame`. Khi kết quả cũ, thiếu history, timeout hoặc fail quality gate, dùng current mathematical path. Không trộn refined shoulder/elbow ở thời điểm cũ với Hand/face mới mà không time-align. Inference time, queue age, look-ahead và total pose age là các metric khác nhau. Mọi latency trên VeilTalk: **NOT MEASURED**.

## 3. Phân biệt các họ phương pháp

Motion Matching là truy hồi sample gần nhất trong database, không nhất thiết có neural network. Learned Motion Matching học thay các phần truy hồi/tiến thời gian/giải mã, thường gắn với database và control features cụ thể. Learned Motion Prior mô hình hóa phân bố chuyển động hợp lý để regularize/complete; nó không chứng minh hành động được suy ra là hành động người thật đã làm. Neural IK học ánh xạ geometry/effectors sang rotations; bản pretrained thường có body schema riêng. MotionBERT là learned body representation/lifting; SmoothNet là temporal pose refiner. AvatarPoser cần sparse 6DoF motion sensing; HuMoR kết hợp learned prior và test-time fitting. [LMM-paper], [LMM-code], [HM-project], [NIKI-model], [MB-readme], [SN-model], [AP-paper].

### 3.1 Input/output và khả năng quan sát

“Có thể” trong cột chất lượng là **INFERENCE/tiềm năng**, trừ khả năng được paper chứng minh trên dataset của nó. Không phương pháp nào trong bảng đã chạy trên VeilTalk.

| Phương pháp | Input → output chính thức/đại diện | Webcam RGB đơn / thân trên | Hand và fingers | Jitter / occlusion / khớp thiếu |
|---|---|---|---|---|
| Motion Matching | Query features từ pose/velocity/trajectory → frame/pose database, transition/inertialization; [LMM-code] | RGB chỉ gián tiếp qua tracker thành query; cần features/database cho seated upper body | Chỉ nếu database/feature có hand pose; không tự track ngón | Transition tự nhiên hơn nhưng có thể đổi ý định; thiếu joint thì retrieval dùng observed mask/IK do ta xây, không tự đo lại |
| Learned Motion Matching | Query/latent state → projector/stepper/decompressor → pose; [LMM-paper] | Không có pretrained webcam denoiser chung; upperbody cần data/control features phù hợp | Không finger reconstructor mặc định | Học phong cách/database, không giải noise/confidence ngoài training domain; completion là prior |
| Learned Motion Prior | Past body state/latent + observation objective → plausible motion distribution/sequence; HuMoR là concrete example; [HM-model] | Có thể regularize body webcam nếu adapter và fitting phù hợp; thiếu pelvis/legs làm prior ảnh hưởng mạnh | Body prior không tự có 21-point hand/finger model | Có khả năng fill gaps; dễ biến ambiguity thành motion hợp lý nhưng sai thật; uncertainty phải giữ |
| Neural IK, cụ thể NIKI | NIKITS dùng `pred_xyz_29`, `pred_sigma`, `pred_beta`, `pred_phi` → SMPL 24-joint rotation representation và body output; [NIKI-model] | Demo RGB qua upstream HybrIK; MediaPipe33 không cung cấp cùng schema/shape/twist uncertainty | Body joints đến wrist; không articulated fingers | Thiết kế chịu joint estimate error; không tự đảm bảo temporal smoothness, missing-effectors hay contact trong VRM |
| MotionBERT | H36M17 2D `(x,y,confidence)` sequence → motion embedding; pose head → root-relative 3D body; mesh head riêng; [MB-readme], [MB-infer] | Có qua 2D detector; upperbody là subset full-body model, crop/missing hips/legs là domain gap | Có wrist position; không palm orientation/finger joints | Mask/noise pretraining hỗ trợ robustness trên benchmark; không bảo đảm complete tay khuất của người ngồi; cần correct pose head, encoder embedding chưa phải pose |
| SmoothNet | `[N,C,T]` 2D/3D positions hoặc continuous 6D rotations → refined window; [SN-model] | Có thể nhận MediaPipe pose trajectories; temporal per-channel nên subset upperbody khả thi | Có thể nhận tensor channels bàn tay về kiến trúc; **chưa có bằng chứng pretrained finger/wrist-twist fidelity** | Mục tiêu giảm jitter; bridge lỗi ngắn từ context, không spatial/anatomical missing-joint reasoning hoặc visibility model |
| AvatarPoser | Head + 2 hand/controller global positions/orientations và velocities theo history → 22-joint SMPL body rotations/root, rồi IK; [AP-paper] | **Không direct RGB webcam**; cần 6DoF chung hệ world, khác MediaPipe camera-relative estimates | Hand là input end effector; không fingers output | Temporal full-body inference từ sparse trackers; che tay webcam không phải missing-controller distribution được bảo đảm |
| HuMoR | Previous body state + latent → next-state distribution; TestOpt fit 2D/3D/RGB(-D) observations → SMPL+H body motion/shape; [HM-project], [HM-readme] | Có RGB qua fitting, không drop-in streaming; full-body/floor/camera assumptions khó với seated crop | Dùng SMPL+H body asset không chứng minh học/refine articulated fingers | Có noisy/partial observation fitting; generative prior không loại ambiguity, optimizer có thể chọn motion sai |
| VideoPose3D (bổ sung) | Temporal 2D body keypoints → 3D joints qua dilated temporal conv; [VP-model], [VP-doc] | Monocular lifting phù hợp loại input; upperbody subset vẫn cần full configured topology | Body wrist; không palm/fingers | Temporal context có thể giảm instability; không dedicated hand/occlusion completion model |
| HumMUSS (bổ sung) | 2D body keypoints/confidence + causal state → 3D body/mesh representations; [HUM-paper], [HUM-supp] | Paper có causal variant và variable-FPS motivation; upperbody crop vẫn là gap | Không finger tracking được xác nhận | State-space context có ích realtime; public usable artifact/license chưa xác minh nên chưa phải lựa chọn thực hành |

**Không dùng AI để tạo confidence giả:** visibility thấp/missing vẫn ghi missing; output tách observed/refined/predicted. Không thêm zeros/duplicated hips như “observed legs” chỉ để đủ 17 joints. NIKI sigma, MotionBERT confidence và VeilTalk handedness score có nghĩa khác nhau (V1/V7; [NIKI-model], [MB-readme]).

### 3.2 Pretrained, training và license theo từng lớp

Code license, training dataset license, parametric body-model license và checkpoint license là **các lớp khác nhau**. “Có weights” chỉ xác nhận tác giả cung cấp đường dẫn; audit chưa tải/hash hay kiểm tra nội dung artifact. “UNKNOWN” dưới đây là thiếu chứng cứ công bố đủ rõ cho lớp đó, không suy ra tự do sử dụng.

| Phương pháp | Pretrained / có cần train lại? | Source code | Dataset / weights / body model |
|---|---|---|---|
| Motion Matching | Pretrained weights: không áp dụng cho search cổ điển. Không cần neural training; cần database, feature extraction/index; chưa có seated webcam corpus phù hợp trong VeilTalk | Example orangeduck MIT; [MM-license] | Demo data từ LAFAN1 CC BY-NC-ND-4.0, không lấy MIT code license áp cho motions; [LAFAN-license]. Có thể thay bằng corpus sở hữu/quyền dùng rõ |
| Learned Motion Matching | Có example training/inference pipeline; bundled pretrained artifacts chưa xác minh. Thay database/query features thường phải retrain decompressor/projector/stepper; không chọn cho yêu cầu pretrained không-training lúc này | Cùng MIT example; [MM-license], [LMM-code] | Database LAFAN1 terms riêng; quyền sử dụng/redistribute demo network artifacts chưa được xác lập riêng trong audit |
| Learned Motion Prior | Không có “generic pretrained prior cho mọi rig”; HuMoR có checkpoints để thử research, VeilTalk adaptation có thể cần fine-tune/teacher-data sau này | Phụ thuộc concrete prior; HuMoR MIT [HM-license] | HuMoR/AMASS/SMPL+H terms ở hàng HuMoR; không đồng nhất prior family với một license |
| Neural IK / NIKI | Official pretrained có link; thử original task không cần train. MediaPipe adapter/uncertainty/shape/twist khác nên chưa biết có cần fine-tune | Chưa xác minh được grant LICENSE độc lập của NIKI từ README/tree đọc; **UNKNOWN**, không mặc định MIT | Config dùng H36M/3DPW/MPI-INF-3DHP; weights license độc lập **UNKNOWN**; SMPL asset có terms riêng. [NIKI-readme], [NIKI-config], [NIKI-model] |
| MotionBERT | Có pretrained encoder/Lite và task-specific fine-tuned weights; không phải mọi checkpoint có pose head. Có thể thử mapped body input không train, domain transfer UNKNOWN | Apache-2.0; [MB-license] | Pretraining AMASS/H36M và 2D data, task head theo dataset; [MB-pretrain]. Explicit checkpoint redistribution/use terms chưa được xác lập riêng; không coi code Apache là toàn bộ quyền weights |
| SmoothNet | Official 8/16/32/64 windows; pretrained temporal refiner có thể thử mà không train. Match checkpoint architecture, output size và preprocessing trước; không sửa window rồi load weights khác shape | LICENSE Apache-2.0 **nhưng README ghi non-commercial scientific research**, cần làm rõ mâu thuẫn; [SN-license], [SN-readme] | Checkpoint provenance AIST-VIBE/3DPW-SPIN/H36M-FCN khác nhau. Artifact terms chưa xác minh riêng; dataset có terms riêng, không chọn production weights chỉ vì download được |
| AvatarPoser | Có official pretrained link; không cần train để reproduce tracker-input task. Webcam-derived 6DoF noisy signals có thể cần adaptation, chưa chứng minh zero-shot | MIT; [AP-license], [AP-readme] | AMASS subsets và SMPL+H/DMPL requirements; checkpoint license riêng chưa xác minh. Không dùng code MIT thay body-model license |
| HuMoR | Official model/HuMoR-Qual/initial-state checkpoints; không train để chạy fitting gốc. MLP prior feedforward khác cả fitting system | MIT; [HM-license] | AMASS noncommercial; SMPL+H bắt buộc, VPoser cho fitting init; checkpoint terms riêng chưa xác minh; [HM-readme], [AMASS], [MANO-license] |
| VideoPose3D | Official H36M243/HumanEva27 checkpoints; causal architecture có, **không mặc định các weights được liệt kê là causal-trained**. Cần causal checkpoint thích hợp hoặc adaptation/retraining nếu muốn reproduce causal quality | CC BY-NC-4.0; README đề cập code/models; [VP-license], [VP-readme] | H36M/HumanEva terms riêng. Không chuyển pretrained symmetric model thành validated causal model chỉ bằng flag |
| HumMUSS | Paper có pretrained/finetuned experiments; **public official checkpoint availability NOT VERIFIED** trong nguồn tìm được | Public official code/license **NOT VERIFIED** | Theo paper dùng pretraining data kiểu MotionBERT; dataset terms riêng. Weights/license UNKNOWN; [HUM-paper], [HUM-supp] |

Dataset/body-model source đã kiểm tra: [AMASS] giới hạn nghiên cứu/giáo dục/nghệ thuật phi thương mại và hạn chế phân phối; [H36M-license] giới hạn academic use miễn phí, có hướng liên hệ commercial; [MANO-license] terms research cho software/data, và [SMPL-FAQ] phân biệt model/body licensing. [AIST-data] liên kết terms của AIST Dance Video Database; không coi video/music/annotation là cùng một license. Với 3DPW/MPI-INF-3DHP/HumanEva, audit này **chưa xác lập đầy đủ terms của đúng artifact/checkpoint**. Không tự kết luận các hạn chế dataset tự động biến thành một license cụ thể cho mọi weights; phải đối chiếu artifact lineage/terms khi chọn model.

Đối chứng neural IK khác: official SMPL-IK code có [SMPLIK-license] cho nghiên cứu học thuật phi thương mại; không dùng checkpoint reproduction từ bên thứ ba như bằng chứng weights chính thức đã được cấp quyền. Vì thế “Neural IK có trên GitHub” chưa thỏa tiêu chí pretrained chi phí thấp và chạy browser.

### 3.3 Realtime, ONNX, browser và VRM

Các nhận định ONNX dưới đây là **INFERENCE từ operators/kiến trúc**, không phải export đã chạy. Tất cả model latency, p95, CPU/GPU usage và E2E trên VeilTalk đều **NOT MEASURED**. Không lấy FPS throughput trên server GPU chia ra làm cam kết latency browser batch=1.

| Phương pháp | CPU/GPU thường và độ trễ | ONNX/browser | Kết hợp Three.js/VRM |
|---|---|---|---|
| Motion Matching | Search/feature size phụ thuộc corpus; có thể CPU realtime với index/budget phù hợp; chưa đo corpus VeilTalk | Không cần ONNX; example có Emscripten web build [LMM-code]. Port/query layer vẫn phải làm | Database pose retarget thành buffer; blend + IK, không cạnh tranh bone writers |
| Learned Motion Matching | NN inference có thể nhẹ hơn database lớn; chi phí offline training/data preparation cao | Có thể port network inference sang WASM/ONNX, chưa xác nhận artifact/export parity | Output cần full rig/rest/scale adapter; đổi feature schema thường kéo retraining |
| Learned Motion Prior | Decoder forward có thể nhanh; **optimization dùng prior** có thể rất chậm. Không có tốc độ chung cho cả họ | Prior MLP có thể export; test-time optimization/autograd/SMPL system không biến thành một ONNX graph chỉ nhờ export decoder | Pose/sequence phải project theo current rig, constraints và observed joints; ưu tiên offline diagnostic |
| Neural IK / NIKI | Original setup PyTorch/CUDA; chưa có consumer CPU/browser timing được xác nhận. Nonlinear fitting không phải cùng cost với feedforward IK | Core flow có khả năng tách, nhưng random latent, PyTorch3D rotations và SMPL layer cần deterministic wrapper/operator audit; [NIKI-model] | SMPL24 output phải retarget, không cùng VRM local deltas; giữ face/hands riêng |
| MotionBERT | Lite là lựa chọn nhẹ hơn full encoder; temporal attention và long windows tăng compute/memory; không giả định causal streaming | Linear/attention/LN/reshape có thể export với fixed shape; public checkpoint chưa được audit ONNX parity/operator coverage. Không biến encoder thành pose head bằng reshape | 3D body joints → current solver/retarget; face/palm/fingers vẫn dùng pipeline hiện tại |
| SmoothNet | MLP nhỏ là ứng viên CPU/WASM hợp lý; cạnh tranh GPU hiện đang dùng cho MediaPipe/render cần đo, chưa bảo đảm realtime | Linear/LeakyReLU/Add, eval-mode dropout off: ứng viên export đơn giản nhất trong danh sách; fix N/C/T theo checkpoint để thử trước; [SN-model] | Refinement ở positions trước solver ít đổi rig logic nhất; 6D rotation variant là thử nghiệm riêng, không lọc quaternion 4 hệ số tùy tiện |
| AvatarPoser | Paper có speed network cao, nhưng cần IK sau forward và input 6DoF đúng; không suy tốc độ toàn pipeline webcam | Transformer core có thể export; root/FK/IK/body assets còn ngoài graph. Chưa official browser integration được xác nhận | Retarget SMPL22; webcam không cung cấp chính xác input sensing mà paper giả định |
| HuMoR | TestOpt official là multi-stage whole-sequence/batched fitting; không chọn làm refinement realtime đầu tiên | Decoder export khả thi về nguyên tắc; fitting gồm optimization/SMPL/initialization không phải một forward ONNX realtime; [HM-readme], [HM-model] | Dùng offline reconstruct/teacher/reference **không phải ground truth**, rồi retarget; không ghi final VRM bones trực tiếp |
| VideoPose3D | Causal temporal conv phù hợp streaming hơn bidirectional lifting; fixed receptive field và CPU/GPU performance vẫn phải đo | Conv/BN/ReLU là hướng export khả thi, nhưng cần causal-trained weights tương ứng; original Python support chưa phải ORT-Web support | 3D joints → current body solver; không thay face/hand/finger pipeline |
| HumMUSS | Paper có recurrent causal inference, hợp mục tiêu dynamic cadence hơn long-window attention về thiết kế | State export, complex/SSM operations và step-state I/O cần audit; public artifact chưa xác minh nên chưa đề xuất implementation | Nếu có artifact, thêm body-source adapter; chưa bằng chứng VRM/browser runtime |

**Bằng chứng hiệu năng công bố, tách khỏi benchmark của VeilTalk:**

- SmoothNet paper §5.1 ghi model khoảng **0.33M parameters** và GPU throughput **46.8k fps trên A100-SXM4-40GB**; có số throughput CPU nhưng chưa xác lập đủ CPU model/batch/timing protocol để dùng làm budget. Các con số là report của tác giả, không bao gồm MediaPipe, frame buffering, browser/VRM/render và không phải end-to-end measured ở máy người dùng. [SN-paper].
- AvatarPoser paper nêu **tối đa 662 fps cho network**; §4.4 đo network trên **NVIDIA RTX 3090**, đồng thời báo IK **khoảng 6 ms/iteration**, dùng **5 iterations**. Không dùng 662 fps để kết luận final-pose latency là 1/662 s. Input vẫn là headset/controllers/head-hand 6DoF. [AP-paper, §4.4][AP-paper].
- HuMoR supplementary Table 7 ghi fitting **90-frame/3 s sequences**, ví dụ i3DB RGB mean sequence time **6.42 phút**, batch size **6**; phần hardware cụ thể của số này chưa xác minh đầy đủ trong audit. Đây là sequence optimization, không decoder-forward latency. [HM-paper, supplementary Table 7][HM-paper].
- HumMUSS paper Fig.8 so causal sequential inference trên **A100 80GB, batch 32**, báo cải thiện **11.1× latency** và **3.8× GPU memory** so comparator MotionBERT ở 243 frames. Đây không phải bằng chứng browser/consumer CPU nhanh tương ứng. Public deployable pretrained package chưa xác minh. [HUM-paper].

Với MotionBERT/NIKI/VideoPose3D và demo Motion Matching/LMM, báo cáo không có đủ **latency batch=1 + hardware + online buffering semantics** chính thức đã kiểm tra để so số trực tiếp. Ghi **NOT ESTABLISHED FOR THIS USE CASE**, không tự ước lượng FPS.

### 3.4 Những rủi ro thường bị bỏ qua

1. **Temporal window không đồng nghĩa latency cố định.** Nếu cần output ở frame giữa cửa sổ, look-ahead phải tính thêm theo sample cadence. SmoothNet forward có thể chỉ nhận cửa sổ `[t-W+1,t]` rồi lấy output slot cuối: đề xuất này không dùng future samples ở runtime, nhưng chưa có chất lượng đo tương đương evaluation gốc. `slide_window_to_sequence` chính thức average nhiều windows cho cùng timestamp; dùng cả các windows kết thúc sau t là offline leakage. [SN-window], [SN-model].
2. **Warmup khác steady-state delay.** Với W=8, cần 7 history intervals trước khi buffer đầy nếu không pad; thời gian là `7 / actual_sample_rate`, không lấy camera ideal FPS làm actual rate. Sau warmup, endpoint-only mode không đòi future wait, nhưng vẫn có inference/queue/filter phase lag. Padding/startup bypass và cadence resampling cần ghi riêng.
3. **Model không nhận timestamps có thể hiểu sai động tác nhanh/chậm.** Current detector outputs không đều và có duplicate/not-sampled (V1/V2/V6). Buffer theo distinct observations; resample chỉ từ quá khứ, log imputation/gaps. Không lấy render 60 Hz làm 60 measured Pose samples. Timestep mismatch pretrained là domain shift, không được “sửa” bằng confidence 1.
4. **Vị trí joint không quyết định axial twist/finger pose.** Shoulder–elbow–wrist giống nhau vẫn có thể pronation/supination khác; body lifting không thay được palm orientation/Hand solver. V4/V7/V8. Đây là lý do giữ wrist/twist/fingers, ngay cả khi body smoother giảm jitter tốt.
5. **Pose đẹp nhưng sai là failure.** Prior/retrieval có thể trả elbow ở phía hợp lý nhưng người thật giơ sang phía khác. Khi joint bị khuất, chỉ đánh giá bằng reference độc lập mới gọi đó là accuracy gain; nếu không có reference chỉ báo plausibility/completion hypothesis.

## 4. Đánh giá năm phương án kiến trúc

Phần này dùng nhãn **ARCH-A…E** để tránh nhầm với ba nhánh experiment **EXP-A/B/C** bên dưới. Chất lượng/latency/effort là đánh giá định tính, chưa có số ngày/chi phí/FPS tự tạo.

| Phương án | Chất lượng dự kiến và giới hạn | Rủi ro / độ trễ | Chi phí phát triển / bảo toàn nghiên cứu |
|---|---|---|---|
| ARCH-A: tiếp tục math engine | Tốt cho lỗi có replay: cadence, confidence/hysteresis, pole singularity, current-parent conversion, smoothing ownership. Không học motion distribution mới | Ít domain/license dependency; tune mạnh có thể tăng lag hoặc làm mất gesture nhỏ. Latency chưa đo | Thấp–trung bình, tận dụng toàn bộ solver/rig/diagnostics, là baseline/fallback bắt buộc |
| ARCH-B: AI landmarks trước solver | Phù hợp nhất cho temporal denoising body observations; SmoothNet endpoint thử đầu. Giữ giải hình học/retarget theo model | Filter stacking, world/image disagreement, stale sample, hallucinated points; cần constraint/quality gate và bounded async results | Trung bình ở adapter/buffer/eval, ít thay solver; bảo toàn giá trị math engine |
| ARCH-C: AI rotations sau solver | Có thể sửa output jitter/pose priors, không cần đổi detector | SO(3), rest/parent domain, twist/finger/contact context dễ sai; sau final contact thì không an toàn. AI có thể làm đẹp lỗi upstream | Trung bình–cao; cần pre-contact seam, recompute downstream constraints, per-bone owner và residual logs |
| ARCH-D: pretrained body solver, giữ face/hand | MotionBERT/VideoPose3D/NIKI có thể thay body estimation/lifting nếu mapped input đúng | Full-body trained domain khác seated crop; missing legs, root/scale/twist conventions; không bảo đảm chính xác hơn MediaPipe world | Cao: topology, normalization, body→rig adapter, checkpoint/head/causal validation; giữ face/fingers nhưng thay nhiều body contribution |
| ARCH-E: motion DB + tracking + IK | Tự nhiên cho idle, activity và short loss; có thể chọn plausible body complement | Retrieval bias, sample coverage, jumping motion modes, license corpus; đẹp không đồng nghĩa faithful. Search/inertialization/IK cost cần đo | Trung bình–cao, cần corpus/features/contact/controller; Motion Matching thường không cần train, LMM có thể cần. Giữ engine làm observed-motion source |

**Thứ tự ưu tiên nghiên cứu mới:** ARCH-A làm control → ARCH-B/SmoothNet shadow trial → ARCH-C rotation-domain chỉ nếu evidence cho thấy geometry/refinement vị trí không đủ. ARCH-D là comparator/body-lifter study sau khi có reference và causal checkpoint thích hợp; ARCH-E dành cho missing-observation/activity, không dùng để công bố tăng tracking accuracy. Không cần làm external-animation POC 1 của báo cáo 07 trước khi thử AI refinement offline; hai hướng nghiên cứu độc lập.

## 5. Thiết kế ứng viên SmoothNet cụ thể

### 5.1 Phạm vi hẹp, có thể rollback

- **Input đầu tiên:** chỉ Pose body-world channels có finite/visibility đủ, ưu tiên shoulder/elbow/wrist; giữ untouched raw frame + original image evidence + sample times. Adapter xác định đơn vị/axes/root normalization từ đúng checkpoint/training-data convention. Loader dataset chính thức lấy 3D từ precomputed `joints_3d`, không cung cấp phép chứng minh rằng MediaPipe world metres hay shoulder-centered coordinates plug-in trực tiếp. [SN-dataset].
- **Không giả topology bắt buộc:** model temporal không trộn C nên không cần ép 33→17 hoặc thêm invisible legs để gọi forward. Nhưng C-flexibility là structural fact, **không bảo đảm scale/axis/translation/finger-domain invariance**. So checkpoint/domain normalization trên replay trước. [SN-model].
- **Giữ observed anchors:** initial trial có thể chỉ thay elbow/wrist derived measurements, giữ shoulder/torso/head raw cho calibration; đây là adapter design phải đo, không phải preset từ paper. Nếu root normalization không tin cậy khi hips ngoài frame, chạy shadow/bypass thay vì dùng synthetic pelvis với confidence cao. Khi đổi normalization mode, reset buffer và blend re-entry.
- **Quality gate:** finite + original sample age + limb-length/visibility/2D direction consistency + bounded correction; output không có calibrated uncertainty thì không tự nhận certainty. Nhiều source world/image ở `prepareArmPoseEvidence` phải thống nhất (V3). AI candidate mâu thuẫn image/depth evidence thì reject/bypass, không xóa raw evidence để solver “đồng ý”.
- **Output:** derived body observations cùng timestamp input, tagged refined/predicted; current body solver + rig retarget + wrist/twist/finger + contact vẫn chạy. Short missing samples giữ loss state/fallback gốc; **lần thử đầu không yêu cầu SmoothNet suy complete tracking loss** vì input graph không có explicit missing mask.

### 5.2 Cửa sổ, backend và checkpoints

Chọn một official checkpoint short-window có config xác minh được; instantiate đúng encoder/resblock count/hidden/output shapes, không lấy mặc định class hay YAML window=100 làm mô tả mọi checkpoint. Thử endpoint-only, batch=1, float32, window trailing; reset khi rig generation/identity/video geometry đổi hoặc gap vượt policy. Trung tâm-window/offline aggregate chỉ là **oracle comparison** riêng, không trộn vào realtime result. [SN-model], [SN-config], [SN-window].

**Ưu tiên thử WASM CPU trước**, vì graph MLP đơn giản và integrated profile đã yêu cầu GPU cho main/Hand MediaPipe (V12); đây là cách cô lập contention, chưa phải kết luận CPU nhanh hơn GPU. Sau đó so WebGPU bằng cùng tensor replay và batch=1. V11 cho thấy có ORT Web 1.29.0 và audio qualification worker tạo session từ `modelBuffer`, chọn `wasm`/`webgpu`, hash model, warmup/run/cleanup. Có thể tái dùng **mẫu lifecycle**, không dùng code audio benchmark zero-tensor như fidelity test motion.

[ORT-Web] hỗ trợ inference local qua JS API; [ORT-WebGPU] yêu cầu kiểm tra backend/operator/device/browser, không bảo đảm mọi ONNX export chạy được. Chưa chạy exporter/PyTorch/ONNX checker/ORT session cho SmoothNet trong audit. Chưa có official ready-to-use SmoothNet ONNX artifact được xác minh; **ONNX conversion status: NOT VERIFIED**.

Export study sau audit cần: eval mode, fixed shapes, exclude training/loss/SMPL evaluation modules khỏi graph, freeze selected output slot hoặc chọn slot trong adapter; test PyTorch↔ONNX↔ORT-WASM/WebGPU numerical parity trên real tensors và pathological cases. Smoothing rotation-domain nếu thử sau phải dùng representation continuous 6D→orthonormal matrix→quaternion hoặc tangent residual có giới hạn, rồi joint/contact projection. Không average thẳng `qx/qy/qz/qw` như bốn positional channels; [SN-geometry], V5/V8.

### 5.3 Privacy và tài nguyên

Refinement worker chỉ nhận tensors/metadata body, **không cần RGB images**. Weights/runtime assets có thể được lưu local/cache sau lần chuẩn bị; model load từ file/static assets khác với upload webcam. Thiết kế không gọi server inference, không truyền video/landmarks lên server, không có telemetry tensors mặc định. Verify bằng network log khi benchmark, rồi chạy offline sau load. Đây là yêu cầu cho POC tương lai, không tuyên bố đã kiểm tra network của một AI feature chưa tồn tại.

Khi model chưa sẵn sàng, warmup, error, timeout, backlog hoặc bad candidate, engine hiện tại tiếp tục chạy. Không freeze render chờ worker; không refresh sample timestamp để che inference latency; không viết trực tiếp vào visible skeleton. Chỉ buffer lịch sử bounded trong RAM theo actor/session; báo memory thật gồm model weights, tensors và runtime, không chỉ size file.

## 6. Thử nghiệm A/B/C cùng nguồn chuyển động

### 6.1 Ba nhánh chính và điều kiện công bằng

| Nhánh | Định nghĩa | Điều giữ cố định |
|---|---|---|
| **EXP-A — Current** | Chính xác current integrated profile V12, bao gồm các conventional filters đã có; không gọi đây là “unfiltered baseline” | Raw recording/timestamps, rig/model, calibration/warmup, renderer, contact settings, selected body mask, camera/input reference |
| **EXP-B — Conventional refinement** | Cùng seam body-conditioning như C, dùng ordinary adaptive OneEuro hoặc causal exponential/vector smoother được tune trên validation split; thay tầng được chọn thay vì nhân đôi mọi filter | Cùng preprocessing normalization, gate, queue policy và downstream solver/filters như C; tune-budget/latency budget công bố |
| **EXP-C — AI refinement** | Cùng seam/input mask/gate của B, SmoothNet pretrained endpoint-only, không train/fine-tune | Cùng filter ownership downstream; khác đúng refinement algorithm + cost của model. File hash/config/backend và output-slot policy phải ghi |

Cần chốt thay thế **tầng cụ thể** trước run: ví dụ selected Pose conditioning branch tại process dòng 792, không vừa bật nó vừa thêm vector smoothing mà không ghi config. A giữ nguyên current behavior; B/C dùng adapter refiner có cùng input-derived contract. Có ablation riêng C+legacy filters hoặc C6D nếu cần, không dùng chúng như nhánh C duy nhất rồi quy mọi lợi ích cho AI. Ghi packet trước contact và final skin sau contact để thấy constraints che lấp/khôi phục lỗi của refiner (V3/V4/V9).

**Matched-latency comparison:** B và C đều chỉ dùng past/current samples; nếu C thử fixed lag/look-ahead, cho B cùng delay và tách bảng kết quả khỏi causal case. Baseline A report ở wall-clock thật. Không offline time-shift C để trông accurate hơn mà quên cộng delay. Có thể báo lag-aligned shape error như metric phụ, luôn kèm unaligned error/latency.

### 6.2 Nguồn dữ liệu và reference

1. Record **một lần**, replay ba nhánh trên cùng raw frames; original detection output/ordering/confidence/loss flags không regenerate mỗi run. MotionRecorder đã lưu raw/packet/diagnostics/finalPose, nhưng vẫn cần tag finalPose sequence tương ứng vì draw có thể trễ packet (V9/V10).
2. Dùng một recording profile/camera cố định cho algorithm study; sau đó live full-pipeline study riêng cho compute/contention/drops. Offline replay tốt không chứng minh camera+MediaPipe+AI+VRM realtime.
3. Có neutral/calibration prefix đủ trước scoring; reset processor/refiner state như nhau cho từng run. Không tune trên test subject/sequence; chia validation/test theo người và session để giảm overfit.
4. **Reference fidelity:** ưu tiên clip test có synchronous independent 3D/multi-view/mocap reference trong môi trường đánh giá, không phải yêu cầu người dùng sản phẩm mang sensor. Nếu chỉ webcam đơn, annotate observed 2D joints/gesture/time events và ràng buộc geometry đã biết; absolute 3D/wrist twist/finger accuracy ở phần không quan sát được là **UNKNOWN**.
5. Controlled corruption replay: từ sequence có reference, tạo noise/dropout/outlier/left-right-label swap theo cùng mask/seed cho A/B/C, giữ clean input riêng. Đây là synthetic robustness test, không thay real occlusion/detector error; chưa tạo hay chạy corruption trong audit.
6. Giữ raw/body-space comparison riêng model-retarget comparison. Human proportions khác VRM nên không đo “avatar wrist world error vs human metres” trực tiếp; dùng limb-normalized endpoints/directions và đúng reference space.

### 6.3 Kịch bản bắt buộc

| Kịch bản | Ground-truth/annotation cần có | Metric/failure cần bắt |
|---|---|---|
| Giơ tay trái / phải, rồi giữ | Active side, onset/apex/end, shoulder–elbow–wrist paths | Side accuracy, endpoint/direction error, angle limits, amplitude loss, static jitter sau giữ |
| Xoay cổ tay | Palm-facing orientation/pronation reference khi có; body endpoints có thể gần không đổi | Forearm twist/wrist swing fidelity; refiner body không được làm hỏng Hand solver; nếu thiếu orientation reference không báo twist accuracy tuyệt đối |
| Vẫy chậm / nhanh | Chu kỳ, biên độ, phase/onset; người giữ body tương đối ổn | Phase lag, frequency/amplitude preservation, peak error, false “smoothness gain” vì làm yếu motion |
| Đưa tay về trước camera | Reference depth sign/trajectory hoặc multi-view | Depth/foreshortening error, elbow branch changes, mean body-size-normalized endpoint error |
| Hai tay chồng/crossing | Persistent left/right IDs, interval occluded, trước/sau depth nếu biết | Identity switches, wrong-hand updates, bimanual/contact penetration, forced pose khi ambiguity |
| Mất tracking ngắn | Same dropped-part mask/duration, distinguish Hand/Pose/full producer stop | Freeze/hold/fallback times, extrapolation error, no false observed confidence |
| Reacquisition | First valid sample/identity, correct returning pose | Max rotation jump, settle time, wrong-identity recovery, window contamination sau gap |
| Quay đầu / thân trên | Head axes/torso lean/shoulder motion và timing | Head–torso relative error, V1→V2 continuity, body refiner không đổi face expression/timing |

Lặp lại với tư thế ngồi/crop thực tế, nhiều tốc độ, ánh sáng bình thường/yếu, tối thiểu hai tỷ lệ avatar và cả VRM0/VRM1 theo inventory báo cáo 04. Số subject/run/duration là thiết kế cần chốt khi có dữ liệu; chưa có dataset test mới thu trong audit.

### 6.4 Metric đồng thời, không gộp thành điểm “đẹp”

| Trục đánh giá | Cách đo | Điều không được kết luận sai |
|---|---|---|
| Accuracy | Root-relative/body-normalized 3D endpoint/MPJPE với independent reference; angular geodesic; 2D reprojection/PCK khi reference chỉ 2D; side/gesture/phase accuracy | PA-MPJPE riêng có thể che orientation/scale error; MediaPipe input hoặc HuMoR output không phải ground truth |
| Smoothness | Static angular-step RMS/p95; acceleration/jerk **error vs reference** khi chuyển động, normalize theo actual dt; segment velocity continuity | Quay ít hoặc đứng im có thể rất mượt nhưng sai. Không dùng acceleration magnitude thấp làm mục tiêu duy nhất trong fast wave |
| Joint plausibility | Limb-length variation, joint-limit violation, elbow/wrist branch flips; final raw-skin penetration/contact residual | Plausible body pose không chứng minh đúng động tác thật; constraints có thể sửa khác từng nhánh |
| Latency | Input sample→refiner complete, queue/resample/look-ahead, processor→final draw, onset/phase lag; sensor-to-photon nếu có external capture | GPU throughput/inference-only latency không bao gồm buffer/render delay; preserve original sample timestamps |
| Performance | Batch=1 median/p95, cold load/warmup, CPU/GPU, main-thread long tasks, actual useful Pose/Hand/publish/render FPS, drops/backlog, heap/resource usage | Render FPS cao vẫn có stale tracking pose; resource counts khác memory bytes |
| Robustness | Missing-joint confidence/mask integrity, false completion, max reacquire jump, identity switches, no future dependency, model fail→fallback | “Không NaN” chỉ là validity, chưa là fidelity |

Quaternion error dùng `2*acos(clamp(abs(dot(normalize(q1),normalize(q2))),0,1))`, tránh nhầm q/−q là motion jump; V10 `rotationStepDegrees` đã có cách tương ứng. Pose acceleration phải theo timebase cố định sau causal resampling hoặc dùng finite differences có dt thực, không so đều-frame derivatives giữa các cadence khác nhau.

Report median/p95 và sample count theo mỗi run/scenario; confidence interval/paired difference theo subject/run khi đủ dữ liệu, không coi từng frame correlated là independent subject. Ghi worst episodes và visual review blind cùng camera/view/time alignment. Tune conventional branch đủ công bằng, không chọn một filter yếu để AI thắng.

### 6.5 Go/no-go và kết quả hiện tại

**Go sang POC live** chỉ khi C giảm jitter/acceleration error với fidelity không kém A/B trong tolerance reference đã chốt, không làm mất fast-motion amplitude, không tăng joint/contact failures, và đáp ứng total-latency/frame-budget của máy mục tiêu. **Không có numeric threshold được ngụy trang thành số đo:** các tolerance cần chốt trước test theo reference uncertainty/product budget. Chọn Pareto trade-off accuracy–lag–smoothness; nếu B đạt tương đương mà rẻ/ít rủi ro hơn thì giữ B.

| Nhánh | Accuracy / smoothness / plausibility | Latency / CPU/GPU / memory | Trạng thái |
|---|---|---|---|
| EXP-A | NOT MEASURED trong nghiên cứu bổ sung này | NOT MEASURED | Current source đã audit; chưa chạy lại motion benchmark |
| EXP-B | NOT MEASURED | NOT MEASURED | Chưa triển khai/tune nhánh so sánh mới |
| EXP-C | NOT MEASURED | NOT MEASURED | Chưa tải/chạy/export SmoothNet |

Existing `benchmarkMotionRecording` (V10) **tắt contact correction**, đo `processor-packet`, bỏ 30 samples đầu và configs comparator không sao chép đủ integrated profile. Không dùng kết quả script đó như A/B/C final-rendered quality. Audio worker V11 đo zero-input inference timing, không kiểm chứng motion fidelity. Bộ unit tests đã qua ở audit trước không phải kết quả AI benchmark; nghiên cứu chỉ thêm tài liệu nên không chạy lại test suite nghiệp vụ.

## 7. Quyết định và việc còn phải xác minh

1. **Ưu tiên 1: SmoothNet short-window body-landmark shadow study** với causal endpoint policy, current engine làm fallback, local WASM rồi WebGPU comparison. Chi phí thấp tương đối vì có pretrained và simple inference graph; actual export/runtime/quality **NOT VERIFIED**. Cần xác minh checkpoint/config/normalization và terms trước khi dùng artifact; chưa phân phối model trong app.
2. **Ưu tiên 2: conventional refinement + cadence/ownership fixes** nếu cùng dữ liệu cho kết quả bằng/tốt hơn. Không cần AI để giải mọi jitter, và AI không bù được stale-target lifecycle/camera-stop gap đã nêu ở report 02.
3. **Ưu tiên 3: causal body lifting comparator**. VideoPose3D có causal implementation nhưng checkpoint phải đúng; MotionBERT-Lite có weights nhưng long-window/full-body input và masking khác webcam seated. HumMUSS có causal design đáng theo dõi, chưa xác minh public deployable checkpoint/license nên chưa phù hợp mục tiêu “pretrained sẵn, chi phí thấp”.
4. **Chưa ưu tiên AvatarPoser/NIKI/HuMoR hoặc Learned Motion Matching** cho phase đầu: sensing/schema/optimization/training/data requirements làm chi phí/rủi ro cao. Giữ chúng làm reference cho body prior/IK/retrieval research; không tự kết luận không bao giờ dùng được.
5. **Không thay face/hands/fingers bằng body pretrained model trong thử nghiệm đầu.** Các model body không giải articulated fingers hoặc axial wrist twist mà source hiện tại đã có solver chuyên biệt. Finger refinement cần separate hand-domain evidence/data/model, không copy claim body jitter reduction.

Phần còn thiếu được ghi rõ: pretrained artifact files/hash/terms; PyTorch↔ONNX↔ORT parity; CPU/WebGPU actual batch=1; uniform/variable cadence và endpoint-only generalization; real occlusion/upperbody/fingers domain transfer; independent motion ground truth; final raw-skin/contact effects. Các trang repo `main/master` là nguồn sống được đọc ngày audit, cần pin commit/version khi làm POC. Không tải model/data để ngầm chấp nhận terms, không train/fine-tune trong lần nghiên cứu này.

## 8. Nguồn primary và khả năng tái kiểm tra

Nguồn dưới đây là paper/project/code/license của tác giả hoặc tổ chức gốc; không dựa vào leaderboard bên thứ ba để quyết định realtime hay license. Links tới weights chỉ được xác nhận là **được công bố trong tài liệu**, không chứng nhận artifact đã tải thành công. Nguồn web có thể thay đổi sau ngày audit.

- Motion Matching / Learned Motion Matching: [paper tác giả][LMM-paper], [official implementation/readme][LMM-code], [code license][MM-license], [LAFAN1 dataset license][LAFAN-license].
- SmoothNet: [paper][SN-paper], [README/checkpoint links][SN-readme], [network forward][SN-model], [window aggregation][SN-window], [checkpoint-related config][SN-config], [dataset adapter][SN-dataset], [rotation conversion][SN-geometry], [LICENSE][SN-license].
- MotionBERT: [official README/model zoo][MB-readme], [official inference][MB-infer], [pretraining data instructions][MB-pretrain], [DSTformer attention implementation][MB-model], [LICENSE][MB-license].
- Neural IK/NIKI: [official README/pretrained links][NIKI-readme], [NIKITS forward][NIKI-model], [training/eval config][NIKI-config]; comparison [SMPL-IK license][SMPLIK-license].
- AvatarPoser: [paper][AP-paper], [official README][AP-readme], [MIT license][AP-license].
- HuMoR / learned prior: [project][HM-project], [paper + supplement][HM-paper], [official README][HM-readme], [HumorModel][HM-model], [MIT license][HM-license].
- VideoPose3D: [official README/models][VP-readme], [causal documentation][VP-doc], [network code][VP-model], [code/model license][VP-license].
- HumMUSS: [CVPR paper][HUM-paper], [supplement][HUM-supp]; public code/checkpoint grant chưa xác minh.
- Data/model terms: [AMASS][AMASS], [Human3.6M][H36M-license], [AIST++ download/terms pointers][AIST-data], [MANO/SMPL+H download terms][MANO-license], [SMPL licensing FAQ của nhóm tác giả][SMPL-FAQ].
- Local browser inference: [ONNX Runtime Web][ORT-Web], [WebGPU execution provider][ORT-WebGPU]. Existing local source anchors V1–V12 ở §2.1.

## 9. Kiểm soát thay đổi và giới hạn xác minh

Đã so SHA256 **1.156 file có sẵn** (Git tracked và untracked không ignored, gồm toàn bộ 00–07): **không đổi nội dung, không mất file**. Danh sách file mới chỉ có **`08_AI_MOTION_REFINEMENT_FEASIBILITY.md`**. Đã kiểm tra 24 local source links/line anchors và 42 research reference definitions; không lỗi locator/reference được phát hiện. Source, package/lockfile và báo cáo trước được giữ nguyên; không commit/push. Các kết quả A/B/C, export/model execution và benchmark đều **NOT MEASURED / NOT VERIFIED** như bảng §6.5. Script đọc/validate tạm nằm ngoài repository; chưa chạy lại test suite vì không đổi code nghiệp vụ.

[LMM-paper]: https://theorangeduck.com/media/uploads/other_stuff/Learned_Motion_Matching.pdf
[LMM-code]: https://github.com/orangeduck/Motion-Matching/blob/main/README.md
[MM-license]: https://github.com/orangeduck/Motion-Matching/blob/main/LICENSE
[LAFAN-license]: https://github.com/ubisoft/ubisoft-laforge-animation-dataset/blob/master/license.txt
[SN-paper]: https://arxiv.org/pdf/2112.13715
[SN-readme]: https://github.com/cure-lab/SmoothNet/blob/main/README.md
[SN-model]: https://github.com/cure-lab/SmoothNet/blob/main/lib/models/smoothnet.py
[SN-window]: https://github.com/cure-lab/SmoothNet/blob/main/lib/utils/utils.py#L63
[SN-config]: https://github.com/cure-lab/SmoothNet/blob/main/configs/h36m_fcn_3D.yaml
[SN-dataset]: https://github.com/cure-lab/SmoothNet/blob/main/lib/dataset/h36m_dataset.py
[SN-geometry]: https://github.com/cure-lab/SmoothNet/blob/main/lib/utils/geometry_utils.py#L58
[SN-license]: https://github.com/cure-lab/SmoothNet/blob/main/LICENSE
[MB-readme]: https://github.com/Walter0807/MotionBERT/blob/main/README.md
[MB-infer]: https://github.com/Walter0807/MotionBERT/blob/main/docs/inference.md
[MB-pretrain]: https://github.com/Walter0807/MotionBERT/blob/main/docs/pretrain.md
[MB-model]: https://github.com/Walter0807/MotionBERT/blob/main/lib/model/DSTformer.py
[MB-license]: https://github.com/Walter0807/MotionBERT/blob/main/LICENSE
[NIKI-readme]: https://github.com/jeffffffli/NIKI/blob/master/README.md
[NIKI-model]: https://github.com/jeffffffli/NIKI/blob/master/niki/models/NIKITS.py
[NIKI-config]: https://github.com/jeffffffli/NIKI/blob/master/configs/NIKI-ts.yaml
[SMPLIK-license]: https://github.com/boreshkinai/smpl-ik/blob/main/LICENSE.md
[AP-paper]: https://www.ecva.net/papers/eccv_2022/papers_ECCV/papers/136650434.pdf
[AP-readme]: https://github.com/eth-siplab/AvatarPoser/blob/master/README.md
[AP-license]: https://github.com/eth-siplab/AvatarPoser/blob/master/LICENSE
[HM-project]: https://geometry.stanford.edu/projects/humor/
[HM-paper]: https://geometry.stanford.edu/projects/humor/docs/humor.pdf
[HM-readme]: https://github.com/davrempe/humor/blob/main/README.md
[HM-model]: https://github.com/davrempe/humor/blob/main/humor/models/humor_model.py
[HM-license]: https://github.com/davrempe/humor/blob/main/LICENSE
[VP-readme]: https://github.com/facebookresearch/VideoPose3D/blob/main/README.md
[VP-doc]: https://github.com/facebookresearch/VideoPose3D/blob/main/DOCUMENTATION.md
[VP-model]: https://github.com/facebookresearch/VideoPose3D/blob/main/common/model.py
[VP-license]: https://github.com/facebookresearch/VideoPose3D/blob/main/LICENSE
[HUM-paper]: https://openaccess.thecvf.com/content/CVPR2024/papers/Mondal_HumMUSS_Human_Motion_Understanding_using_State_Space_Models_CVPR_2024_paper.pdf
[HUM-supp]: https://openaccess.thecvf.com/content/CVPR2024/supplemental/Mondal_HumMUSS_Human_Motion_CVPR_2024_supplemental.pdf
[AMASS]: https://amass.is.tue.mpg.de/license.html
[H36M-license]: https://vision.imar.ro/human3.6m/eula.php
[AIST-data]: https://google.github.io/aistplusplus_dataset/download.html
[MANO-license]: https://mano.is.tue.mpg.de/license.html
[SMPL-FAQ]: https://files.is.tue.mpg.de/black/talks/SMPL-made-simple-FAQs.pdf
[ORT-Web]: https://onnxruntime.ai/docs/tutorials/web/
[ORT-WebGPU]: https://onnxruntime.ai/docs/tutorials/web/ep-webgpu.html
