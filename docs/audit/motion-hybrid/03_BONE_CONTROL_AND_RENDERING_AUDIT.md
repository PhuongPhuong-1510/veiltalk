# 03 — Bone control, retargeting và rendering

Audit 2026-12-11; snapshot `40cf251d0321b0fdd99c055217e3f10936450f72`. “Owner” dưới đây phân biệt **nguồn tính pose**, **writer vào packet**, **writer vào normalized Object3D** và **VRM transfer sang raw skeleton**. Một module tính ra quaternion chưa phải một writer trực tiếp vào bone.

## Dẫn chứng chính

| Mã | Source, symbol và dòng |
|---|---|
| B1 | [avatarMotionProcessor.ts:649](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L649), `processUpperBody`, phân phối/lọc torso/head/shoulder 695–780; `process` 783–1241, arm solve 870, output 1047, twist 1058–1060, wrist 1106, contact/fingers 1215–1237 |
| B2 | [upperBodyComposer.ts:40](../../../frontend/src/lib/avatar-motion/upperBodyComposer.ts#L40), `composeUpperBody`; [torsoMotionSolver.ts:34](../../../frontend/src/lib/avatar-motion/torsoMotionSolver.ts#L34), `solveTorsoMotion`; [headNeckSolver.ts:26](../../../frontend/src/lib/avatar-motion/headNeckSolver.ts#L26), `solveHeadNeckDistribution` |
| B3 | [modelLoader.ts:60](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L60), `createUpperBodyRigProfile`; `createRigProfile` 124; `AvatarModelLoader.load` 250–305, normalized bones 267–276, raw shoulder nodes 281–286 |
| B4 | [jointSolver.ts:97](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L97), `solveParentLocalArmRotations`; [fingerRig.ts:892](../../../frontend/src/lib/avatar-motion/fingerRig.ts#L892), `buildFingerRigProfile`; [wristSwing.ts:92](../../../frontend/src/lib/avatar-motion/wristSwing.ts#L92), `computeWristSwing` |
| B5 | [avatarRenderer.ts:66](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L66), `absoluteLocalFromRestDelta`; `applyPose` 321; `draw` 559–601; `applyTarget` 645–709 |
| B6 | [avatarRenderer.ts:716](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L716), `applySelfCollision`; `applyCorrectedArm` 782–791; `applyFingertipContact` 794–805; `refineFinalFaceContact` 851–870; `rotateBoneDirectionWorld` 873–875 |
| B7 | [motionOwnership.ts:5](../../../frontend/src/lib/avatar-motion/motionOwnership.ts#L5), `contactOwnsArm`, `rendererClearanceMask` 9, `processorOwnsJointTemporal` 13; [avatarPoseTypes.ts:106](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L106), `AvatarMotionOwnershipV1` |
| B8 | [avatarRenderer.ts:138](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L138), `applyShoulderTranslation`; [facialExpressionProfile.ts:25](../../../frontend/src/lib/avatar-renderer/facialExpressionProfile.ts#L25), `VERIFIED_MODEL_TARGETS`, `buildVerifiedFacialExpressionMap` 54 |
| B9 | [avatarPreviewMotionController.ts:46](../../../frontend/src/lib/avatar-preview/avatarPreviewMotionController.ts#L46), `createAvatarPreviewMotionController`, Euler → quaternion 64/98, root update 145–146; [LocalVrmThumbnail.tsx:138](../../../frontend/src/components/avatar/LocalVrmThumbnail.tsx#L138), controller use; [avatarRenderer.ts:365](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L365), `capturePortrait` |
| B10 | [finalFaceContactRefinement.ts:30](../../../frontend/src/lib/avatar-renderer/finalFaceContactRefinement.ts#L30), `FinalFaceContactRefiner.refine`, budget/rollback 55–86; [indexFaceRefinement.ts:7](../../../frontend/src/lib/avatar-renderer/indexFaceRefinement.ts#L7), `refineIndexFace` |

## Trả lời mười câu hỏi về skeleton

1. **Thông qua motion solvers, không copy vị trí landmark thẳng lên bones.** Arm anatomical frame + elbow/wrist reconstruction + parent-local rotation solve; upper-body calibration/distribution; finger observation rồi rig axis retarget. Face blendshape là ánh xạ semantic kèm calibration/dynamics, không phải solver skeletal tương tự arm. B1–B4.
2. **Quaternion là contract và bone runtime; có kết hợp scalar angles/Euler ở các nơi cụ thể.** Solver dùng rotation-vector log/exp, swing/twist và góc khớp; procedural preview dùng `Euler` rồi `Quaternion.setFromEuler`. Không mô tả cả pipeline là Euler-only hay quaternion-only. B2/B4/B5/B9.
3. **Có phân biệt world/local/parent-local.** B4 chuyển world target bằng inverse parent world, rồi inverse rest local. B6 rotation world correction cũng đổi về current parent-local trước khi ghi. Image space và human/Hand/Pose world còn có adapter riêng. Không có scene-world locomotion contract hoàn chỉnh.
4. **Có rest/orientation calibration theo model và neutral theo người dùng.** B3 lưu rest local/world, parent rest, axes và lengths; B4 dựng finger flex/abduction rig; B1 neutral body/head. Không phải mọi generic humanoid/rig đều đã được nghiệm thu.
5. **Rotation live chủ yếu ghi normalized humanoid.** `load` lấy `getNormalizedBoneNode`. VRM `autoUpdateHumanBones:true` transfer sang raw. **Ngoại lệ có chủ đích:** shoulder translation ghi raw shoulder local position sau humanoid update; face raw morphs ghi sau expression manager. B3/B5/B8.
6. **Không có một con số writer cố định cho mọi bone/frame.** Với head/torso thường 1 baseline normalized writer (`applyTarget`), rồi VRM raw transfer. Arm có baseline và nhiều correction writers có điều kiện; xem bảng dưới. Trong processor, solver/temporal/twist/contact cùng biến đổi packet trước khi giao renderer; không đồng nghĩa nhiều module JS chạy song song ghi bone.
7. **Thứ tự:** tracking callback → processor solve/filter/contact → applyPose latch → render draw applyTarget → vrm.update(dt) → raw shoulders → self-collision/inter-arm + fingertip → vrm.update(0) → raw shoulders → raw face morphs → final face/index refine và humanoid sync → render. B1/B5/B6. Không rút gọn thành một `vrm.update` duy nhất.
8. **Có nguy cơ overwrite khi thêm layer hoặc mục tiêu correction cạnh tranh.** Hiện đã có metadata ownership và gate để giảm va chạm giữa contact/clearance/fingertip, nhưng chưa có composer cho arbitrary source/bone masks. B6/B7/B10. Đây là pipeline corrections tuần tự, không phải bằng chứng race đa luồng vào skeleton.
9. **Có hard-code semantic names, nhưng arm không khóa vào một raw bone naming cụ thể.** Danh sách head/neck/hips/leftUpperArm... là VRM semantic contract. Loader cũng hỗ trợ `profile.boneNodes` cho generic mapping. Facial mapping có tên morph VRoid `Fcl_*` và override theo URL fingerprint riêng; không khẳng định engine hoàn toàn model-independent. B3/B8.
10. **Hỗ trợ nhiều model/tỷ lệ theo phiên, chưa xác minh chất lượng trên mọi avatar.** Rig/finger/upper body profiles lấy hình học từng model; load mới reset target/rotations/collision memory. Tuy nhiên preview yêu cầu arm rig hợp lệ và renderer chỉ có một model active. Hai avatar đồng thời trong một scene cần actor runtime mới. B3, [avatarRenderer.ts:267](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L267), `loadModel`, và [AvatarMotionPreview.tsx:68](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L68).

## Owner theo từng nhóm xương

| Nhóm | Pose source / packet owner hiện tại | Bone writer / thứ tự runtime | Phạm vi |
|---|---|---|---|
| Head | V1 facial matrix; V2 head-relative temporal + `solveHeadNeckDistribution` + composer B1/B2 | `applyTarget` normalized head, VRM transfer B5 | V1 chưa neutral calibrated; head null không reset tự động |
| Neck | V2 head-neck distribution B2; có thể góp upper-body layer | `applyTarget` → VRM | Không neck tracking landmark độc lập |
| Chest / upperChest | Torso + head residual theo distribution + life secondary, `composeUpperBody` B2 | `applyTarget` → VRM | Composer giới hạn aggregate; life gated |
| Spine | Torso layer B2 | `applyTarget` → VRM | Rotation-only, không pose locomotion |
| Hips | Torso weight B2, trong giới hạn nhỏ theo rig B3 | `applyTarget` normalized rotation → VRM | Không root translation hoặc pelvis locomotion |
| Shoulder | Shoulder solver + temporal + upperbody composer B1/B2; semantic `shoulderMotion` scalar | Normalized rotation `applyTarget`; **raw local position** `applyShoulderTranslation` sau mỗi VRM update B8 | Hai channel có owner khác nhau được định nghĩa rõ |
| Upper arm | Arm geometry → segment temporal → contact correction B1 | Baseline B5 → body collision/palm/inter-arm B6 → final face arm refine B10 | Nhiều correction pass có gate/budget |
| Lower arm | Arm geometry → temporal → forearm twist → contact B1 | Baseline B5 → arm corrections B6 → final face refine B10 | Forearm owns pronation/supination, wrist owns swing |
| Wrist / hand | Rig-aware swing temporal; contact có thể đổi orientation B1/B4 | Baseline B5; `applyCorrectedArm` bảo toàn hand world bằng đổi local; final face orientation refine B6/B10 | Không chỉ một source angle |
| Fingers | `ContinuousFingerSolver` hoặc gesture preset (hai nhánh loại nhau); bimanual modifiers B1 | Baseline B5 (còn damping); fingertip contact B6; index-face refine B10 | Không mọi joint đều đủ bone/rig; optional |
| Upper leg | Không có source/writer trong packet/controlled-bone map hiện hành | Không được live motion loop điều khiển | Asset có bone không đồng nghĩa app phát animation chân |
| Lower leg | Không có source/writer hiện hành | Như trên | Cần mở rộng semantic pose schema/mask |
| Foot / toes | Không có source/writer hiện hành | Như trên | Không foot locking, grounding, gait IK |

Chứng cứ cho ba hàng chân: [avatarPoseTypes.ts:8](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L8), các union joint hiện hành, và B3 dòng 267–276 chỉ map upper body/arms/fingers. VRM asset có full humanoid vẫn được load trong gltf/vrm; thiếu ở tầng controlled pose, không phải kết luận asset thiếu chân.

## Đếm writer có thể kiểm chứng

Đơn vị đếm là **pass sửa cùng channel**, không số lần gọi `.quaternion.set` trong loop:

| Channel | Baseline | Pass tùy điều kiện tiếp theo | Nhận định |
|---|---|---|---|
| Head/neck/torso normalized rotation | applyTarget | Không có contact pass viết head/torso được thấy trong B6 | Thường 1 writer pass; nhiều solver đã compose trong packet |
| Shoulder normalized rotation | applyTarget | VRM đọc để transfer raw | Raw shoulder position là channel khác, không coi là writer cạnh tranh rotation |
| Upper/lower arm/hand normalized rotation | applyTarget | body clearance, palm assist, inter-arm clearance trong applySelfCollision; final face refiner | Tối đa 5 **nhóm pass** tiềm năng liệt kê; không khẳng định 5 cùng áp trong một frame vì gates loại trừ. Final face refiner bản thân có nhiều bước/sync |
| Finger normalized rotation | applyTarget | fingertip correction; index-face refinement | Tối đa 3 nhóm writer tiềm năng; contact-arm gate chặn fingertip khi arm contact owned. Không có bằng chứng cả ba cùng active |
| Raw shoulder position | applyShoulderTranslation | Apply lại sau `vrm.update(0)` và final refiner `sync` | Một module nhưng có thể viết nhiều lần/frame |
| Raw skeletal rotation | VRM humanoid transfer | Transfer lại trong `vrm.update(0)` và humanoid sync | Hậu quả của normalized writers; không xem như pose source độc lập |
| Facial morph | expression manager từ semantic packet | raw mapped morph override sau update; DEV raw preview có thể override thêm | Có chủ đích để hỗ trợ model; expression retarget tránh stacking vowel/raw lip không kiểm soát |

B7 chỉ phân quyền **temporal arm** và **contact/clearance**, không bao phủ chân/root/external clips hoặc transaction cuối của mọi writer. Đề xuất trong [05](05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md) phải giữ ý nghĩa hai loại ownership này khi mở rộng.

## Rest-pose math và giới hạn tương thích

Contract xương là `Q_applied_local = Q_rest_local * Q_delta_local` (B5). Một clip lưu **absolute local quaternion** không được đưa thẳng vào field delta; cần `Q_delta_local = inverse(Q_rest_local) * Q_clip_local` sau khi retarget đúng parent hierarchy. Ngược lại, writer AnimationMixer trên normalized nodes phải chạy trước VRM transfer. Nếu chạy mixer raw rồi bật autoUpdateHumanBones, VRM có thể ghi đè raw rotation ở cùng frame. Đây là suy luận từ loader/renderer B3/B5 và implementation thư viện cài sẵn: [three-vrm-core.module.js:2098](../../../frontend/node_modules/@pixiv/three-vrm-core/lib/three-vrm-core.module.js#L2098), `VRMHumanoid.update`.

Rest profile được chụp theo model world transform lúc load. Đưa avatar vào Space với root translation/rotation/scale mới cần audit invariance: target camera/human semantic phải biến sang actor-local trước khi dựng world targets/colliders; không tái dùng rest world points như scene world sau khi move root. Chưa có test/demo shared-scene root relocation được chạy trong audit. Không thể kết luận “chỉ scene.add model thứ hai là xong”.

`createAvatarPreviewMotionController` tự ghi head/torso/arms/root cho thumbnail/portrait (B9); đó là procedural preview, không phải imported animation. Trong `capturePortrait`, renderer có cơ chế tạm dùng pose rồi khôi phục; không suy ra controller tự chạy cùng webcam trong live `draw`. Khi tích hợp controller như pose source tương lai, cần chuyển nó sang output buffer/mask thay vì gọi trực tiếp cạnh mixer/processor.

## Các kiểm chứng còn thiếu

- Final raw-skin FK và normalized FK có giữ đúng hand world orientation khi torso/shoulder/root chuyển động: **NOT MEASURED**.
- Mức penetration trên mesh/clothing, contact quality và độ trễ correction: **NOT MEASURED**.
- Rotation continuity V1→V2 ở model thiếu chest/neck, khi calibration khởi tạo giữa chuyển động: **NOT MEASURED**.
- Multi-model automatic test không thay nghiệm thu các model có khác tỷ lệ/axes/blendshape; inventory asset ở [04](04_ANIMATION_COMPATIBILITY_AUDIT.md), protocol ở [07](07_POC_AND_BENCHMARK_PLAN.md).
