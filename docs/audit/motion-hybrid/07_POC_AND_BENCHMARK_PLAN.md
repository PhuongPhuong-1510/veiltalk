# 07 — POC độc lập và kế hoạch benchmark tái lập

Audit 2026-12-11; baseline `40cf251d0321b0fdd99c055217e3f10936450f72`. **Chỉ kế hoạch**: chưa triển khai POC, chưa tải animation, chưa thay dependency/source. Mọi ngưỡng số trong nghiệm thu bên dưới là **TARGET ĐỀ XUẤT**, không phải số đo hiện tại hoặc cam kết hiệu năng.

## Kiểm tra đã thực hiện trong audit

| Kiểm tra | Phương pháp / kết quả | Giới hạn |
|---|---|---|
| Frontend test suite | Tại `frontend`: `npm.cmd test -- --reporter=dot`; exit 0; **152 test files passed, 1.166 tests passed**, Vitest 4.1.10; tổng duration runner 18.11 s | Đo thời gian chạy suite, không phải motion/render benchmark. Không có webcam/real WebGL acceptance |
| Manifest/lock/installed packages | Đọc package.json, package-lock và installed package manifests | Versions ghi ở report 04; không cài package |
| Asset metadata | Read GLB JSON của 10 VRM ở `frontend/public/models/avatars/`; 6 leg bones đều có, embedded animations=0 | Metadata, không normalized skin/rendered quality |
| Runtime call-chain | Đọc preview, tracking/main/worker, processor, rigs/filters/contact, renderer và signaling | CODE FACT, không kết quả visual thực nghiệm |
| Source/doc integrity | SHA256 baseline các file Git tracked và untracked có sẵn, so lại cuối audit; xem executive summary | Không hash toàn node_modules/cache; không coi test cache là source nghiệp vụ |

PowerShell execution policy chặn `npm.ps1` ở lần gọi đầu; chạy `npm.cmd` thành công, không đổi execution policy. Không sử dụng `npm run motion:audit` vì [audit-motion-rigs.mjs:67](../../../frontend/scripts/audit-motion-rigs.mjs#L67) ghi đè `docs/motion-review/rig-audit-and-synthetic-benchmark.json`; dòng 20 còn tham chiếu `reference-avatar.vrm` và `reference-avatar-1.vrm` không nằm trong inventory thư mục avatars hiện tại. Đọc script để đánh giá, không coi nó đã chạy. Không chạy build sinh dist/tsbuildinfo, không commit/push.

## Source anchors cho POC và đo

| Mã | Module / symbol / dòng |
|---|---|
| T1 | [AvatarRendererDevHarness.tsx:45](../../../frontend/src/components/dev/AvatarRendererDevHarness.tsx#L45), `AvatarRendererDevHarness`; `processInput` gần 87–104; recording/replay 107–146; metadata/export UI 442 |
| T2 | [modelLoader.ts:245](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L245), `AvatarModelLoader.constructor/load`; [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`, `applyTarget` 645 |
| T3 | [avatarPoseTypes.ts:118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), V1/V2 packet; [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `process`; `setRigProfile` 611 |
| T4 | [motionReplay.ts:1](../../../frontend/src/lib/avatar-motion/motionReplay.ts#L1), recording/replay types/utilities; [motionBenchmark.ts:18](../../../frontend/src/lib/avatar-motion/motionBenchmark.ts#L18), `benchmarkMotionRecording`; `compareMotionRecording` 59 |
| T5 | [trackingMetrics.ts:124](../../../frontend/src/lib/tracking/trackingMetrics.ts#L124), `TrackingMetricsCollector`; record callbacks 206, avatar timing 216, inference 225, snapshot 257; [rendererMetrics.ts:13](../../../frontend/src/lib/avatar-renderer/rendererMetrics.ts#L13), `RendererMetricsCollector.recordDraw`, snapshot 23 |
| T6 | [trackingPipeline.ts:219](../../../frontend/src/lib/tracking/trackingPipeline.ts#L219), `processFrame`; [trackingObservations.ts:1](../../../frontend/src/lib/tracking/trackingObservations.ts#L1), observations; [TrackingPerformancePanel.tsx:1](../../../frontend/src/components/dev/TrackingPerformancePanel.tsx#L1), diagnostics UI |
| T7 | [armTemporalState.ts:169](../../../frontend/src/lib/avatar-motion/armTemporalState.ts#L169), `updateSegmentTemporalOutput`; [continuousFingerSolver.ts:233](../../../frontend/src/lib/avatar-motion/continuousFingerSolver.ts#L233), `solve`; [motionOwnership.ts:5](../../../frontend/src/lib/avatar-motion/motionOwnership.ts#L5), ownership helpers |
| T8 | [avatarRenderer.ts:716](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L716), self-collision, `applyFingertipContact` 794, `refineFinalFaceContact` 851; [finalFaceContactRefinement.ts:30](../../../frontend/src/lib/avatar-renderer/finalFaceContactRefinement.ts#L30), `refine` |
| T9 | [integratedMotionProfile.ts:4](../../../frontend/src/lib/avatar-motion/integratedMotionProfile.ts#L4), actual profile; [avatarTrackingConfig.ts:4](../../../frontend/src/lib/tracking/avatarTrackingConfig.ts#L4), actual delegate/experiment selection; [AvatarMotionPreview.tsx:44](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L44), callback timing |

## Common POC harness và tiêu chí không regression

POC sau audit dùng route/harness độc lập và flag mặc định off; legacy path vẫn có thể chạy trên cùng recording. Asset manifest cần source, file hash, license/provenance, source skeleton/rest/units, target model hash, converter/version, clip duration/root mode. Không dùng asset mơ hồ để quyết định engine.

Lưu input raw/frame timing + model/rig/calibration/config; mỗi output stage có actor/session/sequence/time/owner. Packet finite/quaternion normalized, binding unresolved và NaN phải bằng 0. Mỗi visible channel có đúng một final owner mỗi simulation tick; exceptions normalized→raw bridge ghi riêng channel, không giấu trong đếm writer. Nếu chưa đạt invariant, gọi là transitional POC, không báo đã có architecture final.

Regression set: head yaw/pitch/roll, blink/brow/mouth/gaze, từng upper/lower arm, pronation/supination, wrist flex/deviation, open/fist/point/pinch, partial arm loss, contact face/chest, two-hand crossing. Test cùng recording và manual clip trên tối thiểu avatar 2 (VRM0), avatar 3 (VRM1), avatar 10 (khác bone count). Nếu không có đủ assets hoặc camera ground truth, ghi từng gate NOT VERIFIED, không suy từ tests passed.

## POC 1 — Một external clip trên avatar hiện có, webcam tắt

- **Tiên quyết:** chọn một clip có provenance và source rig rõ; baseline model load/rig hợp lệ. Chưa có clip tích hợp hiện tại, nên thử nghiệm đang BLOCKED BY MISSING INPUT/IMPLEMENTATION về kế hoạch, không phải task audit bị chặn.
- **Files/modules:** T1/T2; isolated clip import/retarget adapter mới, actor pose source buffer. Không sửa arm solver để làm clip trông đúng.
- **Triển khai dự kiến:** load avatar; disable webcam and packet application; retarget clip đúng normalized humanoid, evaluate mixer vào proxy hoặc isolated actor. Giữ `mixer.update(dt) → VRM update → render`; kiểm tra rest/parent/scale. Nếu clip direct-bind visible bones cho thử nghiệm đơn nguồn, ghi rõ chưa phải multi-source composer.
- **Dependencies:** Three hiện có đủ AnimationMixer/Clip/FBXLoader/GLTFLoader; VRMA là nhánh thay thế cần package `@pixiv/three-vrm-animation` phù hợp release sau audit, không bắt buộc.
- **Nghiệm thu:** clip hoàn tất ≥3 vòng, không unresolved bindings/NaN; chân/hips animate đúng, không raw bones bị VRM reset; clip stop trở về explicit rest/idle; đúng hướng/scale trên 0.x và 1.0. TARGET: loop seam geodesic step ≤5° ở joint không có intentional discontinuity; recording phải gắn nhãn seam có chủ đích.
- **Đo:** per-joint expected retarget track vs normalized và raw FK; loop boundary angular/position jump; CPU clip eval và draw stage riêng, median/p95.
- **Rủi ro:** mapping/rest axes/root scale sai; camera chỉ thấy thân trên che lỗi chân; cần full-body view.
- **Rollback:** unmount harness/stop actions/uncache mixer, dispose proxy; load legacy preview; không migrate profile/avatar asset.
- **Độ khó:** thấp–trung bình so với các POC khác, phụ thuộc độ rõ source rig. **Nên làm đầu tiên.**

## POC 2 — Lower-body animation và webcam face

- **Tiên quyết:** POC 1 pass, face-only baseline có recording; mở controlled leg schema/map và masks trong nhánh POC.
- **Files/modules:** T2/T3/T9; external clip source, expression/gaze adapter hiện hành, composer thử nghiệm.
- **Triển khai dự kiến:** clip owns root policy/hips/legs; webcam chỉ owns expressions/gaze (head rotation tùy thử riêng, mặc định tắt để cô lập). Loại facial/look-at/head tracks của clip khỏi mask. Không cho webcam torso solver viết hips.
- **Dependencies:** tái dùng đường clip POC 1 và MediaPipe đang có; không cần IK/physics library.
- **Nghiệm thu:** lower-body trajectory giống clip-only; expression output giống face-only cùng raw frames, trong tolerance numeric. Clip không reset blink/mouth; mất mặt không dừng chân; camera stop không freeze activity clock. TARGET numeric comparison ≤1e-5 trên channel disjoint trước VRM, không dùng tolerance đó đánh giá hình ảnh.
- **Đo:** diff pose buffers theo mask, expression correlation/phase, final raw morph values, render timeline; median/p95 clip+tracking/face-only.
- **Rủi ro:** clip facial channels ẩn, expression manager override, face availability ảnh hưởng global state.
- **Rollback:** flag composer face/lower-body off, legacy tracking và clip-only path vẫn dùng được.
- **Độ khó:** trung bình. Đây là phép thử ownership sạch nhất sau POC 1.

## POC 3 — Walking clip và webcam head/arms

- **Tiên quyết:** POC 2 và actor-local/world conversion tests; có walk in-place clip để cô lập root trước, floor plane và full-body camera.
- **Files/modules:** T2/T3, upperBodyComposer/jointSolver/rig profiles; thêm locomotion root policy, bone masks và optional foot grounding adapter.
- **Triển khai dự kiến:** gait owns hips/legs; locomotion owns root; webcam head/neck/arms solve theo torso/shoulder **sau composition**. Giới hạn webcam torso override; bật feet constraints sau khi in-place correctness đạt. Activity “walk” do UI/test chọn, không suy từ chân ngoài webcam.
- **Dependencies:** Three + current solvers; cần walk clip và retarget adapter, chưa buộc general IK library.
- **Nghiệm thu:** đổi root yaw 0/90/180° vẫn cùng actor-local pose; arm/face sống khi gait chạy; pelvis không bị webcam overwrite. TARGET planted foot drift ≤2% leg length trên contact interval do clip gắn nhãn; hand root-local endpoint error không xấu hơn baseline quá 10% khi cùng observed input. Các target cần hiệu chỉnh sau baseline đo thật.
- **Đo:** normalize error bằng leg/arm length; contact foot velocity/root drift, head world intent so actor frame; capture slow/fast gestures và tracking loss khi đi.
- **Rủi ro:** gait shoulder bob làm arm endpoint lệch, pose constraints đổi ý nghĩa head-relative, root motion double application, foot sliding.
- **Rollback:** tắt walk/locomotion/composer mask flag; reset actor root về spawn và load legacy local preview; không ghi root vào user data.
- **Độ khó:** cao.

## POC 4 — Mất Hand, blend nghỉ và phục hồi

- **Tiên quyết:** xác định rõ “mất Hand” khác “mất cả arm Pose”; có fake-clock replay và loss injection độc lập từng source. Có idle pose/clip đã retarget, composer tick ngay cả khi không input mới.
- **Files/modules:** T3/T7/T9; tracking loss/hand matching, wrist/finger temporal, controller freshness, renderer stale policy.
- **Triển khai dự kiến:** observed→short hold→fade idle theo hand-part mask; Pose còn thấy shoulder/elbow thì không ép cả upper arm nghỉ. Reacquire cần matched identity/confidence stable rồi blend từ **final displayed pose** về tracking. Tránh cùng áp fallback nội bộ và fallback composer hai lần: adapter expose validity và chọn một owner cho từng transition.
- **Dependencies:** không thêm nếu dùng `buildIdleArmPose`/rest procedural; nếu dùng idle clip tái dùng POC 1.
- **Nghiệm thu:** dropout 1–3 frame, 0.2/0.5/2 s và full camera stop đều có expected transition; tay còn lại không bị reset. SOURCE CONFIG hiện generic hold/return/recovery 250/500/180 ms, không coi là target chung cho mọi part. TARGET: transition monotonic weight, no single-frame unexplained jump >10°, timestamp đảo không revive source; expected idle hoàn tất theo timer được chọn ±1 simulation tick.
- **Đo:** state/weight/identity timelines, angular velocity và reacquire settle, false-idle rate khi xuống bàn phím; so current fallback và composer fallback.
- **Rủi ro:** double fallback, hand-label/matched-side confusion, missed one-hand pose vì frame cadence, source identity reset.
- **Rollback:** disable new controller/source fallback, giữ legacy temporal path; reset epoch/filter state khi chuyển mode.
- **Độ khó:** trung bình–cao; nên benchmark hành vi legacy này ngay, nhưng triển khai POC sau basic composition.

## POC 5 — Ngồi đọc sách, biểu cảm thật

- **Tiên quyết:** POC 1/2; clip ngồi/đọc có pose tay hợp lý; seat/book anchor và grip offsets model-specific; không giả định webcam thấy bàn tay.
- **Files/modules:** T2/T3/T8; actor state machine, prop attachment và hand IK adapter dự kiến; expressions/gaze retarget giữ nguyên.
- **Triển khai dự kiến:** seat owns root/hips; body/arms/fingers từ clip/grip constraints; webcam owns face expressions, head/gaze có policy attention giới hạn. Book scene anchor và hand socket giữ world pose khi attach/release; IK dùng current parent/limb lengths. Hai tay cầm sách không giao đồng thời clip và webcam absolute authority.
- **Dependencies:** Three + clip source; có thể tái dùng two-bone `solveContactArmIk` cho reach. Cần prop asset/clip trong phase triển khai; không buộc physics engine cho sách kinematic.
- **Nghiệm thu:** ngồi không xuyên seat, sách không trôi khỏi tay, face/blink/mouth live, không clip facial overwrite. TARGET grip residual ≤5% palm width và không tăng penetration so baseline đã được duyệt về chất lượng; head within chosen reading range. Chưa có dữ liệu để khẳng định đạt.
- **Đo:** book/hand socket relative transform, skinned hand/object gap, seat/feet contact residual, facial output comparison với face-only; report median/p95 và worst episodes.
- **Rủi ro:** khác tỷ lệ body/seat/arm; clip root offset; grasp pose ngón không hợp sách; face self-contact solver hiện tại không phải book-contact solver.
- **Rollback:** detach book với world transform preserved, clear interaction state, restore standing/idle actor và legacy preview; không lưu activity session vào tài khoản ở POC.
- **Độ khó:** cao.

## POC 6 — Hai avatar độc lập trong cùng scene

- **Tiên quyết:** actor runtime/renderer separation cơ bản; hai model và hai source timelines. Không cần WebRTC để xác minh scene/state isolation.
- **Files/modules:** T2/T3; thay single-model render facade trong harness bằng actor registry; một scene/camera/render loop; loader/processor/mixer riêng mỗi actor.
- **Triển khai dự kiến:** actor A webcam hoặc replay, actor B clip/replay khác. Spawn roots khác vị trí/yaw. Tải đồng thời bằng loader instances khác để tránh generation cancellation. Mỗi actor có buffers, ownership/contact/finger/gaze state và disposal riêng.
- **Dependencies:** Three/VRM hiện có, clip adapter nếu dùng clip. Không cần thêm network stack cho POC này.
- **Nghiệm thu:** đúng một scene/camera/canvas; A động trong khi B pause, đổi model A không reset B; dispose A không phá textures/materials còn dùng bởi B. Hai actor không share mutable skeleton/filter/target. TARGET state cross-contamination count=0 trong replay xác định; hiệu năng phải đo trước khi đặt SLA.
- **Đo:** actorId-tagged pose/FK/sequence, same-source determinism với actor-local transforms, draw calls/geometries/textures/programs, CPU/GPU/frame gap/memory theo 1 vs 2 actors.
- **Rủi ro:** loader generation global, shared material disposal, global scene/camera auto-framing, root-space contacts sai, mesh contact cost tăng.
- **Rollback:** unmount Space harness, dispose owned resources theo reference ownership, restore original single-avatar route. Không đổi routing production mặc định.
- **Độ khó:** trung bình–cao; có thể chạy nhánh đơn nguồn sau POC 1 để phát hiện isolation sớm, không cần đợi POC 5.

## Ma trận hiệu năng hiện tại

| Metric yêu cầu | Trạng thái audit | Instrumentation hiện có / điều còn thiếu |
|---|---|---|
| Camera FPS thực | **NOT MEASURED** | Track settings là negotiated value; T5 `cameraFps` đếm accepted pipeline entries, không tất cả sensor frames. `videoPresentedFps`/callback FPS riêng |
| Face tracking FPS | **NOT MEASURED** | T5 inference ticks; tách invocation FPS và valid detection FPS |
| Hand tracking FPS | **NOT MEASURED** | T5 inference count; tách worker completed, accepted age và useful hand samples; rejected results vẫn có inference tick |
| Pose tracking FPS | **NOT MEASURED** | Full-rate không phải bảo đảm 30 Hz; T5/T6 actual sample timeline |
| Solver update rate | **NOT MEASURED** | T9 onFrame process cadence; arm solve chỉ new Pose, Hand chỉ new sample. Cần per-subsolver counter khi profile sau audit |
| Rendering FPS | **NOT MEASURED** | T5 renderer draw ticks, độc lập tracking FPS |
| Frame time | **NOT MEASURED** | Renderer CPU `draw` duration và frame gap khác nhau; thêm browser/GPU timeline |
| Landmark preprocessing time | **NOT MEASURED** | `mapRawTrackingFrameMs`, worker ROI/mapping; chưa tách toàn bộ conditioner/matching trong processor |
| Motion solver time | **NOT MEASURED** | `motionProcessMs` là tổng process; upper-body collector có thời gian riêng; chưa đủ per-pass arm/hand/contact |
| Main-thread blocking | **NOT MEASURED** | Long Tasks observer; fallback main inference ≥50 ms chỉ proxy, không bao hết solver/GC/tasks khác |
| Worker latency | **NOT MEASURED** | capture/prep/postMessage/roundTrip/wait/workerTotal/inference tách trường; dùng main clock đo RTT, không trừ clock worker tùy tiện |
| End-to-end motion latency | **NOT MEASURED** | `processorInputToDrawMs`, `poseAgeMs` là proxy CPU; cần sensor-to-photon measurement |
| CPU / GPU utilization | **NOT MEASURED** | Không có bộ đo utilization trong motion code; OS/browser trace ngoài app cần ghi phương pháp và sampling rate |
| Allocation / garbage collection | **NOT MEASURED** | Code tạo Vector3/Quaternion/arrays/maps/clones trong hot paths (T2/T3/T8), chưa allocation profile/heap slope; `renderer.info.memory` là resource counts, không JS memory bytes |

T5 renderer `poseAgeMs` dùng timestamp **mới nhất** giữa parts từ `draw` dòng 599; một face mới có thể che Hand cũ. Cần per-part age, source update rate và “render frames without new target”. `avatarApplyMs` chỉ đo `applyPose` latch trong callback, chưa bone apply/render/contact. `frameTimeP95Ms` hiện là p95 CPU draw duration, không trực tiếp GPU frame time/display latency. Không báo các proxy này thành end-to-end latency.

## Protocol benchmark tái lập

### 1. Manifest mỗi run

Ghi commit + dirty state, package-lock hash; CPU/GPU/RAM/OS/power mode/driver; browser full version và flags, display refresh/DPR/tab visibility; actual webcam model/track settings width×height/FPS; avatar file hash/VRM version/mesh/material/triangle count; distance camera, framing, background/occlusion; lighting lux nếu có thiết bị hoặc mô tả cố định; profile/delegate/worker/experiment flags; activity/source masks/calibration state; recording scene/ground-truth method; runId và duration/warmup/sampling.

Máy chạy **unit tests** trong audit: Windows 11 Home 10.0.26200; AMD Ryzen 7 5800H with Radeon Graphics, 8 cores/16 logical; physical RAM reported 17.024.741.376 bytes; Node v24.18.0, npm 11.16.0. Đây không phải cấu hình một motion benchmark đã chạy. Browser/GPU cụ thể, webcam resolution thực, lighting và live scenario: **NOT MEASURED / NOT RECORDED**, không điền bằng default config.

### 2. Ba lớp đo riêng

1. **Deterministic replay:** T4 dùng cùng raw frames và fake observation time; warmup ít nhất 30 distinct samples phù hợp existing method, nhưng recording cần đủ neutral/calibration riêng. Chạy baseline/ablation nhiều lần sau JIT warmup; ghi output states, processing wall-clock median/p95, joint metrics. Replay không đo detector/GPU/photon.
2. **Live pipeline:** dùng current integrated profile T9, 20 s warmup/calibration rồi 60 s per scenario, tối thiểu 3 lượt mỗi cấu hình, cùng framing/light/power. Ghi video/reference có người dùng đồng ý trong phase benchmark; hiện chưa thu. Profile Face/Pose main, Hand worker, bitmap/ROI, solver/contact/render riêng. Đổi một flag mỗi so sánh, đảo thứ tự run để giảm thermal/order bias.
3. **Rendered/physical latency:** dùng video frame/replay timestamp và present/display trace khi có; sensor-to-photon cần external high-speed camera quan sát người và màn hình hoặc reference trigger có timestamp được hiệu chỉnh. Không suy từ `performance.now` trước render submission. Nếu thiếu reference, chỉ báo CPU proxy đúng tên và E2E=NOT MEASURED.

### 3. Scenarios bắt buộc

Static neutral; head axes/strong turn; upper-body lean/shrug; arm lift/fast wave; wrist pronation + flex/deviation; fingers open/fist/point/peace/OK/pinch/edge-on; xuống bàn phím; từng tay ra khỏi frame; tay chồng/crossing; che mặt; elbow/wrist bị che riêng; depth trước/sau đầu/thân; loss/reacquire 1–3 frames và 0.2/0.5/2 s; camera stop/start/disconnect; model swap/resize; profile hidden→visible; clip-only/face+clip/two actors sau POC.

### 4. Tính metric và thống kê

- Angular distance `d(q1,q2)=2*acos(clamp(abs(dot(normalize(q1),normalize(q2))),0,1))`; không dùng coefficient difference để đo jitter vì q/-q tương đương. Static jitter: RMS/p95 angular step sau warmup; fidelity: angular/endpoint error với labeled reference; RMS thấp trong cảnh chuyển động không đồng nghĩa tốt.
- Temporal: sample age theo từng part, onset/peak/settle lag, dropped/duplicate/out-of-order counts, identity switch count, freeze duration, loss state dwell, reacquire progress và maximum unexplained rotation step. Ghi intentional discontinuities riêng.
- Contact: pre/post-pass gap, signed penetration, normal angle, normalized hand endpoint error, correction angular budget và rollback reason; **final raw-skinned** pose mới là kết quả người dùng thấy. Joint-limit residual sau tất cả passes.
- Performance: store raw durations theo stage; median/p95 nearest-rank với sample count, warmup rule, measurement window và uncertainty giữa các lượt. Không average các p95 để gọi pooled p95; báo per-run và pooled samples đúng cách. Tách sensor, callback, accepted process, detector invocation, valid sample, publish và draw rates.
- Resources: browser performance trace/Long Tasks, allocation sampling và heap snapshots sau GC ở điểm lặp lại tương đương, texture/geometry/program counts, GPU timer query nếu hỗ trợ (loại disjoint samples), OS CPU/GPU sampling nêu rõ process/sampling interval. WebGL draw CPU duration không thay GPU timer.

### 5. Giới hạn benchmark sẵn có

T4 `benchmarkMotionRecording` luôn bật contact shadow nhưng **tắt contact correction** tại dòng 26–28; các cấu hình `compareMotionRecording` dòng 60–61 không sao chép đầy đủ integrated profile T9 (ví dụ processorArmTemporal/contact/bodyDepth combination). Kết quả comparator không đại diện tự động cho production profile. Nó đo stage `processor-packet`, loại 30 frame đầu, không renderer damping/final skin/ground truth; không được dùng để quyết định contact quality hoặc thay engine.

Trong phase đo sau audit, dùng harness/profile metadata chính xác và extension benchmark tách riêng cho integrated baseline; không sửa script cũ làm thay nghĩa kết quả lịch sử. Có thể dùng existing tests/replay để xác minh numeric contracts ngay, nhưng mọi benchmark mới phải lưu file output mới trong run folder riêng, không ghi đè audit cũ.

## Thứ tự quyết định

Audit này hoàn thành ở tài liệu và checks, không đợi các POC triển khai. Đề xuất phase kế tiếp: **baseline webcam/replay + POC 1**, rồi POC 2; POC 6 đơn nguồn có thể chạy sớm song song về kế hoạch nhân lực nếu đội triển khai muốn. Sau đó POC 4 và POC 3, cuối cùng POC 5. Chỉ cân nhắc replacement subsystem khi cùng điều kiện đo cho thấy cải thiện fidelity/latency/contact đủ rõ và không phá regression set. Không chọn engine bằng cảm giác “animation mượt hơn” khi đó là clip authored khác chuyển động người thật.
