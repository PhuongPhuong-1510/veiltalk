# 05 — Phase 01B: khảo sát tài liệu hệ thống

Ngày 11/12/2026, Asia/Bangkok. Phase 01B; branch `main`, HEAD `40cf251d0321b0fdd99c055217e3f10936450f72`. Đây là phân tích tài liệu, chưa nghiệm thu source code hoặc runtime.

Đã đọc tuần tự toàn văn chữ 12 tài liệu theo bốn nhóm ba file; không dùng heading scan để đánh dấu FULL_TEXT. Các dẫn L là dòng Markdown; ¶ là thứ tự paragraph OOXML trong `word/document.xml`, gồm paragraph trong bảng, không phải trang Word.

Nhãn chứng cứ: **SRS** = yêu cầu trong SRS Draft; **OWNER_RECORDED** = tài liệu ghi một quyết định cụ thể của chủ dự án, chưa đối chiếu biên bản ngoài repo; **DESIGN** = đặc tả/ADR dự kiến; **PROPOSED** = còn review; **HISTORICAL** = kết quả hoặc trạng thái ở lần ghi trước; **CODE_UNVERIFIED** = phải kiểm mã/runtime sau. Không có nguồn nào được chọn làm chân lý duy nhất.

| Nhóm checkpoint | Tài liệu | Đọc hết | FULL_TEXT / PARTIAL sau nhóm |
| --- | --- | --- | --- |
| 1 | 02, 03, 04 | L1–603; L1–522; L1–1006 | 45 / 80 |
| 2 | 05, 06, 07 | L1–507; L1–1241; L1–517 | 48 / 77 |
| 3 | 08, 10, User Search V2 | L1–356; L1–178; L1–650 | 51 / 74 |
| 4 | Word SAD, UIUX, TaskList | ¶1–575; ¶1–763; ¶1–629 | 54 / 71 |

## 1. System Architecture

[docs/02_SYSTEM_ARCHITECTURE.md](<../../02_SYSTEM_ARCHITECTURE.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/02_SYSTEM_ARCHITECTURE.md L25](<../../02_SYSTEM_ARCHITECTURE.md#L25>); [docs/02_SYSTEM_ARCHITECTURE.md L126](<../../02_SYSTEM_ARCHITECTURE.md#L126>); [docs/02_SYSTEM_ARCHITECTURE.md L147](<../../02_SYSTEM_ARCHITECTURE.md#L147>); [docs/02_SYSTEM_ARCHITECTURE.md L180](<../../02_SYSTEM_ARCHITECTURE.md#L180>); [docs/02_SYSTEM_ARCHITECTURE.md L261](<../../02_SYSTEM_ARCHITECTURE.md#L261>); [docs/02_SYSTEM_ARCHITECTURE.md L293](<../../02_SYSTEM_ARCHITECTURE.md#L293>); [docs/02_SYSTEM_ARCHITECTURE.md L324](<../../02_SYSTEM_ARCHITECTURE.md#L324>); [docs/02_SYSTEM_ARCHITECTURE.md L403](<../../02_SYSTEM_ARCHITECTURE.md#L403>); [docs/02_SYSTEM_ARCHITECTURE.md L498](<../../02_SYSTEM_ARCHITECTURE.md#L498>); [docs/02_SYSTEM_ARCHITECTURE.md L513](<../../02_SYSTEM_ARCHITECTURE.md#L513>); [docs/02_SYSTEM_ARCHITECTURE.md L568](<../../02_SYSTEM_ARCHITECTURE.md#L568>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026 (L11–17); phần bổ sung motion không tăng version. |
| Mục đích và phạm vi | SAD cho MVP client-heavy: browser, signaling, backend, DB, storage và STUN/TURN; không đặc tả chi tiết từng endpoint/schema (L25–41). |
| Chức năng | Tracking local, avatar local/remote, chat offline/idempotent, auth/refresh/logout, email opt-in và thiết lập cuộc gọi (L118–385). Các cập nhật AR3/AR4/F1–F5 là thiết kế và lời ghi implementation, không mặc nhiên thêm vào SRS. |
| Phi chức năng | Privacy, <100 ms, ≥24 FPS, reconnect <5 s; SLO p95 <150 ms, 5xx ≤1%, uptime demo ≥95%, recovery <30 phút và call success ≥90% (L45–65, L399–423). |
| Ràng buộc kỹ thuật | Webcam đơn; raw frame/landmark/matrix local-only; audio track + DataChannel; V1/V2 dispatch, parent-local/rest-relative, một temporal owner; không đưa DEV diagnostics vào wire (L126–170, L186–245). |
| Tiêu chí nghiệm thu | Retarget có nine presets và manual gate riêng; lỗi xoắn webcam còn mở dù regression xanh (L186–229). SLO cần điều kiện/mẫu số/clock đã khóa, chưa có phép đo mới (L403–423). |
| Dependency | SRS v1.0, DDD/ADD; MediaPipe→processor→renderer; caller→signaling→internal notify→messaging của callee; Postgres/Redis/MinIO/TURN (L35–41, L324–343). P4-T15 giữ mixed-peer negotiation. |
| Quyết định và mức xác nhận | ADR01 audio+pose; ADR02 on-device; ADR03 Three.js; ADR04 modular monolith; ADR05 PostgreSQL (L558–600). Đây là ADR được ghi trong tài liệu Draft, chưa có chữ ký phê duyệt toàn bộ SAD. |
| Mâu thuẫn | C06/C09/C12/C13/C14/C23; C27 server push backlog; C28 position exception; C30 sai mã NFR-13 ở ADR; C38 tiền tố /api. Bản Word thiếu toàn bộ các bổ sung motion/internal notify. |
| Lỗi thời/thay thế có bằng chứng | L41 còn nói API chưa soạn dù ADD tồn tại. L251 “chỉ relay” và L531 “stateless” không phản ánh session Map/notify/revocation được mô tả ở L261 và API. Đoạn cookie L498/L513 bị chồng sửa, không dùng làm quyết định bảo mật duy nhất. |
| Nội dung còn thiếu | Wire schema/rate/backpressure/clock mapping đã khóa; active-call signaling policy; protocol đo media E2E; scope admin access log; version cho từng amendment. |
| Kiểm code trong phase sau | Sau Phase 01: kiểm processor→packet→renderer, peer version; session reserve/late offer/last socket; filter+revocation; DB commit→Redis; gọi thật qua TURN. Không thực hiện trong lượt này. |

## 2. Database Design

[docs/03_DATABASE.md](<../../03_DATABASE.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/03_DATABASE.md L45](<../../03_DATABASE.md#L45>); [docs/03_DATABASE.md L69](<../../03_DATABASE.md#L69>); [docs/03_DATABASE.md L124](<../../03_DATABASE.md#L124>); [docs/03_DATABASE.md L131](<../../03_DATABASE.md#L131>); [docs/03_DATABASE.md L161](<../../03_DATABASE.md#L161>); [docs/03_DATABASE.md L190](<../../03_DATABASE.md#L190>); [docs/03_DATABASE.md L192](<../../03_DATABASE.md#L192>); [docs/03_DATABASE.md L232](<../../03_DATABASE.md#L232>); [docs/03_DATABASE.md L236](<../../03_DATABASE.md#L236>); [docs/03_DATABASE.md L407](<../../03_DATABASE.md#L407>); [docs/03_DATABASE.md L428](<../../03_DATABASE.md#L428>); [docs/03_DATABASE.md L475](<../../03_DATABASE.md#L475>); [docs/03_DATABASE.md L487](<../../03_DATABASE.md#L487>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026 (L13–17); nội dung đã mở rộng V2/V3. |
| Mục đích và phạm vi | Schema PostgreSQL MVP và quy ước Redis, ERD dạng chữ, SQL khởi tạo, index và DD01–04 (L25–41). |
| Chức năng | users/settings, avatar 0..1/user, unique conversation pair, messages/status/idempotency, videos và cleanup jobs, refresh hash (L55–65, L79–232). |
| Phi chức năng | UTF-8/UTC, UUID, soft-delete, FK RESTRICT, JSONB validation ở application, timestamp ±5 phút, index theo query (L45–75, L487–519). |
| Ràng buộc kỹ thuật | V1 bất biến khi đã migrate; V2 settings; V3 upload_id + durable cleanup; không coi “schema đầy đủ” V1 là schema HEAD hiện nay (L285–473). |
| Tiêu chí nghiệm thu | Email active unique; pair A/B chỉ một; messages cursor timestamp+id; cleanup NoSuchUpload coi thành công, backoff 60s tối đa 10 lần rồi FAILED_PERMANENT (L137–161, L192–212). |
| Dependency | P1-T01–T06; REQ-N-044/045/046; user/avatar/message/video/refresh services. API phụ thuộc schema; durable cleanup phụ thuộc videos FK và MinIO operation. |
| Quyết định và mức xác nhận | DD01 UUID, DD02 JSONB, DD03 soft-delete, DD04 client_timestamp (L487–519). Chưa có chứng cứ owner chốt toàn bộ thiết kế. |
| Mâu thuẫn | C10 purge sau/trong 30 ngày; C13 Redis keys; C14 quota; C26 index NOW; C29 tạo conversation lazy. SQL có ngoại lệ cho tuyên bố “mọi bảng có updated_at/deleted_at”: refresh_tokens/avatar_profiles không đồng nhất (L69–75, L104–116, L214–232). |
| Lỗi thời/thay thế có bằng chứng | Không mô tả V4–V7 đã được định vị trong checkpoint 04. L236 hứa ERD PNG riêng nhưng bản đồ repo chưa xác định asset đó. “Không có trigger phức tạp” L75 vẫn cho phép trigger timestamp đơn giản, không coi đây là mâu thuẫn. |
| Nội dung còn thiếu | Schema username/portrait hiện hành; policy dữ liệu hội thoại của bên còn lại, purge/backup/order FK; mapping Redis lock/session keys đầy đủ; xử lý job vĩnh viễn thất bại. |
| Kiểm code trong phase sau | Kiểm migration fresh/upgrade, entity enum converter, active filters, index query plans, quota lock ordering, job FK/retention; không chạy SQL hay kiểm DB thực ở Phase 01B. |

## 3. API Design

[docs/04_API.md](<../../04_API.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/04_API.md L31](<../../04_API.md#L31>); [docs/04_API.md L65](<../../04_API.md#L65>); [docs/04_API.md L130](<../../04_API.md#L130>); [docs/04_API.md L143](<../../04_API.md#L143>); [docs/04_API.md L221](<../../04_API.md#L221>); [docs/04_API.md L301](<../../04_API.md#L301>); [docs/04_API.md L359](<../../04_API.md#L359>); [docs/04_API.md L399](<../../04_API.md#L399>); [docs/04_API.md L441](<../../04_API.md#L441>); [docs/04_API.md L504](<../../04_API.md#L504>); [docs/04_API.md L668](<../../04_API.md#L668>); [docs/04_API.md L716](<../../04_API.md#L716>); [docs/04_API.md L851](<../../04_API.md#L851>); [docs/04_API.md L945](<../../04_API.md#L945>); [docs/04_API.md L986](<../../04_API.md#L986>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026 (L13–17); username và media validation là các amendment trong cùng file. |
| Mục đích và phạm vi | Đặc tả REST, lỗi, authorization và hai WS; inventory tài liệu gồm 32 method/path REST phân biệt, không phải inventory source (L65–126 và mục chi tiết). |
| Chức năng | Auth 4; user/settings/email+username 7; avatar 4; conversation/message 6; videos 8+webhook 1; metrics 1; internal notify 1. Tổng 32, xem báo cáo 06. |
| Phi chức năng | Strict JSON/controls/encoding, error envelope, CORS/HSTS, ownership, rate limit, UTC/cursor, after-commit và best-effort Redis (L31–55, L813–845, L934–943). |
| Ràng buộc kỹ thuật | Base không /api. Access 900s/refresh 7 ngày. Browser WS token query, messaging 401 trước upgrade/signaling 4001 sau upgrade. Video binary đi trực tiếp MinIO, backend điều phối metadata (L33–43, L587–589, L861–870, L953–956). |
| Tiêu chí nghiệm thu | 32 row contract ở 06 lưu request/response/auth/error/idempotency/concurrency. Finalize commit processing trước Complete, actual-byte quota ready+processing, HEAD + ffprobe reconcile; webhook batch validate trước update, terminal no-op (L668–741). |
| Dependency | DDD, SAD, SRS; P2-T01–T26/P3-T04; Redis transaction/lock/session; MinIO ListParts/HEAD/ffprobe; frontend REST wrappers và cả hai WS. |
| Quyết định và mức xác nhận | Explicit per-endpoint rules có thể làm rõ câu tổng quát nhưng chưa có decision record chọn phiên bản phát hành. Shared secret không HMAC; credential khác network isolation (L716–741, L986–1003). |
| Mâu thuẫn | C06/C10/C12/C13/C14/C19/C23/C25/C26; C27/C29/C31/C32/C38. Register thêm username nhưng response mẫu chưa có; PUT user còn avatar_url khác lời báo cáo portrait hiện hành (plan 17/11 L117). |
| Lỗi thời/thay thế có bằng chứng | Overview thiếu catalog, username search, internal notify. L130 nói cả nhóm auth không cần Authorization, trái logout L228–242. L968 “bỏ qua thiếu target” không đồng bộ call_id/error mới L970. L951 disconnect ICE-connected chưa hòa giải với active session. |
| Nội dung còn thiếu | Canonical response DTO username/portrait; phần errors/response body chưa nêu ở nhiều endpoint; quyền GET avatar người khác có thực thi “call context” không; expiry part1 renewal/resume client; call role authorization; delete mọi state và physical purge. |
| Kiểm code trong phase sau | Trace controller/DTO/FE wrapper so với 32+alternative portrait; auth/logout race, subscriptions, retries, media browser thật; không suy prose “đã triển khai” thành source verified. |

## 4. UI/UX Design

[docs/05_UI_UX.md](<../../05_UI_UX.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/05_UI_UX.md L57](<../../05_UI_UX.md#L57>); [docs/05_UI_UX.md L101](<../../05_UI_UX.md#L101>); [docs/05_UI_UX.md L222](<../../05_UI_UX.md#L222>); [docs/05_UI_UX.md L230](<../../05_UI_UX.md#L230>); [docs/05_UI_UX.md L272](<../../05_UI_UX.md#L272>); [docs/05_UI_UX.md L288](<../../05_UI_UX.md#L288>); [docs/05_UI_UX.md L326](<../../05_UI_UX.md#L326>); [docs/05_UI_UX.md L356](<../../05_UI_UX.md#L356>); [docs/05_UI_UX.md L365](<../../05_UI_UX.md#L365>); [docs/05_UI_UX.md L385](<../../05_UI_UX.md#L385>); [docs/05_UI_UX.md L405](<../../05_UI_UX.md#L405>); [docs/05_UI_UX.md L430](<../../05_UI_UX.md#L430>); [docs/05_UI_UX.md L453](<../../05_UI_UX.md#L453>); [docs/05_UI_UX.md L486](<../../05_UI_UX.md#L486>); [docs/05_UI_UX.md L504](<../../05_UI_UX.md#L504>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026; có Kokoro P4-T04/T06/T07/T08 được tài liệu ghi chủ dự án duyệt (L57–59, L272–290, L326–328). |
| Mục đích và phạm vi | Design system, component, SCR01–21, user flow và responsive/accessibility; không phải bằng chứng mọi màn hình đã có (L25–53, L232–256). |
| Chức năng | Onboarding/auth/username consent, avatar setup, conversation-first Home, email/username search, chat/status/typing, call controls, standalone recording/library/resume, profile/delete (L260–474). |
| Phi chức năng | Semantic token, dark/light/system server-side, contrast 4.5:1 text/3:1 large, focus2px, touch44px, aria-label/live, rem và reduced-motion (L55–162, L476–504). |
| Ràng buộc kỹ thuật | Home chỉ preview tĩnh, không N+1 avatar/VRM mỗi row; không badge số/presence khi API thiếu; record không trong call control; tracking toggle không được gắn nhãn Camera (L220–230, L365–383). |
| Tiêu chí nghiệm thu | Loading/error/empty/offline/pagination giữ list cũ; local hide id+updated_at tự hiện khi mới; email submit, username debounce350ms/top10/history5; call timeout30s+3s; camera denied vẫn idle (L356–430). |
| Dependency | P4-T04–T24; REQ-F-001–005/011–017/028–034/042–047; catalog, REST+WS, preview asset, device permissions. |
| Quyết định và mức xác nhận | Kokoro/Welcome/layout có lời ghi owner approval cụ thể; không mở rộng approval đó sang quota/resume/username SLO. Grid mới 3 cột desktop/2 mobile và static card thay mô tả Word animated. |
| Mâu thuẫn | C04/C06/C08/C11/C13/C19; C33 Kokoro/Word; C37 429 input. Flow L453 vẫn Splash→Onboarding dù Welcome đã thêm; font Outfit ở các screen còn lệch Manrope L101. |
| Lỗi thời/thay thế có bằng chứng | L405 “ADD chưa typing” đã bị API L904–913 vượt qua; L504 “cần thêm theme” đã có API L279–292. Đây là lỗi đồng bộ tài liệu có bằng chứng, không là thiếu code. |
| Nội dung còn thiếu | Record screen không có SCR-ID riêng; SCR19/20/21 chỉ mô tả ít; microphone/unplug/mobile media support, privacy/terms destinations, cross-device hide; empty copy cho username chưa sửa email. |
| Kiểm code trong phase sau | Kiểm routes/guards, Home finder thay screen riêng, semantics accessibility/visual theme, stale result/pagination, call/record wiring; không xem Figma hoặc render UI ở lượt này. |

## 5. Codebase Guide

[docs/06_CODEBASE_GUIDE.md](<../../06_CODEBASE_GUIDE.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/06_CODEBASE_GUIDE.md L3](<../../06_CODEBASE_GUIDE.md#L3>); [docs/06_CODEBASE_GUIDE.md L24](<../../06_CODEBASE_GUIDE.md#L24>); [docs/06_CODEBASE_GUIDE.md L276](<../../06_CODEBASE_GUIDE.md#L276>); [docs/06_CODEBASE_GUIDE.md L379](<../../06_CODEBASE_GUIDE.md#L379>); [docs/06_CODEBASE_GUIDE.md L414](<../../06_CODEBASE_GUIDE.md#L414>); [docs/06_CODEBASE_GUIDE.md L481](<../../06_CODEBASE_GUIDE.md#L481>); [docs/06_CODEBASE_GUIDE.md L599](<../../06_CODEBASE_GUIDE.md#L599>); [docs/06_CODEBASE_GUIDE.md L658](<../../06_CODEBASE_GUIDE.md#L658>); [docs/06_CODEBASE_GUIDE.md L681](<../../06_CODEBASE_GUIDE.md#L681>); [docs/06_CODEBASE_GUIDE.md L730](<../../06_CODEBASE_GUIDE.md#L730>); [docs/06_CODEBASE_GUIDE.md L774](<../../06_CODEBASE_GUIDE.md#L774>); [docs/06_CODEBASE_GUIDE.md L856](<../../06_CODEBASE_GUIDE.md#L856>); [docs/06_CODEBASE_GUIDE.md L918](<../../06_CODEBASE_GUIDE.md#L918>); [docs/06_CODEBASE_GUIDE.md L1129](<../../06_CODEBASE_GUIDE.md#L1129>); [docs/06_CODEBASE_GUIDE.md L1146](<../../06_CODEBASE_GUIDE.md#L1146>); [docs/06_CODEBASE_GUIDE.md L1213](<../../06_CODEBASE_GUIDE.md#L1213>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | Không version chính thức. Header P4-T10 IN PROGRESS; last Git 9df5c8e 16/09/2026 theo inventory, không coi header là current HEAD (L1–7). |
| Mục đích và phạm vi | Bản đồ đường dẫn và nhật ký triển khai từ P0 tới AR4; lịch sử các lần test/acceptance, không là executable contract (L9–75). |
| Chức năng | Mô tả auth/settings/search/avatar/messaging/video/metrics/signaling/frontend services và motion; nhiều chi tiết dùng để truy vết, không tự tạo thêm feature (L77–612). |
| Phi chức năng | JWT HS256 claims, after-commit, best-effort Pub/Sub, per-session cleanup, generation/lifecycle, privacy, no-leak gate (L276–288, L379–439, L821–854). |
| Ràng buộc kỹ thuật | Access memory, refresh sessionStorage+memory, không localStorage; singleton WS, backoff jitter tới 30 s/10 lần; loop renderer độc lập và latest pose, model capability (L705–854). |
| Tiêu chí nghiệm thu | Các con số 8/43/220/723… PASS là lịch sử có phạm vi khác nhau. Model reload 10/background evidence còn thiếu; frozen pose correctness không chứng minh webcam ổn định (L856–910, L1018–1065). |
| Dependency | Source paths được ghi trong guide; tài liệu acceptance/AR/F được dẫn; REQ-N-043/044/057, REQ-R-080/095/096. Chỉ định vị code để đọc ở phase sau. |
| Quyết định và mức xác nhận | Guide ghi owner nghiệm thu twist 01/08 (L875–881, L1162–1163) nhưng còn đoạn fail/pending khác; cần phân biệt owner claim với verification follow-up. |
| Mâu thuẫn | C06 username L681–682; C07 placeholder L658–662; C12/C13/C16/C17/C21/C28. Các đoạn twist ±75°/hold200ms/re-anchor mỗi epoch L1146–1161 khác SAD L126 đã cập nhật ±90°/80+180ms/preserve neutral. |
| Lỗi thời/thay thế có bằng chứng | L595–597 gọi dependency “mới cài, chưa tích hợp” trong khi chính file mô tả tích hợp; L902–910 còn bảo chưa làm palm/loss; L918 khẳng định rig/solver đã đúng từ preset không đủ loại trừ runtime issues ở SAD L218–220. Không dùng các nhận định tuyệt đối này để đóng bug. |
| Nội dung còn thiếu | Các mục “Lớp WebRTC”, “Các màn hình”, “Luồng dữ liệu chính” chưa hoàn thiện (L1129, L1213–1217); thiếu V5–V7, username/portrait và source state hiện hành; tham chiếu AGENTS chưa tìm thấy ở checkpoint. |
| Kiểm code trong phase sau | Dùng map làm danh sách ứng viên, kiểm tồn tại/behavior ở pha sau; trace đăng ký username, portrait save, token/WS, motion epochs/profile ownership. Không mở sâu các class chỉ vì guide nói PASS. |

## 6. Development & Testing

[docs/07_DEVELOPMENT_AND_TESTING.md](<../../07_DEVELOPMENT_AND_TESTING.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/07_DEVELOPMENT_AND_TESTING.md L21](<../../07_DEVELOPMENT_AND_TESTING.md#L21>); [docs/07_DEVELOPMENT_AND_TESTING.md L27](<../../07_DEVELOPMENT_AND_TESTING.md#L27>); [docs/07_DEVELOPMENT_AND_TESTING.md L45](<../../07_DEVELOPMENT_AND_TESTING.md#L45>); [docs/07_DEVELOPMENT_AND_TESTING.md L110](<../../07_DEVELOPMENT_AND_TESTING.md#L110>); [docs/07_DEVELOPMENT_AND_TESTING.md L126](<../../07_DEVELOPMENT_AND_TESTING.md#L126>); [docs/07_DEVELOPMENT_AND_TESTING.md L185](<../../07_DEVELOPMENT_AND_TESTING.md#L185>); [docs/07_DEVELOPMENT_AND_TESTING.md L206](<../../07_DEVELOPMENT_AND_TESTING.md#L206>); [docs/07_DEVELOPMENT_AND_TESTING.md L226](<../../07_DEVELOPMENT_AND_TESTING.md#L226>); [docs/07_DEVELOPMENT_AND_TESTING.md L238](<../../07_DEVELOPMENT_AND_TESTING.md#L238>); [docs/07_DEVELOPMENT_AND_TESTING.md L240](<../../07_DEVELOPMENT_AND_TESTING.md#L240>); [docs/07_DEVELOPMENT_AND_TESTING.md L273](<../../07_DEVELOPMENT_AND_TESTING.md#L273>); [docs/07_DEVELOPMENT_AND_TESTING.md L358](<../../07_DEVELOPMENT_AND_TESTING.md#L358>); [docs/07_DEVELOPMENT_AND_TESTING.md L407](<../../07_DEVELOPMENT_AND_TESTING.md#L407>); [docs/07_DEVELOPMENT_AND_TESTING.md L437](<../../07_DEVELOPMENT_AND_TESTING.md#L437>); [docs/07_DEVELOPMENT_AND_TESTING.md L462](<../../07_DEVELOPMENT_AND_TESTING.md#L462>); [docs/07_DEVELOPMENT_AND_TESTING.md L490](<../../07_DEVELOPMENT_AND_TESTING.md#L490>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0, 21/06/2026 (L13), cộng các gate P4/AR3/AR4 tới 16/09. |
| Mục đích và phạm vi | Test strategy, môi trường tham chiếu, TC01–69, ma trận FR và protocol retarget/motion (L17–50, L120–264, L266–514). |
| Chức năng | TC auth/avatar/search/conversations/videos, ownership/security; WS heartbeat/typing/status; camera/network/ICE restore (L122–238). |
| Phi chức năng | High-priority TC tất cả PASS, medium ≥90%, Critical=0; avg tracking<100/p95<150, FPSavg≥24/min≥20, setup<5s 90%/10 lần; manual/lifecycle không thay bằng unit (L110–118, L226–238, L358–363). |
| Ràng buộc kỹ thuật | Reference i5 gen10+, 8GB, 720p30,≥200lux, 50–80cm. UI automation/load>50/mobile ngoài testplan gốc; khác roadmap sau. Windows local phải override host, không sửa env secret (L27, L45–108). |
| Tiêu chí nghiệm thu | TC01–69 unique; manual B1–B8 hai side/ba VRM; AR3 E1–12; AR4 U1–13/U6A, VS-U1–16/TL-U1–17; gate p95 audio≤25ms và mọi FPS≥24 (L437–514). |
| Dependency | API/DDD/SAD/SRS; P5-T01–T06/P6-T01–T05; real browser/VRM/device/MinIO; REQ-N-060–063/070. TC69 opt-in skip không tính PASS. |
| Quyết định và mức xác nhận | L273 ghi owner accepted Phase 3B; L435 vẫn gate FAIL. Giữ trạng thái từng evidence, không chốt task DONE hoặc bác owner acceptance. |
| Mâu thuẫn | C08/C09/C16/C24; C30 sai FR05/06, FR09 TC51 không có assertion lost; C31 TC58 luôn failed; TC01 chưa username. Ma trận FR thiếu truy vết trực tiếp FR07/08/15/21. |
| Lỗi thời/thay thế có bằng chứng | TC58 cũ chưa có HEAD+media reconcile; annotation tools Testcontainers/jest không chứng minh dependency đã dùng. Mô tả bằng chữ không chứng minh assertion trong test source tồn tại. |
| Nội dung còn thiếu | Priority không có cột trên TC nên không tính được gate High/Medium trực tiếp; chưa đầy đủ profile PUT, username suite, portrait, media hợp lệ; không có kết quả chạy mới. |
| Kiểm code trong phase sau | Sau audit tài liệu: so assertion/fixtures/harness với từng contract, real-vs-mock/skip; reproducible run ID/SHA; camera/media evidence riêng. Không thực thi snippets hoặc test trong lượt này. |

## 7. Deployment & Operations

[docs/08_DEPLOYMENT_AND_OPERATIONS.md](<../../08_DEPLOYMENT_AND_OPERATIONS.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/08_DEPLOYMENT_AND_OPERATIONS.md L13](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L13>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L23](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L23>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L35](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L35>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L47](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L47>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L59](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L59>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L110](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L110>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L130](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L130>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L136](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L136>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L163](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L163>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L217](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L217>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L225](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L225>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L251](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L251>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L282](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L282>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L305](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L305>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L327](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L327>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L337](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L337>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0, 21/06/2026 (L13); asset verification 27/07/2026 ở L256–303. |
| Mục đích và phạm vi | Yêu cầu môi trường, env/Compose, bootstrap MinIO, assets, health và troubleshooting (L17–51, L191–355). |
| Chức năng | Khởi động 7 service, Flyway khi BE start, MinIO Complete notification/shared secret, health DB/Redis/signaling (L163–235, L305–318). |
| Phi chức năng | Docker24+/Compose2.20+, RAM4GB khuyên 8/CPU2vCPU/disk20GB; secret không commit, CORS allowlist, WSS/query redaction, model redistribution/provenance (L23–35, L124–147, L251–303). |
| Ràng buộc kỹ thuật | Maven host localhost, Compose hostnames postgres/redis; forwarded IP chỉ proxy tin cậy, Nginx overwrite header; không Docker init/baseline DB mới (L59–68, L140–147, L183–219). |
| Tiêu chí nghiệm thu | Health expected UP, notification event chính xác và auth Bearer secret thuần; asset URL trả file thật không index.html, model replacement qua nine presets/lifecycle (L225–235, L279–303). Checklist tick là hạng mục, không tự là log deploy PASS. |
| Dependency | P0-T02/T06/T07, P1-T01, P2-T19/T23/T26; Postgres/Redis/MinIO/nginx/TLS, secret store ngoài Git và static assets có quyền. |
| Quyết định và mức xác nhận | MVP public health chỉ status; harden production là đề xuất. DEV reference VRM bị cấm redistribute theo metadata được tài liệu ghi, chưa xác minh license độc lập (L282–318). |
| Mâu thuẫn | C21 paths/infra, C31 timeout, C38 /api checklist. Table L173 nói signaling chỉ cần JWT không dependency runtime, trái API notify+Redis revocation. L136 dùng JWT_SECRET, L130 SIGNALING_JWT_SECRET và guide entrypoint tên khác. |
| Lỗi thời/thay thế có bằng chứng | infra/minio và docker-compose.dev.yml L47–50 chưa được tìm trong checkpoint map; RAM2.5GB SAD chỉ bốn service khác deployment4GB cho stack lớn hơn, không tự gộp thành xung đột cùng workload. |
| Nội dung còn thiếu | Production DNS/cert/MinIO public signed endpoint/CORS ETag, restore/rollback/retention, internal notify secret và phần lớn mới auth/WS/upload env. ops templates tồn tại nhưng deploy chưa chứng minh. |
| Kiểm code trong phase sau | Kiểm Compose/YAML/Nginx routes/secret wiring/private ports, asset release image, public vs internal signed URL, backup restore trong môi trường tách biệt ở pha sau; không chạy compose down -v trong tài liệu. |

## 8. Performance

[docs/10_PERFORMANCE.md](<../../10_PERFORMANCE.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/10_PERFORMANCE.md L13](<../../10_PERFORMANCE.md#L13>); [docs/10_PERFORMANCE.md L23](<../../10_PERFORMANCE.md#L23>); [docs/10_PERFORMANCE.md L43](<../../10_PERFORMANCE.md#L43>); [docs/10_PERFORMANCE.md L49](<../../10_PERFORMANCE.md#L49>); [docs/10_PERFORMANCE.md L61](<../../10_PERFORMANCE.md#L61>); [docs/10_PERFORMANCE.md L75](<../../10_PERFORMANCE.md#L75>); [docs/10_PERFORMANCE.md L89](<../../10_PERFORMANCE.md#L89>); [docs/10_PERFORMANCE.md L102](<../../10_PERFORMANCE.md#L102>); [docs/10_PERFORMANCE.md L112](<../../10_PERFORMANCE.md#L112>); [docs/10_PERFORMANCE.md L118](<../../10_PERFORMANCE.md#L118>); [docs/10_PERFORMANCE.md L124](<../../10_PERFORMANCE.md#L124>); [docs/10_PERFORMANCE.md L134](<../../10_PERFORMANCE.md#L134>); [docs/10_PERFORMANCE.md L165](<../../10_PERFORMANCE.md#L165>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0; ngày đo ___/___/2026 còn trống (L13), không phải báo cáo benchmark đã hoàn tất. |
| Mục đích và phạm vi | Protocol và mẫu báo cáo cho NFR01–04/API; có development evidence P4/AR3/F5/AR4 tách riêng (L17–19, L89–175). |
| Chức năng | Không thêm chức năng người dùng; yêu cầu instrumentation pipeline, stats/record kết quả, lifecycle load/first-visible/rig-ready (L45–87, L118–122). |
| Phi chức năng | 10 lần×60s, máy/lux/distance/config; avg<100/p95<150/FPSavg≥24/min≥20; RTT<400 và setup<5s/success90% cần chỉnh định nghĩa; endpoint budgets100–500ms (L23–100, L124–143). |
| Ràng buộc kỹ thuật | LIVE fresh packet dùng latency; FROZEN age không dùng PASS/FAIL; presets chỉ angular correctness. Node ORT không thay browser gate (L61–71, L102–116). |
| Tiêu chí nghiệm thu | Ghi hardware/browser/camera/delegate/warmup; bảng chính vẫn placeholder. F5 browser qualification FAIL (p95 tốt nhất 29.17ms, FPS17.4/17.5); không đưa vào production (L106–116). AR4 solver p95≤1.5ms, invalid/violation=0 là seed gate (L165–175). |
| Dependency | SRS reference conditions, SAD SLO, P6-T01–T05; LIVE harness/renderer/RTC stats và hai thiết bị; REQ-N-001–004/070, REQ-R-082/093. |
| Quyết định và mức xác nhận | Không có owner sign-off đạt NFR. Kết quả phát triển giữ loại HISTORICAL; budget API chưa truy vết được mọi số tới SRS, không gọi mọi budget là SRS normative. |
| Mâu thuẫn | C09 RTT/E2E/clock; C35 marker sau inference loại chi phí MediaPipe, khác pipeline-before/after SAD. 60FPS token UI là visual target, không thay ngưỡng 24 FPS. |
| Lỗi thời/thay thế có bằng chứng | Không điền số frozen render 73–77FPS vào tracking gate; Node auto 22.3ms không thay browser 29.17ms. Không suy từ mẫu [PASS/FAIL] thành kết quả. |
| Nội dung còn thiếu | Ngày đo, máy thực, raw samples/run SHA, official results/variance, sync media/capture clock; định nghĩa percentile pooling across runs; bound latency tính inference. |
| Kiểm code trong phase sau | Kiểm timestamp và metric naming, thống kê FPS/sample/draw, network/frame clocks; webcam 10×60 và media latency hai thiết bị chỉ ở pha được giao sau. |

## 9. User Search V2

[docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L3](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L3>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L24](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L24>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L53](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L53>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L77](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L77>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L110](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L110>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L152](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L152>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L164](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L164>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L168](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L168>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L176](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L176>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L249](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L249>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L289](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L289>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L339](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L339>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L370](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L370>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L437](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L437>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L496](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L496>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L528](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L528>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L608](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L608>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L629](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L629>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | DRAFT FOR REVIEW — chưa triển khai; ngày 09/11/2026; không số version (L1–5). Có clause owner decision L170–172. |
| Mục đích và phạm vi | Nâng exact-email lên username exact/prefix, display_name chỉ hiển thị; không feed/matching/fuzzy (L7–22, L618–627). |
| Chức năng | Username bắt buộc với account mới, legacy NULL; hai opt-in false độc lập; normalized handle/reserved/unique, immutable/reuse; email compatibility; username top10; debounce/cancel/history/countdown và rollout kill switch (L53–108, L176–287, L339–420, L528–606). |
| Phi chức năng | Atomic limiter30/min burst10 riêng email10/min; no DB after deny; escaped prefix, deterministic order, no COUNT/cache/PII; proposed 100k/DBp95≤50ms/APIp95≤150ms (L289–368, L437–526). |
| Ràng buộc kỹ thuật | Expand nullable, không sửa V1–V4; uniqueness kể cả soft-deleted cho tới hard-delete; không claim/rename legacy, không backfill email/name; concurrent registration DB authority (L110–174). |
| Tiêu chí nghiệm thu | Giữ TC16–20, migration từ cũ/fresh, SQL wildcard escape _, 11th row truncated, keyboard ARIA, write-cost+EXPLAIN và rollout telemetry; budget còn phải chốt (L454–513, L629–643). |
| Dependency | REQ-F-001/004/026/028–034/071/072; REQ-N-044/051/067/068; database expand→register→consent→backend search→UI→qualification→rollout. Không biến mọi đề xuất thành MVP bắt buộc. |
| Quyết định và mức xác nhận | Chỉ L170–172 ghi rõ giới hạn legacy đã được chủ dự án chấp nhận theo lời tài liệu. Mục 14 vẫn yêu cầu chốt lifecycle/reuse/email canonicalization/top10/3chars/hardware (L608–616). |
| Mâu thuẫn | C06 plan “chưa triển khai” khác API/UI/09; C36 gate bắt EXPLAIN index khác cho phép Seq Scan hợp lý; C37 sửa input khi 429 khác UI disabled input. Username response mẫu trong ADD chưa đồng bộ nullable. |
| Lỗi thời/thay thế có bằng chứng | Mục 2 “hiện trạng đã xác minh” là snapshot ngày lập, không mô tả HEAD đã chứng minh. Prompt reviewer mục 17 là nội dung tài liệu, không là chỉ dẫn để audit tự quyết approve/code. |
| Nội dung còn thiếu | Decision log phê duyệt từng phần, version contract, exact response 409 USERNAME_REQUIRED hay 400, rollout window/concurrency/hardware và canonicalization audit; lifetime handle sau purge phải khớp C10. |
| Kiểm code trong phase sau | Kiểm V5/index/policy/DTO, exact+prefix ranking, Lua limiter, headers/client guards/ARIA/kill switch. Chưa đọc query source, chưa benchmark dataset. |

## 10. Word SAD — đối chiếu độc lập

[docs/_source/VeilTalk_SAD_final.docx](<../../_source/VeilTalk_SAD_final.docx>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/_source/VeilTalk_SAD_final.docx ¶11](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶22](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶48](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶122](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶145](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶179](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶242](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶286](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶337](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶439](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶511](<../../_source/VeilTalk_SAD_final.docx>); [docs/_source/VeilTalk_SAD_final.docx ¶551](<../../_source/VeilTalk_SAD_final.docx>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026 (¶11–13); không đồng nghĩa Markdown cùng nội dung. |
| Mục đích và phạm vi | SAD gốc cho MVP, đủ §§1–11: context/container/browser/sequence/SLO/capacity/security/deployment/ADR (¶22–572). |
| Chức năng | Tracking→filter→IK→render, auth/discovery/chat, call audio+pose/remote metadata, reconnect (¶122–301). Không có P3-T04 internal notify, per-call UUID/busy reservation hay Packet V2. |
| Phi chức năng | Privacy<100ms/24FPS, SLO demo95%/recovery30m/error≤1%/p95<150/call90%, resources và scaling triggers (¶337–437). |
| Ràng buộc kỹ thuật | 19 bảng; webcam đơn/on-device; GLB/GLTF/Three, Java21/Postgres/Redis/Node; client-heavy modular monolith (¶48–171). |
| Tiêu chí nghiệm thu | SLO là mục tiêu; ADR jitter50ms/audio ts chưa map clock. Không có measurement thực hoặc chữ ký owner trong Word (¶337–385, ¶552–560). |
| Dependency | SRS v1.0, DDD, ADD được ghi chưa soạn; P2/P3/P4 và STUN/TURN bên ngoài (¶27–30, ¶168–171). |
| Quyết định và mức xác nhận | Đủ ADR01–05, cùng lựa chọn nền như Markdown; các amendment trong Markdown không tồn tại ở bản Word (¶551–572). |
| Mâu thuẫn | C09/C12/C13/C23/C27/C30/C38. Word ¶468/489 cũng chồng text HttpOnly; ¶286 vẫn /api; ¶257 tự server push backlog. |
| Lỗi thời/thay thế có bằng chứng | Các sequence ¶179–199 không có bước đánh thức callee; pipeline ¶127–135 chưa motion version/rest-local/upper-body. Chỉ xác định Word thiếu amendment, không tuyên bố toàn Word bị chủ dự án hủy. |
| Nội dung còn thiếu | Không có ảnh/diagram nhúng để nghiệm thu đồ họa. External STUN/cost/version claims chưa xác minh. No event schema/state lifecycle hiện hành. |
| Kiểm code trong phase sau | Dùng so sánh sự thay đổi thiết kế, không yêu cầu code quay lại pipeline gốc. Kiểm các trust boundary/clock/session hiện hành ở pha sau. |

## 11. Word UIUX — đối chiếu độc lập

[docs/_source/VeilTalk_UIUX.docx](<../../_source/VeilTalk_UIUX.docx>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/_source/VeilTalk_UIUX.docx ¶11](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶45](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶172](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶266](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶417](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶426](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶485](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶503](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶535](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶587](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶605](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶641](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶663](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶695](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶739](<../../_source/VeilTalk_UIUX.docx>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0 Draft, 21/06/2026 (¶11–13); 28 bảng, đủ §§1–7. |
| Mục đích và phạm vi | Design system Ethereal Dark và SCR01–21, flow/avatar-first, responsive/accessibility, theme server (¶22–763). |
| Chức năng | Auth ba field chưa username; avatar animated-card hai cột; Home unread badge/presence; email-only search/history5; call controls, độc lập record/library/resume/settings (¶503–737). |
| Phi chức năng | Semantic tokens, Outfit+Inter, contrast/focus/keyboard/reduced-motion44px/rem (¶45–346, ¶750–760). |
| Ràng buộc kỹ thuật | No real-face in call, no record call control; hide conversation local không DELETE; no-avatar generic mask (¶417–424, ¶598–603). |
| Tiêu chí nghiệm thu | Token values/spacing/radius/motion, states và SCR flows cụ thể; không có evidence visual QA/owner approval Kokoro trong bản Word (¶45–346, ¶472–737). |
| Dependency | SRS/API/SAD, P4-T04–T24, Figma/asset thực; Word không cung cấp Figma artifact nhúng. |
| Quyết định và mức xác nhận | Theme server-side và opt-in email thuộc thiết kế gốc. Không có bản cập nhật Kokoro/Manrope/Welcome hoặc acceptance later trong Word. |
| Mâu thuẫn | C06/C08/C11/C13/C33/C37. ¶541 animated cards khác ngay Word TaskList ¶350 static; ¶595 badge count/¶599 online khác Markdown L373–375 và API không field; ¶485 khác Welcome. |
| Lỗi thời/thay thế có bằng chứng | Outfit/palette/radius/layout gốc bị Markdown ghi amendment Kokoro cụ thể cho những phần đó; các yêu cầu khác chưa có bằng chứng bị thay thế toàn bộ. Không mặc nhiên áp badge/presence từ Word. |
| Nội dung còn thiếu | No username, no Home API guards/static preview pipeline, no standalone record SCR-ID; thiếu chi tiết failure/resume backend state, no prototype embedded. |
| Kiểm code trong phase sau | Kiểm thiết kế được owner ghi duyệt theo từng màn; đừng restore template Word để “khớp doc”. Đánh giá controls/permissions/accessibility/asset trong phase UI sau. |

## 12. Word TaskList — đối chiếu độc lập

[docs/_source/VeilTalk_TaskList.docx](<../../_source/VeilTalk_TaskList.docx>) — **FULL_TEXT**. Vị trí đối chiếu: [docs/_source/VeilTalk_TaskList.docx ¶11](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶14](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶25](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶78](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶90](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶96](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶140](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶246](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶252](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶302](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶392](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶422](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶454](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶491](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶554](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶598](<../../_source/VeilTalk_TaskList.docx>).

| Khía cạnh | Phân tích |
| --- | --- |
| Phiên bản | v1.0, 21/06/2026 (¶11). Không task checkbox hay kết quả triển khai trong bản này. |
| Mục đích và phạm vi | 8 giai đoạn phát triển P0–P7, task/dependency/AC/effort; đây không phải các phase audit (¶14–25). |
| Chức năng | 83 ID task chi tiết, P4 có 24 task. Auth/avatar/chat/call/record/library/profile theo SRS; P4-T15 audio+pose không webcam, P4-T20 canvas capture (¶34–552). |
| Phi chức năng | Mỗi module test, auth/rate/ownership, performance measurements60s/10setup/50API, documentation/demo/rehearsal (¶455–552). |
| Ràng buộc kỹ thuật | Effort không gồm học; intro 280–320 h, footer 238–273 h là estimate lịch sử. Các dependency nguyên văn được giữ theo Task ID, không áp như baseline đã duyệt (¶25, ¶554–595). |
| Tiêu chí nghiệm thu | Task có 6 field (ID/title/detail/source/dependency/effort). Auth+avatar+call+chat+search bắt buộc theo ưu tiên; typing/resume/theme có thể cắt theo plan, không tự sửa SRS NFR26 (¶598–625). |
| Dependency | P1→P2, P3 độc lập một phần, P4 services→screens, P5→P6→P7. Chẳng hạn P4-T20←P4-T10; P4-T18←P4-T16/P4-T17; P2-T23←P2-T22 (¶252–257, ¶404–427). |
| Quyết định và mức xác nhận | Không có owner phê duyệt cắt resume/record; ưu tiên thiếu thời gian là kế hoạch gốc. ID ổn định không có nghĩa AC không đổi. |
| Mâu thuẫn | C04/C06/C09/C12/C13/C20/C21/C23/C25/C34. ¶80 init.sql/¶92 baseline/¶98 @Enumerated khác 09 hiện tại; ¶248 Complete trước processing khác API; ¶254 HMAC khác shared-secret. |
| Lỗi thời/thay thế có bằng chứng | Footer 78/P4=19 sai với 83/P4=24; webhook HMAC và ordering cũ có amendment cụ thể ở ADD. Không đánh đồng 83 task Word với 83 task Markdown như cùng AC. |
| Nội dung còn thiếu | Không có username/portrait/media-validator/late-offer/per-call concurrency amendments; thiếu TC59–69 trong phase integration; không có raw evidence hoặc plan version sau sửa. |
| Kiểm code trong phase sau | Chỉ dùng Task IDs làm truy vết. Kiểm Flyway converter/complete ordering/shared-secret và task evidence ở pha sau; không chạy bootstrap/manual SQL hoặc sửa nguồn cho đúng Word. |

## Kiểm tra riêng gói Word

| File | Toàn văn đã kiểm | Kiểm cấu trúc gói | Giới hạn |
| --- | --- | --- | --- |
| [docs/_source/VeilTalk_SAD_final.docx](<../../_source/VeilTalk_SAD_final.docx>) | Body ¶1–575; 19 bảng; header “SAD v1.0 / Tài liệu nội bộ”; footer “Trang /”. | 0 media, 0 drawing/pict, 0 oMath, 0 tracked insert/delete. | Chưa render trang hoặc kiểm layout; các bảng C4 là chữ, không tự xem như sơ đồ đồ họa. |
| [docs/_source/VeilTalk_UIUX.docx](<../../_source/VeilTalk_UIUX.docx>) | Body ¶1–763; 28 bảng; header UI/UX v1.0, footer Trang /. | 0 media/drawing/oMath/revision; comments/footnotes/endnotes không có w:t. | Không có prototype Figma nhúng; chưa xem asset/screenshot ngoài file. |
| [docs/_source/VeilTalk_TaskList.docx](<../../_source/VeilTalk_TaskList.docx>) | Body ¶1–629; 3 bảng; header Task List v1.0, footer Trang /. | 0 media/drawing/oMath/revision; comments/footnotes/endnotes không có w:t. | Không đọc bố cục qua render; task AC khác Markdown được giữ riêng. |

Body ba file được trích lại từ file hiện tại và so khớp exact với bản trích checkpoint; sau đó đọc toàn bộ từng đoạn như ledger trên. Header/footer được kiểm thêm qua part XML. Không có nội dung hình nhúng bị bỏ sót đã phát hiện trong ba gói; các sơ đồ ngoài file/Figma và layout chưa kiểm. Những giới hạn Word khác của Phase 01 vẫn giữ nguyên.

## Điều đã làm rõ và giới hạn kết luận

32 REST contract ở ADD là số mục thiết kế phân biệt sau gộp overview/detail, không phải số endpoint đang chạy. Có bằng chứng văn bản về amendment username, media validator, after-commit, static Home preview; chưa có decision log đủ để đóng mọi xung đột. OWNER_RECORDED cho Kokoro và legacy account chỉ áp đúng clause được dẫn. D01–D08 vẫn mở.

Xem [06 — baseline contract](06_ARCHITECTURE_CONTRACT_BASELINE.md) cho hòa giải 12 vấn đề được yêu cầu và C27–C39; [07 — changelog](07_REQUIREMENT_CHANGELOG.md) cho canonical/alias/refinement; [08 — handoff](08_PHASE01B_HANDOFF.md) cho 71 tài liệu chưa đọc hết.
