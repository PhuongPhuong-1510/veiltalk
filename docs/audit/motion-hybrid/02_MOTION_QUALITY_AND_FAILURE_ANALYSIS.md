# 02 — Chất lượng chuyển động, smoothing và failure analysis

Audit 2026-12-11, baseline `40cf251d0321b0fdd99c055217e3f10936450f72`. Kết luận bên dưới phân biệt **CODE FACT** (đọc được từ implementation), **HYPOTHESIS** (cơ chế có thể tạo triệu chứng) và **NOT MEASURED** (chưa có dữ liệu runtime/ground truth). Không khẳng định đã tái hiện triệu chứng webcam của người dùng.

## Evidence index

| Mã | Implementation và call site |
|---|---|
| Q1 | [avatarMotionProcessor.ts:783](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L783), `process`: conditioning 792, tracking 794, solver 870, segment temporal 1041–1047, twist 1058, wrist 1091–1106, fingers/contact 1215–1237 |
| Q2 | [armTemporalState.ts:94](../../../frontend/src/lib/avatar-motion/armTemporalState.ts#L94), `stabilizeActiveSample`; `updateSegmentTemporalOutput` 169–245; hemisphere 17, velocity/deadzone 98–119, static hysteresis 188–202 |
| Q3 | [upperBodyTemporal.ts:39](../../../frontend/src/lib/avatar-motion/upperBodyTemporal.ts#L39), `UpperBodyQuaternionTemporal.update`; `TorsoRelativeSourceSelector.update` 93, `UpperBodySourceTransition.update` 106, `TorsoObservationTransition.update` 122 |
| Q4 | [oneEuroFilter.ts:18](../../../frontend/src/lib/avatar-motion/oneEuroFilter.ts#L18), `OneEuroScalarFilter.filter`; [poseDepthConditioning.ts:24](../../../frontend/src/lib/avatar-motion/poseDepthConditioning.ts#L24), `condition`; [handLandmarkConditioning.ts:17](../../../frontend/src/lib/avatar-motion/handLandmarkConditioning.ts#L17), `condition` |
| Q5 | [handPoseMatching.ts:109](../../../frontend/src/lib/avatar-motion/handPoseMatching.ts#L109), `assignmentCost`, `bestAssignment` 167, `stabilizeBimanualIdentity` 217; processor `computeHandMotion` 1273–1354 |
| Q6 | [handTwistStabilization.ts:102](../../../frontend/src/lib/avatar-motion/handTwistStabilization.ts#L102), `updateHandTwistStabilization`; [handTwistTemporal.ts:87](../../../frontend/src/lib/avatar-motion/handTwistTemporal.ts#L87), `updateHandTwistTemporal`; [handTwistConfidence.ts:86](../../../frontend/src/lib/avatar-motion/handTwistConfidence.ts#L86), `computeHandTwistConfidence`; gọi từ processor `applyHandTwist` 1561–1796 |
| Q7 | [wristSwing.ts:92](../../../frontend/src/lib/avatar-motion/wristSwing.ts#L92), `computeWristSwing`; `updateWristSwingTemporal` 175–203; processor gọi 1094/1102 |
| Q8 | [continuousFingerSolver.ts:233](../../../frontend/src/lib/avatar-motion/continuousFingerSolver.ts#L233), `ContinuousFingerSolver.solve`: robust measurement 379–429, prediction/return 415; [motionConfig.ts:1657](../../../frontend/src/lib/avatar-motion/motionConfig.ts#L1657), `DEFAULT_AVATAR_MOTION_CONFIG.continuousFinger` |
| Q9 | [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`; `applyTarget` 645–709; self-collision 716, corrected arm 782, fingertip 794, final face refine 851; [finalFaceContactRefinement.ts:30](../../../frontend/src/lib/avatar-renderer/finalFaceContactRefinement.ts#L30), `FinalFaceContactRefiner.refine` |
| Q10 | [trackingPipeline.ts:219](../../../frontend/src/lib/tracking/trackingPipeline.ts#L219), `processFrame`: busy guard 224, main inference 293–340, join 346, hand age rejection 372; [AvatarMotionPreview.tsx:78](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L78), `toggleCamera` |
| Q11 | [jointConstraints.ts:16](../../../frontend/src/lib/avatar-motion/jointConstraints.ts#L16), `constrainJointRotation`; [armDofConstraints.ts:8](../../../frontend/src/lib/avatar-motion/armDofConstraints.ts#L8), `constrainElbowFlexion`, `constrainArmDof` 19; [jointSolver.ts:97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97), `solveParentLocalArmRotations` |
| Q12 | [integratedMotionProfile.ts:4](../../../frontend/src/lib/avatar-motion/integratedMotionProfile.ts#L4), profile; [AvatarMotionPreview.tsx:32](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L32), các setter bật feature; [armDepthFusion.ts:80](../../../frontend/src/lib/avatar-motion/armDepthFusion.ts#L80), `ArmDepthFusion.solve` calibration/fusion gates; [armFrameSolver.ts:604](../../../frontend/src/lib/avatar-motion/armFrameSolver.ts#L604), `inferElbow`, `solveSide` 875, `solveAnatomicalArmFrames` 1390 |

## Những yếu tố có bằng chứng cơ chế ảnh hưởng độ mượt

| ID / mức ưu tiên | CODE FACT | Hệ quả suy luận, chưa đo mức độ | Xác minh cần làm |
|---|---|---|---|
| F01 / cao | Q10 callback là nơi duy nhất preview gọi processor. Q9 draw giữ target, không tự kiểm tra timeout tổng thể. Dừng camera reset processor nhưng không gửi pose rest | Fallback không tiến nếu camera/pipeline ngừng hẳn; pose có thể giữ vô hạn. Khác mất riêng Hand trong frame vẫn đang publish | Stop camera ở pose lệch; ngắt track; treo producer; ghi sequence, output tracking state và rendered FK sau 2 s. Kiểm tra UI muốn freeze hay idle |
| F02 / cao | Q9 dòng 705 alpha=1 cho V2 upper body và processor-owned arm; Q1 temporal chạy tại nhịp publish tracking | Tracking sample thấp/không đều tạo bậc ở render dù render FPS cao. Processor smoothing giảm noise giữa samples, không nội suy thời gian giữa hai samples render | Cùng recording phát 10/15/30 Hz, render 60/120 Hz; so angular step ở packet và final skin. Chưa có FPS thực đo trong audit |
| F03 / cao | Q10 Face/Pose main-thread đồng bộ; publish đợi Hand worker; mẫu Hand quá 150 ms bị loại. Worker timeout 350 ms là ngưỡng khác | Một Hand chậm có thể trì hoãn cả face packet và gây gián đoạn Hand; callbackAhead không loại main blocking. Tần suất thực tế phụ thuộc máy | Profile trace, split timing capture/inference/wait/solver; sweep workload; không sửa engine trước khi đo |
| F04 / trung bình–cao | Q1 có nhiều temporal layers; Q8 có median/OneEuro/prediction; Q9 fingers vẫn damping rate 28; Q7 wrist có hold/confirm | Lọc xếp tầng và confirmation đổi jitter lấy lag, nhất là cử chỉ nhanh/nhỏ. Không được quy mọi lag cho MediaPipe | Ablation từng filter/conditioning/temporal/renderer và đo response onset/settle/fidelity trên cùng replay |
| F05 / cao khi contact | Q1 contact sửa packet; Q9 collision, palm/inter-arm, fingertip và final face lại sửa bones theo thứ tự | Các mục tiêu tracking, clearance, contact có thể cạnh tranh, tạo pose khác ý định hoặc pumping. Có budget/rollback, nên chưa chứng minh xung đột thực tế | Ghi baseline → từng pass → raw skin final; tag owner, contact state, penetration và angle constraint trước/sau |
| F06 / trung bình | Q1 `processUpperBody` dòng 690–693 trả null trước neutral; V1 head dùng matrix trực tiếp. V2 sau calibration dùng neutral/torso-relative solver | Đổi semantics V1→V2 cần gate; không có bằng chứng transition luôn mượt trên mọi model hoặc khi model thiếu capability | Quay đầu trong lúc calibration; retest 0.x/1.0, tracking drop lúc neutral collecting; kiểm tra head world continuity |
| F07 / trung bình | Q9 applyTarget chỉ ghi các key packet có, head null không thêm key; chỉ loadModel mới clear target/currentRotations | Omitted channel không tự về rest; V1 face loss/đổi capability có thể giữ rotation cũ. Đây là semantics cần xác định trước layering | Mẫu V1 có head rồi head=null; packet mất một bone key; so desired hold/reset và final FK |

Không có benchmark định lượng chứng minh F02–F06 là nguyên nhân chính của hiện tượng người dùng quan sát. F01/F07 là hành vi suy ra trực tiếp từ flow; tác động cảm nhận vẫn cần chạy UI thật. Source comment ghi lại vấn đề cũ hay số đo cũ không được coi là kết quả audit mới.

## Ma trận failure modes

Tất cả biện pháp ghi “runtime” dưới đây có call chain ở Q1/Q9 và được integrated profile bật (Q12), nhưng có gate riêng. “Cao/trung bình” là đánh giá tác động tiềm năng, không phải tần suất đã đo.

| Vấn đề | Xử lý hiện có và tầng chịu trách nhiệm | Trường hợp vẫn có thể lỗi | Test phân biệt nguyên nhân | Ảnh hưởng |
|---|---|---|---|---|
| Jitter | Runtime OneEuro Z/shape/direction/pole, adaptive quaternion/deadzone/static mode; Q1–Q4 | Z sai nhưng ổn định; biên deadzone tích lũy rồi nhảy; render bậc F02 | Đứng yên 30 s, RMS step chỉ sau warmup; so raw→filtered→solved→skin | Cao |
| Tracking noise | Runtime confidence/visibility, conditioning, robust finger median và length gate; Q4/Q8/Q12 | Detector đoán điểm bị che với confidence cao | Gắn nhãn visibility thực từ video, so raw landmarks trước solver | Cao |
| Motion lag | Adaptive cutoff/velocity và tắt double smooth cho nhiều bone; Q2–Q4/Q9 | Nhiều tầng lọc, worker join, confirmation 2 mẫu ở wrist/finger | Step response/fast gesture, tách inference latency và filter phase lag | Cao |
| Sudden rotation | Velocity cap, recovery blend, source transition, branch confirmation; Q2/Q3/Q12 | Đổi nhánh gần singularity, reset timestamp/geometry, V1/V2 | Slowly straight elbow rồi quay, log branch/source và angular step | Cao |
| Quaternion flipping | Hemisphere continuity Q2; SLERP shortest arc Q9; canonicalization constraints Q11 | Hình học thật đổi sang nghiệm khác hoặc clamp trục gần 180°, không phải chỉ dấu q | So geodesic `2 acos(abs(dot))`, kiểm tra sign-invariance | Cao nếu đổi nghiệm |
| Bone twisting | Anatomical basis/rest/parent conversion, parallel transport và swing/twist; Q11/Q12 | Pole sai ở duỗi thẳng, rig axes hoặc parent animated không đồng hệ | Twist sweep với parent xoay, inspect normalized/raw basis | Cao |
| Wrist flipping | Rig-aware swing, quality/direction rejection, two-sample jump confirmation, hold/return; Q7 | Palm edge-on, Hand/Pose mâu thuẫn, thay identity | Pronation/supination khi lòng bàn tay hướng và nghiêng camera; log reject reason | Cao |
| Elbow instability | IK nghiệm vòng tròn/prior/history/hand evidence, branch switch gate; Q12 | Elbow ngoài khung lâu, foreshortening, prior chọn sai depth | Giơ tay ngoài frame rồi đưa về, giữ wrist ở cùng 2D với nhiều depth | Cao |
| Finger deformation | Rig-derived flex/abduction axes, 3-joint observations, median/limits, contact assists; Q8 | Depth hallucination, thiếu bone, consensus nắm tay áp lên ngón muốn duỗi | Open/fist/point/peace/OK/pinch/edge-on; so từng MCP/PIP/DIP và model | Cao |
| Hyperextension | Generic total-angle cap + local DOF swing/twist + elbow flex cap; Q11 | Không phải complete biomechanical hinge cone; correction sau solver có thể đổi giới hạn | Assert final skin pose sau mọi pass, không chỉ packet | Cao |
| Hand-body occlusion | Partial-arm segmentation, wrist evidence/source switch, hold/return, contact model; Q1/Q2/Q12 | Thiếu dữ liệu không thể suy ra hành động duy nhất; raw hand label khác matching identity | Hạ bàn phím, che khuỷu/cổ tay độc lập, so phần nào vẫn observed | Cao |
| Left/right confusion | Raw candidates giữ nguyên; matching chi phí global 2D, handedness soft, continuity margin; Q5 | Hai wrist trùng hình chiếu, cả hai cùng mất, bootstrap sai | Crossing nhiều lần, đảo label detector trong replay, đếm identity switches | Cao |
| Confidence drop | Quality/age/visibility gate theo từng nguồn, weights twist/depth; Q6/Q12 | Confidence không thống nhất mọi nguồn; face dùng active như quality 1 ở calibration; không có covariance hợp nhất | Confidence sweep cùng geometry, log accepted/rejected và output continuity | Trung bình–cao |
| Depth ambiguity | Pose Z filter, wrist reconstruction/depth memory, calibrated palm-size/geometric cue fusion; Q4/Q12 | RGB monocular thiếu quan sát tuyệt đối; palm orientation/size thay đổi dễ nhầm depth | Cùng projection nhưng trước/sau thân; đánh giá depth sign bằng video/reference | Cao |
| Tracking loss | Per-part state, segment hold/rest, twist fade, finger prediction/return; Q1–Q8 | Không có tick khi producer dừng F01; quá nhiều inference false-positive tránh entering loss | Simulated missing từng part và ngắt toàn pipeline; so riêng hai cơ chế | Cao |
| Tracking reacquisition | Recovery origin cố định, source-specific reacquire, reset matching/discontinuity; Q1/Q2/Q3/Q6 | Lấy lại identity sai, reset neutral sai timing, frame cadence không đều | Loss 1–3 frame và 0.2/0.5/2 s; quay lại ở pose khác; log settle | Cao |
| Hand penetration | Primitive hand/body/inter-arm clearance + fingertip correction + final face mesh probes; Q9 | Capsule/sphere chưa khớp da/quần áo; contact chỉ phần cơ thể; không general physics | Contact vào trán/má/ngực, hai tay; ghi gap và signed penetration final skin | Cao |
| Body penetration | Avatar collision profile tự thân; Q9 | Không floor/seat/object/avatar-vs-avatar scene collision hiện hành | Đi/ngồi sau này cần floor và props colliders; current code không chứng minh hỗ trợ | Cao cho Space |
| Pose discontinuity | Sample epoch reset, geometry reset, duplicate rejection, source transitions; Q1/Q3/Q10 | Renderer giữ bone omitted, sequence epoch reset không có actor/session ID; root placement mới | Model swap, camera stop/start, video resize, packet reorder/restart | Cao |

**Lưu ý quaternion:** `q` và `-q` là cùng một rotation. Gán trực tiếp hai giá trị đó vào bone không tự làm hình ảnh xoay lật. Hemisphere correction hữu ích cho interpolation/filter/derivative, nhưng không dùng comment Q2 dòng 10–15 làm bằng chứng “đảo dấu là nguyên nhân nhìn thấy snap”. Cần đo rotation geodesic và branch target thật.

## Kiểm kê smoothing/fallback theo implementation

| Kỹ thuật yêu cầu | Trạng thái / implementation thực | Runtime và giới hạn |
|---|---|---|
| EMA / exponential damping | Có: `alpha=1-exp(-dt/tau)` twist, arm, life, render; Q2/Q6/Q9; Q8 bone-length EMA `.08` | Runtime. Là exponential smoothing, không phải Kalman |
| One Euro | Có scalar/vector, cutoff tăng theo derivative; Q4 | Pose Z, shape, direction/pole, upper body log-quaternion, fingers qua Q1 |
| Kalman | NOT IMPLEMENTED trong tracking/motion/renderer được tìm kiếm | Không suy ra Kalman từ prediction hay depth fusion |
| Quaternion SLERP | Có Q2/Q3/Q9, và Three Quaternion.slerp Q7 | Recovery, constraints, interpolation tùy channel |
| Adaptive smoothing | Có velocity/static time constants Q2, adaptive OneEuro Q4 | Runtime; chưa đo tune tối ưu |
| Dead zone | Arm quaternion quiet/static deadzone Q2; twist continuous deadzone Q6; finger observed-angle deadband Q8 | Có thể giảm chuyển động nhỏ thật |
| Velocity filtering/prediction | Arm angular velocity cap Q2; OneEuro derivative Q4; short finger prediction Q8 | Không phải full motion prediction hay lower-body estimator |
| Confidence weighting | Twist influence Q6; palm/depth gates Q12; contact ownership Q1 | Chưa có unified per-bone blending với external animation |
| Joint angle limits | Total angle, swing/twist, elbow, upper body ellipsoid, finger semantic limits; Q8/Q11 | Partial anatomical model; phải check final correction |
| Temporal consistency | Duplicate/reverse timestamp, history, identity/source transition; Q1–Q5 | Không áp cho remote packet stream chưa xây |
| Outlier rejection | Finite/visibility/geometric gate, speed clamp, finger median/length validation; Q2/Q7/Q8/Q11 | Không bảo đảm loại hallucination có confidence cao |
| Hysteresis | Static enter/exit/dwell, source selector, visibility enter/exit, identity switch margin; Q1–Q5 | Runtime; thêm confirmation gây latency phụ thuộc sample rate |
| Hold-last-valid | Arm giữ output đã lọc, lower partial hold dài hơn; Q1/Q2 | Giữ parent-local nên lower vẫn đi theo upper |
| Tracking fallback | Per-part và segment held→return→idle; Q1/Q2/Q3/Q6–Q8 | Chỉ tiếp tục khi processor được gọi |
| Blend-to-rest | Arm về idle rig-derived, upperbody identity/neutral, wrist/finger return; Q2/Q3/Q7/Q8 | Không phải clip animation idle; không đồng nghĩa cả avatar sẽ tự nghỉ nếu camera dừng |

Các hằng số từ [motionConfig.ts:868](../../../frontend/src/lib/avatar-motion/motionConfig.ts#L868), `DEFAULT_AVATAR_MOTION_CONFIG`: freshness face/hand/pose 100/150/150 ms; generic hold 250 ms, partial wrist hold 600 ms, return 500 ms, recovery 180 ms. Upper body có timers riêng tại processor dòng 450–456: head hold/return/reacquire 120/300/180 ms, torso 160/420/220 ms. Finger cấu hình hold/prediction end/return end 80/180/450 ms (Q8); wrist 120/240 ms (Q7). Đây là **tham số code**, không phải latency quan sát được; không cộng máy móc các timer vì nhiều nhánh chạy song song hoặc không kích hoạt.

## Bảy tình huống phải nghiệm thu

| Tình huống | Hành vi dự kiến từ source | Điểm cần quan sát |
|---|---|---|
| Tay xuống bàn phím | Pose có thể còn upper; hand/finger loss đi hold/prediction/return; lower hold 600 ms khi riêng wrist không hợp lệ; Q1/Q2/Q8 | Không buộc cả arm rơi về idle khi upper còn observed; không hiểu false-positive bàn phím là tay |
| Tay ra khỏi camera | Segment mất geometry hoặc wrist inference dùng prior; twist/wrist/fingers có timer riêng | Không kỳ vọng một thời điểm “tay nghỉ” chung; ghi riêng state và owner |
| Hai tay chồng nhau | Matching hysteresis, bimanual evidence, inter-arm clearance; Q5/Q9 | Identity switch, palm depth ordering, contact force khi thật ra chỉ đi ngang nhau |
| Tay che mặt | Face có thể lost, upper body fallback; hand-face contact cần evidence/rig/freshness | Không giữ head V1 vĩnh viễn vì null channel; contact không tự tạo biểu cảm |
| Quay đầu mạnh | Matrix→quaternion, neutral relative, ellipsoid, temporal hold/reacquire; Q1/Q3/Q11 | Yaw saturation, face detector drop, neck/head allocation và trở lại neutral |
| Cử chỉ nhanh | Adaptive smoothing phản ứng nhanh nhưng median/confirm/rate cap còn hoạt động | Đo missed gesture/onset/overshoot, không chỉ visual “mượt” |
| Loss ngắn rồi quay lại | Last output held, reacquire blend source-specific; Q1/Q2/Q6 | So short dropout và full-stop; source đổi liên tục không restart recovery vô hạn |

## Phân loại root cause bằng dữ liệu

Lưu cùng sequence: raw landmark/visibility → conditioned measurement → solver target → temporal output → packet → renderer baseline → từng contact correction → raw skinned FK. Nếu raw sai trước processing, nghi detector/điều kiện ảnh; raw đúng nhưng axis đảo, nghi conversion; geometry sai ở depth/branch, nghi solver; normalized đúng nhưng da/raw sai, nghi retarget/VRM; chỉ filtered trễ, nghi temporal; packet đúng nhưng final skin lệch, nghi render/contact. Không dùng FPS cao hoặc RMS thấp làm bằng chứng fidelity cao.

Các test hiện có đã qua toàn frontend (152 file / 1.166 tests), gồm các suite `armTemporalState.stability`, `handTwistRootCauseValidation`, `wristSwing.rigAware`, `edgeOnFingerTracking`, `motionOwnership`, `avatarCollision`, `finalFaceContactRefinement` và `motionReplay`. Kết quả là kiểm chứng tự động, không thay manual camera/rendered-contact acceptance. Kế hoạch đo và ngưỡng đề xuất ở [07](07_POC_AND_BENCHMARK_PLAN.md).
