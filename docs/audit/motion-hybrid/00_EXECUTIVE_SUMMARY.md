# VeilTalk — Deep Audit: Motion Engine & Hybrid Avatar Animation

Ngày: **2026-12-11, Asia/Bangkok**. Repository: `C:\project\veiltalk`. Baseline Git: `40cf251d0321b0fdd99c055217e3f10936450f72`. Phạm vi: nghiên cứu source thực tế, kiểm tra có sẵn và đề xuất kiến trúc/POC; không triển khai tính năng.

**Khuyến nghị: giữ Motion Engine hiện tại, cải thiện các failure modes bằng replay/đo thực tế, sau đó bổ sung animation layers và Motion Composer theo từng giai đoạn. Chưa có bằng chứng cần thay toàn bộ engine.** Hybrid phù hợp về nền tảng, nhưng chưa phải chức năng có thể bật ngay: hiện thiếu player external clips, full-body/root schema, single final-pose ownership, multi-actor runtime và frontend remote-pose transport.

## Mười câu trả lời trực tiếp

### 1. Motion Engine thực sự vận hành thế nào?

`AvatarMotionPreview` trong production build nhận webcam local, chạy `TrackingPipeline`, đưa raw frame qua `AvatarMotionProcessor.process`, rồi latch packet vào `AvatarRenderer.applyPose`. Face/Pose chạy đồng bộ main thread; Hand chạy worker với ROI/sensitive detector theo integrated profile, có fallback sang main. Processor gồm nhiều solver/calibration/filter/IK chứ không copy landmark trực tiếp vào bone. Renderer áp rest-relative parent-local quaternions lên normalized VRM bones, cập nhật VRM, sửa collision/contact, sync lại rồi render.

Bằng chứng: [AvatarMotionPreview.tsx:44](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L44), `onFrame`; [trackingPipeline.ts:219](../../../frontend/src/lib/tracking/trackingPipeline.ts#L219), `processFrame`; [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `process`; [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`. Sơ đồ và hợp đồng từng tầng ở [01](01_MOTION_PIPELINE_CURRENT_STATE.md).

### 2. Có bằng chứng nào giải thích motion thiếu mượt?

Có các **cơ chế/ràng buộc đọc được từ code**, chưa có phép đo xác định mức đóng góp vào triệu chứng webcam:

- **Nhịp tracking và render khác nhau:** renderer alpha=1 cho V2 upper-body và processor-owned arm. Smoothing ở processor không tự nội suy giữa render frames; tracking chậm/không đều có thể tạo motion bậc. [avatarRenderer.ts:705](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L705), `applyTarget`.
- **Publish đợi Hand worker:** Face/Pose vẫn block main; worker age >150 ms bị loại, timeout 350 ms riêng. Có thể làm thiếu mẫu/lag nhưng cần trace để xác nhận. [trackingPipeline.ts:293](../../../frontend/src/lib/tracking/trackingPipeline.ts#L293), `processFrame`, join 346 và acceptance 372; [handTrackingWorker.ts:31](../../../frontend/src/lib/tracking/handTrackingWorker.ts#L31), constructor.
- **Filter/confirmation nhiều tầng:** Pose Z, hand shape, direction/pole, arm temporal, twist/wrist/finger và render damping ngón. Chúng đổi noise lấy lag; không thể kết luận chỉ do MediaPipe. [avatarMotionProcessor.ts:792](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L792), conditioning/solver; [armTemporalState.ts:94](../../../frontend/src/lib/avatar-motion/armTemporalState.ts#L94), `stabilizeActiveSample`; [continuousFingerSolver.ts:379](../../../frontend/src/lib/avatar-motion/continuousFingerSolver.ts#L379), robust measurement/fallback.
- **Final pose có nhiều correction pass:** contact processor, body/inter-arm clearance, fingertip và final face/index refinement có thể làm pose khác tracking baseline. Có gates/budgets/rollback; chưa chứng minh pumping thực nghiệm. [avatarMotionProcessor.ts:1215](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L1215), contact update; [avatarRenderer.ts:716](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L716), self-collision, 794 fingertip, 851 final face.
- **Gap đã rõ về lifecycle:** fallback không tiến khi producer dừng hẳn, vì processor chỉ được gọi từ onFrame; renderer giữ target cuối. Head/bone bị omit không tự reset. [AvatarMotionPreview.tsx:78](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L78), `toggleCamera`; [avatarRenderer.ts:321](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L321), `applyPose`, và `applyTarget` 683–709. Cần xác định product policy freeze/idle; không đồng nhất gap này với detector trả lost khi pipeline vẫn hoạt động.

Chi tiết F01–F07, 19 failure modes và test phân biệt root cause ở [02](02_MOTION_QUALITY_AND_FAILURE_ANALYSIS.md).

### 3. Những gì vẫn chỉ là nghi ngờ/chưa kiểm chứng?

Mức jitter, lag, identity switches, wrist/elbow snaps, raw-skin penetration; nguyên nhân chính là detector, conversion, solver, filtering hay renderer; GPU contention; allocation/GC bottleneck; V1→V2 continuity; root relocation invariance; hai avatar chạy cùng scene và chất lượng external clip retargeting: **chưa đo hoặc chưa nghiệm thu**.

Camera/Face/Hand/Pose/solver/render FPS thực, frame time, stage processing time, worker latency, sensor-to-photon latency, CPU/GPU utilization và memory/GC đều **NOT MEASURED** trong audit. Các giá trị hằng số code là config, không phải benchmark. Không dùng unit-test duration hoặc source comment về số đo cũ làm motion benchmark. Kế hoạch tái lập và các proxy dễ hiểu sai ở [07](07_POC_AND_BENCHMARK_PLAN.md).

### 4. Những gì đang làm tốt và nên giữ?

Nên giữ **cấu trúc và cơ chế có kiểm tra tự động**, chưa gọi là đã đạt chất lượng webcam trên mọi máy:

- Plain-data pose boundary, frame/generation/duplicate guards và worker bounded transport: `processFrame` ở [trackingPipeline.ts:219](../../../frontend/src/lib/tracking/trackingPipeline.ts#L219), `HandTrackingWorker.detect` [66](../../../frontend/src/lib/tracking/handTrackingWorker.ts#L66).
- Rig-derived rest/axes/lengths, parent-local retargeting, normalized VRM rotation, VRM0 normalization: `AvatarModelLoader.load` [250](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L250), `solveParentLocalArmRotations` [97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97).
- Hand↔Pose matching thay vì tin handedness tuyệt đối, partial-arm temporal state, forearm-twist/wrist-swing separation, continuous fingers: `assignmentCost` [handPoseMatching.ts:109](../../../frontend/src/lib/avatar-motion/handPoseMatching.ts#L109), processor arm/wrist [1041](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L1041), `ContinuousFingerSolver.solve` [233](../../../frontend/src/lib/avatar-motion/continuousFingerSolver.ts#L233).
- Upper-body composer, neutral calibration, semantic expressions/gaze, contact budgets/rollback và replay diagnostics: `composeUpperBody` [40](../../../frontend/src/lib/avatar-motion/upperBodyComposer.ts#L40), `FinalFaceContactRefiner.refine` [30](../../../frontend/src/lib/avatar-renderer/finalFaceContactRefinement.ts#L30), `benchmarkMotionRecording` [18](../../../frontend/src/lib/avatar-motion/motionBenchmark.ts#L18).

### 5. Có nên thay Motion Engine không?

**Chưa nên thay toàn bộ.** Engine đã có geometry solver, retargeting theo rig, partial tracking/fallback, filters và contact logic. Thiếu bằng chứng comparative benchmark để kết luận một thư viện khác tốt hơn. Ưu tiên A (sửa lỗi tái hiện được) và B (thêm composer/layers); C (thay subsystem) chỉ sau đo cùng input/model/final-skin metrics. So sánh đủ chất lượng, fidelity, latency, độ khó, refactor, rủi ro và giá trị nghiên cứu ở [05](05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md).

### 6. Có nên tích hợp external animation không?

**Có, phù hợp để mở rộng walk/sit/read và idle không quan sát được bằng webcam ngồi**, sau POC xác minh. App hiện chưa có AnimationMixer player, VRMA plugin hoặc imported clip pipeline. Installed Three 0.185.1 và three-vrm 3.5.5 tạo nền tảng; `@pixiv/three-vrm-animation` chưa cài. Không bắt buộc chuyển FBX/GLB sang VRMA: cần retarget/rest/axes/root/masks đúng ở bất kỳ format nào.

Đã đọc manifest/lock/installed package và GLB metadata của 10 avatar: tất cả có leg bones, **0 embedded animation**. Đây là kiểm tra asset, không chứng minh locomotion đã triển khai. Dẫn chứng dependencies/loader, inventory và primary-source research ở [04](04_ANIMATION_COMPATIBILITY_AUDIT.md).

### 7. Hybrid có phù hợp kiến trúc hiện tại không?

**Phù hợp ở ranh giới packet/rig**, chưa có bộ phối tổng quát. `upperBodyComposer` chỉ compose các layer thân trên nội bộ; `motionOwnership` hiện chỉ giải temporal/contact arm policy. Mixer bind cùng skeleton rồi chạy cạnh processor/renderer sẽ có nguy cơ overwrite. Đề xuất các source ghi pose buffers, mixer evaluate proxy rig, per-actor composer quyết định masks/weights, constraint/contact transaction validate rồi một owner commit visible pose. [upperBodyComposer.ts:40](../../../frontend/src/lib/avatar-motion/upperBodyComposer.ts#L40), `composeUpperBody`; [motionOwnership.ts:5](../../../frontend/src/lib/avatar-motion/motionOwnership.ts#L5), ownership helpers; thiết kế ở [05](05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md).

### 8. Cần refactor đến mức nào?

**POC clip đơn nguồn:** scope nhỏ, harness độc lập, chưa cần rewrite solver. **Hybrid/Space đầy đủ:** scope vừa–lớn ở orchestration: pose schema root/legs/channels, tracking-vs-simulation clock, actor runtime, renderer nhiều actors, clip source/retargeting, ownership/state machine, staging contact validation và remote wire protocol. Có thể giữ phần lớn math/solver/filter/rig modules. Bone ownership và raw shoulder/morph exceptions được liệt kê ở [03](03_BONE_CONTROL_AND_RENDERING_AUDIT.md).

### 9. POC nào đầu tiên?

**POC 1: external clip trên chính VRM hiện có khi tắt webcam**, cùng baseline recording/benchmark legacy. Sau đó POC 2 lower-body clip + face để cô lập masks. POC 6 hai actor đơn nguồn có thể thử sớm nhằm kiểm chứng scene/state isolation. POC 4 loss/recovery, POC 3 walk + head/arms và POC 5 đọc sách cần lần lượt thêm clock/root/contact policy. Sáu POC đều có prerequisite/modules/dependencies/acceptance/metrics/risks/rollback/relative difficulty ở [07](07_POC_AND_BENCHMARK_PLAN.md); chưa POC nào được triển khai trong audit.

### 10. Có blocker kỹ thuật với VeilTalk Space không?

**Có các khoảng trống triển khai, chưa có blocker nền tảng chứng minh bất khả thi.** Renderer sở hữu một model và một target; load mới remove model cũ; packet thiếu root/legs/actor timeline; frontend call routes là placeholder dù signaling server đã relay offer/answer/ICE. Chưa remote pose interpolation, general object attachment, seat/foot grounding hoặc partner-hand interaction. Webcam RGB ngồi có giới hạn quan sát cần bù bằng activity state/clip/IK, không cần mặc định thay engine hoặc thêm VR hardware.

Bằng chứng: `AvatarRenderer.loadModel` [267](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L267), `AvatarPosePacketV1/V2` [118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), call routes [App.tsx:621](../../../frontend/src/App.tsx#L621), signaling `RELAY_MESSAGE_TYPES` [server.js:6](../../../signaling/src/server.js#L6). Matrix SUPPORTED/PARTIAL/NOT IMPLEMENTED/UNKNOWN và lộ trình tái sử dụng ở [06](06_VEILTALK_SPACE_FEASIBILITY.md).

## Xác minh và giới hạn cuối audit

- **Tests:** `npm.cmd test -- --reporter=dot` tại frontend, exit 0: **152 files / 1.166 tests passed**. Không coi đây là webcam/visual/performance acceptance.
- **Source integrity:** đã chụp SHA256 **1.148 file có sẵn** gồm Git tracked và untracked không ignored, rồi so lại: không đổi nội dung, không mất file. `git diff` tracked trống. **Source code nghiệp vụ, package/lockfile và báo cáo audit cũ không bị thay đổi.**
- **Existing user work:** `docs/VEILTALK_MVP_COMPLETION_PLAN.md` và các tài liệu `docs/audit/2026-12-11-phase-01/` đã có ở trạng thái untracked trước audit; giữ nguyên, không nhận là output mới của audit này. Thư mục `motion-hybrid` chưa tồn tại lúc bắt đầu.
- **Output mới:** chỉ tám Markdown report trong `docs/audit/motion-hybrid/`; scripts đọc/validate tạm đặt ngoài repository. Không refactor, cài dependencies, tải animation, commit hoặc push.
- **Review:** kiểm tra local file links và line anchors không vượt file source; sửa locator khi đối chiếu lại. Source claim và proposal được tách rõ; binary asset dùng JSON-pointer locator thay số dòng giả.
- **Chưa kiểm chứng:** real webcam visual quality/lighting, sensor-to-photon latency, actual browser/GPU/camera configuration, CPU/GPU utilization/GC, external playback, multi-actor/remote/shared interaction và các target POC. Tất cả số đo motion chưa thu được ghi **NOT MEASURED**; format/version mới chỉ nghiên cứu từ nguồn primary và installed source, không integration test.

## Bộ báo cáo

| File | Nội dung |
|---|---|
| [01_MOTION_PIPELINE_CURRENT_STATE.md](01_MOTION_PIPELINE_CURRENT_STATE.md) | Runtime call chain, Mermaid, input/output, cadence, coordinates, sync và implementation status |
| [02_MOTION_QUALITY_AND_FAILURE_ANALYSIS.md](02_MOTION_QUALITY_AND_FAILURE_ANALYSIS.md) | F01–F07, failure modes, smoothing/fallback runtime và kiểm thử |
| [03_BONE_CONTROL_AND_RENDERING_AUDIT.md](03_BONE_CONTROL_AND_RENDERING_AUDIT.md) | Mười câu hỏi skeleton, owner từng nhóm bone, writers, rest/raw/normalized và render order |
| [04_ANIMATION_COMPATIBILITY_AUDIT.md](04_ANIMATION_COMPATIBILITY_AUDIT.md) | Versions, asset inventory, VRMA/FBX/GLB/Mixamo/Quaternius/Mixer và mười câu hỏi tích hợp |
| [05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md](05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md) | A/B/C, composer, clock/masks/root/constraints/single-writer design và refactor stages |
| [06_VEILTALK_SPACE_FEASIBILITY.md](06_VEILTALK_SPACE_FEASIBILITY.md) | Space capability matrix, actor/scene/camera/remote/interaction gaps |
| [07_POC_AND_BENCHMARK_PLAN.md](07_POC_AND_BENCHMARK_PLAN.md) | Sáu POC độc lập, test evidence, metric status, protocol benchmark và nghiệm thu |
