# 01 — Motion pipeline hiện tại

Ngày audit: 2026-12-11 (Asia/Bangkok). Baseline Git: `40cf251d0321b0fdd99c055217e3f10936450f72`. Phạm vi: đọc source, chạy test sẵn có, phân tích thiết kế; không triển khai POC. Các dòng dẫn chứng thuộc snapshot này.

## Quy ước bằng chứng

**IMPLEMENTED**: có implementation và call chain trong source. **PARTIAL**: chỉ đáp ứng một phần yêu cầu. **PROTOTYPE**: mã thử nghiệm/diagnostics, chưa có bằng chứng nghiệm thu sản phẩm. **ROADMAP / NOT IMPLEMENTED**: chưa có runtime tương ứng trong phạm vi tìm kiếm. Các nhãn này không đồng nghĩa đã kiểm chứng chất lượng webcam. Mọi FPS/latency thực tế chưa thu trong audit đều là **NOT MEASURED**.

Các mã P dưới đây là dẫn chứng source, gồm file, symbol và dòng. Các nhận định dẫn P tương ứng có thể kiểm tra trực tiếp tại liên kết.

| Mã | File, symbol, dòng | Điều đã xác nhận |
|---|---|---|
| P1 | [AvatarMotionPreview.tsx:14](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L14), `AvatarMotionPreview`, dòng 18–80; [App.tsx:611](../../../frontend/src/App.tsx#L611), route `/avatar/motion` | Entry có trong production build, tạo processor, nối callback tracking → process → applyPose, tải rig |
| P2 | [integratedMotionProfile.ts:4](../../../frontend/src/lib/avatar-motion/integratedMotionProfile.ts#L4), `INTEGRATED_MOTION_PROFILE`; [avatarTrackingConfig.ts:4](../../../frontend/src/lib/tracking/avatarTrackingConfig.ts#L4), `AVATAR_TRACKING_CONFIG` | Profile thực sự được preview sử dụng; GPU main/worker và callbackAhead |
| P3 | [cameraController.ts:17](../../../frontend/src/lib/tracking/cameraController.ts#L17), `CameraController.start`, dòng 17–38 | getUserMedia, video dimensions và frameRate chỉ là ideal |
| P4 | [trackingPipeline.ts:190](../../../frontend/src/lib/tracking/trackingPipeline.ts#L190), `scheduleNext`, `processFrame` 219–444, `fallbackHands` 447–456 | Lịch camera, capture, inference, join worker, map, publish và fallback |
| P5 | [mediaPipeRuntime.ts:144](../../../frontend/src/lib/tracking/mediaPipeRuntime.ts#L144), `initializeWithFallback`, `createTasks` 166–211; [handTrackingWorker.ts:31](../../../frontend/src/lib/tracking/handTrackingWorker.ts#L31), constructor, `detect` 66–77 | Task/model/delegate; transport worker có timeout và kiểm tra ID/timestamp |
| P6 | [rawTrackingMapper.ts:143](../../../frontend/src/lib/tracking/rawTrackingMapper.ts#L143), `mapRawTrackingFrame`; `mapHands` 67–100, `mapRawHandCandidates` 106–120 | Contract raw, sample timestamp, tracked/lost/not-sampled, giữ candidates |
| P7 | [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `AvatarMotionProcessor.process`, dòng 783–1241; `computeHandMotion` 1273–1354 | Bộ xử lý hợp nhất, output packet V1/V2, matching và solver |
| P8 | [modelLoader.ts:250](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L250), `AvatarModelLoader.load`, dòng 250–305; `createRigProfile` 124, `createUpperBodyRigProfile` 60 | Normalize VRM0, normalized bones, rest/rig/finger profiles |
| P9 | [avatarRenderer.ts:321](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L321), `applyPose`; `draw` 559–601, `applyTarget` 645–709, `refineFinalFaceContact` 851–870 | Target latch, nhiều bước sửa pose và cập nhật VRM |
| P10 | [avatarPoseTypes.ts:118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), `AvatarPosePacketV1/V2`, dòng 118–179 | Quaternion rest-relative parent-local, semantic face/gaze; có field local chỉ dùng đúng model |
| P11 | [trackingScheduler.ts:10](../../../frontend/src/lib/tracking/trackingScheduler.ts#L10), `resolveTrackingExperiments`; [AvatarRendererDevHarness.tsx:45](../../../frontend/src/components/dev/AvatarRendererDevHarness.tsx#L45), `AvatarRendererDevHarness`, dòng 45–120 | Các experiment ngoài callbackAhead mặc định false; harness có cấu hình/replay/diagnostics riêng |
| P12 | [server.js:6](../../../signaling/src/server.js#L6), `RELAY_MESSAGE_TYPES`, xử lý relay 239–338; [App.tsx:621](../../../frontend/src/App.tsx#L621), call placeholders | Có signaling server; chưa có frontend call/remote motion pipeline tương ứng |

## Pipeline thực tế

```mermaid
flowchart TD
  Camera[CameraController getUserMedia] --> Video[HTMLVideoElement]
  Video --> Schedule[TrackingPipeline rVFC hoặc rAF]
  Schedule --> Guard[Generation epoch và single in-flight guard]
  Guard --> Capture[ImageBitmap snapshot và bản copy cho Hand]
  Capture --> Main[Main thread Face rồi Pose detectForVideo]
  Capture --> Worker[Hand worker ROI 512 và Hand detectForVideo]
  Worker --> Join[Chờ worker và kiểm tra age tối đa 150 ms]
  Main --> Join
  Join --> Map[mapRawTrackingFrame]
  Map --> Process[AvatarMotionProcessor.process]
  Process --> Condition[Pose Z conditioning và Hand-Pose matching]
  Condition --> Solve[Upper body arm frame wrist twist finger solvers]
  Solve --> Temporal[Temporal filters và hold return reacquire]
  Temporal --> Contact[Processor contact IK và ownership metadata]
  Contact --> Packet[AvatarPosePacket V1 hoặc V2]
  Packet --> Latch[AvatarRenderer.applyPose giữ target mới nhất]
  Latch --> RAF[Render rAF độc lập]
  RAF --> Target[Retarget face gaze và restLocal nhân deltaLocal]
  Target --> VRM[vrm.update dt]
  VRM --> Shoulder[Áp raw shoulder translation]
  Shoulder --> Clearance[Self collision inter-arm và fingertip correction]
  Clearance --> Sync[vrm.update 0 và raw shoulder translation]
  Sync --> Morph[Raw facial morph weights]
  Morph --> Refine[Final face và index contact refinement có gate]
  Refine --> Render[WebGLRenderer.render]
```

Sơ đồ mô tả profile tích hợp có parallelHands (P1–P4). Nếu worker không khởi tạo/chạy được, `fallbackHands` khởi tạo Hand trên main; lúc đó Face → Hand → Pose chạy đồng bộ tuần tự, bỏ frame lỗi khi đang nạp fallback (P4, P5). Không có một Motion Solver duy nhất xử lý mọi bộ phận; processor điều phối nhiều solver và temporal state. Contact vừa có ở processor vừa có ở renderer (P7, P9).

## Hợp đồng, nhịp và rủi ro từng tầng

| Tầng | Input → output / thuật toán | Nhịp và đồng bộ | Tọa độ | Rủi ro, bằng chứng |
|---|---|---|---|---|
| Capture | Webcam RGB → video track → video element | Yêu cầu ideal 1280×720, 30 fps; tùy chọn 640×480. Không phải FPS đã đo; lấy settings thực tế từ track | Image chưa mirror trong dữ liệu | Negotiation, camera disconnect, quyền camera; P3 |
| Scheduler | rVFC mediaTime → `processFrame`; rAF fallback dùng video time | Chỉ xử lý video timestamp mới; single in-flight; busy/duplicate callback bị drop; callbackAhead đăng ký callback sớm nhưng không tạo inference chồng nhau | mediaTime dùng làm frame ID; performance clock dùng sample time; MediaPipe timestamp monotonic riêng | Callback FPS khác processed FPS; P4, P11 |
| Snapshot + worker | Video → immutable ImageBitmap; copy bitmap transfer cho Hand | Face/Pose và Hand dùng cùng snapshot trong nhánh worker; processor đợi join. ID, generation và sample time bảo vệ kết quả cũ | Pixel image cùng frame | Capture/copy/transfer có chi phí; Hand chậm làm trì hoãn publish cả Face; P4, P5 |
| Face | FaceLandmarker → landmarks, blendshape scores, matrix 4×4 | Mỗi frame được xử lý, VIDEO, 1 face; main thread | Normalized image; facial transformation matrix riêng | Mất mặt hoặc matrix không hợp lệ; không có confidence covariance chung; P5–P7 |
| Hand | Pose hint frame trước → plan ROI → detector normal/sensitive → map về full image | Full-rate thử mỗi frame; staggered mới dùng handInterval mặc định 66.7 ms. Worker timeout 350 ms; kết quả nhận khi age 0–150 ms | ROI normalized → full-image normalized; Hand world giữ hệ riêng | Pose hint cũ, ROI miss/crossing; nhạy hơn không bảo đảm chính xác hơn; P4, P5, P6 |
| Pose | PoseLandmarker full mặc định → 33 image/world landmarks | Full-rate mỗi frame được xử lý; staggered interval mặc định 66.7 ms; boundedPose chỉ opt-in | Image normalized và Pose world tương đối cơ thể; không phải tọa độ phòng | Chiều sâu suy đoán, điểm khuất, confidence thấp; P4, P5 |
| Mapping | Results → `RawTrackingFrameV1` | Timestamp sample chung `startedAt` cho snapshot; bỏ detector invocation → `not-sampled` giữ payload trước; detector chạy nhưng không phát hiện → `lost` | Không chuyển toàn bộ landmark sang rig ở bước này | `leftHand/rightHand` là label detector; `rawHands` giữ toàn bộ để matching sau. Không coi label là identity chắc chắn; P6 |
| Preprocess | Raw → PoseDepthConditioner, HandLandmarkConditioner, matching | Chỉ mẫu mới tiến lịch sử; reset khi geometry/timestamp discontinuity | Z image và Z world lọc riêng; Hand shape wrist-relative/palm-width normalized; matching 2D aspect-corrected | Lọc nhiều tầng có thể tăng lag; không trừ trực tiếp Hand world và Pose world; P7 và dẫn chứng dưới |
| Upper body | Face matrix + shoulders/hips + neutral → head/neck/torso/shoulder layers | `processUpperBody` gọi mỗi published frame; chỉ phát V2 khi neutral calibrated | Neutral-relative semantic → rig local axes → local delta | Trước calibration phát V1 head legacy; chưa có root locomotion; P7 |
| Arm/wrist/finger | Landmark evidence + rig profile → anatomical frame/IK → quaternion deltas | New Pose solve arm; temporal đánh giá trong process; new Hand solve matching/palm/twist/finger; không chạy lại toàn solver mỗi render | Human semantic world → target avatar world → parent-local rest-relative; ngón theo axis model | Depth ambiguity, pole/source switching, heuristics/prior; P7, P8 |
| Packet | Các kết quả → full pose snapshot có version và sequence | `applyPose` nhận sequence không giảm, giữ target. Không có network queue/interpolation buffer | Quaternion local; face/gaze semantic; localBodyContactGoals có fingerprint | Packet này chưa phải wire protocol an toàn cho remote; P9, P10 |
| Retarget/bones | Packet → model expressions + gaze; `restLocal * deltaLocal` | Mỗi render; alpha=1 cho V2 upper body và arm do processor sở hữu temporal; fingers vẫn có damping | Normalized humanoid bones; ngoại lệ shoulder raw position | Smoothing ở processor không tạo thêm mẫu render; chỉ ghi các key có trong packet; P8–P10 |
| VRM/contact/render | Normalized → raw via VRM; correction và sync; skin/morph → WebGL | rAF riêng, dt clamp ≤0.1 s; VRM full update dt rồi update 0; final refine có humanoid sync thêm | Normalized và raw world frames, mesh probes, model-local anchors | Các pass sửa cùng chain; GPU completion không đo bởi CPU duration; P9 |

Các implementation preprocessing: [poseDepthConditioning.ts:24](../../../frontend/src/lib/avatar-motion/poseDepthConditioning.ts#L24), `PoseDepthConditioner.condition`; [handLandmarkConditioning.ts:17](../../../frontend/src/lib/avatar-motion/handLandmarkConditioning.ts#L17), `HandLandmarkConditioner.condition`; [handPoseMatching.ts:90](../../../frontend/src/lib/avatar-motion/handPoseMatching.ts#L90), `aspectCorrectedPoint`, `assignmentCost` 109, `stabilizeBimanualIdentity` 217; [poseGuidedHandInput.ts:25](../../../frontend/src/lib/tracking/poseGuidedHandInput.ts#L25), `planPoseGuidedHandInput`, `mapHandResultFromInput` 71. `mapHandResultFromInput` map image coordinates nhưng giữ world landmarks detector, không biến chúng thành Pose world.

## Hệ tọa độ và thời gian cần giữ nguyên nghĩa

1. Image `(x,y)` là normalized theo kích thước video; aspect correction dùng chiều rộng/cao thật. CSS mirror chỉ đổi cách xem, không phải một phép đổi hệ dữ liệu. [coordinateAdapter.ts:6](../../../frontend/src/lib/avatar-motion/coordinateAdapter.ts#L6), `subtract`, đổi dấu Y/Z; `quaternionFromRotationMatrix` dòng 37–59 giữ quaternion matrix sau normalize. Comment dòng 39 nói đổi dấu nhưng thân hàm cuối không làm điều đó: kiểm tra hành vi code, không dựa comment.
2. Pose world và Hand world không có origin/scale phòng dùng chung. Matching cố ý ở image space; giải arm dùng basis cơ thể, rig length và parent rotation. [jointSolver.ts:97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97), `solveParentLocalArmRotations`, dòng 120–157: `targetLocal = inverse(parentTargetWorld) * targetWorld`; `deltaLocal = inverse(restLocal) * targetLocal`.
3. `frameTimestampMs` bắt nguồn video time, không dùng trừ thẳng với `performance.now()` để đo latency. `sampledAtMs` là performance time lúc bắt đầu xử lý frame; chưa phải sensor exposure time. `processedTimestampMs` là clock processor. P4, P7, P10.
4. Sample timestamp được gán chung theo frame để tránh skew giả do detector tuần tự. Đây là quy ước logic; không chứng minh video sensor frame được capture đúng tại `startedAt`. P4.
5. Renderer không tiếp tục gọi `process` khi không có published frame. Khi dừng camera, reset processor không phát packet reset vào renderer; target cuối vẫn tồn tại. Đây là gap về stale-target policy, không đồng nhất với fallback khi detector trả `lost`. P1 dòng 78, P4 dòng 167, P9 dòng 321/565.

## Trạng thái triển khai

| Thành phần | Trạng thái trong repository | Phạm vi đã xác nhận |
|---|---|---|
| Webcam face/hand/upper-body control | IMPLEMENTED | Production-build local preview và DEV harness; không suy ra đang hoạt động trong cuộc gọi; P1, P11 |
| Worker Hand, ROI, sensitive detector | IMPLEMENTED | Bật ở integrated profile, có main-thread fallback; P2–P5 |
| Bounded pose / cached pose hint / ROI recovery experiment | PROTOTYPE, opt-in | `resolveTrackingExperiments` mặc định false; callbackAhead true từ config; P11 |
| Continuous fingers | IMPLEMENTED | Preview gọi `setContinuousFingerEnabled(true)`; gesture presets là nhánh thay thế, không phải nhánh mặc định đang chạy; P1, P7 dòng 1221–1226 |
| Contact research, final face/index correction | IMPLEMENTED về call chain; chất lượng nghiệm thu UNKNOWN | Integrated profile bật COMBINED và indexTip; còn phụ thuộc tracking/rig/ownership/freshness; P2, P7, P9 |
| Procedural life motion | IMPLEMENTED có gate | [upperBodyLifeMotion.ts:15](../../../frontend/src/lib/avatar-motion/upperBodyLifeMotion.ts#L15), `UpperBodyLifeMotion.update`; speech chest, sway chỉ cinematic và motion nhỏ; gọi từ processor dòng 766 |
| Procedural thumbnail/portrait wave | IMPLEMENTED, luồng khác | [avatarPreviewMotionController.ts:46](../../../frontend/src/lib/avatar-preview/avatarPreviewMotionController.ts#L46), `createAvatarPreviewMotionController`; renderer chỉ dùng khi capturePortrait, không tự cạnh tranh live draw |
| AnimationMixer, external animation importer | NOT IMPLEMENTED trong app | P8 giữ gltf nhưng không tạo mixer/action hoặc play clips; P9 không có mixer.update |
| WebRTC pose sender/receiver và remote interpolation | NOT IMPLEMENTED trong frontend được audit | Call routes placeholder, không tìm thấy app implementation RTCPeerConnection/createDataChannel; signaling relay chỉ là PARTIAL nền tảng call; P12 |

Xem [02](02_MOTION_QUALITY_AND_FAILURE_ANALYSIS.md) về failure modes, [03](03_BONE_CONTROL_AND_RENDERING_AUDIT.md) về ownership và [07](07_POC_AND_BENCHMARK_PLAN.md) về kiểm chứng còn thiếu.
