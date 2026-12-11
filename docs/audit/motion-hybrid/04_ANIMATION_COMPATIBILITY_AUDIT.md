# 04 — Tương thích animation bên ngoài

Audit 2026-12-11, baseline `40cf251d0321b0fdd99c055217e3f10936450f72`. Phần “có thể” là đánh giá kỹ thuật, **không phải tính năng đã tích hợp**. Không cài dependency, không tải hoặc import animation trong audit.

## Dependency thực tế

Đã đọc manifest, lockfile và `node_modules/<package>/package.json` hiện có, không dùng range manifest làm installed version.

| Package/capability | Manifest | Lock / installed | Source evidence |
|---|---|---|---|
| `three` | `^0.185.1` | `0.185.1` / `0.185.1` | [package.json:28](../../../frontend/package.json#L28), [package-lock.json:3315](../../../frontend/package-lock.json#L3315) |
| `@pixiv/three-vrm` | `3.5.5` | `3.5.5` / `3.5.5` | [package.json:21](../../../frontend/package.json#L21), [package-lock.json:1096](../../../frontend/package-lock.json#L1096) |
| `@pixiv/three-vrm-animation` | Không khai báo | Không có entry / không cài | Tìm exact package trong manifest/lock và kiểm tra path node_modules; package này tách biệt với three-vrm |
| `@mediapipe/tasks-vision` | `^0.10.35` | `0.10.35` / `0.10.35` | [package.json:20](../../../frontend/package.json#L20), [package-lock.json:714](../../../frontend/package-lock.json#L714) |
| `@types/three` | `0.185.1` | `0.185.1` / `0.185.1` | [package.json:36](../../../frontend/package.json#L36), [package-lock.json:2214](../../../frontend/package-lock.json#L2214) |
| GLTFLoader + VRMLoaderPlugin | Có qua packages trên | App import/register hiện hành | [modelLoader.ts:245](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L245), `AvatarModelLoader.constructor` |
| FBXLoader, SkeletonUtils | Có sẵn trong Three addon package | Chưa app import để animation runtime | [FBXLoader.js:78](../../../frontend/node_modules/three/examples/jsm/loaders/FBXLoader.js#L78), `FBXLoader`; [SkeletonUtils.js:226](../../../frontend/node_modules/three/examples/jsm/utils/SkeletonUtils.js#L226), `retargetClip` |
| AnimationMixer, Clip, Action | Có trong Three core | Chưa có app player/mixer lifecycle | [AnimationMixer.js:676](../../../frontend/node_modules/three/src/animation/AnimationMixer.js#L676), `update`; [AnimationAction.js:334](../../../frontend/node_modules/three/src/animation/AnimationAction.js#L334), `crossFadeFrom` |

Tìm trong `frontend/src` và `signaling`: `AnimationMixer|AnimationClip|AnimationAction|FBXLoader|VRMAnimation`. Không tìm thấy player external animation trong app runtime. Loader giữ `gltf` ở `LoadedAvatarModel`, nhưng không có code lấy `gltf.animations` để tạo/play action: [modelLoader.ts:305](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L305), `load`; [modelTypes.ts:56](../../../frontend/src/lib/avatar-renderer/modelTypes.ts#L56), `LoadedAvatarModel`; [avatarRenderer.ts:559](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L559), `draw`.

## Inventory VRM đang có

Đọc trực tiếp GLB JSON chunk của 10 file tại `frontend/public/models/avatars/`, không chỉ catalog. Cách đọc: xác định GLB header/chunk JSON, parse `extensions.VRM.humanoid.humanBones` cho 0.x hoặc `extensions.VRMC_vrm.humanoid.humanBones` cho 1.0; đếm `json.animations`. Đây là kiểm tra metadata asset, không load normalized skeleton hoặc render.

| Asset | VRM extension | Human bone entries | Có cả 6 upper/lower leg và foot | Embedded glTF animations |
|---|---|---:|---|---:|
| `reference-avatar-2.vrm` | VRM 0.x | 54 | Có | 0 |
| `reference-avatar-3.vrm` | VRMC_vrm 1.0 | 54 | Có | 0 |
| `reference-avatar-4.vrm` | VRM 0.x | 52 | Có | 0 |
| `reference-avatar-5.vrm` | VRM 0.x | 55 | Có | 0 |
| `reference-avatar-6.vrm` | VRMC_vrm 1.0 | 54 | Có | 0 |
| `reference-avatar-7.vrm` | VRM 0.x | 53 | Có | 0 |
| `reference-avatar-8.vrm` | VRM 0.x | 53 | Có | 0 |
| `reference-avatar-9.vrm` | VRM 0.x | 53 | Có | 0 |
| `reference-avatar-10.vrm` | VRM 0.x | 52 | Có | 0 |
| `reference-avatar-11.vrm` | VRM 0.x | 54 | Có | 0 |

Binary asset không có số dòng văn bản; đường dẫn + JSON pointer là locator kiểm chứng tương ứng. Không gán số dòng giả cho binary. Việc tìm `.vrma/.fbx/.gltf/.glb/.bvh` trong `frontend/public` không thấy file animation tương ứng. Không kết luận các nguồn animation bên ngoài tương thích chỉ vì asset hiện tại có leg bones.

## Khả năng theo định dạng/công cụ

| Nguồn | Hiện trạng app | Đường tích hợp khả thi (đề xuất) | Chuẩn hóa/rủi ro |
|---|---|---|---|
| VRMA | NOT IMPLEMENTED; thiếu plugin/package | `VRMAnimationLoaderPlugin` → `createVRMAnimationClip(vrmAnimation, vrm)` → sampled clip source | Plugin giải format humanoid, chưa giải ownership/root/contact. Chọn version tương thích và nghiệm thu 0.x/1.0 trước |
| FBX | NOT IMPLEMENTED ở app; loader đã thuộc Three | FBXLoader đọc source rig/clip; semantic bone mapping + rest conversion sang normalized target | Unit scale, axes, T/A pose, bind/rest, bone length, root/hips track; tên bone không đủ để retarget |
| GLTF/GLB animation | Loader đọc format, chưa phát | Lấy `gltf.animations`; direct playback chỉ khi node bindings đúng rig đích; khác rig phải retarget | UUID/names binding, interpolation, hierarchy, skeleton, morph/expression channels |
| Mixamo | Chưa asset/player/mapping | Có thể dùng clip biped và map sang VRM semantics; cần kiểm tra file cụ thể | Thường cần mapping tên source và rest axes; không hứa mọi export có cùng prefix/scale; không upload VRM làm auto-rig trong audit |
| Quaternius | Chưa asset/player/mapping | Pack có FBX/GLB, dùng như source clip và retarget | Universal rig không đồng nghĩa normalized VRM rig. Chọn in-place hay root motion rõ ràng |
| AnimationMixer/Clip/Action | Thư viện hỗ trợ, app chưa tích hợp | Mixer mỗi actor hoặc proxy skeleton, `clipAction` quản lý action/weights; update mỗi simulation tick | Mixer viết vào target properties, không tự phối với packet writer |
| Cross-fading | Library có; app chưa có | `AnimationAction.crossFadeFrom/To` cho các clip trong cùng mixer; composer blend webcam/clip theo mask | Crossfade actions không tự tạo per-bone ownership đối với webcam |
| Retargeting | Có riêng webcam→VRM hiện hành, chưa external clip retargeter | Offline bake vào semantic clip hoặc adapter; SkeletonUtils có thể là công cụ hỗ trợ | Normalized bones không nhất thiết là một SkinnedMesh source/target như API generic yêu cầu; cần adapter/fixture |

Nguồn primary được kiểm tra trong audit: [Three AnimationMixer](https://threejs.org/docs/pages/AnimationMixer.html), [AnimationAction](https://threejs.org/docs/pages/AnimationAction.html), [FBXLoader](https://threejs.org/docs/pages/FBXLoader.html), [SkeletonUtils](https://threejs.org/docs/pages/module-SkeletonUtils). Local installed source ở bảng đầu là căn cứ cho API version 0.185.1; tài liệu web có thể ở release mới hơn.

API VRMA là module riêng: [Pixiv createVRMAnimationClip](https://pixiv.github.io/three-vrm/docs/functions/three-vrm-animation.createVRMAnimationClip.html), [VRMAnimationLoaderPlugin](https://pixiv.github.io/three-vrm/docs/classes/three-vrm-animation.VRMAnimationLoaderPlugin.html), [package source tag v3.5.5](https://github.com/pixiv/three-vrm/blob/v3.5.5/packages/three-vrm-animation/package.json). Phương án sau audit có thể pin cùng release family; **chưa cài/chưa thử dependency resolution, compatibility gate UNKNOWN**. Không tự đổi Three/VRM version để lấy ví dụ mới nhất.

[Quaternius Universal Animation Library](https://quaternius.com/packs/universalanimationlibrary.html) công bố FBX/GLB/Blend, bản có/không root motion; page ghi CC0. [Adobe Mixamo FAQ](https://helpx.adobe.com/creative-cloud/faq/mixamo-faq.html) mô tả thư viện biped và giới hạn humanoid. Đây là xác nhận nguồn/định dạng, không phải đánh giá chất lượng clip trên VeilTalk hoặc kết luận pháp lý cho mọi asset. Giữ provenance/license của file được chọn ở POC sau.

## Trả lời mười câu hỏi tích hợp

1. **Avatar có thể phát external animation về mặt nền tảng, app hiện tại chưa có tính năng đó.** VRM humanoid/Three supports nền tảng; cần importer/retargeter/player và frame integration. Procedural wave ở [avatarPreviewMotionController.ts:46](../../../frontend/src/lib/avatar-preview/avatarPreviewMotionController.ts#L46) không phải bằng chứng FBX/VRMA playback.
2. **Asset cần chuẩn hóa:** bone semantic mapping, source/target rest pose, parent axes, scale/metres, forward/up, quaternion convention, root/hips extraction, loop endpoints và expression/look-at channel masks. Với output packet delta: `deltaLocal = inverse(restLocal) * retargetedAbsoluteLocal`; xem [avatarRenderer.ts:66](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L66), `absoluteLocalFromRestDelta`.
3. **Không bắt buộc chuyển sang VRMA.** Có thể retarget FBX/GLB sang Three AnimationClip hoặc bake semantic pose samples. VRMA là lựa chọn chuẩn hóa humanoid tốt cho trao đổi, không xóa yêu cầu mask/composition và không bắt buộc cho POC đầu.
4. **Mixer có thể xung đột nếu bind trực tiếp cùng bones mà `applyTarget` và contact đang viết.** Mixer trên raw bị VRM transfer ghi đè; mixer trên normalized trước applyTarget bị packet ghi đè; chạy sau contact sẽ phá contact. Dẫn chứng [modelLoader.ts:247](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L247), autoUpdateHumanBones, và [avatarRenderer.ts:565](../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts#L565), draw order. Giải pháp ưu tiên: mixer trên proxy skeleton → pose buffer → single composer commit.
5. **Lower-body clip + upper-body tracking khả thi sau mở rộng.** Joint schema hiện không có chân, loader controlled map không expose chân; hơn nữa webcam V2 có ghi hips/spine/chest nên mask “upper/lower” phải phân quyền pelvis/root chính xác. [avatarPoseTypes.ts:8](../../../frontend/src/lib/avatar-motion/avatarPoseTypes.ts#L8); [modelLoader.ts:267](../../../frontend/src/lib/avatar-renderer/modelLoader.ts#L267); [torsoMotionSolver.ts:15](../../../frontend/src/lib/avatar-motion/torsoMotionSolver.ts#L15), `WEIGHTS`.
6. **Reading clip + live expressions là POC phù hợp**, tách facial channel khỏi body clip, tắt clip expression/look-at tracks hoặc giao owner rõ; đọc sách không yêu cầu quay đầu/arm mimic toàn phần. Không giữ cả webcam arm và clip cầm sách weight 1.
7. **Chuyển mượt được về thiết kế, chưa IMPLEMENTED.** Cần root alignment, masks, time-based fade, last final output làm transition origin, per-source freshness và reset epoch. Không chỉ gọi crossFade hai clip rồi kỳ vọng webcam tự blend.
8. **Partial tracking loss → idle clip khả thi**, nhưng hiện chỉ có procedural/rest fallback. Tạo state theo body part, giữ pose ngắn rồi fade sang idle source; re-entry blend về target tracking. Cần tick ngay cả khi producer dừng (F01 ở report 02).
9. **Module cần thay đổi nếu quyết định triển khai:** processor tách source output/constraints thay vì tự nhận quyền cuối; poseTypes mở rộng leg/root/mask; renderer tách bone commit với validation/contact; loader tạo clip target/full rig map; thêm actor controller/state machine và lifecycle mixer. Chưa cần viết lại solver nội bộ để thử isolated POC 1.
10. **Có rủi ro regression** ở head/torso relative math, forearm twist/wrist frame, finger timing, raw shoulder translation, face morph stacking và final mesh contact. Feature flag mặc định tắt, replay cùng input, per-pass FK và baseline manual gate là điều kiện bảo toàn; xem [07](07_POC_AND_BENCHMARK_PLAN.md).

## Chọn đường thử đầu tiên

POC 1 nên tắt webcam và chạy một clip có provenance rõ trên avatar hiện có trong harness độc lập, tránh đồng thời sửa tracking. Có thể chọn GLB/FBX → retargeted normalized clip bằng Three đã cài để không buộc thêm package, hoặc thử VRMA ở một nhánh POC sau khi version gate được duyệt trong giai đoạn triển khai. Audit này chưa có clip đầu vào để chứng minh fidelity; trạng thái external playback end-to-end là **NOT VERIFIED**.
