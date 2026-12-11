# VeilTalk – Khảo sát source code và kế hoạch hoàn thiện MVP

Ngày khảo sát: **17/11/2026**, múi giờ Asia/Bangkok. Commit khảo sát: `40cf251d0321b0fdd99c055217e3f10936450f72`.

Phạm vi thay đổi của lần khảo sát: chỉ tạo tài liệu này. Không triển khai chức năng, sửa cấu hình, migration, dependency hoặc assertion. Các lệnh test/build tạo artifact trong thư mục build/target bị ignore. Không đọc hoặc đưa giá trị secret vào báo cáo.

**Kết luận:** dự án có nền backend, realtime và pipeline Avatar local đáng kể; chưa có trải nghiệm MVP hoàn chỉnh cho gọi và tạo video. Frontend gọi/quay là placeholder, chưa có WebRTC media client, recorder hoặc mixer nhạc. Không nên viết lại backend hay bộ solver Avatar. Công việc trọng tâm là nối các thành phần hiện có, đóng lỗi vòng đời và chứng minh hành vi trong browser/qua mạng thật.

## Phần 1 – Tổng quan hiện trạng

### 1.1. Phương pháp và độ tin cậy

Khảo sát entrypoint/routes, dependency manifests, API client/controller/service/repository, Flyway SQL, signaling, tracking/renderer/solver, media storage, Docker/Nginx và test runner. Tìm kiếm toàn bộ mã ứng dụng cho `RTCPeerConnection`, `RTCDataChannel`, `MediaRecorder`, `captureStream`, `AudioContext`, `ffmpeg`, STUN/TURN; đối chiếu các kết quả với import/call site. Không coi README, tên file hoặc task được đánh dấu xong là bằng chứng E2E.

Quy ước trạng thái sử dụng xuyên suốt:

| Mã | Trạng thái | Ý nghĩa bằng chứng |
|---|---|---|
| S1 | Đã hoàn thiện trong phạm vi đã kiểm chứng | Có assertion chạy thành công trong lần khảo sát; ghi rõ chỉ backend, unit hay browser. Không đồng nghĩa toàn module sẵn sàng phát hành. |
| S2 | Đã triển khai, chưa xác minh hoạt động đầy đủ | Đọc được luồng thực thi nhưng chưa chạy hành trình tương ứng. |
| S3 | Đã triển khai một phần | Có ít nhất một đoạn quan trọng, còn thiếu đoạn để chạy trọn luồng. |
| S4 | Mới có giao diện/API | Hợp đồng hoặc màn hình có, chưa có chức năng đầu-cuối. |
| S5 | Chưa triển khai | Không tìm thấy implementation trong phạm vi mã đã kiểm tra. |
| S6 | Lỗi/rủi ro | Là nhãn bổ sung; phân biệt lỗi tái hiện, rủi ro từ source và lỗi chỉ ghi trong báo cáo lịch sử. |

### 1.2. Kiến trúc thực tế

| Thành phần | Công nghệ và vai trò đã tìm thấy | Nguồn |
|---|---|---|
| Web client | React 19, TypeScript 6, Vite 8, Tailwind 4, Zustand 5, React Router 7; SPA, lazy-load một số màn hình | [package.json](../frontend/package.json), [App.tsx](../frontend/src/App.tsx), [main.tsx](../frontend/src/main.tsx) |
| Tracking | `@mediapipe/tasks-vision`; Face/Hands/Pose chạy local, model và WASM self-host; Hands có worker riêng và fallback main thread | [trackingPipeline.ts](../frontend/src/lib/tracking/trackingPipeline.ts), [mediaPipeRuntime.ts](../frontend/src/lib/tracking/mediaPipeRuntime.ts), [handTrackingWorker.ts](../frontend/src/lib/tracking/handTrackingWorker.ts) |
| Motion/3D | Three.js, `@pixiv/three-vrm`; raw frame → motion processor → pose packet V1/V2 → renderer. Có solver thân, tay, ngón, gaze, biểu cảm, contact/collision | [avatarMotionProcessor.ts](../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts), [avatarPoseTypes.ts](../frontend/src/lib/avatar-motion/avatarPoseTypes.ts), [avatarRenderer.ts](../frontend/src/lib/avatar-renderer/avatarRenderer.ts) |
| Audio research | `onnxruntime-web` và worker benchmark model; hiện là DEV qualification, chưa phải thu microphone/lip-sync production | [audio-lipsync](../frontend/src/lib/audio-lipsync), [F5 report](F5_0_AUDIO_MODEL_QUALIFICATION_REPORT.md) |
| Backend | Java 21, Spring Boot 3.5.16, Security, Validation, Data JPA, Redis, WebSocket, Actuator; modular monolith theo feature | [pom.xml](../backend/pom.xml), [application.yml](../backend/src/main/resources/application.yml) |
| API | REST JSON ở `/auth`, `/users`, `/avatars`, `/conversations`, `/videos`, `/metrics`; portrait dùng multipart. Bearer access token; refresh qua JSON body | [API client](../frontend/src/lib/api/client.ts), các `*Controller.java` trong backend |
| Realtime tin nhắn | Native WebSocket `/ws/messaging`, Redis Pub/Sub `messaging:user:{id}`; không thấy Socket.IO/STOMP | [messagingWS.ts](../frontend/src/lib/ws/messagingWS.ts), [MessageRealtimePublisher.java](../backend/src/main/java/com/veiltalk/messaging/MessageRealtimePublisher.java), [MessagingRedisSubscriber.java](../backend/src/main/java/com/veiltalk/messaging/MessagingRedisSubscriber.java) |
| Signaling | Node CommonJS, `ws`, `jsonwebtoken`, Redis để kiểm tra thu hồi token. Relay offer/answer/ICE/end/reject; session trong RAM một process | [signaling/package.json](../signaling/package.json), [server.js](../signaling/src/server.js), [revocationStore.js](../signaling/src/revocationStore.js) |
| DB | PostgreSQL 16, Flyway V1–V7, Hibernate `ddl-auto=validate`; JSONB cho customization | [migrations](../backend/src/main/resources/db/migration) |
| Object storage | MinIO/S3-compatible: presigned multipart PUT/GET cho video; portrait qua backend. Redis giữ tiến độ upload; PostgreSQL lưu metadata/cleanup jobs | [MinioMultipartStorage.java](../backend/src/main/java/com/veiltalk/video/MinioMultipartStorage.java), [RedisVideoUploadSessionStore.java](../backend/src/main/java/com/veiltalk/video/RedisVideoUploadSessionStore.java) |
| Media server-side | `ffprobe` qua `ProcessBuilder` kiểm tra file đã tải về thư mục tạm; image processor xử lý portrait. Docker backend cài gói ffmpeg nhưng chưa có luồng mix/transcode bằng ffmpeg trong application | [VideoMediaValidator.java](../backend/src/main/java/com/veiltalk/video/VideoMediaValidator.java), [backend/Dockerfile](../backend/Dockerfile), [AvatarPortraitImageProcessor.java](../backend/src/main/java/com/veiltalk/avatar/AvatarPortraitImageProcessor.java) |
| Deploy | Compose: PostgreSQL, Redis, MinIO, backend, signaling, frontend Nginx, reverse proxy Nginx; TLS template, logging config | [Compose](../docker-compose.yml), [production override](../docker-compose.production.yml), [Nginx template](../ops/nginx/veiltalk.conf.template) |

Không tìm thấy WebRTC peer/media client, cấu hình STUN/TURN đang được ứng dụng sử dụng, recorder video, audio mixer, music catalog hoặc service encode. Có thư mục/module không chứng minh công nghệ đã được nối vào sản phẩm. Signaling WebSocket đang hoạt động không chứng minh cuộc gọi WebRTC hoạt động.

```mermaid
flowchart LR
  UI[React SPA] --> REST[Spring REST API]
  REST --> DB[(PostgreSQL)]
  REST --> R[(Redis)]
  R --> MWS[Messaging WebSocket]
  MWS --> UI
  UI --> CAM[Camera local]
  CAM --> TRACK[MediaPipe + Hands worker]
  TRACK --> MOTION[AvatarMotionProcessor]
  MOTION --> POSE[AvatarPosePacket V1/V2]
  POSE --> RENDER[Three.js VRM canvas]
  SIG[Node signaling] --> NOTIFY[Internal call notify]
  NOTIFY --> R
  REST --> STORE[(MinIO)]
  STORE --> HOOK[Webhook + ffprobe]
  HOOK --> DB
  POSE -. chưa có adapter mạng .-> PEER[WebRTC audio + DataChannel]
  RENDER -. chưa có recorder .-> REC[Video Blob + microphone]
  REC -. chưa có upload client .-> STORE
```

### 1.3. Database và hợp đồng cần giữ

| Schema | Vai trò hiện tại và ràng buộc |
|---|---|
| `users` | Email/password hash/display name/avatar URL/role; discoverable mặc định false; settings email/theme từ V2; username và opt-in tìm kiếm từ V5; soft delete. Username unique kể cả row soft-deleted. |
| `avatar_profiles` | Một profile/user; model URL, JSONB customization; V7 thêm revision, portrait key/version, request id/hash phục vụ optimistic concurrency/idempotency. |
| `conversations`, `messages` | Hội thoại 1–1, unique cặp UUID chuẩn hóa; UUID message từ client làm idempotency key; trạng thái sent/delivered/read; cursor lịch sử. |
| `videos` | Metadata riêng tư của owner; `recording → processing → ready/failed`; format mặc định mp4 ở backend; V3 lưu upload ID bền vững. Không có post/feed/audience/nhạc. |
| `refresh_tokens` | Hash token, expiry/revocation; không có API liệt kê/thu hồi từng thiết bị từ UI. |
| `video_cleanup_jobs` | Retry abort multipart/remove object; V4 cho phép video ID null ở compensation trước insert. |
| `avatar_portrait_cleanup_jobs` | Xóa portrait cũ hoặc object cần cleanup. Không phải retention engine cho mọi dữ liệu tài khoản. |

Redis dùng cho blacklist/user revocation, rate limiting, messaging Pub/Sub, upload state và distributed locks. Redis không lưu signaling session. Không có bảng call history, music assets, notifications inbox hoặc public posts. Không cần thêm các bảng đó để chạy MVP đề xuất.

### 1.4. Kiểm chứng đã thực hiện trong lần khảo sát

Môi trường có Node `v24.18.0`, Java 21, Docker, ffprobe, dependency frontend/signaling đã cài. PowerShell chặn `npm.ps1`; dùng `npm.cmd`, không thay execution policy.

| Lệnh/kiểm tra | Kết quả | Phạm vi và giới hạn |
|---|---|---|
| `frontend: npm.cmd test` | **152 files, 1.166 tests PASS** | Unit/component/mock; không có webcam hoặc hai browser thật. |
| `frontend: npm.cmd run lint` | Exit 0, còn nhiều warning | Có exhaustive-deps ở AvatarColorLab, irregular whitespace và warning khác; không gọi là sạch lint. |
| `frontend: npm.cmd run build` | **PASS** | TypeScript + Vite; có chunk cảnh báo >500 kB. Build dùng asset có sẵn trên máy. |
| `signaling: npm.cmd test` | **41/41 PASS** | Relay với socket thật nhưng notify/revocation dependencies trong test được kiểm soát; không có SDP media thật. |
| Backend Maven subset | **24/24 PASS** | `JwtServiceTests,CallSessionIdGeneratorTests,EnumConverterTests,EnumMappingAnnotationTests,VideoCleanupRetryJobTests,MinioPublicEndpointTests`; không phải full Maven suite. |
| `node scripts/e2e/run.cjs` | **12/14 PASS**, exit 1 | JAR build từ source, PostgreSQL/Redis/MinIO mới, webhook thật, HTTP/WS thật. Không dùng DB/volume hiện có. |
| Compose production `config --quiet` | **FAIL**, YAML scanner L17 | File override có dòng `P` ở cuối; chưa sửa. |
| `npm.cmd audit --omit=dev --json` | Báo 2 dependency entries High, cùng một advisory React Router | Một advisory đi qua `react-router` và `react-router-dom`; không phải hai exploit độc lập. Phạm vi RSC, xem Phần 5. |

E2E run ID: `veiltalk-e2e-1794851937294-1b361f`, timestamp artifact `2026-11-16T18:00:01.545Z` = **01:00:01 ngày 17/11/2026 Bangkok**. Artifact local: [run.json](../backend/target/e2e/run.json), [results.xml](../backend/target/e2e/results.xml), [backend.log](../backend/target/e2e/backend.log). Các file này bị ignore và có thể bị ghi đè bởi lần chạy sau; số liệu tóm tắt trong tài liệu này là bản ghi của lần khảo sát. Kiểm tra container theo đúng run label sau khi runner kết thúc trả danh sách rỗng.

**12 case PASS:** E01 auth; E02 profile/settings lưu DB; E04 HTTP message đến hai socket recipient; E05 gửi đồng thời cùng ID chỉ tạo một row; E06 typing/read/authorization; E07 lấy lại tin offline; E08 relay signaling và incoming qua backend; E09 callee mở signaling sau incoming vẫn nhận offer; E10 logout chặn reconnect; E12 abort upload; E13 soft-delete chặn login/access; E14 telemetry validation.

**Hai case FAIL cần sửa harness trước khi đánh giá lại chức năng:**

- E03 gọi `PUT /avatars/me` JSON và đòi 201; source hiện chỉ lưu bằng `PUT /avatars/me/complete` multipart. Tái hiện 405. Đây là test contract cũ; chưa có E2E hiện hành chứng minh portrait save thành công.
- E11 upload `Buffer.alloc(...)` và chuỗi giả, đòi `ready`; log có `VIDEO_MEDIA_INVALID`, trạng thái `failed`. Validator từ chối dữ liệu không phải video. Đây là fixture sai với contract hiện tại; **không chứng minh webhook hoặc upload video hợp lệ bị hỏng**, cũng chưa chứng minh video browser thật phát được.

Không chạy full Maven integration suite, T04/T05/T06/T07 đầy đủ, browser E2E, webcam benchmark, call NAT/TURN, soak test hay deployment HTTPS. Các báo cáo cũ là bằng chứng lịch sử có phạm vi riêng. Ví dụ `scripts/t07-kichban/results/latest/RESULTS.md` ghi PASS 89, FAIL_PRODUCT 6 và FAIL_TEST 83: không được gọi cả 89 FAIL là bug sản phẩm, hoặc coi 6 bug đã tái hiện trên commit hiện tại.

## Phần 2 – Báo cáo kiểm kê chức năng

Các đường dẫn trong bảng là implementation/call site, không chỉ tài liệu thiết kế. `BE` là `backend/src/main/java/com/veiltalk`, `FE` là `frontend/src`; các task bên dưới cũng dùng hai tiền tố này.

| Module/chức năng | Trạng thái | Bằng chứng source và kiểm thử | Phần còn thiếu/giới hạn |
|---|---|---|---|
| Đăng ký/đăng nhập | S1 backend; S2 browser | `FE/App.tsx` Login/Register → `lib/store/authStore.ts` → auth endpoints → `BE/auth/AuthController.java`, `AuthService.java`; E01 PASS | Chưa chạy onboarding thật; error login đang gộp nhiều lỗi, cần phân biệt mất mạng/429. |
| Refresh/restore/logout | S1 đường thông thường; S6 concurrency | `authStore.ts`, `api/client.ts` dedupe refresh; `AuthService`, `JwtBlacklistService`, `refresh_tokens`; E01/E10 PASS | Refresh không rotate; logout chỉ revoke access JTI hiện tại + refresh của phiên. Race refresh/logout ghi FAIL_PRODUCT lịch sử, phải tái hiện; không có UI quản lý thiết bị. |
| Hồ sơ/tên hiển thị | S1 backend; S2 UI | `components/connected/ProfileScreen.tsx` → `endpoints/users.ts` → `UserProfileController/Service`; E02 PASS | Bio là text cố định, không có schema edit bio. Email/username không có update API; không nên dựng UI giả. |
| Chọn/customize Avatar và portrait | S3 toàn luồng | `App.tsx`, `AvatarColorLab.tsx`, `AvatarPreviewScreen.tsx` → `avatars.ts.completeMyAvatar` → `AvatarController/Service`, `AvatarCompleteTransaction`, V7; `AvatarUpsertIntegrationTests` có assertions | Đã nối FE/BE; chưa E2E browser hiện hành. Revision/idempotency/storage rollback cần retest thật. Asset chính không tracked và quyền phân phối chưa xác minh. |
| Avatar URL/ảnh đại diện | S2 | Portrait capture từ canvas; PNG validation, MinIO storage, URL versioned và public portrait route; `AvatarPortraitResolver`, `AvatarPortraitCleanupWorker` | `PUT /users/me` từ chối `avatar_url`; không phải chức năng upload ảnh cá nhân tùy ý. Kiểm tra public portrait sau xóa tài khoản và request save cạnh tranh. |
| Tìm người dùng | S2 UI/API; có test source | `HomeUserFinder.tsx` → `/users/search`, `/users/search/usernames`; `UserSearchService`, `UsernameSearchService`, V5; component/integration tests | Search email chính xác và username prefix opt-in, rate limit. Browser E2E chưa chạy. `SearchScreen.tsx` tồn tại nhưng `/search` redirect về Home finder. |
| Tạo/liệt kê hội thoại | S1 backend; S2 UI | `HomeScreen.tsx`, `conversations.ts`, `ConversationController/Service/Repository`; pair creation trong E04–E07 PASS | Paging/refetch cần browser regression; không có group chat. `ConversationScreen.tsx` không phải route sử dụng chính hiện tại. |
| Gửi/lịch sử tin nhắn | S1 backend; S2 UI; S6 retry UX | `HomeScreen.ChatPane` → REST create → `MessageService` insert-if-absent/after-commit → DB/Redis/WS; E04/E05/E07 PASS | UI tạo UUID mới mỗi lần nhấn gửi; retry sau mất HTTP response có thể thành tin trùng nội dung dù backend hỗ trợ idempotency. Reconnect chỉ tải latest 30, có thể thiếu khoảng tin dài. |
| Typing/read receipts | S1 backend; S2 UI | `messagingWS.ts`, `MessagingTypingService`, `MessageService.updateStatus`; E06 PASS | Read initial/latest chỉ mark một message cụ thể; cần xác minh các row cũ/unread badge, không giả định cumulative read. |
| Thông báo realtime | S3 | `MessageRealtimePublisher`, WS NEW_MESSAGE/status/typing; `CALL_INCOMING` được parse trong `messagingWS.ts`; E08/E09 PASS | Chưa có handler `onMessage("CALL_INCOMING", ...)` ở UI, chưa có incoming overlay toàn app. |
| Email/push notification | S4 setting; S5 delivery | `ProfileScreen`, `UserSettingsRequest/Response`, `users.email_notifications` | Lưu preference có thật, chưa thấy sender/provider/job, Notification permission, service worker push/inbox. |
| Signaling gọi | S1 relay subset; S6 | `signaling/src/server.js`, `callNotifyClient.js`; `BE/call/CallNotifyService`; 41 tests và E08–E10 PASS | Chưa có media; races duplicate offer/multi-socket trong T07 cũ. Chưa heartbeat, giới hạn frame/queue và authorization theo vai trò cuộc gọi cần siết. |
| Gọi thoại/video | S4 UI; S5 peer/media | `/calls/new`, `/calls/incoming` trong `App.tsx` đều `TaskPlaceholder`; nút gọi trong `HomeScreen` chỉ navigate | Chưa có RTCPeerConnection, audio track, DataChannel, ICE queue, state machine, reject/hangup UI, NAT/TURN. |
| Camera | S2; có unit PASS | `cameraController.ts`, `trackingPipeline.ts`, `useTracking.ts`; dùng trong preview và DEV harness | `audio:false`, chỉ video. Chưa microphone; lỗi permission wrapper chưa được UI phân loại đúng mọi nơi. `ideal:30` không phải hard cap. |
| Face/hand/pose tracking | S2; unit PASS | `trackingPipeline`, `MediaPipeRuntime`, Hands worker/protocol, metrics, scheduler, raw mapper; self-host model | GPU được chọn tường minh ở product preview; fallback GPU→CPU chỉ tự động khi delegate AUTO. Chưa đo lại trên thiết bị phát hành. |
| Motion/render VRM | S2; unit PASS, lịch sử webcam chưa đủ | `AvatarMotionProcessor`, `AvatarPosePacketV1/V2`, `AvatarRenderer`, `modelLoader`, `AvatarCanvas`; local preview production có | Nhiều feature contact/solver bật chung, chưa có release profile đã benchmark; draw loop không giới hạn 30. Không có remote stream integration. |
| Recording/replay diagnostics | S2, công cụ DEV | `lib/avatar-motion/motionReplay.ts`, `MotionReplayPanel`, DEV harness | Là dữ liệu frame/pose để chẩn đoán, **không phải video có audio** hoặc recorder thành phẩm. |
| Quay Avatar video | S4 UI/API; S5 recorder | `/videos/record` placeholder; API wrappers `startRecording/getNextChunkUrl/finalizeVideo/abortRecording` tồn tại | Không có MediaRecorder/canvas capture/microphone/Blob preview/upload orchestrator. |
| Thư viện/xem/đổi tên/xóa video | S2 | `VideoLibraryScreen.tsx` → list/get/rename/delete → `VideoController/Service/Repository` | Có player và presigned URL nhưng chưa kiểm tra browser media hợp lệ. Resume link không thực hiện được, ready URL hết hạn chưa có renewal tự động, lỗi chọn nhanh có thể trả detail cũ. |
| Upload/storage video | S1 abort; S3 toàn luồng; S6 | Backend multipart/quota/ETag/locks/webhook/probe/cleanup; E12 PASS, E11 fixture FAIL | Chưa upload client, chưa ghi hình thực. `processing` chủ yếu là validation, không phải encode server. Delete thường chỉ soft-delete, chưa thấy job quét mọi soft-deleted ready object. |
| Ghép nhạc | S5 | Không tìm thấy mixer, track catalog, trim/start-offset API/UI hoặc processing pipeline | Cần một đường preview/export đơn giản và nhạc có quyền; không cần editor timeline. |
| Theme | S2 | `ThemeProvider.tsx` sync API và DOM; `ProfileScreen` có lựa chọn | Nhiều root màn hình gán class `dark`; cần visual smoke để chứng minh light/system tác dụng đúng. |
| Xóa tài khoản | S1 revoke backend; S3 xóa dữ liệu | `UserAccountService`, `VideoAccountCleanupService`; E13 PASS | Soft-delete + revoke + abort recordings và portrait cleanup. Không chứng minh đã xóa vĩnh viễn messages/videos; UI hiện dùng từ “vĩnh viễn” quá mức implementation. |
| Settings quyền thiết bị | S5 màn settings; S3 lỗi camera local | Preview có camera button; chưa có device settings chung | Chưa kiểm tra mic, chọn nguồn, hướng dẫn browser permission, xử lý unplug/background. Không thể cấp quyền hệ điều hành bằng boolean DB. |
| Vận hành/metrics | S3; S6 deployment | `/metrics/client`, `MetricsService`, Actuator health, Dockerfiles/Nginx/logging; E14 PASS | Telemetry chỉ nhận session_type call/preview; production YAML lỗi, route `/videos` trùng API, chưa clean-clone/deploy/backup restore gate; chưa thấy CI workflow. |

## Phần 3 – Phân tích những phần còn thiếu

### 3.1. Luồng tài khoản → Avatar → hồ sơ

1. Register UI gửi email/password/display name/username/opt-in → `AuthService` lưu user, refresh hash và trả token: **có, backend verified E01**.
2. Router yêu cầu setup Avatar → catalog/chọn màu → preview tracking: **có source**.
3. Preview dừng camera, capture portrait, gửi multipart kèm request ID/revision → sanitize PNG, lưu MinIO và transaction lưu profile/user: **đã tích hợp bằng code**, chưa chạy browser E2E; E03 hiện không kiểm tra API mới.
4. Refresh profile/portrait trên Home/Profile: **có resolver và client refresh**, chưa chứng minh asset/portrait route qua HTTPS production.
5. Update tên/settings/logout/delete: **backend E02/E13 verified**, UI chưa chạy thực. Không có reset/update password, đổi email/username hoặc session management UI.

Hai rủi ro source cần test cụ thể: retry cùng request ID/payload tại `AvatarService.complete` ghi cùng object key trước transaction, rồi compensation khi request cạnh tranh thất bại có thể xóa key đang được request khác dùng; và preview/load model phải giữ đúng customization/revision khi đổi màn hình nhanh. Đây là giả thuyết từ thứ tự side effect, chưa phải lỗi được tái hiện.

### 3.2. Luồng nhắn tin

`HomeUserFinder → create conversation → Home ChatPane → POST message → membership check → PostgreSQL insertIfAbsent → after-commit Redis publish → subscriber → recipient WS → UI merge` đã có đủ source; E04–E07 chứng minh đoạn backend/DB/WS bằng dữ liệu thật.

Còn cần: giữ một UUID cho cùng thao tác retry; reconcile lịch sử khi reconnect lâu thay vì chỉ latest page; tránh response cũ của hội thoại A cập nhật B sau chuyển nhanh; không âm thầm biến thất bại read status thành trạng thái đã xem. DB idempotency không tự sửa retry của UI.

### 3.3. Luồng gọi Avatar từng bước

| Bước | Hiện trạng |
|---|---|
| Nhấn gọi từ hội thoại | Có navigate `/calls/new?user=...`, sau đó placeholder. |
| Chuẩn bị model/thiết bị/state cuộc gọi | Chưa có coordinator; preview camera hiện độc lập. |
| Tạo peer/audio/data channel và SDP | Chưa có. Không có offer media thật do frontend tạo. |
| Gửi offer qua authenticated signaling | Server có; chưa có frontend signaling client. |
| Signaling reserve user pair/call_id, notify Spring | Có RAM maps, UUID call_id mới; E08/E09 kiểm chứng relay subset. `call_session_id` backend sinh cho cặp khác `call_id` của lần gọi, không dùng thay nhau. |
| Spring → Redis → Messaging CALL_INCOMING | Có, E08/E09 PASS; publish lỗi bị log/drop, 200 notify không chứng minh người nhận đã thấy. |
| Người nhận thấy overlay ở Home/Profile/Videos | Chưa handler toàn cục; WS mới được connect từ Home/legacy ConversationScreen. Mở thẳng Profile không bảo đảm có messaging socket. |
| Accept/reject/no-answer/cancel | Server có answer/reject/end/timeout pending 30 s; UI/state machine chưa có. Chưa guard rõ caller/callee direction cho mọi sự kiện. |
| Exchange ICE, setRemoteDescription, phát audio | Relay ICE có; peer client, candidate queue và audio autoplay handling chưa có. Candidate gửi khi callee chưa mở signaling không được lưu giống offer. |
| Camera → tracking → motion → local Avatar | Đã có pipeline preview, chưa được call session sở hữu. |
| Truyền Avatar → render bên nhận | Chưa có transport DTO, DataChannel, timestamp normalization, remote Avatar profile loading/customization. |
| Kết thúc/mất mạng/permission/device loss | Server dọn khi socket đóng, pending timeout có; client cleanup, reconnect/media recovery và UX chưa có. |

**Kiến trúc thực tế hướng tới audio + skeleton DataChannel**, bên nhận render Avatar bằng cùng bộ render. Chưa có cả skeleton transport lẫn canvas-video transport. Giữ hướng skeleton trước để tận dụng packet/renderer và tránh thêm video encode vào máy đã chịu tải tracking. Cần một prototype hai máy sớm để xác nhận; không tuyên bố skeleton đã chạy hoặc luôn nhanh hơn truyền canvas.

### 3.4. Luồng quay, xem trước, lưu

Hiện chỉ có camera/motion/canvas local và backend upload. Cần thêm:

`RecordScreen → shared Avatar runtime → canvas stream + microphone → MediaRecorder → Blob preview/download → presigned multipart client → finalize → webhook/probe → ready → VideoLibrary player`.

Để giảm scope, MVP quay tối đa **60 giây**, tối đa **50 MiB** file thành phẩm, output **1280×720/30 FPS mục tiêu**, máy yếu 640×480/24 FPS theo profile đã đo. Đây là giới hạn đề xuất, chưa có trong code và cần benchmark trước khi khóa. Camera input và canvas output là hai cấu hình khác nhau.

Quay xong xem trước trong memory rồi mới upload giúp ít trạng thái lỗi hơn upload trong lúc đang quay. Với 3 Mbps video + 128 kbps audio, 60 giây khoảng 23.5 MB, chỉ là ước lượng danh nghĩa; vẫn phải đếm byte thực và dừng theo giới hạn. Memory gồm Blob, encoder buffers, decoded video và model, không chỉ kích thước file. Không resume phiên camera sau reload; chỉ retry upload khi Blob còn trong cùng phiên. Muốn resume qua reload phải lưu Blob/parts an toàn, là scope sau.

### 3.5. Chi tiết multipart dễ tích hợp sai

- `POST /videos`: title, estimated size, **chunk size ≥5.242.880 bytes**; trả upload ID và URL part 1. `MediaRecorder.timeslice` không bảo đảm kích thước byte và không được coi mỗi event là một S3 part.
- `POST /videos/{id}/chunks` với part K ghi ETag K−1 và cấp URL K. Ghép các recorder Blob giữ nguyên thứ tự thành file, rồi slice theo byte sau khi stop; mọi part trừ cuối đủ minimum. Browser phải đọc được header ETag, cần MinIO CORS đúng ở topology cross-origin.
- Redis ban đầu `nextPartNumber=2`; finalize N part đòi `nextPartNumber=N+1` và N−1 ETag. Client không gọi `/chunks` xin part N+1 sau khi PUT part cuối. Một part duy nhất finalize trực tiếp với ETag part 1. Cần test N=1,2,3 để tránh off-by-one.
- Endpoint `/chunks` hiện tin `etag_previous` client cung cấp khi reserve; đối chiếu MinIO parts ở finalize. Nếu siết để chứng minh part trước đã tồn tại, phải giữ retry idempotent và tính đến timeout PUT.
- Finalize không hoàn toàn idempotent khi mất response: `requireOwnedRecording` sẽ từ chối video đã processing/ready. Client phải GET status để reconcile trước retry; có thể bổ sung kết quả idempotent cùng upload ID, không tạo video mới vô điều kiện.
- Backend default `mp4`; client phải gửi format thực của MIME đã chọn, không đổi đuôi WebM thành MP4.
- `/chunks` chỉ nhận part ≥2; không có API cấp lại URL part 1 hiện tại. MVP có thể giữ Blob, abort phiên cũ rồi tạo phiên upload mới nếu URL part 1 hết hạn; part ≥2 dùng retry cùng request/ETag để ký lại. Không dùng cách này cho finalize mất response: phải GET reconcile trước để tránh tạo bản lưu trùng.
- `ffprobe` hiện đòi duration container >0 và codec allowlist. MediaRecorder output thực, khả năng seek/duration, âm thanh và browser decode phải qua spike trước khi xây màn quay hoàn chỉnh. Chưa có bằng chứng mọi output browser đáp ứng validator này.

### 3.6. Luồng ghép nhạc tối giản

Chưa có đoạn nào trong application. Đề xuất cho MVP đầy đủ A–D:

1. Chọn từ 3–5 track self-host có quyền đã xác minh, hoặc một file local do người dùng có quyền sử dụng; ưu tiên catalog nhỏ để tránh mở thêm upload-audio backend.
2. Sau quay, chọn điểm bắt đầu nhạc, volume gốc và volume nhạc; đoạn lấy bằng duration video, không timeline nhiều layer, không loop tự động. Clamp start ≤ max(0, music duration − video duration); track ngắn thì dừng nhạc, không cắt ngắn video.
3. Preview video và mix bằng Web Audio, user gesture để khởi động; không thu webcam lại.
4. Export bằng phát video Avatar đã quay lên canvas 2D và encode lại với mixed audio stream. Đây là pipeline export media, **không phải hệ tracking/Avatar thứ hai**. Thời gian export gần bằng thời lượng video; giữ tab foreground, có progress/cancel, kiểm tra drift.
5. Upload duy nhất Blob kết quả cuối bằng pipeline hiện có. MVP không cần lưu project/timeline hay original+derived lâu dài. Video đã lưu chỉ được remix sau khi owner tải lại Blob còn hiệu lực, nếu hỗ trợ có thể bổ sung sau beta.

Đây là phương án ít backend mới, cần prototype codec và đồng bộ trước. Nếu real-time re-encode không đạt chất lượng trên thiết bị mục tiêu, dừng nhánh export client và chọn **một** job ffmpeg giới hạn trong Spring hiện có; không đồng thời dựng hai hệ editor/processing. Thay đổi đó phải có ước lượng riêng sau spike, vì hiện chưa có job queue media. Chưa có cơ sở mặc định phải dùng FFmpeg WASM hoặc dịch vụ mới.

## Phần 4 – Đánh giá kiến trúc và khả năng tái sử dụng

### 4.1. Giữ các lõi đang có, gom ownership

| Lõi hiện có | Dùng cho preview | Dùng cho cuộc gọi | Dùng cho quay | Điều chỉnh tối thiểu |
|---|---|---|---|---|
| CameraController | Có | Camera chỉ để tracking | Camera chỉ để tracking | Quyền/lỗi/ended, start-stop có cancellation; tuyệt đối không đưa raw camera track vào peer/recorder. |
| TrackingPipeline + Hands worker | Có | Phát packet local | Phát packet local | Cấu hình profile, metrics sink, lease một runtime/session; không thay detector. |
| AvatarMotionProcessor | Có | Tạo wire-safe pose | Apply cùng pose lên canvas | Tách cấu hình dùng chung từ các preview; giữ solver API. |
| AvatarRenderer + modelLoader | Có | Local + remote render | Canvas nguồn recorder | Dùng cùng loader/customization; remote không mở camera/processor; hook context loss. |
| AvatarPosePacket | Có V1/V2 | Adapter sang DTO mạng mới | Không cần lưu pose để quay | Không serialize toàn packet nội bộ. |
| Audio session mới | Chưa | Microphone → peer | Microphone → recorder/mixer | Một owner track/context, consumers không tự ý stop stream của nhau. |
| Media export mới | Chưa | Chưa cần cho skeleton call | canvas capture/recorder/mix | Tách khỏi solver, chỉ nhận canvas/audio. |
| Video backend hiện tại | Không | Không cần ghi cuộc gọi MVP | Metadata/multipart/quota/validation | Giữ API chính, chỉnh race/idempotency/validation khi có fixture thật. |

Đề xuất thêm `FE/lib/avatar-session/AvatarSessionController.ts` (tên dự kiến): nhận model/customization/profile, quản lý camera/tracking/processor/renderer bindings, cung cấp `start/stop/dispose`, pose subscription và metrics. Hook chỉ quản lifecycle; hot frame không đẩy vào React state. Không tạo framework toàn cục hay chuyển tất cả thành Zustand.

Preview, RecordScreen và local call dùng adapter mỏng quanh controller. Remote call chỉ dùng renderer/profile loader và remote packet adapter. Chặn record và call tranh thiết bị trong MVP: khi có cuộc gọi đến trong lúc quay, cho từ chối/báo bận; muốn nhận phải xác nhận dừng/lưu nháp trong UI sau này. Không tự dừng bản quay gây mất dữ liệu.

### 4.2. Wire DTO riêng cho cuộc gọi

`AvatarPosePacket` chứa `handMotion` diagnostics, timestamps local, model-specific contact goals và nhiều optional research fields. Không dùng `JSON.stringify(packet)` làm protocol production. Đề xuất DTO versioned gồm protocol version, call ID, sequence, relative sender time, model/revision reference, expression scalars, gaze/head/joint rotations và shoulder state đã allowlist. Không có raw image/landmarks/rig debug/contact probes. Chốt chính xác danh sách từ renderer consumption, không cắt field làm sai pose rồi gọi là tối ưu.

Quy định finite numbers, ranges, quaternion normalize, giới hạn message bytes và joints, drop version lạ/sequence cũ, giảm tần số gửi 15–24 Hz khi cần, latest-only khi `bufferedAmount` cao. Tách reliable control (profile/version) và transient pose (unordered/limited retransmit), hoặc một control channel với policy tương đương. Không backlog hàng trăm pose.

`performance.now()` giữa hai máy không chung mốc. Không lấy receiver now trừ `processedTimestampMs` của sender để báo latency. Adapter đổi timestamps sang timeline local để renderer metrics/hold/loss dùng được; giữ sender-relative time cho ordering, có offset estimate riêng nếu đo mạng. Call mới phải reset sequence/timeline/renderer state.

### 4.3. Phương án transport và điểm quyết định

Ưu tiên skeleton + audio vì đúng định hướng repository và không thêm video encoder trong call. Đổi lại: bên nhận phải tải đúng model/customization, xử lý jitter và sync audio/pose ở tầng app. WebRTC không tự đồng bộ audio RTP với một JSON DataChannel tùy ý.

Prototype M18–M19 phải chứng minh hai model cùng catalog, cuộc gọi 10 phút và clip clap/speech sync. Timebox 3–5 ngày cho phần quyết định ban đầu. Nếu không thể đạt gate mà không mở rộng lớn, lập ADR so sánh canvas-video track cùng audio: tận dụng A/V transport sẵn của WebRTC nhưng phải đo encode cost + chất lượng trên máy yếu. Chỉ chọn một đường phát hành; không xây đồng thời cả hai, không gửi webcam thật trong bất cứ fallback nào.

### 4.4. Giới hạn riêng tư cần diễn đạt đúng

Lời hứa có thể kiểm chứng là **raw webcam chỉ xử lý local**. Không nên gọi hệ thống “ẩn danh tuyệt đối”: backend giữ email, bên nhận có thể nhận diện giọng nói, chuyển động/Avatar và kết nối P2P có thể lộ IP. Dùng TURN relay-only nếu sản phẩm yêu cầu che IP peer, nhưng phải tính bandwidth/chi phí và đo trên mạng thật. Tuyệt đối không dùng TURN như một cam kết pháp lý/bảo mật đã được chứng minh.

## Phần 5 – Phân tích hiệu năng và rủi ro

### 5.1. 30 FPS trong code thực sự là gì?

- `cameraController.ts:24` yêu cầu `frameRate: { ideal: 30 }`: là preference thương lượng, **không phải hard maximum 30**. Phải ghi `track.getSettings().frameRate` và cadence thực tế.
- `trackingPipeline.ts` nhận `requestVideoFrameCallback`, fallback rAF; xử lý một frame đang in-flight, drop busy/duplicate. Callback-ahead đã bật ở `avatarTrackingConfig.ts`; pipeline FPS phụ thuộc thời gian thực thi, không có bằng chứng một limiter 30 độc lập ở đây.
- Hands/Pose có profile full-rate/staggered và sampling interval; giảm sample rate là quyết định cấu hình khác với render rơi frame.
- `animationFrameLoop.ts` dùng rAF theo refresh màn hình, `AvatarRenderer.draw` vẽ liên tục; **không thấy cap renderer 30 FPS**. Vì vậy render 60/120 FPS có thể tranh tài nguyên với pipeline mà vẫn hiển thị motion mới ít hơn.
- `AvatarRenderer.applyPose` chỉ gán target. `avatarApplyMs` trong preview là thời gian enqueue target, không phải thời gian toàn bộ skeletal update/collision/draw hay GPU hoàn thành. Cần đo ở `draw` cho chi phí thực.

Phải hiển thị riêng: requested camera FPS, track setting, video callback/presented FPS, accepted pipeline FPS, Face/Hands/Pose sample FPS, publish/apply FPS, actual render FPS, recorder output cadence và remote pose rate. Renderer vẽ 60 lần cùng một pose không có nghĩa tracking 60 FPS.

### 5.2. Điểm nóng có căn cứ source, chưa phải kết luận root cause

| Quan sát source | Chi phí/rủi ro cần đo | Cách xác nhận |
|---|---|---|
| Face và Pose `detectForVideo` đồng bộ trên main thread; default Pose Full; Hands worker có thể fallback main | Main thread block, GPU contention; không được kết luận Three.js là nguyên nhân | Trace Face/Pose/Hands riêng; GPU/CPU AUTO và full/lite A/B giữ điều kiện. |
| Worker path tạo snapshot bitmap rồi copy bitmap cho Hands; chờ worker trước publish | Copy/transfer/wait có thể tăng tổng latency, worker chậm vẫn chặn output | `captureVideoBitmapMs`, `captureHandBitmapMs`, worker wait/roundtrip + totalProcessFrame. |
| INTEGRATED_MOTION_PROFILE bật nhiều contact/depth/finger features | Solver cost hoặc correction quality, đặc biệt hai tay/che mặt | Ablation từng nhóm trên cùng recording; không xóa solver theo phỏng đoán. |
| Renderer mỗi rAF: apply target, VRM update, self-collision/fingertip, VRM update(0), final refinement/measurement, render | CPU FK/IK + geometry checks lặp cả khi target không đổi | Instrument từng stage trong draw; static pose và dynamic pose riêng; renderer.info calls/triangles/memory. |
| DPR cap hiện 1.5, antialias false; model 7.9–64.7 MB local | Pixel fill/texture/skinning hoặc startup parse/VRAM | DPR 1 vs 1.5; model/texture/triangle counts; GPU timer query nếu có, startup network/parse/visible riêng. |
| Trước đây benchmark local renderer frozen nhanh, live chậm hơn | Chỉ là lịch sử, không đủ quy nguyên nhân hiện tại | Lặp lại protocol dưới đây trên đúng commit và production preview. |
| stop tracking giữ runtime model để tái dùng, dispose mới close; renderer chạy tới unmount | Retained resources hợp lệ có thể bị hiểu là leak; tab background cần policy | 20 vòng enter/start/stop/leave; phân biệt warm cache plateau với tăng memory vô hạn. |
| Preview ép GPU; fallback AUTO có nhưng không được chọn tại product call site | Một số máy GPU init fail không tự chuyển CPU như kỳ vọng | Test GPU unavailable, worker unavailable và CPU low profile; báo selected delegate thực. |

`docs/10_PERFORMANCE.md` còn nhiều ô trống. Các số 28.4 FPS tracking, 73–77 FPS frozen hoặc 22–27 FPS live là **bằng chứng phát triển lịch sử**, không phải số mới của khảo sát. F5 report ghi audio model candidate trượt gate và tracking nền thấp; không suy ra ONNX đang làm chậm production, vì nó chỉ ở DEV qualification.

### 5.3. Instrumentation và benchmark bắt buộc

Tái sử dụng `TrackingMetricsCollector`, `TrackingObservationCollector`, `RendererMetricsCollector`, `CameraCadencePanel`, `videoCadence.ts`, `motionBenchmark.ts` và JSON exports; không dựng dashboard telemetry mới trước MVP.

| Bài đo | Thiết lập | Thu thập và quyết định |
|---|---|---|
| B0 camera-only | Theo [camera cadence protocol](camera-cadence-comparison.md), 720p/30 ideal, cùng ánh sáng/khoảng cách | settings + independent presented cadence; callback cũng chung main thread, không gọi là sensor timestamp. |
| B1 tracking-only | Face → Face+Pose → all; GPU/AUTO/CPU và full/lite có kiểm soát | p50/p95 từng inference, bitmap, worker wait, accepted samples, busy drop và age. |
| B2 renderer-only | Synthetic/replay pose, model release cố định, DPR 1/1.5 | draw CPU stages, GPU timing khi hỗ trợ, triangles/calls/textures; đo live/replay riêng. |
| B3 integrated local | B1 + processor + renderer, static/speech/head turn/hands occlusion | p95 totalProcessFrame, processor→draw, oldest/newest part age, visible stalls và fidelity. |
| B4 record | B3 + microphone + recorder, 10/30/60 s | File bytes, MIME thực, decoded frame count/PTS, A/V clap drift, preview/seek và ffprobe. |
| B5 call | Hai máy, local+remote renderer, audio+pose; LAN rồi WiFi↔4G và relay | offer→ICE và accept→audio/first pose riêng; RTT/jitter/loss/DC buffer, packet rate và sync quan sát. RTT không phải one-way media latency. |
| B6 music export | Quay 60 s, mix gốc+nhạc, export/cancel 3 lần | Output validity, audio peak/clipping, offset/drift đầu/cuối, memory và thời gian export. |
| B7 lifecycle/soak | 20 vòng đổi màn, start/stop, logout, permission denied, unplug; call 30 phút | Live tracks/workers/RAF/sockets, heap/renderer.info trước-sau, object URLs, timers, callback stale. |

Protocol: ghi CPU/GPU/RAM/OS/browser/camera/model checksum, resolution/DPR/delegate/profile/visibility/power; warmup 20–30 s, reset, đo ít nhất 60 s ×3 cho lựa chọn profile; acceptance chính thức theo SRS có thể cần 10 lần. Một scenario và một camera page tại một thời điểm. Export JSON theo commit; raw webcam không đi vào telemetry. DevTools Performance + Memory và browser WebRTC internals hỗ trợ điều tra; trace có thể tạo overhead nên đo control không mở DevTools nữa.

Gate đề xuất cho thiết bị desktop tham chiếu đã công bố: output render ổn định ≥24 FPS trung bình, tránh cửa sổ 1 s <20 kéo dài; processor-input→draw p95 ≤150 ms; đo camera→draw proxy riêng vì chỉ số trên bỏ qua một phần inference. Báo pipeline fresh samples riêng, không làm đẹp số bằng render lặp. Mức giảm cấu hình 24 FPS/480p phải được mô tả trung thực cho người dùng nếu không đạt full mode. A/V drift mục tiêu ≤150 ms đầu/cuối clip 60 s; call pose/audio skew mục tiêu ≤200 ms qua bài clap/speech. Các ngưỡng này là **đề xuất nghiệm thu**, chưa có PASS và phải khóa trên thiết bị/mạng mục tiêu.

**Trước khi tích hợp call và recorder:** phải có B0–B3 baseline, runtime ownership/cleanup, lỗi thiết bị/fallback rõ ràng, model release hợp lệ và một profile đủ ngân sách. Không cần hoàn thiện mọi cử chỉ/contact; chỉ sửa điểm nóng có số đo. Ưu tiên face/head/expression; hands/pose có thể giảm cadence hoặc bỏ ở low profile.

### 5.4. Risk register và biện pháp cho một developer

| ID/ưu tiên | Rủi ro, mức bằng chứng | Giảm thiểu và điều kiện đóng |
|---|---|---|
| R01 P0 | Gọi chưa có media; NAT traversal chưa cấu hình | Audio-first peer test, rồi pose; TURN credentials ngắn hạn; test direct và relay thực. |
| R02 P0 | Avatar tụt FPS: có phản ánh, source có workload; root cause chưa xác minh | B0–B3, profile theo máy; giới hạn render/sample hợp lý sau đo. Hoãn contact fidelity nâng cao. |
| R03 P0 | Signaling không ping/pong trong khi proxy `read_timeout 75s`; token expiry sweep đóng socket | Heartbeat dưới timeout, refresh/re-auth socket không làm kết thúc call nhầm; test cuộc gọi >15 phút và idle >75 s qua Nginx. Chưa tái hiện production. |
| R04 P0 | Skeleton/audio hai clock; timestamp packet local | DTO rebasing, bounded jitter/latest-only; test AV sync; không coi getStats RTT là latency đầu-cuối. |
| R05 P0 | Codec/container recorder có thể không qua ffprobe/player | M11 spike trước UI; fixture video thật, stop event hoàn tất Blob; validate duration/seek/audio thay vì đổi extension. |
| R06 P0 | Upload/finalize/delete/abort cạnh tranh; lịch sử T07 có FAIL_PRODUCT | Reproduce case IDs, cùng video lock và terminal-state semantics, GET reconcile; không hạ assertion cho xanh. |
| R07 P0 | Soft-delete video thường không có job xóa mọi ready object; delete account chưa full purge | Durable cleanup có retry, retention rõ và runbook kiểm tra object/DB; không hứa xóa vĩnh viễn tức thời. |
| R08 P0 | Model chính ignored, licenseStatus unknown ở preview | Asset manifest/checksum/quyền phân phối; kiểm tra fresh clone/image. Preview VRM tracked cũng cần review quyền, không chỉ model chính. |
| R09 P0 | Production YAML lỗi đã tái hiện; SPA `/videos` trùng regex proxy API | Sửa override và tách API public namespace tại proxy hoặc đổi route SPA thư viện; navigation refresh/deep-link + media URL tests qua HTTPS. |
| R10 P0 | Camera/mic/worker/GL/RAF/DC/socket/Blob URL leak | Một session owner, idempotent dispose, cancellation generation, track ended/context lost/route/unload handling; B7. |
| R11 P1 | Nhạc lệch/clipping, file quá lớn, export foreground bị throttle | 60 s/50 MiB, gain cap, clamp offset, stream cùng graph/clock, output probe; hủy khi hidden nếu cần thay vì báo thành công giả. |
| R12 P0 | Private media qua presigned URL là bearer link; xóa metadata không revoke link tức thì | TTL ngắn hợp lý, object delete, kiểm tra expiry, không log signed URL/query token. Không thêm public feed. |
| R13 P1 | Migration phá data/revision, model catalog FE/BE lệch | Migration mới additive, backup/restore thử trên snapshot; không sửa V1–V7 đã chạy; catalog consistency tests. |
| R14 P0 | Regression auth/msg; logout/refresh race lịch sử | Dedicated tests, giữ message UUID qua retry, kiểm tra revoke HTTP/2 WS channels; closed beta trước public. |
| R15 P1 | Signaling input/queue có thể chiếm memory; broadcast nhiều tab | `maxPayload`, per-frame rate, bound pre-auth queue, validate call role/target, readyState/backpressure; một owner tab cho call. Chưa load-test DoS. |
| R16 P1 | Thiếu permission/error UX; email notification toggle hứa sai | Dùng typed CameraPermissionError; mic states; ẩn delivery chưa có, sửa copy. |
| R17 P1 | `npm audit` báo Router advisory | Advisory [GHSA-qwww-vcr4-c8h2](https://github.com/remix-run/react-router/security/advisories/GHSA-qwww-vcr4-c8h2) nói chỉ ảnh hưởng unstable RSC APIs, patched 7.18.2. App hiện BrowserRouter SPA, chưa thấy RSC; không kết luận khai thác được. Nâng patch tương thích và routing regression, đánh giá backend/signaling dependencies riêng. |

T07 lịch sử cần tái hiện đúng sáu case: `T07-AUTH-005` refresh/logout; `T07-CALL-009` duplicate offer khi registration giao notify; `T07-CALL-013` multi-socket answer; `T07-VID-002` finalize/abort; `T07-VID-003` delete làm leak upload session; `T07-VID-005` cấp part sau trước khi part trước thực sự tồn tại. Code hiện vẫn có đường liên quan, nhưng chưa chạy lại T07 trong khảo sát; không đánh dấu chúng là lỗi runtime mới được xác nhận.

### 5.5. Tham chiếu kỹ thuật ngoài repository

Các chuẩn dưới đây dùng để kiểm tra phương án tích hợp, không làm bằng chứng VeilTalk đã triển khai chúng:

- [W3C MediaStream Recording](https://www.w3.org/TR/mediastream-recording/): capability check MIME; recorder chunks có thể không phát riêng, cần ghép đủ sau stop.
- [W3C Media Capture from DOM Elements](https://www.w3.org/TR/mediacapture-fromelement/): canvas stream và yêu cầu origin-clean. Asset khác origin phải kiểm tra CORS thực.
- [W3C Web Audio](https://www.w3.org/TR/webaudio/): audio graph/destination stream dùng cho mix.
- [W3C WebRTC](https://www.w3.org/TR/webrtc/): peer/data channel, buffering/reliability; không thay thế kiểm thử browser/NAT.

Quyền nhạc/model chưa có hồ sơ đủ để xác nhận. Với MVP dùng asset tự sở hữu hoặc có giấy phép cho phân phối, đồng bộ âm thanh với video và nội dung người dùng tạo; lưu license/source/attribution. “Miễn phí nghe” không tự chứng minh quyền đưa vào video. Đây là yêu cầu bằng chứng asset cho release, chưa phải kết luận pháp lý về bất kỳ track cụ thể nào.

## Phần 6 – Phạm vi MVP đề xuất

### 6.1. Bắt buộc cho bản MVP đủ bốn mục tiêu A–D

- Account đăng ký/login/restore/logout, tên hiển thị, chọn/customize Avatar có portrait, discoverability opt-in và deletion policy đúng implementation.
- Tìm người và chat 1–1 hiện có, history/reconnect/read/typing đủ ổn định; không làm mất regression khi nối call.
- Avatar face/head/expression trên ít nhất một model release hợp lệ; có low profile. Hands/pose chỉ giữ nếu đạt ngân sách; không chặn call vì contact chưa hoàn hảo.
- Gọi 1–1 audio + Avatar, incoming toàn app khi tab mở, accept/reject/cancel/no-answer/busy/end, mic mute và dừng camera/Avatar fallback riêng tư; lỗi thiết bị/mạng rõ ràng. Không nhận cuộc gọi khi tab đã đóng trong MVP.
- Quay ngắn bằng canvas Avatar + mic, stop/preview/discard/download/save; xem/đổi tên/xóa riêng tư; upload retry/progress/quota và cleanup.
- Ghép một track với offset và hai volume, preview/export thành file; không có editor nhiều track.
- HTTPS thực, deployment lặp lại được, backup/restore, log redaction, observability cơ bản và acceptance trên hai máy/mạng khác nhau.

### 6.2. Đơn giản hóa để giảm công

Desktop Chrome/Edge là target đầu tiên sau capability smoke; không hứa mọi mobile/Safari. Catalog có thể giảm còn 1–3 Avatar có quyền/đã benchmark. Một người chỉ ở một media session; không quay cuộc gọi. Chỉ video riêng tư trong thư viện, “lưu” là đưa vào hệ thống cho owner xem, chưa có “đăng công khai”. Một track nhạc, offset theo giây, không waveform/cắt nhiều đoạn. Một signaling instance, một backend instance là đủ MVP; chưa thêm multi-node signaling.

Closed beta có thể được đưa cho tester sau call+record+profile; music thêm sau để hoàn tất phạm vi A–D. Phải đặt tên bản beta thiếu nhạc rõ ràng, không báo hoàn thành toàn yêu cầu khi M23–M24 chưa xong.

### 6.3. Chuyển V2/V3

| Giai đoạn | Hoãn |
|---|---|
| V2 | Reset/change password qua email nếu mở public signup rộng; device/session list/logout all UI; email/web push thực; chọn nhiều camera/mic; mobile/Safari support; upload resume qua reload; tải video cũ remix; sharing có authorization; block/report nếu mở cộng đồng công khai. |
| V3 | Feed/recommendation/follow/like/comment, public music marketplace, editor timeline/effects nhiều layer, group calls/SFU, multi-node signaling, advanced audio-viseme ML, contact/collision fidelity chuyên sâu, auto-retarget model arbitrary, creator monetization. |

Khôi phục tài khoản và chống quấy rối có thể hoãn cho **beta mời có kiểm soát**; nếu phát hành public tự đăng ký/nhận gọi từ người lạ thì phải bổ sung recovery và block/report/rate policy trước public. Không ngầm coi beta và public có cùng tiêu chí vận hành.

## Phần 7 – Roadmap hoàn thiện MVP

### 7.1. Giả định ước lượng

Một developer đã quen React/Java của repo, làm khoảng 5–6 giờ tập trung/ngày, 5 ngày/tuần; có hai thiết bị test, webcam/mic, HTTPS domain và TURN dùng thử. Ngày công là effort, không phải cam kết ngày lịch. Không bao gồm chờ mua/quyền asset/domain hoặc mở rộng sang iOS/Safari/native app. Tối ưu hiệu năng có timebox, không tiếp tục nghiên cứu rig vô hạn.

28 task bên dưới cộng **43–81,5 ngày công**. Dành thêm 20–30% cho rework/triage/manual QA: khoảng **52–106 ngày công, tương đương 11–22 tuần** cho một người theo giả định trên. Số thấp chỉ khi các spike/profile thành công và không phát sinh đổi transport/export. Không cộng buffer hai lần vào từng giai đoạn.

| Giai đoạn | Task/phụ thuộc | Mục tiêu và công việc | FE/BE/DB/API và tái sử dụng | Nghiệm thu/kiểm thử | Ưu tiên/effort |
|---|---|---|---|---|---|
| G0 Baseline có thể phát hành | M01–M06; M27; bắt đầu ngay | Sửa fixture cũ, deploy route/YAML, asset release, auth/signaling/upload race | FE routing/client; BE services hiện có; signaling; migrations chỉ nếu cần cleanup index. Giữ REST chính | E2E current contract, case race liên quan, clean clone + HTTPS route smoke; không cần xanh mọi FAIL_TEST chưa thuộc scope | P0, **9,5–18 ngày** |
| G1 Một pipeline Avatar có ngân sách | M07–M10; M03; dùng baseline G0 | Đo, chọn profile, gom ownership, permission/context loss/cleanup | Camera/tracking/processor/renderer hiện có; thêm session adapter/mic; không DB mới | B0–B3/B7, fixture determinism, start-stop/navigation tests, target máy tham chiếu | P0, **6–11 ngày** |
| G2 Tạo video E2E trước | M11–M15; M06/M09/M10 | Codec spike → record/preview → multipart → playable ready/library | FE recorder/upload; BE validator limits/metadata nếu cần. Giữ MinIO/quota/cleanup | Video canvas+mic thật 10/30/60 s, 1–3 part, mất response, quota, seek, delete | P0, **7–13 ngày** |
| G3 Call E2E | M16–M22; M05/M09/M10; ưu tiên G2 trước để có media fixture chung | DTO, global signaling/incoming, audio peer, remote pose, state UI, TURN/soak | FE mới transport/controller/UI; BE chỉ ICE config nếu cấp credentials; signaling hardening; không call DB mới | Hai máy LAN+4G+relay, 20 lần setup, 30 phút call, idle/token expiry, reject/busy/cancel/permission | P0, **12–23 ngày** |
| G4 Hoàn thiện A–D và release | M23–M26/M28; G2/G3; M27 đã làm G0 | Nhạc tối giản, settings đúng thực tế, retention/privacy, release matrix | Web Audio/recorder tái dùng; BE cleanup durable; không music DB/editor | B4–B7, audio export/license, private-media/delete, full user journeys + backup restore | P0/P1, **8,5–16,5 ngày** |

Các nhánh không bắt buộc song song với một người. Có thể xử lý profile copy trong lúc chờ benchmark thủ công, nhưng không mở thêm solver research hoặc UI social mới. Nếu B3 không đạt, hoàn thành M08 trước recorder/call; nếu M11 không có codec path, đóng quyết định format trước M12/M13.

## Phần 8 – Danh sách task chi tiết cho Codex

Mỗi task là phạm vi giao việc riêng, không phải ủy quyền triển khai trong lần khảo sát. Tiền tố `FE/BE` được định nghĩa ở Phần 2; file có ký hiệu **mới** là đề xuất, chưa tồn tại. Các Definition of Done bao gồm cập nhật tài liệu contract bị ảnh hưởng và báo kết quả test thực, không khai PASS cho test chưa chạy.

### M01 – Khôi phục baseline test theo hợp đồng hiện hành

- **Nghiệp vụ/hiện trạng:** có thể tin kết quả trước khi sửa MVP; E03/E11 hiện fail do contract/fixture cũ, T07 có phân loại khác nhau.
- **File:** `scripts/e2e/backend.test.cjs`, `scripts/e2e/README.md`; rà `scripts/t04-api`, `scripts/t05-e2e`, `scripts/t07-kichban` ở các helper avatar/media; lưu artifact mới theo run ID.
- **Kỹ thuật:** cập nhật helper lưu Avatar bằng multipart portrait PNG + request/revision; fixture video hợp lệ có provenance/MIME và fixture invalid riêng; không bỏ assertion authorization/quota/invalid-media. Chạy lại sáu case T07 đã nêu, phân loại source/contract/harness/env.
- **Phụ thuộc:** không. **P0; 1,5–3 ngày**.
- **DoD:** baseline auth/msg/portrait/upload hợp lệ qua real HTTP/DB/Redis/MinIO; invalid fixture vẫn failed; report pin commit. Case chưa chạy vẫn chưa xác minh.
- **Test:** integration fixture đúng/sai, E2E E01–E14 hiện hành, T07 targeted. **Rủi ro:** suite khác có thể dùng chung helper cũ; không chỉnh expected để hợp thức bug.

### M02 – Sửa cấu hình production và xung đột SPA/API routes

- **Nghiệp vụ/hiện trạng:** deploy và refresh trang video được; override YAML có `P`, proxy `/videos` đi API khi browser mở deep link.
- **File:** `docker-compose.production.yml`, `ops/nginx/veiltalk.conf.template`, `frontend/nginx.conf`, `FE/App.tsx`, `FE/lib/api/client.ts`, `FE/lib/ws/messagingWS.ts` nếu đổi public prefix; docs deployment.
- **Kỹ thuật:** bỏ token YAML lỗi; chọn `/api/...` tại proxy cho REST và để backend paths cũ bên trong (rewrite/strip prefix); giữ WS explicit. Cập nhật client base và portrait URL resolver tương ứng, tránh `/api/api` hoặc signed MinIO URL bị rewrite. Nếu chọn đổi SPA `/videos` thay prefix API, phải thống nhất mọi link/deep link và ghi ADR; không dựa vào Accept header nhập nhằng.
- **Phụ thuộc:** M01 để regression. **P0; 1–2 ngày**.
- **DoD:** `compose config --quiet` pass, HTTPS `/home`, `/profile`, `/videos`, `/videos/record` trả SPA đúng; API JSON/portrait/MinIO signed GET/PUT và WSS đúng topology.
- **Test:** proxy integration/navigation refresh, expired auth, headers/CORS/COOP/COEP, portrait dưới/trên 1 MiB nếu cho phép. **Rủi ro:** regex proxy và default Nginx body limit, relative media URLs.

### M03 – Đóng gói catalog Avatar có quyền và tái lập được

- **Nghiệp vụ/hiện trạng:** người clone/deploy thấy Avatar; model chính local ignored, catalog trỏ path chưa đảm bảo có trong image.
- **File:** `.gitignore`, `backend/src/main/resources/avatar-models.json`, `FE/lib/avatar/localAvatarCatalog.ts`, `frontend/public/models`, `frontend/scripts/build-avatar-previews.mjs`, `render-avatar-thumbnails.mjs`; **mới** manifest license/checksum hoặc script fetch asset có kiểm chứng.
- **Kỹ thuật:** chọn 1–3 model hợp lệ, verify quyền source/preview/thumbnail; một manifest làm tham chiếu cả FE/BE; package hoặc download build-time theo checksum tùy quyền. Fail rõ nếu asset thiếu, không fallback HTML 200 thành model giả.
- **Phụ thuộc:** không; phối hợp M02. **P0; 1–2 ngày**, chưa gồm chờ asset owner.
- **DoD:** fresh checkout/build image tải và render được catalog release; license attribution có bằng chứng; model tối đa budget đã ghi.
- **Test:** manifest consistency, missing/corrupt model, loader startup smoke và image build. **Rủi ro:** model nhỏ chưa chắc rig/morph tốt; không tự đổi model làm mất customization cũ.

### M04 – Chặn race refresh/logout và xác định semantics phiên

- **Nghiệp vụ/hiện trạng:** logout không để refresh đồng thời cấp access ngoài hợp đồng; E01 PASS nhưng T07-AUTH-005 lịch sử FAIL.
- **File:** `BE/auth/AuthService.java`, `RefreshTokenRepository.java`, `JwtBlacklistService.java`, `UserTokenRevocationService.java`, tests auth; `FE/lib/store/authStore.ts`/`api/client.ts` nếu cần reconcile UX.
- **Kỹ thuật:** tái hiện với barrier; serialize refresh/logout trên cùng row/phiên bằng lock hoặc transaction policy hẹp, xác định xử lý access vừa cấp trước revoke. Không thay bằng revoke toàn user làm logout tab này vô hiệu mọi phiên ngoài ý muốn. Token hết hạn trong media session phải có policy rõ.
- **Phụ thuộc:** M01. **P0; 1–2 ngày**.
- **DoD:** expected race thống nhất HTTP và WS; token đã thu hồi bị chặn, session độc lập không bị ảnh hưởng; refresh dedupe vẫn chạy.
- **Test:** T07-AUTH-005 + refresh/logout/delete overlap, E01/E10/E13, nhiều phiên. **Rủi ro:** Redis và DB không atomic cùng nhau; phải chứng minh failure policy, không mặc định rotation là bắt buộc MVP.

### M05 – Làm signaling đủ an toàn cho cuộc gọi dài

- **Nghiệp vụ/hiện trạng:** không duplicate ring hoặc tự rớt sau idle; server maps/relay đã có, chưa heartbeat và broadcast mọi socket user.
- **File:** `signaling/src/server.js`, `rateLimiter.js`, `server.test.js`; `BE/call/CallNotifyService.java`/publisher nếu cần biết delivery; proxy timeout M02.
- **Kỹ thuật:** fix pending-offer delivery một lần/connection, reserve trước async notify và cancel guard; direction caller/callee/self-call; bound payload/rate/pre-auth queue; ping/pong theo socket, close dead peers. Chọn socket owner khi accept, thông báo sibling tab đã nhận; định nghĩa handoff khi token refresh, tránh disconnect cuối socket làm end call nhầm.
- **Phụ thuộc:** M01, M04. **P0; 2–3 ngày**.
- **DoD:** T07-CALL-009/013 đã tái hiện và pass theo contract; idle >75 s qua proxy không chết; event call cũ không sửa call mới; timeout offline rõ ràng.
- **Test:** overlapping offers, registration crossing notify, multi-tab accept, cancel trong notify, payload quá lớn, heartbeat timeout, expiry/re-auth. **Rủi ro:** không mở multi-instance signaling; call_id và call_session_id không thay thế nhau.

### M06 – Đồng bộ terminal state và cleanup upload

- **Nghiệp vụ/hiện trạng:** abort/delete/finalize không mất quota hoặc leak upload; backend hiện có lock cho finalize/abort, delete chỉ soft-delete; T07-VID-002/003/005 lịch sử FAIL.
- **File:** `BE/video/VideoService.java`, `VideoRepository.java`, `RedisVideoUploadSessionStore.java`, `VideoCleanupTransactionSupport.java`, `VideoCleanupRetryJob.java`, `RedisDistributedLock.java`; video integration/concurrency tests.
- **Kỹ thuật:** tái hiện từng case, dùng một operation lock/conditional state transitions kể cả delete; terminal conflict có semantics ổn định; cleanup durable Redis+MinIO khi delete recording/processing. Kiểm chứng ETag/part existence ở ranh giới đã chốt, giữ retry cùng part. Finalize mất response có status reconciliation hoặc idempotent outcome cùng session.
- **Phụ thuộc:** M01. **P0; 2–4 ngày**.
- **DoD:** race case không leak session/object, một terminal winner; retry không tạo object mới; quota đồng thời không vượt hạn. Không sửa migration cũ; nếu index mới thì migration additive.
- **Test:** T07-VID-002/003/005, one/two/three-part finalize, invalid etag, wrong owner, MinIO/Redis outage, deleted video không trở lại ready. **Rủi ro:** lock lease renew thất bại hiện chỉ log; cần conditional writes/fail-closed theo bằng chứng.

### M07 – Đo baseline camera/tracking/render có thể tái lập

- **Nghiệp vụ/hiện trạng:** xác định nơi tụt FPS; đã có collectors/harness, chưa có kết quả mới đủ chuẩn.
- **File:** `FE/components/dev/CameraCadencePanel.tsx`, `TrackingDevHarness.tsx`, `AvatarRendererDevHarness.tsx`, `lib/tracking/trackingMetrics.ts`, `lib/avatar-renderer/rendererMetrics.ts`; **mới** report/artifact B0–B3.
- **Kỹ thuật:** dùng reset/export hiện có, instrument draw stages còn thiếu; phân biệt set target/draw/GPU và sample FPS; không dùng raw camera trong log.
- **Phụ thuộc:** M03. **P0; 1–2 ngày**, cần webcam test thủ công.
- **DoD:** ≥3 run/mode trên một máy tham chiếu, settings/commit/profile/checksum đủ; kết luận bottleneck dựa số đo hoặc ghi inconclusive.
- **Test:** unit metric percentile/reset, B0–B3, trace control không DevTools. **Rủi ro:** light/camera power/throttling làm kết quả không so sánh được.

### M08 – Chọn release performance profile theo số đo

- **Nghiệp vụ/hiện trạng:** giữ chuyển động đủ mượt trên máy mục tiêu; full profile đang bật nhiều correction, GPU explicit.
- **File:** `FE/lib/tracking/avatarTrackingConfig.ts`, `trackingPipeline.ts`, `mediaPipeRuntime.ts`, `lib/avatar-motion/integratedMotionProfile.ts`, `lib/avatar-renderer/avatarRenderer.ts`, `animationFrameLoop.ts` nếu thêm cadence.
- **Kỹ thuật:** ưu tiên thay config trước rewrite: AUTO fallback, 480p, lite/staggered hands/pose, DPR1, giới hạn draw về mục tiêu thay vì chạy refresh cao. Chỉ tắt contact/refinement/diagnostic hot path khi ablation chứng minh lợi ích và không phá face/head baseline. Có high/low profile rõ, không tự đổi semantics quaternion.
- **Phụ thuộc:** M07. **P0; 2–4 ngày**, timebox.
- **DoD:** B3 đạt gate Phần 5 trên target đã công bố; cấu hình và quality tradeoff được ghi; profile lỗi fallback không loop vô hạn.
- **Test:** existing motion regression + B1/B2/B3 A/B, CPU-only/worker unavailable, 20 phút thermal. **Rủi ro:** đổi solver chữa nhầm symptom, frozen FPS không đại diện live.

### M09 – Tạo session adapter dùng chung cho Avatar local

- **Nghiệp vụ/hiện trạng:** call và record dùng cùng lõi; cấu hình/ownership đang lặp ở `AvatarPreviewScreen` và `AvatarMotionPreview`.
- **File:** **mới** `FE/lib/avatar-session/AvatarSessionController.ts`/hook; sửa hai preview, `AvatarCanvas.tsx`; dùng `TrackingPipeline`, `AvatarMotionProcessor`, `AvatarRenderer`, customization helpers hiện có.
- **Kỹ thuật:** chuyển composition/lifecycle/config sang adapter, nhận canvas/video bindings, model revision/customization, pose subscribers, metrics; remote renderer là consumer riêng. Gắn generation/cancellation, idempotent stop/dispose; một active media session.
- **Phụ thuộc:** M08. **P0; 2–3 ngày**.
- **DoD:** preview hành vi cũ được giữ, cùng config dùng cho recorder/call, không raw frame qua React state/transport, không mở hai webcam pipelines.
- **Test:** mount/unmount StrictMode, start-stop-start, model load out-of-order, route switch giữa startup, consumer subscription cleanup. **Rủi ro:** không refactor toàn bộ motion math; phân biệt warm stop và full dispose.

### M10 – Microphone, quyền thiết bị và lỗi vòng đời chung

- **Nghiệp vụ/hiện trạng:** người dùng hiểu lỗi và có thể dừng/nhận mic đúng; CameraController audio:false, permission error là custom class.
- **File:** `FE/lib/tracking/cameraController.ts`, `components/avatar/AvatarPreviewScreen.tsx` cameraFailure; **mới** `FE/lib/media/AudioSession.ts`, permission/device status helper; `AvatarCanvas`/session context-loss binding.
- **Kỹ thuật:** mic acquisition riêng có owner/lease, typed denied/unavailable/busy/ended, mute track; UI hướng dẫn browser permission thay DB toggle. Camera denied không tự bật raw fallback; mic denied không báo đang gọi/quay có tiếng. Context lost vào trạng thái recover/error có cleanup.
- **Phụ thuộc:** M09. **P0; 1–2 ngày**.
- **DoD:** denied/unplug/hidden/logout/unmount giải phóng tài nguyên; không tự phát lại sau user stop; ghi silent chỉ khi người dùng chọn rõ.
- **Test:** unit fake tracks và manually permission deny/revoke/device unplug; stale getUserMedia resolution sau unmount. **Rủi ro:** stream dùng chung bị một consumer stop sớm, AudioContext autoplay/user gesture.

### M11 – Chốt codec/container bằng video browser thật

- **Nghiệp vụ/hiện trạng:** file quay phải phát và qua server; chưa có recorder, validator yêu cầu duration/codec cụ thể.
- **File:** **mới** media capability probe/fixture trong `FE/lib/media`; `BE/video/VideoMediaValidator.java`; `scripts/e2e` video fixtures và report tương thích.
- **Kỹ thuật:** synthetic Avatar canvas + microphone hoặc deterministic test audio tạo 10/30/60 s; `MediaRecorder.isTypeSupported` rồi thử start thực, không chỉ capability boolean. So MIME/extension/codec/duration/seek ở Chrome/Edge target và ffprobe. Ghi raw output nếu duration N/A; chọn format thật và sửa validation bằng measured media duration khi cần, không tin duration client.
- **Phụ thuộc:** M09/M10; M01 fixture helper. **P0; 1–2 ngày**.
- **DoD:** ít nhất một đường browser → valid file → server probe → player seek có tiếng đã chứng minh; quyết định WebM/MP4 được ghi.
- **Test:** unsupported MIME, codec khác allowlist, empty/no-audio file, truncated data; ffprobe thật. **Rủi ro:** browser-recorded WebM duration metadata thiếu cần giải pháp hẹp, không mở transcoder mặc định.

### M12 – Quay Avatar, dừng, preview và download local

- **Nghiệp vụ/hiện trạng:** thay `/videos/record` placeholder bằng luồng dùng được.
- **File:** **mới** `FE/components/recording/RecordScreen.tsx`, `FE/lib/media/AvatarRecorder.ts`; `FE/App.tsx`; dùng M09/M10.
- **Kỹ thuật:** canvas Avatar capture + mic stream, recorder states idle/preparing/recording/stopping/preview/error/disposed; chờ final dataavailable và stop trước Blob; fixed output canvas dimensions, timer dựa monotonic clock, cap 60 s/50 MiB đề xuất. Blob preview/download/discard, không upload khi chưa chọn lưu.
- **Phụ thuộc:** M11. **P0; 2–3 ngày**.
- **DoD:** quay 10/30/60 s đúng Avatar có âm thanh, không webcam; preview/seek/download, leave có bảo vệ dữ liệu; mọi track/URL dọn đúng.
- **Test:** stop/error race, double click, limit, permission, route/logout trong recorder startup, browser E2E synthetic + manual webcam. **Rủi ro:** WebGL capture black frames, output aspect ratio, hidden-tab throttle.

### M13 – Upload Blob bằng multipart có retry và reconcile

- **Nghiệp vụ/hiện trạng:** nhấn lưu từ preview ra video riêng tư; API wrappers đã có, chưa client orchestrator.
- **File:** **mới** `FE/lib/media/VideoUploadController.ts`; `FE/lib/api/endpoints/videos.ts`, RecordScreen; BE chỉ sửa theo M06 khi cần.
- **Kỹ thuật:** start upload sau quay/export, slice Blob theo byte ≥5 MiB trừ cuối, một part PUT tại một thời điểm, giữ normalized ETag và parts list. Retry cùng part/bytes; part ≥2 ký lại bằng request cũ/ETag cũ, còn URL part 1 hết hạn thì giữ Blob, abort phiên cũ và re-init có kiểm soát vì hiện chưa có API renew part 1. Progress, cancel/abort; GET reconcile nếu finalize response mất. Không hứa resume sau reload, không log presigned URL.
- **Phụ thuộc:** M06/M12; M14 để acceptance valid-ready. **P0; 2–3 ngày**.
- **DoD:** 1/2/3 part đều ready với file hợp lệ; upload không khiến canvas phải chạy; lỗi mạng retry không duplicate video/quota; cancel dọn session.
- **Test:** lost PUT response sau MinIO commit, expired URL, CORS ETag, 401 refresh, finalize lost response, quota/abort/delete race và wrong owner. **Rủi ro:** requestNextChunk chỉ ghi ETag trước đó; không xin part thừa.

### M14 – Validator và giới hạn video khớp recorder release

- **Nghiệp vụ/hiện trạng:** valid output không bị loại, video độc hại không ready; hiện probe một frame, duration chỉ kiểm tra positive và metadata duration từ client.
- **File:** `BE/video/VideoMediaValidator.java`, `VideoWebhookService.java`, `VideoTimeoutCleanupJob.java`, `VideoService.java`, `CreateVideoRequest.java`, `FinalizeVideoRequest.java`, VideoProperties; video tests.
- **Kỹ thuật:** chốt MIME/format allowlist, max bytes/duration/resolution theo M11; lấy duration đo thực có timeout (scan packets có giới hạn nếu thiếu container duration), so client estimate theo tolerance. Giữ codec allowlist. Đặt bound tải object/probe concurrency/temp storage, HTTP timeouts và cleanup process/file khi fail; không chỉ timeout ffprobe mà để download chờ vô hạn. Nếu cần remux, chỉ làm khi spike chứng minh và ghi thêm quota/object overwrite semantics trước triển khai.
- **Phụ thuộc:** M11/M06. **P0; 1–3 ngày**.
- **DoD:** browser fixture valid ready và phát/seek; fake/truncated/oversized/overduration failed; probe infra error retry có giới hạn, không kẹt processing vô thời hạn.
- **Test:** thật ffprobe + webhook duplicate/delayed/out-of-order; timeout download/probe, disk full, one/two uploads đồng thời, actual metadata khác client. **Rủi ro:** probe không chứng minh toàn file decode hoàn hảo; không tin file extension hoặc một client number.

### M15 – Hoàn thiện thư viện theo vòng đời thực

- **Nghiệp vụ/hiện trạng:** library có list/player/rename/delete nhưng resume link placeholder và response detail có thể cũ.
- **File:** `FE/components/connected/VideoLibraryScreen.tsx`, `FE/lib/api/endpoints/videos.ts`, `FE/lib/api/types.ts` nếu thêm trạng thái thông báo; BE list/detail giữ nguyên nếu đủ.
- **Kỹ thuật:** remove/đổi resume camera thành recoverable upload thông báo đúng; bounded poll processing hoặc refresh rõ; guard request selection stale; renew URL khi expired/player error một lần; update quota theo server sau delete. Không tự tải toàn library chỉ để search nếu dữ liệu lớn; MVP có thể ghi rõ search trong danh sách đã tải.
- **Phụ thuộc:** M13/M14. **P0; 1–2 ngày**.
- **DoD:** save→processing→ready→play/seek→rename→delete có thể thực hiện; failed/expired/session lost hiển thị đúng.
- **Test:** delayed detail A/B, expired URL, pagination/filter/status, delete trong poll và browser journey. **Rủi ro:** soft-delete giảm UI quota trước object delete cần R07/M26 đóng.

### M16 – Thiết kế và kiểm thử pose DTO qua mạng

- **Nghiệp vụ/hiện trạng:** chuyển động local truyền được mà không lộ dữ liệu dư; packet hiện V1/V2 có local diagnostics và timestamps.
- **File:** **mới** `FE/lib/webrtc/poseProtocol.ts`, `poseCodec.ts`, `remotePoseBuffer.ts`; `FE/lib/avatar-motion/avatarPoseTypes.ts` chỉ bổ sung adapter types nếu cần; renderer không đổi math ngoài phạm vi.
- **Kỹ thuật:** allowlist semantic fields, call/version/model revision/sequence, finite/range/size guard, relative time→receiver local rebasing; latest-only/drop stale, bounded jitter. Chốt profile control reliable và pose transient, không serialize internal packet nguyên khối.
- **Phụ thuộc:** M09/M07. **P0; 1,5–3 ngày**.
- **DoD:** roundtrip semantic pose đúng trên release rig; no raw landmarks/images/debug; stale/new call/version/malformed không crash render, buffer bounded.
- **Test:** encode/decode, NaN/oversize/quaternion, loss/reorder/duplicate, clocks cách nhau nhiều phút, packet capture privacy audit. **Rủi ro:** contact goal model-specific và diagnostics không được đưa lên wire tùy tiện.

### M17 – Signaling client và incoming subscription toàn app

- **Nghiệp vụ/hiện trạng:** mọi màn authenticated đang mở nhận cuộc gọi; parser CALL_INCOMING đã có nhưng chưa consumer, Home mới connect WS.
- **File:** **mới** `FE/lib/ws/signalingWS.ts`, `FE/lib/call/callStore.ts` hoặc controller, `FE/components/call/CallProvider.tsx`; `FE/App.tsx`, `lib/ws/messagingWS.ts`, auth hooks; giảm ownership socket ở Home nếu cần.
- **Kỹ thuật:** một messaging connection cho authenticated app và một incoming handler; signaling open/auth/heartbeat/re-auth cùng M05; correlate call_id, dedupe incoming/offer, queue ICE trước remote description. Không open camera/mic chỉ vì có incoming.
- **Phụ thuộc:** M05/M04. **P0; 1,5–3 ngày**.
- **DoD:** ở Profile/Videos hoặc open deep-link vẫn có incoming, reconnect không double overlay; logout unbind mọi handler/socket; busy khi recording không phá dữ liệu.
- **Test:** component provider multi-route, duplicate event, timeout trước offer, token refresh, nhiều tab, stale end và first authenticated page Profile. **Rủi ro:** singleton WS hiện tồn tại qua route; không thêm duplicate connection.

### M18 – WebRTC audio peer và ICE lifecycle

- **Nghiệp vụ/hiện trạng:** hai người nghe nhau; signaling đã có nhưng chưa peer client.
- **File:** **mới** `FE/lib/webrtc/PeerSession.ts`, integration fixture; dùng M10 AudioSession, M17 signaling.
- **Kỹ thuật:** caller/callee SDP audio + negotiated data channels, ICE candidate buffering, connection state/timeouts; add **audio tracks only**; audio playback theo accept user gesture, mute. Close peer/tracks/handlers idempotent; policy reconnect/ICE restart có giới hạn, fail rõ khi không phục hồi.
- **Phụ thuộc:** M10/M17/M16 protocol skeleton. **P0; 2–4 ngày**.
- **DoD:** hai browser/hai máy có audio hai chiều và một DC open, reject/cancel không mở media thừa; không track webcam trong senders; getStats cơ bản có.
- **Test:** offer/answer/glare policy, early ICE, lost signaling, autoplay denied, mic ended, ICE failed/disconnected, assert senders audio-only. **Rủi ro:** test mock peer không đủ; phải có LAN test thực trước remote pose.

### M19 – Remote Avatar profile và pose playback

- **Nghiệp vụ/hiện trạng:** người nhận thấy Avatar người gọi đúng màu/model; có GET `/avatars/{userId}`, renderer local, chưa nối DC.
- **File:** M16 codec/buffer, M18 PeerSession; **mới** `FE/components/call/RemoteAvatar.tsx`, remote adapter; `FE/lib/api/endpoints/avatars.ts` chỉnh response type public riêng nếu cần; customization logic dùng chung M09.
- **Kỹ thuật:** lấy catalog/profile theo authenticated peer ID, kiểm tra model allowlist/revision; load remote renderer không camera; feed normalized packets; reset khi call/model đổi; no-data hold→idle, bounded interpolation. Profile chuẩn bị song song ring/accept theo budget.
- **Phụ thuộc:** M16/M18/M03. **P0; 2–4 ngày**.
- **DoD:** local+remote đúng model/expression/head trên hai máy; loss không freeze mãi; packet time metrics đúng local clock; không double tracking. Prototype quyết định transport theo Phần 4.
- **Test:** customizations tương đồng, model load fail/late, packets before load, loss/reorder, high DC buffer, two calls sequence reset, clap/speech sync. **Rủi ro:** hai renderer + tracking tranh GPU, không so FPS renderer remote với tracking local.

### M20 – State machine và giao diện cuộc gọi đầy đủ

- **Nghiệp vụ/hiện trạng:** thay call placeholders, tránh treo ring/call; server đã có terminal events nhưng UI chưa có.
- **File:** `FE/App.tsx`, `components/home/HomeScreen.tsx`, M17 call controller; **mới** `FE/components/call/CallScreen.tsx`, IncomingCallDialog, controls.
- **Kỹ thuật:** trạng thái idle/preparing/outgoing/ringing/connecting/active/reconnecting/ended/error; transition theo call_id, caller cancel/callee reject, pending timeout, busy, mic mute, camera-off giữ neutral Avatar/audio rõ. Một cleanup path cho mọi terminal state, Back/route/logout không để call mồ côi.
- **Phụ thuộc:** M17/M18/M19. **P0; 2–3 ngày**.
- **DoD:** mọi thao tác A→B→accept/reject/no-answer/end có UX rõ; không lộ webcam fallback, không nhận cuộc gọi làm mất recording; keyboard/accessibility cơ bản.
- **Test:** transition table unit; browser journeys hai context; lỗi quyền, double accept, incoming khi record, stale CALL_END, callee offline. **Rủi ro:** không dùng UI route làm nguồn state duy nhất.

### M21 – ICE/TURN và kiểm thử khác mạng

- **Nghiệp vụ/hiện trạng:** gọi qua WiFi/4G và NAT khó; chưa thấy runtime ICE config.
- **File:** **mới** ICE config helper FE và, nếu chọn TURN credentials động, `BE/call/CallIceController.java`/properties; `.env.example`, Compose/deployment docs; giữ secrets server-only.
- **Kỹ thuật:** cấu hình STUN/TURN vừa đủ, credential TTL theo phiên; ưu tiên dịch vụ được cấp sẵn hoặc TURN nhỏ với runbook, không thêm SFU. Chọn relay-only nếu yêu cầu che IP; ghi cost/privacy decision. Auth/rate limit endpoint ICE nếu có.
- **Phụ thuộc:** M18/M02. **P0; 1,5–3 ngày**, chưa gồm cấp hạ tầng.
- **DoD:** direct và forced relay thành công hai máy, credentials expiry/rotation không leak secret; không hardcode TURN password dài hạn trong JS.
- **Test:** 20 lần setup đại diện LAN/WiFi↔4G/relay, network cut/recovery, candidate type từ getStats. **Rủi ro:** môi trường không có 4G/relay không được đánh PASS NAT bằng LAN.

### M22 – Call soak, token expiry và A/V acceptance

- **Nghiệp vụ/hiện trạng:** cuộc gọi dài ổn định; chưa có media soak hoặc sync evidence.
- **File:** call/peer/metrics modules M16–M21; `FE/lib/api/endpoints/metrics.ts`, `BE/metrics` nếu cần field có nghĩa; scripts/report benchmark mới.
- **Kỹ thuật:** call 30 phút với idle signaling, expiry/re-auth, network cut; đo accept→audio, pose freshness, frame budget, A/V skew, cleanup; sửa đúng bottleneck phát hiện. Không đổi NFR end-to-end thành RTT.
- **Phụ thuộc:** M20/M21. **P0; 1,5–3 ngày**.
- **DoD:** không rớt bởi 75 s idle/15 phút token expiry theo policy đã chọn; không unbounded heap/DC buffer; 20 lần setup và 30 phút có report; mục tiêu ≥90% setup trên matrix đã công bố, timeout/busy phân loại riêng.
- **Test:** B5/B7, repeated call/hangup 20 vòng, browser-close, mic revoke, memory plateau. **Rủi ro:** receiver record để đo sync cần consent tester, không log webcam hay token.

### M23 – Chọn nhạc, offset và preview hai nguồn audio

- **Nghiệp vụ/hiện trạng:** nghe thử nhạc kèm bản Avatar đã quay; hiện chưa có music code/assets.
- **File:** **mới** `FE/lib/media/musicCatalog.ts`, `AudioMixPreview.ts` và UI preview trong RecordScreen; assets/manifest license nhỏ.
- **Kỹ thuật:** một track, start offset, original/music gains; Web Audio sources + destination, mute duplicate HTML audio, resume theo user gesture; clamp duration/offset, no loop default; credits/link license dễ xem.
- **Phụ thuộc:** M12/M03 quy trình asset. **P1; 1,5–2,5 ngày**.
- **DoD:** play/pause/seek preview không double audio, volume/offset đúng, missing/short track graceful; mọi track có quyền cần thiết được ghi.
- **Test:** clamp boundary, seek/restart, gốc mute, short music, audio context suspended, node disconnect/revoke URL. **Rủi ro:** không suy đoán license theo tên “royalty-free”; chưa có quyền thì dùng asset tự tạo.

### M24 – Export bản mix và lưu qua upload hiện có

- **Nghiệp vụ/hiện trạng:** file tải/lưu có nhạc thật, không chỉ preview; chưa có exporter.
- **File:** **mới** `FE/lib/media/VideoMixExporter.ts`; M12 recorder helpers/M23 mixer/M13 uploader; BE validator theo M14.
- **Kỹ thuật:** phát Avatar Blob lên canvas 2D, capture video + mixed destination audio, encode theo codec M11; sync start trong cùng export session, monotonic progress, final stop flush, output cap/cancel/hidden handling. Không chạy lại camera/MediaPipe; upload chỉ kết quả người dùng xác nhận.
- **Phụ thuộc:** M23/M11/M13/M14. **P1; 2–4 ngày**.
- **DoD:** 10/30/60 s có tiếng gốc+nhạc/offset đúng, không clipping rõ, drift trong gate; download và saved video cùng nội dung, preview không ghi đè original khi lỗi/cancel.
- **Test:** B6, audio-only original muted, cancel/hidden, short track, output bytes/max duration, backend ready/player seek. **Rủi ro:** re-encode giảm chất lượng hoặc WebM duration; nếu spike fail phải ADR job server với effort mới, không âm thầm mở editor lớn.

### M25 – Đóng khoảng trống hồ sơ/settings và copy sản phẩm

- **Nghiệp vụ/hiện trạng:** người dùng chỉ thấy chức năng thật; profile đã nối API nhưng email delivery chưa có, theme cần visual verification.
- **File:** `FE/components/connected/ProfileScreen.tsx`, auth screens trong `App.tsx`, `ThemeProvider.tsx`, CSS các màn chính; BE settings giữ field để không phá client cũ.
- **Kỹ thuật:** giữ tên/Avatar/discoverability/theme/logout/delete; ẩn/disable email notification có giải thích chưa hỗ trợ, không dựng mail service. Hiển thị permission status từ M10; email/username read-only. Sửa “xóa vĩnh viễn” khớp retention M26 và điều khoản/privacy links thật. Làm rõ mất mạng/429 login, brand VeilTalk/Kokoro thống nhất tối thiểu.
- **Phụ thuộc:** M09/M10; M26 để khóa deletion copy. **P1; 1–2 ngày**.
- **DoD:** edit/save/reload/validation/privacy opt-in đúng; theme light/dark/system đã xem thực; không nút chết/false promise trong scope MVP.
- **Test:** Profile component/API integration, browser name/theme/searchability/avatar edit/logout/delete journeys, permission denied. **Rủi ro:** class dark cứng, busy state hoặc stale requests khi logout.

### M26 – Cleanup bền vững và retention đúng lời hứa riêng tư

- **Nghiệp vụ/hiện trạng:** xóa video/tài khoản có kết quả đo được; đã có compensation jobs, thiếu bằng chứng purge mọi deleted ready object/user data.
- **File:** `BE/video/VideoService.java`, `VideoAccountCleanupService.java`, cleanup jobs/repositories; `BE/user/UserAccountService.java`, avatar cleanup; **mới nếu cần** bounded purge job + migration V8 trở lên/index; privacy/runbook docs.
- **Kỹ thuật:** enqueue removal sau delete ready, abort recording kể cả Redis mất, account cleanup liên kết; chốt retention messages/metadata/backups và job idempotent batches. Không xóa lịch sử bên còn lại ngoài policy; presigned URL expiry/object removal và public portrait deletion được test. Audit compensation portrait race Phần 3 trước release.
- **Phụ thuộc:** M06/M01; triển khai policy trước khóa M25. **P0; 2–4 ngày**.
- **DoD:** retry khi MinIO down, không orphan ngoài retention, soft-deleted không cấp URL mới; purge/backup retention và giới hạn “vĩnh viễn” được ghi; migrations chạy với DB cũ.
- **Test:** delete failed/ready/recording/processing, delete account concurrent save/upload, old presigned URL, cleanup repeated, snapshot upgrade/restore. **Rủi ro:** storage và DB không atomic; không hard-delete FK rows tùy ý hoặc sửa V1–V7.

### M27 – Dependency và security regression tối thiểu

- **Nghiệp vụ/hiện trạng:** release không mang advisory chưa đánh giá; audit hiện có Router advisory RSC, chưa thấy code RSC.
- **File:** `frontend/package.json`, `package-lock.json`, signaling manifests nếu advisory thực; auth/security/proxy modules chỉ khi có finding được chứng minh; test security hiện có.
- **Kỹ thuật:** cập nhật patch tương thích đã fix advisory, không upgrade major hàng loạt; audit frontend/signaling + Java dependencies, đánh giá reachability; BOLA private video/avatars/conversation, rate limits, signed URL/token redaction, internal endpoints secret/không expose proxy.
- **Phụ thuộc:** M01/M02; làm sớm G0 và rerun phần bị đổi ở release. **P0; 1–2 ngày** cho security release gate; riêng advisory không reachable được đánh giá thấp hơn bug khai thác được, không nâng major ngoài phạm vi.
- **DoD:** advisory disposition có evidence; no known reachable blocker; routing/auth/realtime regression pass; không log secret hoặc webcam. Không khai hệ thống “an toàn hoàn toàn” chỉ vì audit xanh.
- **Test:** T06 subset liên quan BOLA/auth/search/rate/media/internal; dependency audit; browser XSS payload render như text, build/lint/unit. **Rủi ro:** npm severity khác advisory owner; BrowserRouter không phải RSC.

### M28 – Release candidate, smoke matrix và runbook một người vận hành

- **Nghiệp vụ/hiện trạng:** tester dùng được bản triển khai tái lập; chưa có production acceptance đầy đủ.
- **File:** docs acceptance/runbooks/deployment, Compose/Nginx build artifacts, scripts E2E hiện có; **mới tùy chọn** CI minimal chạy test/build/compose lint, không tạo pipeline phức tạp.
- **Kỹ thuật:** pin release commit/assets/env contract, deployment sạch HTTPS, MinIO bucket/CORS/webhook/probe/temp space, DB/MinIO backup + restore rehearsal, rollback app tương thích migration, failed cleanup alert; canary tester mời trước public.
- **Phụ thuộc:** M01–M27 đóng các gate bắt buộc; không đòi P2/V2. **P0; 2–4 ngày**.
- **DoD:** checklist Phần 9 có artifact/owner/date, không P0 mở; toàn luồng account→chat→call và record→mix→save→play→delete trên deployment thật; constraints browser/network hiển thị đúng.
- **Test:** clean checkout/image, regression suite, 2-device E2E/B4–B7, restore và rollback diễn tập. **Rủi ro:** mock-only results, LAN-only calls, asset local hoặc .env vô tình che lỗi release.

## Phần 9 – Checklist nghiệm thu MVP

Mỗi ô chỉ đánh dấu khi có artifact trên release candidate; hiện chưa đánh dấu PASS cho checklist toàn hệ thống. Các kết quả đã chạy riêng được ghi ở Phần 1.

### 9.1. Chức năng và trải nghiệm

- [ ] Register/login/restore/logout, account duplicate/invalid/429/network có thông báo rõ; không mất session bất thường sau reload.
- [ ] Onboarding chọn Avatar, customize, camera preview tùy chọn, capture portrait, save; profile edit/reload đúng model/màu/tên.
- [ ] User search tôn trọng opt-in email/username, không lộ email người khác hoặc trạng thái tài khoản qua lỗi ngoài contract.
- [ ] Chat hai browser: send/history/typing/read, offline/reconnect dài, retry cùng UUID, chuyển hội thoại nhanh không lẫn dữ liệu.
- [ ] Cuộc gọi từ Home tới user, incoming ở Profile/Videos, accept/reject/cancel/no-answer/offline/busy hoạt động.
- [ ] Hai máy nghe audio và thấy Avatar đúng; mic mute, camera off, mất camera/mic, WebGL context lost có hành vi rõ và riêng tư.
- [ ] Quay/dừng/preview/discard/download/save đúng Avatar có mic; giới hạn thời lượng/byte không làm file hỏng.
- [ ] Chọn nhạc/offset/volume/preview/export có âm thanh trong file cuối; hủy export không mất original.
- [ ] Library processing/failed/ready, play/seek/expired URL/rename/delete/quota; không còn resume giả hoặc link placeholder trong đường phát hành.
- [ ] Settings chỉ chức năng thật; light/dark/system, quyền thiết bị và deletion copy đúng thực tế; điều khoản/privacy có nội dung.

### 9.2. Hiệu năng và media correctness

- [ ] B0–B3 có commit/device/browser/model/profile/settings và ít nhất 3 run đủ warmup/reset; FPS cấu hình và thực tế được ghi riêng.
- [ ] ≥24 FPS mục tiêu ở release profile trên máy tham chiếu và p95 ≤150 ms processor-input→draw; raw tracking freshness và camera→draw proxy được báo riêng.
- [ ] B4/B6 file 10/30/60 s: MIME/codec/container/duration/seek/actual bytes đúng; drift mục tiêu ≤150 ms đầu/cuối; không black output hoặc cắt mất tiếng cuối.
- [ ] Call LAN/khác mạng/forced relay: 20 lần setup, tỉ lệ mục tiêu ≥90% theo matrix; offer→connected và accept→first media tách riêng, người không nhấc máy không tính lỗi ICE.
- [ ] Call pose/audio skew mục tiêu ≤200 ms bằng clap/speech; ghi jitter/loss/DC buffer; không lấy RTT thay one-way media latency.
- [ ] 30 phút call và 20 vòng start/stop/navigation: không drop vì 75 s idle hoặc token expiry ngoài policy; tracks/workers/RAF/sockets/Blob URLs được đóng, heap/VRAM đạt plateau.
- [ ] Chỉ bật hand/contact fidelity được benchmark; không load ONNX audio research trong production path.

### 9.3. Bảo mật/quyền riêng tư/dữ liệu

- [ ] Peer senders/recorder input không chứa raw webcam track; network/telemetry không raw images/landmarks/debug skeleton extras.
- [ ] Cross-user GET/rename/delete/upload/finalize/abort private video bị từ chối; conversation membership và read status đúng quyền.
- [ ] Signaling call_id/version/role/target/maxPayload/rate limit, old-call events/multi-tab được kiểm thử; internal notify/webhook không public qua proxy.
- [ ] Logout/refresh/delete race, token expiry, HTTP và hai WS channels revoke đúng; refresh sessionStorage tradeoff/XSS được đánh giá.
- [ ] Presigned links hạn dùng đúng và không vào log; xóa video/account dừng cấp link mới, object/metadata/backup retention có bằng chứng.
- [ ] Model chính/preview/thumbnail và track nhạc có source/license/checksum/attribution, quyền phù hợp mục đích phát hành; không phụ thuộc asset ignored trên máy dev.
- [ ] Có policy beta/public về email recovery, IP P2P/TURN, voice, data retention và abuse; public signup rộng cần recovery/block-report trước khi mở.
- [ ] Upgrade DB snapshot cũ và backup restore không mất dữ liệu ngoài retention; không sửa migration đã áp dụng.

### 9.4. Hạ tầng, ổn định và regression

- [ ] Production Compose parse/build/start thành công từ checkout sạch; SPA refresh/deep-link và REST namespace không xung đột.
- [ ] HTTPS/WSS, CORS/ETag/portrait, signed MinIO PUT/GET qua public host đúng; camera/mic chạy trong secure context.
- [ ] Bucket private, webhook thật, ffprobe trong PATH/container, bound temp disk/download/probe concurrency và retry/backoff được kiểm tra.
- [ ] Current-contract E2E auth/profile/portrait/msg/signaling/video hợp lệ đều PASS; lỗi fixture tách khỏi lỗi sản phẩm.
- [ ] T07 targeted sáu historical failures đã tái hiện/đóng hoặc có giải thích contract được duyệt; không coi FAIL_TEST không chạy là PASS.
- [ ] Frontend unit/build/lint policy, signaling tests, backend integration cần thiết và security subset qua; báo rõ warning/skip chưa xử lý.
- [ ] App có thông báo mất mạng/storage down/upload retry; không spinner vô hạn; cleanup lỗi có log/metric/runbook.
- [ ] Backup/restore/rollback đã diễn tập, có release notes/known constraints và người chịu trách nhiệm tiếp nhận lỗi beta.

## Phần 10 – Đề xuất thứ tự công việc tiếp theo

10 task đầu theo thứ tự một developer nên thực hiện:

| Thứ tự | Task | Lý do |
|---|---|---|
| 1 | **M01 – baseline hiện hành** | Có ngay hai test lệch contract; cần căn cứ để sửa đúng chỗ và không đánh giá sai E2E. |
| 2 | **M03 – model release** | Avatar là cốt lõi; asset local ignored/quyền chưa rõ làm clone/deploy không tái lập và benchmark không có target cố định. |
| 3 | **M02 – production routes/config** | YAML đã fail và route thư viện xung đột API; sửa sớm để mọi vertical slice test trên topology thật. |
| 4 | **M04 – session race** | Chặn rủi ro logout trước khi call giữ phiên dài. |
| 5 | **M05 – signaling lifecycle** | Đóng historical races/heartbeat; M17 không phải xây trên relay đang thiếu contract. |
| 6 | **M06 – upload transitions** | Recorder chỉ có giá trị khi lưu/xóa không leak; backend đã nhiều phần, nên đóng chỗ hở trước. |
| 7 | **M07 – benchmark baseline** | Tách nguyên nhân camera/tracking/render thay vì thêm tải encode/remote render vào hệ chưa đo. |
| 8 | **M08 – profile đủ ngân sách** | Chỉ tối ưu điểm nóng được chứng minh, chốt face-first/low profile cho MVP. |
| 9 | **M09 – session adapter chung** | Tránh nhân đôi pipeline giữa recorder và call; refactor composition hẹp sau khi đã hiểu profile. |
| 10 | **M10 – mic/permission/lifecycle** | Điều kiện chung cho cả hai luồng media; tránh quyền/lifecycle được xử lý khác nhau ở mỗi màn. |

Sau đó làm **M11 → M12 → M14 → M13 → M15** để có một hành trình tạo–xem–lưu video thật; M13 phụ thuộc validator đã chốt để acceptance ready có ý nghĩa. Tiếp **M16 → M17 → M18 → M19 → M20 → M21 → M22** cho cuộc gọi hai máy. Chèn **M27** ngay sau baseline/deploy hoặc trước freeze dependency; hoàn thiện **M23 → M24** cho nhạc, **M26 → M25** cho retention/settings và kết thúc bằng **M28**. Không cần triển khai đúng thứ tự nhóm A/B/C/D trong yêu cầu ban đầu.

Điểm bắt đầu phù hợp là **baseline kiểm chứng + lõi Avatar/media local**, không phải viết một video-call screen lớn. Quay local trước giúp kiểm tra model, quyền mic, canvas output, codec, lifecycle và lưu trữ trên một máy; call sau dùng chính lõi đã được kiểm tra và chỉ thêm signaling/peer/remote timing. Toàn bộ phạm vi MVP A–D chỉ hoàn thành khi call, record, music và profile cùng qua checklist; hiện chưa đủ bằng chứng để gọi dự án sẵn sàng phát hành hoặc đưa tỷ lệ phần trăm hoàn thành.
