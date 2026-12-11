# 08 — Phase 01B handoff

Ngày 11/12/2026, Asia/Bangkok. Phase 01B; branch `main`, HEAD `40cf251d0321b0fdd99c055217e3f10936450f72`. Đây là phân tích tài liệu, chưa nghiệm thu source code hoặc runtime.

**Scope Phase 01B đã hoàn tất; Phase 01 tổng thể vẫn PARTIAL.** Đọc đủ 12/12 tài liệu được giao. Không bắt đầu Phase 01C hoặc Phase 02. D01–D08 chưa chốt; code/runtime NOT_ASSESSED.

| Mục | Trước | Sau |
| --- | --- | --- |
| Document denominator | 125 | 125, không cộng audit/history |
| FULL_TEXT / PARTIAL_REVIEW | 42 /83 | 54 /71 |
| Requirement IDs giữ lại | 229 F69/N66/R94 | 240 F72/N72/R96 |
| Alias / non-alias | 0 /229 (chưa dedup) | 2 /238; không phải238 feature |
| SRS FR / NFR | 21 /32 | 21 /32 |
| C conflicts / D owner groups | 26 /8 | 38 /8; D vẫn mở |

## Ledger đọc và checkpoint từng nhóm

| Nhóm | Tài liệu đọc toàn văn | Giới hạn chữ đã đọc | Coverage sau nhóm |
| --- | --- | --- | --- |
| 1 | [docs/02_SYSTEM_ARCHITECTURE.md](<../../02_SYSTEM_ARCHITECTURE.md>)<br>[docs/03_DATABASE.md](<../../03_DATABASE.md>)<br>[docs/04_API.md](<../../04_API.md>) | L1–603; L1–522; L1–1006 | 45 FULL_TEXT /80 PARTIAL_REVIEW |
| 2 | [docs/05_UI_UX.md](<../../05_UI_UX.md>)<br>[docs/06_CODEBASE_GUIDE.md](<../../06_CODEBASE_GUIDE.md>)<br>[docs/07_DEVELOPMENT_AND_TESTING.md](<../../07_DEVELOPMENT_AND_TESTING.md>) | L1–507; L1–1241; L1–517 | 48 FULL_TEXT /77 PARTIAL_REVIEW |
| 3 | [docs/08_DEPLOYMENT_AND_OPERATIONS.md](<../../08_DEPLOYMENT_AND_OPERATIONS.md>)<br>[docs/10_PERFORMANCE.md](<../../10_PERFORMANCE.md>)<br>[docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md>) | L1–356; L1–178; L1–650 | 51 FULL_TEXT /74 PARTIAL_REVIEW |
| 4 | [docs/_source/VeilTalk_SAD_final.docx](<../../_source/VeilTalk_SAD_final.docx>)<br>[docs/_source/VeilTalk_UIUX.docx](<../../_source/VeilTalk_UIUX.docx>)<br>[docs/_source/VeilTalk_TaskList.docx](<../../_source/VeilTalk_TaskList.docx>) | ¶1–575; ¶1–763; ¶1–629 | 54 FULL_TEXT /71 PARTIAL_REVIEW |

Checkpoint nhóm 1/2/3/4 đã được ghi vào file 08 ngay sau khi đọc nhóm tương ứng; bảng này bảo toàn lịch sử 45/80→48/77→51/74→54/71. Phân tích nhóm và từng tài liệu ở 05. Ba Word có body 575/763/629 paragraph và 19/28/3 bảng; đã kiểm header/footer và part comments/footnotes/endnotes (không có text); 0 media/drawing/math/revision. Chưa render layout/Figma/sơ đồ ngoài file; không suy Word tương đương Markdown.

Trong12 file được giao không còn file đọc dở. **71 file còn lại dưới đây chưa đọc hết**; chúng trích chữ được, không có lỗi quyền/giải mã cần người dùng sửa.

## Requirement inventory và các thay đổi

Canonical FR22 giữ REQ-F-004, alias F022; F061 alias N027 do cùng NFR26.11 ID mới: F070–072 (upload session bound, username lifecycle, search rollout); N067–072 (search qualification/PII metrics, SLO budget, benchmark protocol, WS Redis outage, internal notify auth); R095–096 (model generation, Hand epoch). Đây là nghĩa vụ con có AC riêng, không thêm 11 feature độc lập. Mọi field thay đổi và source ở 07; mapping toàn 240 ID ở 02.

Đã giữ riêng parent/refinement/workpackage; R020/AR2 fusion overlap R006/F5, không dùng nhãn AR2 mở lại F5 deferred. Research deferred giữ UNSCHEDULED_MVP; priority do audit chưa là owner approval. Inventory vẫn chưa exhaustive do71 file còn partial.

## Mâu thuẫn mới và các điểm đã làm rõ

| Mã mới | Nội dung | Nguồn |
| --- | --- | --- |
| C27 | Đồng bộ backlog offline — SAD/Word yêu cầu server phát hiện online rồi đẩy backlog; API mới nói Pub/Sub không replay, client resync history. | [docs/02_SYSTEM_ARCHITECTURE.md L356](<../../02_SYSTEM_ARCHITECTURE.md#L356>); [docs/_source/VeilTalk_SAD_final.docx ¶242](<../../_source/VeilTalk_SAD_final.docx>); [docs/04_API.md L942](<../../04_API.md#L942>) |
| C28 | Quyền ghi position của renderer — SAD L180 nói không ghi bone position/scale, nhưng L156–157 và guide L1225 yêu cầu raw shoulder displacement sau vrm.update. | [docs/02_SYSTEM_ARCHITECTURE.md L156](<../../02_SYSTEM_ARCHITECTURE.md#L156>); [docs/02_SYSTEM_ARCHITECTURE.md L180](<../../02_SYSTEM_ARCHITECTURE.md#L180>); [docs/06_CODEBASE_GUIDE.md L1225](<../../06_CODEBASE_GUIDE.md#L1225>) |
| C29 | Tạo conversation và định danh — DDD L124 nói ID tính từ pair nhưng SQL random UUID; L131/SRS nói lazy khi tin đầu; API POST cho phép tạo khi bấm Nhắn tin trước message. | [docs/03_DATABASE.md L124](<../../03_DATABASE.md#L124>); [docs/03_DATABASE.md L131](<../../03_DATABASE.md#L131>); [docs/03_DATABASE.md L337](<../../03_DATABASE.md#L337>); [docs/04_API.md L441](<../../04_API.md#L441>); [docs/01_PRODUCT_REQUIREMENTS.md L216](<../../01_PRODUCT_REQUIREMENTS.md#L216>) |
| C30 | Sai ánh xạ mã FR/NFR — Test matrix gán FR05/06 thành bảo mật danh tính, còn SRS là face/hand tracking. ADR gọi lip-sync NFR13, SRS NFR13 là tracking status; lip-sync thuộc FR14. | [docs/07_DEVELOPMENT_AND_TESTING.md L248](<../../07_DEVELOPMENT_AND_TESTING.md#L248>); [docs/02_SYSTEM_ARCHITECTURE.md L568](<../../02_SYSTEM_ARCHITECTURE.md#L568>); [docs/01_PRODUCT_REQUIREMENTS.md L225](<../../01_PRODUCT_REQUIREMENTS.md#L225>); [docs/01_PRODUCT_REQUIREMENTS.md L245](<../../01_PRODUCT_REQUIREMENTS.md#L245>); [docs/01_PRODUCT_REQUIREMENTS.md L302](<../../01_PRODUCT_REQUIREMENTS.md#L302>) |
| C31 | Timeout processing luôn failed — TC58 và Deployment troubleshooting luôn yêu cầu failed sau10 phút; API amended HEAD+ffprobe có thể reconcile ready hoặc giữ processing nếu MinIO unavailable. | [docs/07_DEVELOPMENT_AND_TESTING.md L238](<../../07_DEVELOPMENT_AND_TESTING.md#L238>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L116](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L116>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L327](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L327>); [docs/04_API.md L684](<../../04_API.md#L684>); [docs/04_API.md L734](<../../04_API.md#L734>) |
| C32 | Auth heading / overview không đầy đủ — ADD L130 nói cả nhóm auth không cần Authorization, trái logout. Overview thiếu GET catalog, username search, internal notify. | [docs/04_API.md L65](<../../04_API.md#L65>); [docs/04_API.md L130](<../../04_API.md#L130>); [docs/04_API.md L228](<../../04_API.md#L228>); [docs/04_API.md L359](<../../04_API.md#L359>); [docs/04_API.md L373](<../../04_API.md#L373>); [docs/04_API.md L986](<../../04_API.md#L986>) |
| C33 | UIUX Word và Kokoro amendments — Word palette/Outfit/radius, animated 2-column cards, Home unread badge/online và Splash trực tiếp onboarding khác Markdown Kokoro/Manrope/static cards/Home guards/Welcome. | [docs/_source/VeilTalk_UIUX.docx ¶172](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶485](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶541](<../../_source/VeilTalk_UIUX.docx>); [docs/_source/VeilTalk_UIUX.docx ¶595](<../../_source/VeilTalk_UIUX.docx>); [docs/05_UI_UX.md L57](<../../05_UI_UX.md#L57>); [docs/05_UI_UX.md L101](<../../05_UI_UX.md#L101>); [docs/05_UI_UX.md L326](<../../05_UI_UX.md#L326>); [docs/05_UI_UX.md L373](<../../05_UI_UX.md#L373>) |
| C34 | AC TaskList Word đã lệch phiên bản — Word init.sql/manual bootstrap/Flyway baseline/@Enumerated; webhook HMAC; Complete trước processing. 09 và ADD mô tả Flyway-only/converter/shared-secret/processing trước Complete. | [docs/_source/VeilTalk_TaskList.docx ¶80](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶92](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶98](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶248](<../../_source/VeilTalk_TaskList.docx>); [docs/_source/VeilTalk_TaskList.docx ¶254](<../../_source/VeilTalk_TaskList.docx>); [docs/09_ROADMAP_AND_TASKS.md L52](<../../09_ROADMAP_AND_TASKS.md#L52>); [docs/04_API.md L670](<../../04_API.md#L670>); [docs/04_API.md L718](<../../04_API.md#L718>) |
| C35 | Biên đo tracking latency — Performance bắt đầu marker sau MediaPipe trả kết quả; SAD đo trước/sau pipeline. Processor→draw không bao gồm inference nên có thể PASS dù camera→draw không đạt. | [docs/10_PERFORMANCE.md L49](<../../10_PERFORMANCE.md#L49>); [docs/10_PERFORMANCE.md L63](<../../10_PERFORMANCE.md#L63>); [docs/02_SYSTEM_ARCHITECTURE.md L405](<../../02_SYSTEM_ARCHITECTURE.md#L405>); [docs/01_PRODUCT_REQUIREMENTS.md L274](<../../01_PRODUCT_REQUIREMENTS.md#L274>) |
| C36 | Query-plan gate trong V2 — Plan cho phép Seq Scan hợp lý trên bảng nhỏ/selectivity thấp, nhưng exit Phase 4 lại yêu cầu EXPLAIN dùng index. | [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L504](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L504>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L571](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L571>) |
| C37 | UI khi bị rate limit — UIUX/Word disable input; V2 yêu cầu khóa request nhưng vẫn sửa input, monotonic countdown từ Retry-After. | [docs/05_UI_UX.md L394](<../../05_UI_UX.md#L394>); [docs/_source/VeilTalk_UIUX.docx ¶619](<../../_source/VeilTalk_UIUX.docx>); [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md L412](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md#L412>) |
| C38 | Base URL /api còn sót — ADD bỏ tiền tố /api; SAD search sequence và deployment checklist register/login/video vẫn dùng /api. Guide nói đã phát hiện/sửa base qua smoke lịch sử. | [docs/04_API.md L33](<../../04_API.md#L33>); [docs/02_SYSTEM_ARCHITECTURE.md L380](<../../02_SYSTEM_ARCHITECTURE.md#L380>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L349](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L349>); [docs/08_DEPLOYMENT_AND_OPERATIONS.md L353](<../../08_DEPLOYMENT_AND_OPERATIONS.md#L353>); [docs/06_CODEBASE_GUIDE.md L723](<../../06_CODEBASE_GUIDE.md#L723>) |
| C39 | Thời điểm xác minh ETag của part trước — ADD L650 nói backend không gọi MinIO verify từng ETag khi cấp chunk URL; T07-VID-005 được ghi owner xác nhận yêu cầu part trước đã PUT và ETag thực được xác minh trước khi cấp part tiếp. Finalize ListParts là bước muộn hơn. | [docs/04_API.md L640](<../../04_API.md#L640>); [docs/04_API.md L650](<../../04_API.md#L650>); [docs/04_API.md L684](<../../04_API.md#L684>); [scripts/t07-kichban/CONTRACT_DECISIONS.md L3](<../../../scripts/t07-kichban/CONTRACT_DECISIONS.md#L3>); [scripts/t07-kichban/CONTRACT_DECISIONS.md L18](<../../../scripts/t07-kichban/CONTRACT_DECISIONS.md#L18>) |

12 vấn đề cũ đã đối chiếu sâu ở 06: C06/C07/C10/C12/C13/C14/C19/C20/C21/C23/C25/C26. Đã làm rõ khác biệt quota used/reserved, registry/lease khác presence, softdelete khác purge, logout JTI khác global delete, task ID khác AC version và SQL comment khác migration đã chạy. C20 chốt bộ đếm tài liệu 83/P4=24 và 21 FR; các quyết định sản phẩm vẫn mở. Không gọi mọi mâu thuẫn là bug code.

## Vấn đề phải kiểm code ở các phase sau

| Nhóm | Kiểm tra có bằng chứng cần lấy |
| --- | --- |
| Auth/user/DB | Refresh/logout timeline, phạm vi revoke, user watermark, index expiry, active filters; migration fresh/upgrade, username constraints/reuse/DTO null; không suy từ prose PASS. |
| Avatar/SPA | PUT JSON vs multipart portrait revision/requestID; public portrait/privacy cleanup; guards/stale-response/theme/a11y/static preview; source route khác UI hoạt động. |
| Messaging/signaling | After-commit/no outbox/history long-gap; Redis outage; leases/multi-session không là presence; late offer/glare/call_id/role/last socket/token expiry; disconnect ICE-connected policy. |
| WebRTC/motion | Audio hai chiều/DataChannel thực/receiver profile/clock mapping/TURN; generation and neutral epoch; single temporal owner; shoulder raw-position exception; FPS và marker LIVE đúng biên. |
| Video | Part1expiry/renewal, ETag order/ListParts, actual quota reservations, terminal races, ffprobe-valid media, webhook no-retry reconciliation, cleanup dead letter/purge. |
| Production/performance | Compose/Nginx /api vs root và SPA /videos; secret/env/internal network/public MinIO signed URL; valid assets/license, backup restore; official 10×60s và SLO denominator. |

Đây là danh sách chuyển giao, không là lệnh bắt đầu phase code. D01–D08 vẫn ở 03.

## Danh sách chính xác cần đọc tiếp ở Phase 01C

Đây là backlog toàn bộ 71 tài liệu PARTIAL_REVIEW sau Phase 01B, không tự áp lịch hoặc bắt đầu01C. Có thể chia thành checkpoint 3–4 file khi người dùng giao tiếp. Giữ mỗi result-run riêng vì nội dung/classification khác nhau, không gộp theo basename.

| Document ID | Đường dẫn chính xác | Phạm vi chữ theo inventory | Trạng thái |
| --- | --- | --- | --- |
| DOC-003 | [docs/_source/VeilTalk_Deploy.docx](<../../../docs/_source/VeilTalk_Deploy.docx>) | 17007 B / 242 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-004 | [docs/_source/VeilTalk_PerfReport.docx](<../../../docs/_source/VeilTalk_PerfReport.docx>) | 15756 B / 198 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-008 | [docs/_source/VeilTalk_TestPlan.docx](<../../../docs/_source/VeilTalk_TestPlan.docx>) | 23511 B / 528 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-025 | [docs/AR3_EYE_GAZE_ATTENTION_IMPLEMENTATION_PLAN.md](<../../../docs/AR3_EYE_GAZE_ATTENTION_IMPLEMENTATION_PLAN.md>) | 20444 B / 378 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-026 | [docs/AR4_HEAD_NECK_TORSO_SHOULDER_IMPLEMENTATION_PLAN.md](<../../../docs/AR4_HEAD_NECK_TORSO_SHOULDER_IMPLEMENTATION_PLAN.md>) | 47090 B / 872 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-027 | [docs/AR4_T03_VERTICAL_SHRUG_EXTENSION_PLAN.md](<../../../docs/AR4_T03_VERTICAL_SHRUG_EXTENSION_PLAN.md>) | 16935 B / 309 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-028 | [docs/AR4_T06_HYBRID_TORSO_LEAN_PLAN.md](<../../../docs/AR4_T06_HYBRID_TORSO_LEAN_PLAN.md>) | 24223 B / 483 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-029 | [docs/AR5_T01_ANATOMICAL_ARM_CONSTRAINTS_PLAN.md](<../../../docs/AR5_T01_ANATOMICAL_ARM_CONSTRAINTS_PLAN.md>) | 37724 B / 689 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-030 | [docs/AR6_CONTINUOUS_FINGER_TRACKING_IMPLEMENTATION_PLAN.md](<../../../docs/AR6_CONTINUOUS_FINGER_TRACKING_IMPLEMENTATION_PLAN.md>) | 38605 B / 912 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-032 | [docs/AR9_FACE_HAND_CONTACT_RESEARCH_PLAN.vi.md](<../../../docs/AR9_FACE_HAND_CONTACT_RESEARCH_PLAN.vi.md>) | 34097 B / 224 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-033 | [docs/AR9_HAND_BODY_CONTACT_IMPLEMENTATION_PLAN.md](<../../../docs/AR9_HAND_BODY_CONTACT_IMPLEMENTATION_PLAN.md>) | 24848 B / 621 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-035 | [docs/F3_WEBCAM_MOUTH_CORE_MATH_PLAN.md](<../../../docs/F3_WEBCAM_MOUTH_CORE_MATH_PLAN.md>) | 18113 B / 355 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-036 | [docs/F4_EXPRESSION_DYNAMICS_MIXER_MATH_PLAN.md](<../../../docs/F4_EXPRESSION_DYNAMICS_MIXER_MATH_PLAN.md>) | 26469 B / 485 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-039 | [docs/F5_AUDIO_WEBCAM_FUSION_MATH_PLAN.md](<../../../docs/F5_AUDIO_WEBCAM_FUSION_MATH_PLAN.md>) | 27196 B / 489 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-040 | [docs/F6_CONVERSATIONAL_EXPRESSION_LAYER_MATH_PLAN.md](<../../../docs/F6_CONVERSATIONAL_EXPRESSION_LAYER_MATH_PLAN.md>) | 19462 B / 404 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-043 | [docs/MOTION_IMPLEMENTATION_AND_WEBCAM_TEST.vi.md](<../../../docs/MOTION_IMPLEMENTATION_AND_WEBCAM_TEST.vi.md>) | 17538 B / 107 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-046 | [docs/motion-review/SA-VEILTALK-COMPARISON-2026-10-07.md](<../../../docs/motion-review/SA-VEILTALK-COMPARISON-2026-10-07.md>) | 15938 B / 99 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-047 | [docs/motion-review/SOURCE-INDEX.md](<../../../docs/motion-review/SOURCE-INDEX.md>) | 21201 B / 239 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-049 | [docs/P4_T10_PHASE1_DIAGNOSTICS_REPORT.md](<../../../docs/P4_T10_PHASE1_DIAGNOSTICS_REPORT.md>) | 11911 B / 329 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-050 | [docs/P4_T10_PHASE2_ACCEPTANCE_REPORT.md](<../../../docs/P4_T10_PHASE2_ACCEPTANCE_REPORT.md>) | 11611 B / 226 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-051 | [docs/P4_T10_PHASE3A_ACCEPTANCE_REPORT.md](<../../../docs/P4_T10_PHASE3A_ACCEPTANCE_REPORT.md>) | 8805 B / 104 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-052 | [docs/P4_T10_PHASE3B_HAND_TWIST_STATUS_AND_PLAN.md](<../../../docs/P4_T10_PHASE3B_HAND_TWIST_STATUS_AND_PLAN.md>) | 15266 B / 184 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-053 | [docs/P4_T10_PHASE3B_PARTIAL_ARM_ACCEPTANCE_REPORT.md](<../../../docs/P4_T10_PHASE3B_PARTIAL_ARM_ACCEPTANCE_REPORT.md>) | 9552 B / 155 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-054 | [docs/P4_T10_PHASE3B3_HAND_GESTURE_PLAN.md](<../../../docs/P4_T10_PHASE3B3_HAND_GESTURE_PLAN.md>) | 53640 B / 791 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-055 | [docs/P4_T10_PHASE3B4_WRIST_RECONSTRUCTION_STATUS_AND_ACCEPTANCE.md](<../../../docs/P4_T10_PHASE3B4_WRIST_RECONSTRUCTION_STATUS_AND_ACCEPTANCE.md>) | 13742 B / 215 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-056 | [docs/performance/AVATAR_VIDEO_CALL_PERFORMANCE_AUDIT.md](<../../../docs/performance/AVATAR_VIDEO_CALL_PERFORMANCE_AUDIT.md>) | 116202 B / 756 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-057 | [docs/PRIORITY_BUG_REPORT_2026-10-28.md](<../../../docs/PRIORITY_BUG_REPORT_2026-10-28.md>) | 21990 B / 438 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-063 | [docs/tracking-phase-b-verification.md](<../../../docs/tracking-phase-b-verification.md>) | 9958 B / 147 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-067 | [docs/XR_TRACKING_RUNTIME_PART1_AUDIT.vi.md](<../../../docs/XR_TRACKING_RUNTIME_PART1_AUDIT.vi.md>) | 16205 B / 102 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-068 | [docs/XR_TRACKING_RUNTIME_PART2_NOTES.vi.md](<../../../docs/XR_TRACKING_RUNTIME_PART2_NOTES.vi.md>) | 10000 B / 59 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-069 | [docs/XR_VEILTALK_MOTION_REVIEW.vi.md](<../../../docs/XR_VEILTALK_MOTION_REVIEW.vi.md>) | 60087 B / 501 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-078 | [review and learn/VEILTALK_HOC_SAU_BACKEND_THEO_NOTE_HUY.md](<../../../review and learn/VEILTALK_HOC_SAU_BACKEND_THEO_NOTE_HUY.md>) | 79085 B / 581 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-082 | [scripts/t04-api/RESULTS.md](<../../../scripts/t04-api/RESULTS.md>) | 4893 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-083 | [scripts/t04-api/VEILTALK_T04_API_CONTRACT_TEST_CASES.md](<../../../scripts/t04-api/VEILTALK_T04_API_CONTRACT_TEST_CASES.md>) | 51758 B / 346 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-085 | [scripts/t05-e2e/RESULTS.md](<../../../scripts/t05-e2e/RESULTS.md>) | 4434 B / 143 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-086 | [scripts/t05-e2e/results/env-003-first/RESULTS.md](<../../../scripts/t05-e2e/results/env-003-first/RESULTS.md>) | 4462 B / 143 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-087 | [scripts/t05-e2e/results/probe-env-005/RESULTS.md](<../../../scripts/t05-e2e/results/probe-env-005/RESULTS.md>) | 4892 B / 142 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-088 | [scripts/t05-e2e/VEILTALK_T05_END_TO_END_TEST_CASES.md](<../../../scripts/t05-e2e/VEILTALK_T05_END_TO_END_TEST_CASES.md>) | 128479 B / 2033 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-090 | [scripts/t06-seciurity/results/abuse/RESULTS.md](<../../../scripts/t06-seciurity/results/abuse/RESULTS.md>) | 16046 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-091 | [scripts/t06-seciurity/results/bound/RESULTS.md](<../../../scripts/t06-seciurity/results/bound/RESULTS.md>) | 16928 B / 228 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-092 | [scripts/t06-seciurity/results/config/RESULTS.md](<../../../scripts/t06-seciurity/results/config/RESULTS.md>) | 16938 B / 228 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-093 | [scripts/t06-seciurity/results/expiry/RESULTS.md](<../../../scripts/t06-seciurity/results/expiry/RESULTS.md>) | 16049 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-094 | [scripts/t06-seciurity/results/input/RESULTS.md](<../../../scripts/t06-seciurity/results/input/RESULTS.md>) | 16928 B / 228 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-095 | [scripts/t06-seciurity/results/inputfix/RESULTS.md](<../../../scripts/t06-seciurity/results/inputfix/RESULTS.md>) | 16050 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-096 | [scripts/t06-seciurity/results/latest/RESULTS.md](<../../../scripts/t06-seciurity/results/latest/RESULTS.md>) | 15521 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-097 | [scripts/t06-seciurity/results/media/RESULTS.md](<../../../scripts/t06-seciurity/results/media/RESULTS.md>) | 16050 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-098 | [scripts/t06-seciurity/results/multipart/RESULTS.md](<../../../scripts/t06-seciurity/results/multipart/RESULTS.md>) | 16049 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-099 | [scripts/t06-seciurity/results/new-local/RESULTS.md](<../../../scripts/t06-seciurity/results/new-local/RESULTS.md>) | 16032 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-100 | [scripts/t06-seciurity/results/postcheck/RESULTS.md](<../../../scripts/t06-seciurity/results/postcheck/RESULTS.md>) | 16050 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-101 | [scripts/t06-seciurity/results/quota/RESULTS.md](<../../../scripts/t06-seciurity/results/quota/RESULTS.md>) | 16049 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-102 | [scripts/t06-seciurity/results/remaining/RESULTS.md](<../../../scripts/t06-seciurity/results/remaining/RESULTS.md>) | 16079 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-103 | [scripts/t06-seciurity/results/remaining-local-audit/RESULTS.md](<../../../scripts/t06-seciurity/results/remaining-local-audit/RESULTS.md>) | 16076 B / 221 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-104 | [scripts/t06-seciurity/results/RESULTS.md](<../../../scripts/t06-seciurity/results/RESULTS.md>) | 17548 B / 225 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-105 | [scripts/t06-seciurity/VEILTALK_T06_SECURITY_TEST_CASES.md](<../../../scripts/t06-seciurity/VEILTALK_T06_SECURITY_TEST_CASES.md>) | 255557 B / 2274 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-108 | [scripts/t07-kichban/results/latest/RESULTS.md](<../../../scripts/t07-kichban/results/latest/RESULTS.md>) | 23047 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-109 | [scripts/t07-kichban/results/verify-auth-expiry/RESULTS.md](<../../../scripts/t07-kichban/results/verify-auth-expiry/RESULTS.md>) | 29613 B / 193 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-110 | [scripts/t07-kichban/results/verify-fail001/RESULTS.md](<../../../scripts/t07-kichban/results/verify-fail001/RESULTS.md>) | 29676 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-111 | [scripts/t07-kichban/results/verify-five/RESULTS.md](<../../../scripts/t07-kichban/results/verify-five/RESULTS.md>) | 29626 B / 192 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-112 | [scripts/t07-kichban/results/verify-lock009/RESULTS.md](<../../../scripts/t07-kichban/results/verify-lock009/RESULTS.md>) | 29676 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-113 | [scripts/t07-kichban/results/verify-message-network-cuts/RESULTS.md](<../../../scripts/t07-kichban/results/verify-message-network-cuts/RESULTS.md>) | 29600 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-114 | [scripts/t07-kichban/results/verify-pubsub-restart/RESULTS.md](<../../../scripts/t07-kichban/results/verify-pubsub-restart/RESULTS.md>) | 29676 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-115 | [scripts/t07-kichban/results/verify-quota-races/RESULTS.md](<../../../scripts/t07-kichban/results/verify-quota-races/RESULTS.md>) | 29750 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-116 | [scripts/t07-kichban/results/verify-quota-races-2/RESULTS.md](<../../../scripts/t07-kichban/results/verify-quota-races-2/RESULTS.md>) | 29524 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-117 | [scripts/t07-kichban/results/verify-real-batch-1/RESULTS.md](<../../../scripts/t07-kichban/results/verify-real-batch-1/RESULTS.md>) | 29385 B / 193 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-118 | [scripts/t07-kichban/results/verify-redis-outage/RESULTS.md](<../../../scripts/t07-kichban/results/verify-redis-outage/RESULTS.md>) | 29684 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-119 | [scripts/t07-kichban/results/verify-socket-resources/RESULTS.md](<../../../scripts/t07-kichban/results/verify-socket-resources/RESULTS.md>) | 29600 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-120 | [scripts/t07-kichban/results/verify-vid005-race/RESULTS.md](<../../../scripts/t07-kichban/results/verify-vid005-race/RESULTS.md>) | 29746 B / 193 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-121 | [scripts/t07-kichban/results/verify-video-stream-abort/RESULTS.md](<../../../scripts/t07-kichban/results/verify-video-stream-abort/RESULTS.md>) | 29676 B / 194 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-122 | [scripts/t07-kichban/RESULTS_NOT_RUN.md](<../../../scripts/t07-kichban/RESULTS_NOT_RUN.md>) | 17496 B / 212 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-123 | [scripts/t07-kichban/VEILTALK_T07_RELIABILITY_CONCURRENCY_TEST_CASES.md](<../../../scripts/t07-kichban/VEILTALK_T07_RELIABILITY_CONCURRENCY_TEST_CASES.md>) | 186442 B / 1983 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |
| DOC-125 | [scripts/t08-perfomace/VEILTALK_T08_PERFORMANCE_LOAD_TEST_CASES.md](<../../../scripts/t08-perfomace/VEILTALK_T08_PERFORMANCE_LOAD_TEST_CASES.md>) | 173395 B / 1825 dòng/paragraph | PARTIAL_REVIEW; cần đọc toàn văn |

## Snapshot và kiểm bảo toàn

Branch/HEAD đầu và cuối Phase 01B vẫn `main` / `40cf251d0321b0fdd99c055217e3f10936450f72`. Working tree đầu: hai mục untracked kế hoạchMVP và docs/audit; cuối chỉ các mục đó, mọi thay đổi audit ở cùng thư mục. Không checkout/reset/stash.125 file tài liệu gốc được băm ở đầu và so lại cuối; không đổi byte. Không build/test/deploy hoặc thay source/config/dependency/DB.

| 12 nguồn Phase 01B | SHA-256 đọc từ file hiện tại |
| --- | --- |
| [docs/02_SYSTEM_ARCHITECTURE.md](<../../02_SYSTEM_ARCHITECTURE.md>) | f12a7b2782afa243b7fd0931c93e0200cd3a9fb40fffc7b211fc02266e230141 |
| [docs/03_DATABASE.md](<../../03_DATABASE.md>) | 4d89afe85b19647541674b9be5664c792ddd43904faaace1d853150742ed25db |
| [docs/04_API.md](<../../04_API.md>) | 4839a647df5fd6f97138a8b8d9bb1fdc30a20115db674336a74db0731e015360 |
| [docs/05_UI_UX.md](<../../05_UI_UX.md>) | 3b2efb9f39f3456cb214128ae969c76c05964f149db16441f86a437746f8e7e6 |
| [docs/06_CODEBASE_GUIDE.md](<../../06_CODEBASE_GUIDE.md>) | 98d65f0dfd7e494398cf832b4d0e5c67f148116e1a9eb408f35e6ce2151237f9 |
| [docs/07_DEVELOPMENT_AND_TESTING.md](<../../07_DEVELOPMENT_AND_TESTING.md>) | d367b6924424cc5b017a364e2044c63496628b45bc8d2188e32c4920673e2071 |
| [docs/08_DEPLOYMENT_AND_OPERATIONS.md](<../../08_DEPLOYMENT_AND_OPERATIONS.md>) | 5fb03a5800cb501f8cfacb4aad7f0ab3915f4a2baf0e793468d9e10a53537fe2 |
| [docs/10_PERFORMANCE.md](<../../10_PERFORMANCE.md>) | d329cae56b62bc985f0e5282fe78788afa316bfa40ef704235134ca814452c34 |
| [docs/USER_SEARCH_V2_IMPLEMENTATION_PLAN.md](<../../USER_SEARCH_V2_IMPLEMENTATION_PLAN.md>) | 85d8eb7cc64ed464a8c3e347f7489b52a04bd8b5da9889381ef203c0916621bd |
| [docs/_source/VeilTalk_SAD_final.docx](<../../_source/VeilTalk_SAD_final.docx>) | 3b415a7d4c5c2094471176d5c4bef9b71f0f658563616bccf2c76e718ec66ac6 |
| [docs/_source/VeilTalk_UIUX.docx](<../../_source/VeilTalk_UIUX.docx>) | dcdb62c0804e3224bdfb5b39afba6a6b471763e66dfdf858ed37b25cfd499b36 |
| [docs/_source/VeilTalk_TaskList.docx](<../../_source/VeilTalk_TaskList.docx>) | 5754796aa75a72a950349be9136551e139f49144b383576aee3e72a5ee43873a |

Kế hoạch MVP untracked vẫn SHA256 `c7ed22787d047701edb88c3db2b35bb6f67cd53cb665e3032ad0e1398675d1e2`. Các số PASS/FAIL đã dẫn thuộc artifact lịch sử, không phải lần chạy này. Kết quả kiểm link/ID/table/hash được ghi sau self-review ở cuối file.

## Danh sách file tạo/cập nhật chính xác

| Thao tác | File |
| --- | --- |
| UPDATE | 00_AUDIT_PROGRESS.md |
| UPDATE | 01_DOCUMENT_INVENTORY.md |
| UPDATE | 02_REQUIREMENT_INVENTORY.md |
| UPDATE | 03_ROADMAP_BASELINE.md |
| UPDATE | 04_REPOSITORY_MAP.md |
| CREATE | 05_PHASE01B_SYSTEM_DOCUMENT_REVIEW.md |
| CREATE | 06_ARCHITECTURE_CONTRACT_BASELINE.md |
| CREATE | 07_REQUIREMENT_CHANGELOG.md |
| CREATE | 08_PHASE01B_HANDOFF.md |
| CREATE backup nguyên byte | _history/phase01-before-01b/00_AUDIT_PROGRESS.md |
| CREATE backup nguyên byte | _history/phase01-before-01b/01_DOCUMENT_INVENTORY.md |
| CREATE backup nguyên byte | _history/phase01-before-01b/02_REQUIREMENT_INVENTORY.md |
| CREATE backup nguyên byte | _history/phase01-before-01b/03_ROADMAP_BASELINE.md |
| CREATE backup nguyên byte | _history/phase01-before-01b/04_REPOSITORY_MAP.md |
| CREATE history manifest | _history/phase01-before-01b/MANIFEST.md |

Tất cả path trong bảng tương đối với `C:/project/veiltalk/docs/audit/2026-12-11-phase-01/`. Tổng 5 file cập nhật, 10 file tạo (4 báo cáo+5 backup+1 manifest). Không có file source hay tài liệu gốc trong danh sách thay đổi. Các script làm việc tạm ở ngoài repository, không là deliverable.

## Kết quả tự rà soát cuối lượt

- Đối chiếu đủ 125 dòng Document Inventory: 54 FULL_TEXT và 71 PARTIAL_REVIEW; handoff có đúng 71 Document ID/path tương ứng. Cả 12 tài liệu Phase 01B có bounds đọc toàn văn và trạng thái FULL_TEXT.
- Registry có 240 ID duy nhất: F72/N72/R96; hai alias F022→F004 và F061→N027; 238 mục không phải alias. Cả 240 ID có quan hệ root/alias/refinement/workpackage. Không dùng các số này làm số feature hoặc tỷ lệ hoàn thành.
- 32 cặp REST method/path phân biệt; 16 nhóm contract; đủ C01–C39 và D01–D08. Các clause T07 được ghi owner xác nhận đã được tách khỏi kết quả test lịch sử; D01–D08 không bị tự chốt.
- Kiểm tra 2.017 liên kết cục bộ trong chín báo cáo hiện hành: đích tồn tại, dẫn L trong giới hạn file. Kiểm 75 bảng có số cột nhất quán, không có ký tự lỗi UTF-8. Liên kết trong năm backup giữ nguyên byte và base path cũ như manifest đã giải thích.
- So SHA-256 của 125 tài liệu gốc giữa đầu và cuối lượt: không đổi. Kế hoạch MVP untracked vẫn đúng hash đã ghi. Branch/HEAD giữ nguyên; `git diff` và staged diff không có file. Working tree vẫn chỉ có hai mục untracked đã mô tả.
- Chỉnh khoảng trắng trong prose là sửa trình bày; changelog ghi các thay đổi nội dung/ID/AC/dependency/status/source. Không chạy test sản phẩm, build, benchmark, migration hoặc deploy; không sửa tài liệu gốc hay source code.

**Dừng ở Phase 01B.** Phase 01 tổng thể vẫn PARTIAL; không bắt đầu Phase 01C hoặc Phase 02.
