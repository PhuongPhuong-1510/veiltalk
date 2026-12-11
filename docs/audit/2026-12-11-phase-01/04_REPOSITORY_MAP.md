# 04 — Bản đồ repository để chuẩn bị các pha sau

Ngày khảo sát: **11/12/2026**, Asia/Bangkok. Branch **main**, HEAD `40cf251d0321b0fdd99c055217e3f10936450f72`. Chỉ Phase 01; không phải audit logic hoặc nghiệm thu runtime.

[00_AUDIT_PROGRESS.md](00_AUDIT_PROGRESS.md) · [01_DOCUMENT_INVENTORY.md](01_DOCUMENT_INVENTORY.md) · [02_REQUIREMENT_INVENTORY.md](02_REQUIREMENT_INVENTORY.md) · [03_ROADMAP_BASELINE.md](03_ROADMAP_BASELINE.md) · [04_REPOSITORY_MAP.md](04_REPOSITORY_MAP.md)

## Mức kiểm tra

Đã quét cấu trúc toàn workspace và đọc manifest/entrypoint/router ở mức sơ bộ để xác định đường dẫn và công nghệ. Không audit nghiệp vụ, không kết luận API/solver/call đã hoàn thành. Chỉ có các quan sát cấu trúc như “route trỏ component” hoặc “có 7 migration files”.

## Cây module

```text
veiltalk/
  backend/        Java/Spring modular monolith; main/resources; test
  signaling/      Node WS signaling + tests
  frontend/       SPA; components; lib/tracking; avatar-motion; avatar-renderer
    public/       MediaPipe models/WASM; local VRM/previews/thumbnails
    dev-assets/   Audio model candidates, không là production feature
    scripts/      Rig/contact/preview/thumbnail audit generators
  docs/           00–13 + plans/reports; _source; motion-review; performance; runbooks
  scripts/        e2e; T04 API; T05 backend E2E; T06 security; T07 race; T08 load
  ops/            nginx; logging; tls (private key/cert chưa đọc)
  infra/          .gitkeep
  review and learn/  Tài liệu học/backend explanations
  .github/modernize/ generated tooling/assessment
  .vscode/        IDE config
  tools/          Không có file trong bản quét
  .tts_runtime/   Runtime cục bộ, loại trừ
  docker-compose*.yml; Makefile; README; .env.example
```

## Công nghệ phát hiện trực tiếp từ manifest

| Nguồn | Phiên bản/công nghệ khai báo |
| --- | --- |
| [frontend/package.json](<../../../frontend/package.json>) | React^19.2.7, Router^7.18.1, TS~6.0.2, Vite^8.1.1, Three^0.185.1, three-vrm3.5.5, MediaPipe^0.10.35, ORT1.29.0 |
| [signaling/package.json](<../../../signaling/package.json>) | CommonJS; ws^8.21.1, JWT^9.0.3, Redis^5.12.1, dotenv^17.4.2 |
| [backend/pom.xml](<../../../backend/pom.xml>) | Java21, SpringBootparent3.5.16; Web/Security/DataJPA/Validation/WebSocket/Redis/Actuator; MinIO8.5.17 |
| [docker-compose.yml](<../../../docker-compose.yml>) | postgres: 16-alpine, redis: 7-alpine, minio: latest, nginx: alpine; backend/signaling/frontendbuild |

Semverrange/manifests là **khai báo**, không chứng minhinstalledruntimeversion hoặc compatibility. Chưa thực thi npm/Maven/build/audit. Không tự nâng dependency hoặc browse advisory để đánh giá security ở Phase 01.

## Các module, entrypoint và dependency sơ bộ

| Module | Công nghệ/vai trò | Entrypoint/vị trí | Phạm vi bên trong | Dependency để audit sau | Mức bằng chứng | Pha tiếp theo |
| --- | --- | --- | --- | --- | --- | --- |
| Frontend SPA | React19/TypeScript6/Vite8/Tailwind4/Zustand5/Router7 | [frontend/src/main.tsx](<../../../frontend/src/main.tsx>); [frontend/src/App.tsx](<../../../frontend/src/App.tsx>) | src/components/auth, avatar, home, connected, dev; lib/api, store, theme | Backend REST; messagingWS; tracking/motion/renderer | App routes có vị trí component; không đánh giá luồng sâu | 04/05 |
| Backend modular monolith | Java21/SpringBoot3.5.16/Security/DataJPA/Redis/WebSocket/Actuator | [backend/src/main/java/com/veiltalk/BackendApplication.java](<../../../backend/src/main/java/com/veiltalk/BackendApplication.java>) | auth, user, avatar, messaging, call, video, metrics; exception/config ở auth và package liên quan | PostgreSQL/Redis/MinIO; internal notify/webhook | Tìm package/class, không trace controller→service→DB | 03 |
| Signaling service độc lập | NodeCommonJS; ws/jsonwebtoken/redis/dotenv | [signaling/src/index.js](<../../../signaling/src/index.js>) | server.js, auth.js, revocationStore.js, rateLimiter.js, callNotifyClient.js | JWT/Redisrevocation; Backendinternalnotify | Entrypoint và filenames đã định vị; không nghiệm thu SDP/ICE | 02/07 |
| Motion Tracking browser | MediaPipeTasksVision0.10.35 khai báo | [frontend/src/lib/tracking/trackingPipeline.ts](<../../../frontend/src/lib/tracking/trackingPipeline.ts>) | cameraController, mediaPipeRuntime, handTrackingWorker, metrics, scheduler, raw schema/mapper | Camera; frontend/public/mediapipe/models và wasm | Không phải microserviceCV hoặc Pythonserver | 06 |
| Motion Solver browser | TypeScript, Three math | [frontend/src/lib/avatar-motion/avatarMotionProcessor.ts](<../../../frontend/src/lib/avatar-motion/avatarMotionProcessor.ts>) | arm/finger/gaze/torso/head/constraints/filters/replay/contact/collision | Raw tracking + immutable rig/profile; outputAvatarPosePacket | Chỉ phân vùng mã; chưa audit toán/quaternion/performance | 06 |
| Avatar Rendering browser | Three0.185/three-vrm3.5.5 khai báo | [frontend/src/lib/avatar-renderer/avatarRenderer.ts](<../../../frontend/src/lib/avatar-renderer/avatarRenderer.ts>) | modelLoader, modelCapability, renderedContactGeometry, avatarContactRig, collision/refinement/metrics | Posepacket + VRMassets + AvatarCanvas | Không xác minh skin/GPU/model license hay chất lượng render | 06 |
| Audio R&D | onnxruntime-web1.29.0 | [frontend/src/lib/audio-lipsync/](<../../../frontend/src/lib/audio-lipsync/>) | Qualification controller/worker/model descriptor; dev-assets candidates | DEV harness; localcandidate; notebook/modelcard | Dependency tồn tại không chứng minh productionmic/lip-sync | 06/07 |
| Realtime Messaging browser/backend | NativeWS+Redis Pub/Sub | [frontend/src/lib/ws/messagingWS.ts](<../../../frontend/src/lib/ws/messagingWS.ts>); backend/.../messaging/ | sessionregistry, heartbeat, typing, publisher, subscriber/config/health | RESTmessage persistence; Redis fanout; authenticatedUI | Hai WS mục đích khác nhau, không coi WS relay là WebRTC media | 05/07 |
| Database và migration | PostgreSQL16/Flyway | [backend/src/main/resources/db/migration/](<../../../backend/src/main/resources/db/migration/>) | V1initial; V2settings; V3cleanup; V4compensation; V5username; V6portraitsync; V7portraits | Backend entities/repositories | Định vị 7 SQL; chưa migrate/schema/ERD AS-IS | 03 |
| Redis | Redis7 trongCompose; JavaRedis+NodeRedis | [docker-compose.yml](<../../../docker-compose.yml>); backend/.../auth, messaging, video; [signaling/src/revocationStore.js](<../../../signaling/src/revocationStore.js>) | Blacklist, ratelimit, PubSub, uploadstate/lock theo tài liệu | Auth/messaging/video/signaling | Không mở dịch vụ/không đọc keys/dữ liệu thật | 03/07/08 |
| MinIO/video/portrait | S3-compatible; JavaMinIO8.5.17; ffprobe theo docs | [backend/src/main/java/com/veiltalk/video/](<../../../backend/src/main/java/com/veiltalk/video/>); [backend/src/main/java/com/veiltalk/avatar/](<../../../backend/src/main/java/com/veiltalk/avatar/>) | Multipartstorage, webhook, validator, cleanup; portraitstorage/imageprocessor | DB metadata/Redis upload state; directpresignedrequests | Không đọc object/credentials, không upload xóa file | 03/07/08 |
| Infrastructure/ops | DockerCompose, Nginx, TLS/syslog/logrotatetemplates | [docker-compose.yml](<../../../docker-compose.yml>); [docker-compose.production.yml](<../../../docker-compose.production.yml>); [docker-compose.logging.yml](<../../../docker-compose.logging.yml>) | backend/Dockerfile; signaling/Dockerfile; frontend/Dockerfile, nginx.conf; ops/nginx, logging, tls; infra/.gitkeep | Seven services; runtime env; TLSmaterials | Có template không đồng nghĩa production parse/health/publicnetwork PASS | 02/08 |
| Test và tooling | JUnit/Mockito, Vitest/happy-dom, node: test, Node harness, k6/PowerShell | [backend/src/test](<../../../backend/src/test>); frontend/src/**/*.test.*; `signaling/src/*.test.js`; [scripts/](<../../../scripts/>) | e2e, t04-api, t05-e2e, t06-seciurity, t07-kichban, t08-perfomace; frontend/scripts | Docker/test stack/model assets/media fixtures | Định vị và đọc tài liệu, không rerun suite | 08 |
| Documentation/research | Markdown/TXT/OOXML; JSON/log/XMLsidecars | [docs/](<../../../docs/>); [review and learn/](<../../../review and learn/>); [README.md](<../../../README.md>); `ops/*/README.md`; `scripts/*/*.md` | Requirements/architecture/API/UI/roadmaps; motion-review/performance/runbooks/_source | Git/version/source/artifact links | 125 tài liệu chính; đọc full 54, đọc chọn lọc 71 | 01 |
| Automation metadata | GitHubJavaModernize generatedhooks/assessment | [.github/modernize/](<../../../.github/modernize/>) | agent-hooks, assessment/reports .json/.log | .Không phải pipelineCIworkflows đã được xác minh | Không chạy hook; không tự là service business | 08 |

## Sơ đồ vị trí dự kiến, không phải sơ đồ AS-IS đã nghiệm thu

```mermaid
flowchart LR
  UI[frontend: React routes/API/WS] --> BE[backend: Spring feature packages]
  BE --> PG[(PostgreSQL/Flyway)]
  BE --> RD[(Redis)]
  BE --> MI[(MinIO)]
  SIG[signaling: Node ws] --> BE
  SIG --> RD
  UI --> TR[lib/tracking]
  TR --> MO[lib/avatar-motion]
  MO --> RE[lib/avatar-renderer]
  UI -. đường media cần audit Phase07 .-> RTC[WebRTC audio + pose theo thiết kế]
  OPS[Compose/Nginx/logging templates] --> BE
  OPS --> SIG
```

Đường dependency ứng viên từ import/manifest/tài liệu, nét đứt là thiết kế cần xác minh. Không dùng sơ đồ này chứng minh cuộc gọi hoặc storage đã vận hành.

## Route inventory sơ bộ

Nguồn [frontend/src/App.tsx:597](<../../../frontend/src/App.tsx#L597>): auth/welcome/onboarding; avatarsetup/customize/preview và edit flow; avatar/motion; home; videos; profile; DEVtracking/avatar-renderer/facial. `/search`redirectHomefinder,`/conversations/:id`redirectHomequery. `/videos/record`,`/calls/new`,`/calls/incoming`trỏ TaskPlaceholder(lines620–622). Đây chỉ là định vị tại entrypoint, không thẩm định logic bên trong route component hoặc tính toàn vẹn E2E.

## Migration inventory sơ bộ

| File migration hiện diện | Phạm vi theo tên để chuẩn bị đọc SQL |
| --- | --- |
| [backend/src/main/resources/db/migration/V1__initial_schema.sql](<../../../backend/src/main/resources/db/migration/V1__initial_schema.sql>) | V1  initial schema |
| [backend/src/main/resources/db/migration/V2__add_user_settings.sql](<../../../backend/src/main/resources/db/migration/V2__add_user_settings.sql>) | V2  add user settings |
| [backend/src/main/resources/db/migration/V3__video_cleanup_durability.sql](<../../../backend/src/main/resources/db/migration/V3__video_cleanup_durability.sql>) | V3  video cleanup durability |
| [backend/src/main/resources/db/migration/V4__allow_preinsert_multipart_cleanup.sql](<../../../backend/src/main/resources/db/migration/V4__allow_preinsert_multipart_cleanup.sql>) | V4  allow preinsert multipart cleanup |
| [backend/src/main/resources/db/migration/V5__add_usernames_and_search.sql](<../../../backend/src/main/resources/db/migration/V5__add_usernames_and_search.sql>) | V5  add usernames and search |
| [backend/src/main/resources/db/migration/V6__sync_avatar_portraits.sql](<../../../backend/src/main/resources/db/migration/V6__sync_avatar_portraits.sql>) | V6  sync avatar portraits |
| [backend/src/main/resources/db/migration/V7__add_avatar_portraits.sql](<../../../backend/src/main/resources/db/migration/V7__add_avatar_portraits.sql>) | V7  add avatar portraits |

Chưa kiểm schema/constraint/entity/FK/index hoặc chạy Flyway; không vẽ ERD thực tế ở Phase 01.Không suy 7 file thành 7 migration đã áp trên DB hiện tại.

## File phụ trợ và loại trừ

Bản quét đếm file theo nhóm top-level(kể cả ignored local asset/report, trừ dependency/build/cache):

| Top-level | Số file trong bản quét |
| --- | --- |
| .env | 1 |
| .env.example | 1 |
| .gitattributes | 1 |
| .github | 14 |
| .gitignore | 1 |
| .vscode | 1 |
| Makefile | 1 |
| README.md | 1 |
| backend | 244 |
| backend.zip | 1 |
| docker-compose.logging.yml | 1 |
| docker-compose.production.yml | 1 |
| docker-compose.yml | 1 |
| docs | 97 |
| frontend | 464 |
| infra | 1 |
| ops | 8 |
| review and learn | 2 |
| scripts | 318 |
| signaling | 14 |

Loại trừ `.git/`, mọi`node_modules/target/dist/build/.venv/__pycache__/.cache/coverage/playwright-report/test-results`và`.tts_runtime`. Ảnh/VRM/ONNX/WASM/TASK, zip và TLS không được mở đánh giá nội dung binary. Có 20 VRM local ở public, đếm file tồn tại**không xác nhận 20 model có quyền/đạt rig/chạy được**. Không đọc giá trị`.env`, token, private key hay dữ liệu DB/Redis/MinIO. `.github/modernize`khác`.github/workflows`; chưa tìm thấy workflow file trong bản quét.

## Phạm vi chuẩn bị cho Phase 02–10

| Pha | Module/đường dẫn phải audit | Câu hỏi/evidence cần lấy |
| --- | --- | --- |
| 02 | App/main/imports; BackendApplication/package graph; signaling/index; Compose/ops | AS-IStrustboundaries/dependency/datapath; soSAD; không chỉ sơ đồ thiết kế |
| 03 | backend/src/main; db/migration; src/test; DBtestisolated | Controller→service→repository→DB→response; auth/transaction/constraint; migrationfresh+upgrade |
| 04 | frontend/src/App; components; lib/api, store, auth, theme, ws | Mỗi route/UI/realvsmock/loading/error/empty/session; không coi component tồn tại là hoạt động |
| 05 | APIcontrollers/DTO+FEendpointwrappers/callsites; 04_API | Method/path/schema/auth/status; trace2-accountjourney; portraitcontractvsoldJSON |
| 06 | lib/tracking, avatar-motion, avatar-renderer; models; frontend/scripts; motion-review | Raw→solve→packet→finalskin; coordinate/clock/ownership; occlusion/contactlimits; manualmulti-model gate |
| 07 | signaling/src; backend/call, messaging, video; FEws/media/callroutes | SDP/ICE/audio/DataChannel/remote/lifecycle/TURN; recordcanvas+micvsreplay; 2devices |
| 08 | scripts/T04–T08; ops; Docker; auth/security; manifests/locks | Reproducibletests/classifications; TLS/secrets/retention; controlledbenchmark; không tiêm mất DB thật |
| 09 | 09taskIDs, 11AR/F, 13weeks, M tasks; reqIDregistry | Mỗi item code/runtimeevidence, status và gaps; chỉ tính%khi đủ baseline/evidence |
| 10 | Kết quả 02–09+decisionsD01–D08 | Remainingtasks/criticalpath7/14/30 ngày, effort thực tế, thesiscontribution/limitations |

Phạm vi 10 pha đề xuất này do audit phân rã từ mục đích người dùng; người dùng chưa cung cấp tên chính thức của 9 pha sau. Không tự khởi chạy Phase 02.

## Cập nhật Phase 01B — contract cần kiểm tra về sau

Không mở rộng audit source trong lượt này. Các entrypoint/routes/migration/manifest phía trên là quan sát cấu trúc từ checkpoint Phase 01 trên cùng HEAD; Phase 01B đọc tài liệu hệ thống và bổ sung câu hỏi kiểm code sau. Không chuyển phase hoặc nghiệm thu API/runtime.

| Vị trí ứng viên từ checkpoint | Contract cần đối chiếu | Nguồn và vấn đề |
| --- | --- | --- |
| frontend/src/App.tsx, lib/api, lib/store, lib/ws | Session restore/stale response, username DTO, Home finder, call/record placeholder và incoming subscription. | ACB01/06/08/11; C06/C07/C12/C23; [docs/06_CODEBASE_GUIDE.md L658](<../../06_CODEBASE_GUIDE.md#L658>); [docs/06_CODEBASE_GUIDE.md L730](<../../06_CODEBASE_GUIDE.md#L730>) |
| backend auth/user + Flyway | Logout/refresh linearization, global delete watermark, active filters, username nullable/index reservation, expired refresh query. | ACB03/06/07/08; C10/C25/C26; [docs/03_DATABASE.md L232](<../../03_DATABASE.md#L232>); [docs/04_API.md L221](<../../04_API.md#L221>) |
| backend avatar + frontend avatar APIs | JSON PUT so multipart portrait/revision; catalog ownership/404; avatar_url policy và asset release license. | ACB09; C19/C33; [docs/04_API.md L399](<../../04_API.md#L399>) |
| backend messaging + Redis + signaling/src | After-commit/history recovery, multi-session leases không là presence; role/call_id/busy/lastsocket/notify auth. | ACB04/10–13; C13/C23/C27; [docs/04_API.md L934](<../../04_API.md#L934>); [docs/04_API.md L986](<../../04_API.md#L986>) |
| backend video + Redis + MinIO | Actual quota reserve, ListParts/ETag/pointer, finalize-before-webhook, media validation/reconciliation, cleanup durable. | ACB05/14; C14/C31/C34; [docs/04_API.md L668](<../../04_API.md#L668>); [docs/04_API.md L734](<../../04_API.md#L734>) |
| frontend tracking/avatar-motion/avatar-renderer | Temporal ownership, generation/stale model load, neutral epoch, raw shoulder position exception, metric marker. | REQ-R-095/096; C28/C35; [docs/02_SYSTEM_ARCHITECTURE.md L126](<../../02_SYSTEM_ARCHITECTURE.md#L126>); [docs/02_SYSTEM_ARCHITECTURE.md L186](<../../02_SYSTEM_ARCHITECTURE.md#L186>) |
| Compose/Dockerfiles/ops/nginx/logging | Root route vs /api, SPA/videos collision, private internal paths, secret env names, public MinIO signed URL, health and backup restore. | ACB15/16; C21/C38; [docs/08_DEPLOYMENT_AND_OPERATIONS.md L337](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L337>) |

Xem [06 architecture contract](06_ARCHITECTURE_CONTRACT_BASELINE.md). Bản trước giữ nguyên tại [_history/phase01-before-01b/04_REPOSITORY_MAP.md](./_history/phase01-before-01b/04_REPOSITORY_MAP.md). Độ phủ tài liệu hiện54/71; logic source vẫn NOT_ASSESSED.
