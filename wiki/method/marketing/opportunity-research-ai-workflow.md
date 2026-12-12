---
sources: [ecomamin-untapped-opportunity-cowork-prompts, ecomamin-ai-audit-battle-plan-workflow, ecomamin-competitor-weakness-opus-mcp, ecom-amin-opus5-icp-research-prompt, ecomamin-claude-6step-ecom-workflow]
updated: 2026-12-12
---

# Tìm cơ hội untapped bằng AI research (Claude Cowork/browsing)

Nguồn: [[ecomamin-untapped-opportunity-cowork-prompts]] (@eCom_Amin). Quy trình 5 bước dùng AI có web-browsing (Claude Cowork, tương đương Claude với web search/vision) để tìm cơ hội sản phẩm/thị trường TRƯỚC khi nó bão hoà, thay vì copy 1 brand đang thắng rõ ràng (= vào market đã 200 đối thủ cạnh tranh giá).

## Vì sao KHÔNG copy brand đang thắng
Copy brand thắng rõ ràng = vào thị trường đã race-to-bottom về giá. Hệ này tìm **giao điểm 5 yếu tố**: xu hướng vĩ mô đang lên (tailwind) + 1 micro-segment trong đó chưa ai phục vụ (ít cạnh tranh) + vấn đề thật chưa giải (demand có thật) + pattern góc-thắng đã proven từ category liền kề (message đã chứng minh hiệu quả) + thứ THỰC SỰ dựng/sourcing được.

## 5 bước + cấu trúc prompt
1. **Tìm ngành đang lên** — prompt research bài về "ngành tăng trưởng nhanh nhất", xu hướng đầu tư VC, chatter Reddit/social, thay đổi luật tạo demand mới, dịch chuyển demographic (dân số già, thói quen Gen Z, WFH). Lọc: tăng trưởng ≥20%/năm nhưng market-size còn dưới $5B (đủ sớm để vào, đủ lớn để đáng làm).
2. **Tìm pain-point trong ngành đó** — mine Reddit (top post 3 tháng gần nhất trong sub liên quan), review 1-2★ trên Amazon của brand đầu ngành, thread forum "problems with X", comment YouTube review. Output: pain-point xếp hạng THEO ĐÚNG NGÔN NGỮ khách hàng dùng, vì sao giải pháp hiện tại fail, mức sẵn sàng trả.
3. **Tìm segment chưa ai phục vụ** — scrape top-10 brand site trong ngành xem họ target AI (demo/ngôn ngữ/testimonial họ show), rồi tìm ai VẮNG MẶT (demographic không được nhắc, price-tier bỏ trống, vùng địa lý bị bỏ qua) + góc giao thoa (`[ngành đang lên] + [demographic cụ thể]`, vd "adaptogen cho ĐÀN ÔNG" khi cả ngành target phụ nữ) + lifestyle-segment mà giải pháp hiện tại không hợp (phụ huynh bận rộn, ca-đêm, người thuê nhà).
4. **Rút ra ý tưởng sản phẩm cụ thể** — research sản phẩm ở segment liền kề có thể adapt, mine ngôn ngữ "ước gì có ai làm ra X" trên forum, check Kickstarter/Indiegogo đã gọi vốn thành công trong category liên quan (feature nào khiến người backer), soi thị trường Nhật/Hàn/Âu đã bình thường hoá nhưng chưa qua Mỹ. Output mỗi ý tưởng: mô tả + khác biệt vs giải pháp hiện tại + COGS ước tính + giá bán thực tế + **BẰNG CHỨNG demand thật** (số lần nhắc trên forum, search volume, số backer) — không chỉ cảm tính.
5. **Reverse-engineer góc-thắng từ brand liền kề đã thành công** — scrape 3-5 brand thành công: headline chính, unique-mechanism claim, loại social-proof, cấu trúc guarantee, cách xử lý objection, ngôn ngữ khách dùng tự nhiên trong review tích cực. Output: công thức góc + pattern chung giữa các brand thắng + gap (góc CHƯA AI dùng trong ngành đó).

## Bước tiếp theo sau khi có ý tưởng sản phẩm
- **Competitive gap analysis** — map giá/feature/positioning đối thủ trực tiếp + liền kề để tìm gap THẬT (không tưởng tượng): 1 price-tier chưa ai phục vụ, 1 feature chưa ai có, 1 claim positioning chưa ai nói.
- **Chọn loại funnel** — khớp theo mức education/trust/consideration cần cho đúng customer+price (direct-PDP cho high-intent-ít-cân-nhắc, advertorial cho cần-giáo-dục, quiz cho multi-SKU-choice-paralysis, comparison page cho đã-biết-đang-chọn-giữa-brand, VSL cho high-ticket/story-driven). → [[funnel-and-landing]], [[presell-pages]].
- **Sinh 10 ad-angle** — kết hợp hook-category (problem/benefit/story/contrarian/question) + credibility-element (social-proof-count/authority/science-citation/founder-story) + urgency-mechanic (discount/scarcity/bonus/guarantee), validate ngược lại với Meta Ad Library/Google Ads preview đang chạy thật trong category đó. → [[angles]], [[hooks]].

## 5 ví dụ output minh hoạ (chỉ để hiểu HÌNH DẠNG output, không phải số liệu đã kiểm chứng)
Chăm sóc răng miệng pet cao cấp (nước súc miệng enzyme + bàn chải ngón tay, định vị chống lại lịch cạo vôi $800+ có gây mê thú y, $47/tháng). Hệ phục hồi dân văn phòng (dụng cụ massage + chương trình giãn cơ + chỉnh tư thế cho remote worker, $127 + $29/tháng app). Hệ giấc ngủ tiền mãn kinh (topper mattress làm mát + adaptogen + tracker, $297 + $67/tháng). Bộ tối ưu dinh dưỡng trẻ kén ăn (bột dinh dưỡng không mùi vị + sách công thức, $89/tháng). Bộ an toàn du lịch 1 mình cho nữ (chặn cửa + báo động + tracker + app, $147 1 lần).

> [!warning] Cảnh báo tự kiểm chứng
> Mọi số market-size/growth-rate/search-volume trong nguồn gốc là output minh hoạ CỦA CHÍNH AI research, KHÔNG phải số liệu ngành độc lập đã kiểm chứng — coi là ví dụ về HÌNH DẠNG kết quả quy trình cho ra, phải tự verify lại (Google Trends thật, keyword tool thật) trước khi đặt cược quyết định sản phẩm thật.

## Biến thể 2: audit → KIẾN TRÚC account, chạy TRƯỚC khi tiêu đồng đầu tiên ([[ecomamin-ai-audit-battle-plan-workflow]]) ⭐
Quy trình 5 bước ở trên tìm **cơ hội sản phẩm/thị trường**; bản này cùng tư duy nhưng áp cho **kiến trúc kênh**: nạp 4 input về business hiện có → xuất ra battle plan Google Ads (funnel nào, ICP nào trước, campaign nào theo mức budget, dựng theo thứ tự nào). Tác giả nêu gap đúng chỗ đau: audit agency thường dừng ở **chẩn đoán** ("feed title cần sửa", "tách branded khỏi non-branded") — đúng nhưng hiển nhiên; nó **không nói phải XÂY gì** cho đúng sản phẩm/margin/thị trường của bạn.

**4 input:** (1) **product + offer** — mechanism, USP, giá, **margin/đơn**, AOV, consumable hay mua-1-lần (quyết định funnel type: hàng $30 consumable margin 70% khác hẳn gadget $300 margin 40%); (2) **AOV + margin tier** — quyết định thứ tự ưu tiên campaign + bid strategy: margin cao → TOF mạnh tay; margin thấp → chỉ high-intent, mỗi click phải đáng; (3) **niche + competitive landscape** — ai đang chạy Shopping trong category, title họ ra sao, landing page họ làm gì, khoảng trống ở đâu; (4) **channel mix hiện tại** — và đây là input quyết định "làm gì TRƯỚC".

**Luật "làm gì trước" theo channel mix (net-new, dùng được ngay không cần AI):**
| Đang ở đâu | Ưu tiên #1 |
|---|---|
| 100% Meta | **branded search protection** (bảo vệ demand Meta vừa sinh ra) |
| Đã chạy Google nhưng chững | **funnel + YouTube demand gen** (mở cold, hết trần capture) |
| Chưa từng chạy Bing | **mirror nguyên structure Google** sang → doanh thu incremental gần như tức thì |
→ Khớp 1:1 §demand-CAPTURE + §5-traffic-leaks ở [[google-ads]] — đây là bản rút gọn thành 1 bảng quyết định.

**Prompt 5 block (dùng lại được cho MỌI account):** ① context injection (product/margin/landscape/channel-mix) → ② **funnel type** → ③ **ICP cluster** 3-5 cụm, xếp hạng theo search volume × mức cạnh tranh × buyer intent × độ khớp USP → ④ **campaign architecture theo bậc budget** → ⑤ timeline 90 ngày: campaign nào launch trước, khi nào chuyển manual → smart bidding, KPI phải chạm trước khi scale tầng kế.

**2 quy tắc cứng rút ra từ block ② và ④:**
- **Funnel type theo GIÁ:** advertorial cho sản phẩm **dưới ~£100** · **quiz** cho trên £100 · **product-matcher quiz** khi có **3+ SKU**. (Khớp bar "quiz > advertorial khi AOV >£100" đã có ở [[google-ads]] + [[quiz-funnels]] — giờ có thêm nhánh 3+ SKU.)
- **Bậc budget → campaign được phép có:** `<£5k/tháng` = branded search + non-branded Shopping + **1** search campaign · `£5-15k` = thêm PMax + non-branded search tách theo **ICP angle** + DSA · `£15k+` = thêm YouTube Shorts demand gen + Bing mirror + remarketing. → xác nhận độc lập cho §Day-0 starter system (2 campaign, đừng đẻ 40) ở [[google-ads]]; **MaxPro nằm bậc 1** — mọi thứ ở bậc 2-3 là bẫy phân tán.

> [!warning] Đọc trừ hao phần claim
> Đây là bài **lead-gen cho dịch vụ audit DFY** ("DM me AUDIT"), câu mở *"20 phút thay cho audit $5,000/2 tuần"* là copy bán hàng. Phần dùng được là **khung 4-input + 5-block + 2 bảng quyết định ở trên**; phần "AI tự tìm ra gap đối thủ" vẫn dính đúng cảnh báo tự-kiểm-chứng ở §trên (output AI ≠ số liệu đã verify). 2/3 ảnh trong bài chỉ là screenshot minh hoạ "agency khác bị đối thủ đứng trên chính tên họ" — không mang cơ chế.

> [!tip] Áp cho "quá nhiều idea, cần nơi sắp xếp"
> Đây là quy trình NGƯỢC lại brainstorm tự do — bắt đầu từ research có cấu trúc (5 bước, mỗi bước có prompt cụ thể) thay vì từ ý tưởng cá nhân. Có thể dùng để mở rộng ngoài MaxPro (nail grinder) khi cần tìm sản phẩm #2 cho pet store, hoặc để kiểm chứng 1 ý tưởng đã có sẵn bằng bước 2+3+4 (pain-point → segment → competitive-gap) thay vì đoán.

## Opus 5 ICP research — 2 prompts replacing 6h manual research ([[ecom-amin-opus5-icp-research-prompt]]) ⭐
eCom_Amin: 2 chained prompts → full ICP map với exact psychological triggers + buyer language, faster and deeper than manual research.

**Prompt 1 — pain point cluster map (paste into Opus 5, fill [product category]):**
> *"research the top 5 pain point clusters for [product category] buyers. for each cluster identify: the primary frustration in the buyer's own language, the failed solutions they have tried, the exact phrases they use on reddit, quora, amazon reviews, and niche forums, the emotional state behind the search query, the belief preventing them from solving the problem, and the trigger event moving them from browsing to buying. return as a structured table ranked by estimated search demand"*

Output: table ranked by search demand. Each row = exact buyer language → becomes ad headlines, advertorial hooks, shopping titles, remarketing copy directly.

**Prompt 2 — deep-dive on highest-ranked cluster:**
> *"for pain point cluster [highest-ranked cluster], identify: the 3 most common objections about purchasing a solution, the competitor solutions they have tried and why each failed, the 'aha moment' converting previous buyers, and the language gap between how brands describe this product and how buyers describe their need"*

Output: conversion triggers + objections landing page must handle + competitor weaknesses for conquesting copy.

**Why it beats manual research:** output is NOT demographic data ("women 25-45 interested in health") — it's the ACTUAL words buyers use. Phrase like *"i fall asleep fine but wake up at 3am every night"* becomes headline directly. Buyers respond to their own language, not marketing language.

**Compounding effect (moat):** run weekly for 12 weeks → ICP library contains patterns no competitor can replicate without doing same 12 weeks. Learns which pain point clusters convert by season, which competitor weaknesses are worsening, which queries spike during cultural moments.

Tie §5 bước tìm cơ hội (bước 2: pain-point mining) — these 2 prompts are the accelerated, structured version of that step. Tie [[angles]] §Belief-shift diagnosis (30-min audience diagnosis before writing) — same concept, AI does the research. Tie [[google-ads]] §ICP cluster.

## Competitor weakness profile — Opus 5 + Google Ads MCP ([[ecomamin-competitor-weakness-opus-mcp]])
eCom_Amin (2026-08-17): prompt Opus 5 được nối trực tiếp vào Google Ads account qua MCP → đọc live auction insights → research toàn bộ profile đối thủ → biến điểm yếu của họ thành ad copy.

**Prompt nguyên văn (copy-paste):**
> *"Pull my auction insights data for the last 30 days. Identify the top 5 competitors by impression share in my non-branded campaigns. Then for each of the top 3, research: their homepage positioning and primary offer, their active Google ads from the transparency center, and their review sentiment on Amazon and Trustpilot. Identify the gap between their product promise and actual delivery. Compile into a conquest weakness file with specific attack angles."*

**Output:** "conquest weakness file" — gap giữa promise đối thủ và actual delivery từ review data thật.

**Case thật (supplement brand):** đối thủ #1 có 4.2★ Amazon nhưng 73% đánh giá 1★ đề cập cùng 1 vấn đề: capsule quá to để nuốt. Không có gì trên product page và ads đề cập. → angle được phát hiện: *"smallest capsule in the category"* → advertorial hook: *"if you have ever gagged on a horse pill supplement, you understand why capsule size matters more than dosage."*

**Tại sao mạnh hơn brainstorm thông thường:** angle không đến từ suy nghĩ — đến từ **review data thật của đối thủ**, khách hàng họ tự nói điều gì sai. Opus 5 cross-reference 100s reviews đồng thời (human researcher bỏ lỡ pattern mà model thấy ngay).

**Cũ vs Mới:** 3-4h manual research/đối thủ (đọc review, forum, cross-reference) → **1 prompt, ~30 phút**. Tie §5 bước tìm cơ hội (bước 5: reverse-engineer góc thắng từ brand liền kề) — workflow này là bản **nhanh + live-data** của bước 5, áp cho competitor trực tiếp thay vì brand liền kề. Tie [[google-ads]] §Competitor defense protocol + §Transparency Center — Opus 5 MCP đọc Transparency Center tự động thay vì làm tay.

## Claude 6-step: VOC → angles → keywords → creatives → pages ([[ecomamin-claude-6step-ecom-workflow]])
eCom_Amin: quy trình dùng Claude ĐÚNG trong ecom — không phải để viết ad (phần nhỏ nhất), mà để research, angles, keywords, creatives, landing pages từ customer's own words.

**6 bước:**
1. **High-level research (Claude Project)** — tạo Claude Project cho niche, drop vào: reviews của mình, bad reviews của đối thủ, Reddit threads, support emails. Hỏi: ai mua, tại sao, họ đã thử gì trước, điều gì suýt ngăn họ. Output: buyer types + problems viết bằng ngôn ngữ người thật dùng. Mọi thứ tiếp theo build từ đây.
2. **Competitor research (trendtrack MCP)** — kết nối trendtrack MCP để pull live ads đối thủ đang chạy, hoặc paste từ Google Ads Transparency Center + product page + offer. Hỏi: angle họ lead với là gì, offer họ push là gì, họ KHÔNG BAO GIỜ đề cập điều gì. Gap = chỗ angle của mình đến từ.
3. **Angle map** — group mọi lý do mua thành angles: pain / use case / who it's for / benefit / comparison. Mỗi angle kèm EXACT customer phrase đứng sau nó → biết cái nào thật, cái nào Claude tự bịa. 1 angle = 1 title + 1 ad + 1 creative + 1 page.
4. **Keyword sorting (Keyword Planner + Search Terms Report 90 ngày)** — Claude sort theo intent: problem search / category search / best+comparison / ready-to-buy / brand+competitor. Flag: search terms đã convert → target đúng; junk → negative. Tie [[google-ads]] §Keyword layers by awareness stage.
5. **Creatives (revana MCP)** — kết nối revana MCP. Input: 1 angle + customer phrases + offer thật + swipe winning creatives đang chạy. Output: volume creative off real winners. Claude cho volume, operator quyết định cái nào live. Tie [[creative-testing]] §AI-assisted ad production.
6. **Landing pages** — cùng angle + cùng customer phrases → page khớp traffic intent: problem search → advertorial; "best" search → comparison page. Feed vào Claude winning landing page structures từ swipe file. Rule: đừng để Claude bịa review, số liệu, claim — nếu không có trong input thì không lên page. Tie [[funnel-and-landing]], [[presell-pages]].

**Core thesis:** feed customer's OWN words first → Claude research/angle/keyword/creative/page từ đó. Hầu hết store dùng Claude viết ad = phần nhỏ nhất. Quy trình này dùng toàn bộ pipeline từ VOC đến landing page.

> [!note] MaxPro
> Claude Project MaxPro: load reviews + bad reviews đối thủ Amazon + Reddit dog grooming → bước 1 ra buyer types thật. Keyword planner export + 90-ngày search terms → bước 4 sort intent → tích hợp vào [[google-ads]] §Keyword layers. trendtrack MCP → bước 2 pull active ads đối thủ cùng category.
