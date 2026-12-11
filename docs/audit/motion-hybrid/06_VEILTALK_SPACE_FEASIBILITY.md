# 06 — Khả thi mở rộng VeilTalk Space

Audit 2026-12-11; baseline `40cf251d0321b0fdd99c055217e3f10936450f72`. Đánh giá **app hiện hành**, phân biệt với capability của Three.js/VRM và phần đề xuất. Không xem hai canvas/thumbnail là hai avatar cùng scene.

## Source anchors

| Mã | File / symbol / dòng |
|---|---|
| S1 | [avatarRenderer.ts:194](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L194), `AvatarRenderer`: scene/camera 196, single model/target 202 trở đi; `loadModel` 267–313, `draw` 559–601, `frameModel` 878–904 |
| S2 | [avatarMotionProcessor.ts:299](../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts#L299), `AvatarMotionProcessor`, instance state; constructor 414; `process` 783; `setRigProfile` 611 và `setUpperBodyRigProfile` 620 |
| S3 | [AvatarCanvas.tsx:1](../../../frontend/src/components/avatar/AvatarCanvas.tsx#L1), `AvatarCanvas`; [AvatarMotionPreview.tsx:16](../../../frontend/src/components/avatar/AvatarMotionPreview.tsx#L16), component refs và load/process callbacks |
| S4 | [avatarPoseTypes.ts:118](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L118), `AvatarPosePacketV1/V2`; không actorId/root transform/legs/wire timeline |
| S5 | [modelLoader.ts:250](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L250), `AvatarModelLoader.load`, generation/cancel 251–253, normalized control map 267–276, raw shoulder 281–286 |
| S6 | [contactArmIk.ts:53](../../../frontend/src/lib/avatar-motion/contactArmIk.ts#L53), `solveContactArmIk`; [avatarRenderer.ts:716](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L716), `applySelfCollision`; `refineFinalFaceContact` 851 |
| S7 | [App.tsx:611](../../../frontend/src/App.tsx#L611), motion route; call routes 621–622 là `TaskPlaceholder`; [server.js:6](../../../signaling/src/server.js#L6), `RELAY_MESSAGE_TYPES`, relay 239–338 |
| S8 | [avatarPreviewMotionController.ts:46](../../../frontend/src/lib/avatar-preview/avatarPreviewMotionController.ts#L46), controller, root sway/bounce 145–146; [motionOwnership.ts:5](../../../frontend/src/lib/avatar-motion/motionOwnership.ts#L5), ownership policy |

## Capability matrix

**SUPPORTED** = có implementation đủ cho capability nhỏ được nói rõ. **PARTIAL** = có nền tảng/một phần, chưa use case end-to-end. **NOT IMPLEMENTED** = không thấy app implementation sau đọc/search phạm vi. **UNKNOWN** = thiếu chứng cứ/đo, không dùng thay cho chức năng biết là chưa làm.

| Capability | Trạng thái | Evidence hiện tại | Tận dụng và phần còn thiếu |
|---|---|---|---|
| Nhiều avatar cùng Three Scene | PARTIAL | S1 scene là Three Scene, nhưng `model` chỉ một; loadModel add mới rồi remove/dispose model trước | Scene có thể chứa nhiều roots; thay single model/target bằng actors registry; tách lights/camera/render loop dùng chung. Chưa có demo shared-scene |
| Motion State độc lập mỗi avatar | PARTIAL | S2 fields thuộc instance, S3 tạo processor/renderer riêng | Dùng processor/rig/filters theo actor. Chưa map nhiều actor trong một scene; không dùng một processor cho hai rig |
| AnimationMixer độc lập mỗi avatar | NOT IMPLEMENTED | S1 draw không mixer, S5 load không player | Three hỗ trợ mixer per object; app cần source/lifecycle và isolated binding |
| Avatar local | SUPPORTED, local preview | S3 onFrame→process→applyPose; S7 route `/avatar/motion` | Có nền tảng local expressive motion; không đồng nghĩa avatar call |
| Avatar remote | NOT IMPLEMENTED ở frontend | S7 call placeholders; không frontend WebRTC/datachannel pose sender/receiver | Signaling là PARTIAL infrastructure, cần peer/session lifecycle, wire schema, clock sync, jitter buffer, retarget |
| Root position | PARTIAL ở Object3D/preview, không locomotion | S8 root sway/bounce; S4 packet không root position; S1 camera auto frame model | Actor root transform và floor coordinates, authoritative movement; không lấy Pose hips làm world position |
| Root rotation | PARTIAL ở Object3D/preview | S8 procedural roll; S4 không heading/root channel; hips rotation chỉ body | Locomotion heading/yaw và actor-local transforms; camera independent |
| Third-person camera | PARTIAL | S1 PerspectiveCamera framing/zoom/vertical offset | Có camera nhìn model từ ngoài, nhưng chưa orbit/follow locomotion, collision/occlusion camera |
| First-person camera | NOT IMPLEMENTED | S1 `frameModel` đặt camera phía +Z nhìn bounding box center | Head anchor, clipping/mesh visibility, user camera control và motion sickness policy |
| Conversation camera | NOT IMPLEMENTED | S1 single model framing | Two-avatar framing, shot selection, target interpolation và screen-space composition |
| Walking animation | NOT IMPLEMENTED | S4 không legs, S5 không controlled leg map; không mixer | Gait clip, pelvis/root policy, floor grounding, foot locking, speed/phase matching |
| Sitting / stand up | NOT IMPLEMENTED | S8 bounce/sway không phải sit/stand transition | Seat anchor/height, pelvis-leg clip, foot contact, reach adjust và transitions |
| Object attachment | NOT IMPLEMENTED như hệ app | Không prop attach/inventory state trong S1/S4/S6 | Object3D parenting có thể tận dụng; cần hand sockets/grip offsets, release/reparent giữ world pose, shared-object ownership |
| Hand IK cho self-contact | PARTIAL | S6 two-bone contact arm IK + renderer wrist orientation/contact | Giữ solver; chưa general scene target, two-hand object grip, whole-body reach hay partner interaction |
| Remote pose interpolation | NOT IMPLEMENTED | S1 chỉ latch latest sequence; S4 timestamp/sequence local | Buffer theo actor/session, reorder/drop, mapped clock, slerp, bounded extrapolation và freeze/fade |
| General floor/scene/avatar-avatar collision | NOT IMPLEMENTED | S6 self-body + inter-arm trong cùng avatar | Cần colliders actor↔scene/actor↔actor; vật lý nếu cần, không bắt buộc cho POC đơn giản |
| Hiệu năng hai avatar và mesh contact cùng scene | UNKNOWN, NOT MEASURED | S1 có metrics một renderer; chưa chạy two-actor scene | Profile GPU/CPU/memory; shared render loop và per-actor quality tier |

Đối với mixer độc lập, khả năng nền tảng được xác nhận từ [Three AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html): mixer gắn với một root và có thể dùng riêng cho các object độc lập. Điều này không thay bằng chứng app chưa có mixer.

## Những blocker thực sự và điều không phải blocker

1. **Không có blocker nền tảng được chứng minh buộc đổi Three/VRM hoặc cần VR headset.** Đây là inference từ khả năng scene/bones/clip của dependencies và API hiện có, không phải kết quả demo Space. Full-body activity có thể authored thay vì cố đo chân từ camera ngồi.
2. **Blocker triển khai hiện tại:** renderer single-model và camera auto-frame (S1), schema không root/legs/actor timeline (S4), chưa mixer/controller (S1/S5), frontend call/remote pose còn placeholder (S7). Muốn chạy yêu cầu Space phải xây các phần này, không thể bật một option hiện có.
3. **Blocker về quan sát:** webcam RGB ngồi không cung cấp vị trí tuyệt đối bàn tay/ngón ngoài frame hoặc locomotion toàn thân đáng tin cậy. Cần activity selection, authored motion và interaction targets; không hứa tracking full-body thật. [handPoseMatching.ts:4](../../../frontend/src/lib/avatar-motion/handPoseMatching.ts#L4), chú thích được corroborate bởi implementation matching image-only 90–130; [armDepthFusion.ts:80](../../../frontend/src/lib/avatar-motion/armDepthFusion.ts#L80), calibration và bounded heuristic fusion, không phải depth sensor.
4. **Rủi ro phải test trước root movement:** rest-world rig/collider snapshots S5 và camera semantics hiện gắn vào avatar được load. Kiểm tra actor đặt `(x,z)` khác nhau, yaw 90°/180°, cùng non-unit uniform scale; cùng một tracking input phải cho actor-local pose tương đương. Non-uniform scale có thể không phù hợp rig/IK lengths và cần policy reject/bake.

## Đề xuất scene/runtime

`SpaceScene` sở hữu scene, environment, lights và camera director; `ActorRuntime` sở hữu model/rig/source buffers, processor, mixer, final pose, constraints và actor root. Shared render loop tick từng actor, rồi render đúng một scene/camera. `AvatarRenderer` hiện tại nên thành facade preview hoặc trích các adapter, tránh mỗi actor tự có WebGLRenderer/canvas.

`AvatarModelLoader` có generation hủy request cũ (S5). Nếu dùng chung một loader instance tải đồng thời hai actor, request mới có thể làm request trước bị coi stale; vì vậy mỗi actor cần loader instance hoặc request context riêng. Đây là dependency lifecycle cụ thể cần giữ khi xây POC 6, không chỉ “tạo thêm model”.

Pose source và root transform phải thống nhất actor-local space. Camera rotation không được trở thành head/root rotation. Interaction targets từ scene (book/socket/partner hand) phải đổi vào solver frame hiện hành; hand IK phải dùng posed parent sau body composition (S6 và [jointSolver.ts:120](../../../frontend/src/lib/avatar-motion/jointSolver.ts#L120)).

## Call và shared interaction sau POC local

Hiện signaling server relay offer/answer/ICE/session events, không truyền avatar pose (S7). Contract local S4 có `handMotion` diagnostics, `observedBodyDepth`, model-specific `localBodyContactGoals`; không gửi toàn packet như wire format ổn định. Thiết kế wire version riêng: actor/session epoch, sequence, sender sample time, activity/clip state, semantic expressive channels hoặc receiver-retargetable pose, root state và interaction identifiers. Raw video/landmarks không cần để render remote avatar.

Receiver phải ước lượng clock offset/drift, dùng receive time và interpolation delay, handle packet loss/out-of-order/reconnect. `sequence >= current` trong applyPose không đủ vì session restart có thể sequence về nhỏ; `performance.now` khác máy không cùng gốc. Model-specific contact anchors cần tái tạo trên rig nhận hoặc truyền semantic body-region/target intent.

Cầm/trao đồ vật, đập/nắm tay cần session interaction state gồm inviter/partner, accepted phase, anchor, contact/release và authority của object/root. Hai solver độc lập cùng ép khoảng cách không thay thế sự đồng thuận target/timeline. Có thể làm local scripted POC trước network; tính năng này hiện **NOT IMPLEMENTED**, chất lượng/latency **NOT MEASURED**.

## Phạm vi tận dụng

Giữ loader/capability manifests, per-model rigs, parent-local solver, forearm/wrist separation, continuous fingers, calibration, filters, contact budgets/rollback, diagnostics/replay và tests. Xây thêm actor/root/controller/masks/clip retargeting, floor/prop/partner targets và networking. Đề xuất không bao gồm tải asset hay đổi dependencies trong audit. Xem [05](05_HYBRID_MOTION_ARCHITECTURE_PROPOSAL.md) và [07](07_POC_AND_BENCHMARK_PLAN.md).
