# 05 — Đề xuất Hybrid Motion Architecture

Đây là **PROPOSAL**, chưa triển khai. Audit 2026-12-11, baseline `40cf251d0321b0fdd99c055217e3f10936450f72`. Khuyến nghị: giữ motion engine hiện tại làm webcam source và phần lớn solver/rig/filter; thử composer tổng quát theo từng giai đoạn sau khi có baseline đo được.

## Những ràng buộc từ source hiện tại

| Mã | Bằng chứng | Hệ quả thiết kế |
|---|---|---|
| H1 | [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `process` xuất plain-data packet, contact 1215–1237 | Đã có ranh giới thuận lợi cho pose source adapter; không cần thay detector/solver để thêm clip |
| H2 | [upperBodyComposer.ts:40](../../../frontend/src/lib/avatar-motion/upperBodyComposer.ts#L40), `composeUpperBody`, gọi ở processor 775 | Đã có composer **upper-body nội bộ**, không xây thêm một composer cùng tên/nghĩa và gọi đây là cơ chế hoàn toàn mới |
| H3 | [motionOwnership.ts:5](../../../frontend/src/lib/avatar-motion/motionOwnership.ts#L5), `contactOwnsArm`, `rendererClearanceMask`, `processorOwnsJointTemporal` | Bảo tồn temporal/contact ownership hiện hành; chưa phải arbitrary clip masks |
| H4 | [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`, corrections 716/794/851 | Final pose hiện trải qua nhiều writer; thêm mixer trực tiếp không giải layering |
| H5 | [avatarPoseTypes.ts:118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), V1/V2 và localBodyContactGoals 163; [modelLoader.ts:267](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L267), controlled map | Cần schema mới cho full-body/root/source metadata; contact anchor local không dùng nguyên xi cho remote |
| H6 | [AvatarMotionPreview.tsx:44](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L44), `onFrame`; camera stop 78; [avatarRenderer.ts:321](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L321), `applyPose` | Tracking producer và simulation/render consumer phải có clock độc lập để xử lý stale/fallback |
| H7 | [modelLoader.ts:60](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L60), rig rest axes/positions, `createRigProfile` 124; [jointSolver.ts:97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97), parent-local conversion | Không bỏ rig-aware retargeting. Root/world conversion phải rõ trước khi Space |

## Các nguồn và giao diện đề xuất

```mermaid
flowchart LR
  Tracking[Webcam observations] --> Engine[Giữ existing solvers và temporal state]
  Engine --> TrackBuf[TrackingPoseSource buffer]
  Clips[Retargeted clips] --> Proxy[AnimationMixer trên proxy rig]
  Proxy --> ClipBuf[ClipPoseSource buffer]
  Proc[Life idle gaze procedural] --> ProcBuf[ProceduralPoseSource buffer]
  Remote[Remote semantic snapshots] --> NetBuf[Clock mapping và interpolation]
  NetBuf --> RemoteBuf[RemotePoseSource buffer]
  State[Actor state machine và freshness] --> Compose[ActorMotionComposer]
  TrackBuf --> Compose
  ClipBuf --> Compose
  ProcBuf --> Compose
  RemoteBuf --> Compose
  Compose --> Candidate[CandidatePose và root]
  Candidate --> Constraints[Joint limits grounding interaction IK]
  Constraints --> Stage[Staging FK và contact mesh validation]
  Stage --> Final[Validated FinalPose]
  Final --> Commit[BoneCommitter normalized channels một lần]
  Commit --> VRM[VRM update và raw shoulder bridge]
  VRM --> Render[Shared Scene Renderer]
```

Đề xuất `PoseSourceSample` gồm actorId, sourceId, epoch, sequence, sampleTime/receiveTime (clock domain rõ), normalized local rotation hoặc semantic intent có space tag, per-joint validity/confidence, channel mask, root policy và expressions/gaze riêng. Pose sample lưu **absolute state**, không tích lũy delta frame. Rig generation/fingerprint dùng để reject buffer của model cũ. Những field này chưa có đầy đủ ở H5.

`TrackingPoseSource` ban đầu bọc packet hiện tại, không rewrite solver. `ClipPoseSource` evaluate mixer trên proxy graph có binding/parent/rest giống target đã retarget; đọc absolute locals rồi chuyển về common representation. `ProceduralPoseSource` không vừa chạy life motion trong processor vừa thêm life motion lần hai. `RemotePoseSource` dùng receiver-local clock, không trừ trực tiếp hai performance.now của hai máy. Mixed sources ở một actor không đồng nghĩa hai local avatar dùng chung processor state.

## Trách nhiệm và single-writer rule

| Trách nhiệm | Module đề xuất | Quy tắc |
|---|---|---|
| Bone/channel ownership | `ActorMotionComposer` với `MotionPolicy` | Mỗi bone rotation/position và mỗi expression channel có một quyết định final per tick; source chỉ ghi buffer |
| Source priority | `MotionPolicy` theo activity + per-part evidence | Safety/contact có mục tiêu constraints; activity clip và tracking phân quyền có chủ ý, không “tracking luôn thắng” |
| Blend weights | `BlendScheduler` trong controller/composer | Weight theo thời gian thực, confidence đã được kiểm tra; hysteresis và dwell ngăn nhấp nháy; normalize override weights |
| State transition | `ActorAnimationController` | Activity state riêng tracking validity; enter/exit alignment; capture last final pose làm transition origin |
| Root transform | `LocomotionController` | Owner duy nhất của actor scene root. Clip root motion chỉ là requested displacement, không trực tiếp move Object3D |
| Final pose | `ActorMotionComposer` + `ConstraintPipeline` | Không publish candidate chưa validate như final; constraints báo residual/reason và fallback |
| Contact constraints | `InteractionConstraintSolver` và `ContactValidator` | Hand/object/avatar/floor anchors có space và authority rõ; giới hạn lượng correction và rollback |
| Ghi bones | `BoneCommitter` | Source/IK không ghi visible skeleton. Commit normalized rotation/hips channel đúng một lần; raw shoulder bridge là channel adapter riêng sau VRM |
| VRM secondary updates | `ActorVrmAdapter` | `vrm.update(dt)` một lần tick; staging sync chỉ humanoid/FK hoặc update 0 có kiểm soát, không advance spring dt nhiều lần |
| Camera/render | `SpaceRenderer` / `CameraDirector` | Không sở hữu motion state; camera di chuyển không đổi tracking convention |

“Một writer” là một owner cho **visible pose channels**; VRM vẫn phải transfer normalized→raw và cập nhật expressions/springs. Contact cần final skinned geometry không thể đơn giản xóa pass hiện tại. Lộ trình hợp lý là cho các correction adapter chạy trên **staging skeleton/mesh** hoặc pose transaction, trả candidate/delta; sau khi đạt constraints mới commit visible skeleton. Chi phí staging mesh/FK phải đo. Trong giai đoạn chuyển tiếp có thể giữ correction passes tuần tự trong một transaction có owner, nhưng chưa tuyên bố hoàn thành single-write invariant nếu chúng vẫn ghi visible bones nhiều lần.

## Thứ tự mỗi frame đề xuất

1. Thu latest observation/remote buffer không block render; kiểm tra epoch/model generation, sample age từng part, không lấy `max(sampleTime)` che part cũ.
2. Tick actor simulation bằng monotonic clock/dt có chính sách pause/resume rõ. Tracking inference bất đồng bộ có cadence riêng; không chạy detector theo render FPS.
3. Cập nhật activity state + per-part tracking state. Đánh giá idle/held/fading/reacquiring dù không nhận frame mới, giải F01. Không gọi solver duplicate timestamp chỉ để lọc observation nhiều lần.
4. Evaluate clip/procedural vào buffer; sample tracking pose ở simulation time với interpolation/extrapolation giới hạn. Tách smoothing measurement và interpolation output.
5. Locomotion resolve root position/yaw, floor/seat constraints và extract root motion; camera-to-actor transform đưa human semantic về actor-local.
6. Composer ghép base clip, tracking override, additive life layers theo masks. Quaternion override dùng hemisphere-aligned slerp; additive delta dùng rest-reference ổn định và thứ tự phép nhân định nghĩa, không average Euler.
7. Tính FK của candidate; giải foot grounding, hand/object/partner interaction IK theo priority/budget. Constraints phải tính current parent sau root/torso composition; không dùng shoulder rest world khi torso đang animated.
8. Áp giới hạn/clearance/contact như một pipeline có residual kiểm tra lại. Nếu hard constraints không đồng thời thỏa, giảm weight/release contact có hysteresis; không oscillate hai solver ép pose qua lại. Không dùng clamp cuối tùy tiện làm phá foot/hand anchor rồi vẫn báo contact thành công.
9. Validate staging FK/skin (đặc biệt mesh face/hand), finite rotations, penetration và maximum correction. Rollback về safe candidate nếu không cải thiện. Lưu `FinalPose`, active owners và residuals cho diagnostics.
10. Commit normalized bones và semantic face/gaze, VRM update(dt), raw shoulder bridge, raw morph adapter; render shared scene. Nếu còn validation sau raw transfer, adapter phải đưa correction về transaction có kiểm soát, không cho external source viết tiếp sau final validation.

Đây là thay đổi kiến trúc có chủ đích ở H4, không khẳng định current draw đã chạy thứ tự mới. Các spring/look-at/expression semantics của VRM cần regression test để staging không tạo hiệu ứng phụ.

## Mask và state cho các activity cụ thể

| Activity | Base/root owner | Tracking override | Interaction/procedural | Điều phải tránh |
|---|---|---|---|---|
| Avatar call ngồi | Idle body clip, root đứng yên/seat anchor | Face/gaze/head/arms nếu confidence đủ | Breathing/life nhỏ | Cộng life motion hai lần; làm tay che mặt sai vì head-relative tính trước torso cuối |
| Walk + webcam head/arms | Gait owns hips, legs, foot; locomotion owns root | Head/neck và arm rotations trong actor-local; torso override giới hạn | Foot grounding; arm balance nếu webcam mất | Webcam hips rotation phá gait pelvis; camera-facing arms biến thành scene-world |
| Read book | Seat/reading clip owns hips/torso/arms/fingers cần grasp | Facial expression; tùy policy gaze/head trong biên nhỏ | Book attach + two-hand contact; head attention target | Full tracking arms overwrite tay đang cầm sách |
| Lost hand | Current activity/idle trở thành hand-part source | Blend lại khi identity/freshness ổn định | Hold ngắn, fade; chỉ đoán giới hạn | Mất Hand tự ép cả torso/upper arm idle dù Pose còn observed |
| High-five/hold hands | Shared interaction target + actor root reach adjustment | Face/head vẫn live; arm tracking thành intent/weight tùy trạng thái | Two-actor hand IK, synchronized enter/release | Hai actor có quyền tuyệt đối ép một anchor ngược nhau; local-only wall clock |
| Write/pet interaction | Activity pose + prop/pet scene target | Face + limited head; pointer/click chọn ý định | Wrist/finger IK và contact | Yêu cầu webcam bàn làm việc nhìn thấy bút/ngón một cách chắc chắn |

Với RGB webcam người ngồi, không nên suy chân đang đi hoặc thao tác chính xác với vật ảo từ điểm ngoài khung. Walk/sit/read được chọn bằng UI/activity state, webcam giữ phần expressive đáng tin cậy. Đây là quyết định thiết kế sản phẩm, không phải thay detector bằng animation giả rồi gọi là motion fidelity.

## So sánh A / B / C

Các đánh giá dưới đây là **ước lượng định tính**, không có số ngày, FPS hoặc chi phí benchmark được tạo ra.

| Tiêu chí | A — Giữ engine, cải thiện tracking | B — Giữ engine + layers/composer | C — Thay một phần engine |
|---|---|---|---|
| Chất lượng motion | Có thể cải thiện local jitter/occlusion; không tự sinh locomotion | Tốt hơn cho activity/whole-body có authoring, nếu masks/contact đúng | Có thể tốt cho subsystem có bằng chứng yếu; phụ thuộc replacement |
| Fidelity người thật | Giữ nguyên mục tiêu mimic trong vùng observed | Giữ face/head/arms theo policy; body clip là authored, không giả làm observed | Có thể mất calibration/rig-specific corrections đã có |
| Độ trễ | Có thể giảm scheduling/filter overhead; NOT MEASURED | Thêm evaluation/IK; bù render interpolation; NOT MEASURED | Không thể hứa nhanh hơn khi chưa đo cùng conditions |
| Độ khó | Thấp–trung bình cho từng lỗi có replay | Trung bình–cao: clock, masks, root, ownership, contact | Cao nếu thay core; trung bình nếu chỉ replace cô lập |
| Mở rộng Space | Hạn chế, thiếu activity/root/multi-actor | Phù hợp nhất với mục tiêu clip + webcam + IK | Tùy framework; migration không tự có interaction/network |
| Refactor | Nhỏ, cục bộ | Vừa ở pose boundary, actor runtime/renderer; giữ solver nội bộ | Lớn hoặc không chắc; asset/packet/regression thay nhiều |
| Rủi ro | Local fix có thể tăng lag hoặc overfit | Writer conflict, root/IK mismatch; kiểm soát bằng isolated POC | Regression diện rộng, dependency/rig mismatch, mất hiểu biết engine |
| Giá trị nghiên cứu đồ án | Giữ đóng góp solver/filter; phạm vi chủ yếu webcam | Giữ + mở rộng nghiên cứu confidence/masking/contact/composition | Cần chứng minh đóng góp còn lại, tránh chỉ wrapper thư viện |

**Chọn B theo giai đoạn, kết hợp A có dữ liệu.** A giải các failure modes đã tái hiện; B cho activity không thể quan sát bằng webcam ngồi. Chỉ chọn C sau comparative replay/final-skin benchmark chứng minh một subsystem gây giới hạn không sửa hợp lý. Hiện không có bằng chứng yêu cầu bỏ toàn bộ engine.

## Lộ trình refactor dự kiến, chưa thực hiện

1. Baseline record/replay và tests hiện có; POC 1 trong harness độc lập để xác minh clip/rig.
2. Tách `ActorRuntime` khỏi shared `SpaceRenderer`; giữ API renderer hiện tại qua facade cho preview. Processor và loaders instance-per-actor, không singleton state.
3. Thêm pose-source buffer, complete channel mask, simulation clock và stale policy; đầu tiên chỉ face tracking + lower-body clip (POC 2). Chưa bật general IK.
4. Mở rộng hips/root/legs và retarget adapter; POC 3. Preserve current upperBodyComposer như producer layer, không thay math khi chưa có regression evidence.
5. Gom corrections thành transaction/staging validation; dùng ownership metrics và restore baseline khi flag tắt. POC 4/5 trước interaction người-người.
6. POC 6 xác minh một scene/camera và actor state độc lập; sau đó mới thiết kế network transport/interpolation và shared-object authority.

Điểm rollback: feature flags mặc định tắt, facade legacy path được giữ, không migrate dữ liệu tài khoản/asset để test. Mỗi phase chỉ được coi đạt khi cùng recording/avatar không mất face/twist/finger/contact correctness đã có, chứ không chỉ “animation đã chạy”. Chi tiết nghiệm thu ở [07](07_POC_AND_BENCHMARK_PLAN.md).
