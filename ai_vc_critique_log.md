# AI VC Critique Log

## Original Pitch
### Pitch Memo Gốc:
    # Pitch Memo - Smart Radiology
    **Nền tảng luyện đọc phim X-quang/CT/MRI với Socratic feedback tức thì cho sinh viên y và bác sĩ nội trú Việt Nam**

    Bọn em là Smart Radiology. Bọn em giúp 50,000 SV y Việt Nam phá thói quen đoán bệnh sớm khi đọc phim X-quang/CT/MRI, bằng AI 3-agent giáo dục chẩn đoán theo từng bước. ARPU 50k/SV/tháng, LTV/CAC ~3.5x. Gọi vốn 2 tỷ VND cho runway 12 tháng.

    ---

    ## 1. THE PROBLEM

    **Sinh viên y Việt Nam đang luyện đọc phim sai cách và không ai nói cho họ biết.**

    **Concrete numbers:**

    - 72% SV y báo cáo nhận quá ít đào tạo chẩn đoán hình ảnh trong toàn bộ chương trình 6 năm [10], gap được xác nhận bởi khảo sát quốc gia tại Mỹ và phản ánh đúng thực trạng tại Việt Nam.
    - Việt Nam chỉ có ~2,000 bác sĩ chẩn đoán hình ảnh trên cả nước, tỷ lệ thấp nhất ASEAN, dẫn đến mỗi giảng viên CĐHA tại các trường y top như HMU, UMP phải kèm 30-50 sinh viên/lớp [3], [4].
    - **2-3 giờ/case study** là thời gian sinh viên bỏ ra để đọc 1 case một mình khi không có ai review, không có feedback theo từng bước.
    - Đào tạo truyền thống tại VN vẫn passive learning [8]: Sinh viên ngồi nghe giảng case xong → tự về nhà luyện → lên lớp lại nghe giảng. Loop này không có chỗ nào để giảng viên thấy SV đang suy luận sai ở bước nào.
    - Cộng thêm việc phần kiến thức chẩn đoán hình ảnh rời rạc ở các môn liên quan đến khoa khác nhau, dẫn đến khi đi lâm sàng sinh viên cần phải tốn thời gian tìm lại tài liệu để ôn tập kiến thức cũ. 

    **Pain point cốt lõi:**

    Khi không có feedback tức thì, SV hình thành thói quen tư duy nguy hiểm: nhìn ảnh → đoán bệnh ngay (premature closure), bỏ qua quy trình systematic reading. Đây là một vấn đề được ghi nhận rõ trong y văn: mối quan hệ giữa confidence và competence của SV CĐHA bị lệch nghiêm trọng khi thiếu cơ chế feedback chuẩn. Đến khi đứng trước bệnh nhân thật, thói quen này không tự sửa được và đó là lúc chẩn đoán sai xảy ra.

    **Tại sao đây là vấn đề economic, không chỉ educational:**

    - Việt Nam có >50,000 sinh viên y đang theo học, cho thấy demand đào tạo chất lượng cao là khổng lồ.
    - Bộ Y tế đã chính thức cảnh báo về chất lượng đào tạo ngành y [2], đây là vấn đề cấp quốc gia, không phải pain point ngách.
    - Mỗi bác sĩ ra trường thiếu kỹ năng dẫn đến chi phí xã hội kéo dài qua nhiều năm residency.

    Vấn đề thực sự không phải "thiếu kiến thức" hay "thiếu cases", mà là thiếu cơ chế feedback từng bước trong quá trình luyện. Đây là gap không một sản phẩm tiếng Việt nào hiện đang giải quyết.

    ---

    ## 2. THE INSIGHT

    Insight phản trực giác:

    "Sinh viên y không thiếu cases. Họ thiếu một người đủ kiên nhẫn để cắt ngang giữa lúc họ đang suy luận sai."

    Bọn em đặt giả thuyết rằng nguyên nhân sâu xa của vấn đề trong Section 1 không nằm ở số lượng case study, cũng không nằm ở chất lượng nội dung lý thuyết. Nó nằm ở  thói quen tư duy được hình thành trong những giờ tự học không có ai giám sát.

    Khi một sinh viên đọc một phim X-quang ngực mà không có ai bên cạnh, họ đi theo lối tắt tự nhiên của não bộ: nhìn - nhận diện - kết luận. Lối tắt này hiệu quả với người đã thành thạo, nhưng tai hại với người mới học. Sinh viên không bao giờ luyện được quy trình đọc có hệ thống (systematic reading) vì không ai bắt họ phải giải thích từng bước. Đến năm thứ 6, thói quen này đã ăn sâu và gần như không thể sửa.

    Vì sao mọi competitor không giải bài toán này:
        - Radiopaedia, AMBOSS, Osmosis và các platform giáo dục y khoa hàng đầu đều theo cùng một công thức: tăng số lượng case, tăng chất lượng annotation, tăng độ phong phú của chương trình dạy. Bọn em cho rằng đây là cách tối ưu input và nó đã chạm trần. Một sinh viên đọc 100 case trên Radiopaedia vẫn đoán bệnh sớm như khi đọc 10 case, vì cấu trúc tư duy không thay đổi.
        - ChatGPT và các LLM thông dụng còn tệ hơn cho mục đích giáo dục: chúng trả lời đáp án ngay khi được hỏi và cần người dùng mất thời gian yêu cầu thêm mới giải thích chi tiết hơn hay đánh giá luồng suy nghĩ của người dùng. 
        - Cách tiếp cận đúng là ép sinh viên giải thích quá trình suy luận và xen vào ngay khi họ sai một bước nhỏ, trước khi sai số tích lũy thành kết luận sai. Đây là phương pháp Socratic dạy y khoa cổ điển, đã được chứng minh hiệu quả trong y văn hiện đại [9].
        - Nhưng Socratic method có một vấn đề kinh tế nghiêm trọng: nó không scale. Một bác sĩ chẩn đoán hình ảnh chỉ có thể Socratic 1-2 sinh viên cùng lúc. Việt Nam có ~50,000 sinh viên y nhưng chỉ có ~2,000 bác sĩ CĐHA [6], không có cách nào để mỗi sinh viên có đủ giờ Socratic với một bác sĩ thật.
    Đây chính là chỗ AI tạo ra giá trị duy nhất không thể thay thế: không phải để chẩn đoán, không phải để trả lời, mà để scale Socratic method tới từng sinh viên, 24/7, ở chi phí khả thi.

    ---

    ## 3. THE SOLUTION

    **Smart Radiology là gì:**

    Một web app AI tích hợp 3 agent dẫn sinh viên y qua từng bước trong pipeline chẩn đoán hình ảnh, không cho phép skip bước, không cho phép chẩn đoán ngay theo thói quen.

    ### Kiến trúc 3-agent

    | Agent | Vai trò | Khi nào activate |
    |---|---|---|
    | **Computer Vision Agent** | Nhận diện ảnh y tế (X-quang, CT, MRI), xác định bất thường... nhằm tạo chuẩn tham khảo câu trả lời | Khi SV upload/select case |
    | **Socratic Agent** | Dẫn sinh viên qua quy trình đọc ảnh có hệ thống qua 6 bước (đặt câu hỏi): Observe - Describe - Intepret - Hypothesis - DDx - Conclusion | Suốt quá trình SV đọc case |
    | **LLM Agent** | Đối chiếu reasoning của sinh viên với ground truth, chỉ ra chỗ sai, giải thích | Sau mỗi bước Socratic + cuối case |

    ### MVP scope

    - **20-30 cases phổ biến nhất** theo khoa: Pneumonia, Pleural effusion, Pneumothorax (Hô hấp); Fracture, Dislocation (Cơ-xương-khớp); Brain tumor, Stroke (Thần kinh); Acute abdomen findings (Tiêu hóa)
    - Mỗi case được xem xét bởi bác sĩ chẩn đoán Việt Nam,ground truth là human-validated, không phải AI hallucination
    - Web-first (laptop/tablet trong giờ học), mobile-friendly cho luyện ngoài giờ

    ### Differentiator

    | Feature | ChatGPT/Gemini | Radiopaedia | AMBOSS | **Smart Radiology** |
    |---|---|---|---|---|
    | Step-by-step Socratic | Trả lời ngay | Static text | MCQ-based | Multi-turn conversation |
    | Computer Vision nhận diện ảnh | General | Không có | Không có  | Specialized CV agent |
    | Tiếng Việt native | Có | Tiếng Anh | Tiếng Anh/Đức | Có |
    | Bác sĩ Việt review ground truth | Không | Cộng đồng global | Không | Mỗi case |
    | Các bệnh phổ biến VN (lao phổi, sốt xuất huyết) | Bias dataset Mỹ | Có nhưng ít | Hiếm | Focus chính |
    | Identity-safe positioning | Dùng AI | Neutral | Neutral | Luyện như thi vấn đáp |

    **KHÔNG phải:**

    - Không phải tool chẩn đoán cho bác sĩ thật (Smart Radiology lai giữa Edtech và Medtech, thiên về tool giáo dục hơn, không đưa ra chẩn đoán thật)
    - Không thay thế giảng viên, chỉ là hỗ trợ thực hành.


    ## 4. WHY NOW

    **1. Thị trường online radiology education global đang bùng nổ.**

    Theo GlobeNewswire, thị trường nền tảng giáo dục CĐHA online toàn cầu sẽ đạt $3.35 tỷ vào 2030, được thúc đẩy bởi AI-powered training và CME demand [7]. Việt Nam là một trong những thị trường có growth rate cao nhất ASEAN nhưng chưa có ai có ai làm local.

    **2. Cost của medical vision AI giảm 10× chỉ trong 12 tháng.**

    - 2024: GPT-4 Vision $0.01-0.03/image, MedVLM-R1 chưa public, không có model medical vision open-source.
    - 2026: GPT-4o Vision $0.003/image, **MedVLM-R1 + MedGemma open-source self-hostable trên ZeroGPU**. Cost/case session từ $0.50-1.00 xuống $0.10.

    **Hệ quả:** Unit economics cho EdTech medical AI lần đầu khả thi ở mức sinh viên hay các trường y Việt Nam có thể chi trả (~50-100k VND/tháng với mỗi sinh viên).


    **3. Bộ Y tế VN đã đặt cải thiện chất lượng đào tạo y khoa thành ưu tiên quốc gia [11].**

    Báo cáo "8 kết quả nổi bật ngành y tế năm 2024" của Bộ Y tế nêu rõ định hướng tăng cường ứng dụng công nghệ trong đào tạo và khám chữa bệnh, tạo cơ hội cho việc tích hợp AI trong giáo dục y khoa

    ---

    ## 5. TRACTION

    Ở giai đoạn pre-seed, bọn em hiểu "traction" có nghĩa là bằng chứng team có thể execute và bài toán giải được về kỹ thuật, không phải doanh thu.

    ### Technical feasibility:

    Các foundation models cần đều đã tồn tại và open-source:

    - **MedGemma** (Google DeepMind, 2024): Vision-language model cho radiology, self-host được trên ZeroGPU → CV Agent.
    - **GPT-4o + Claude Sonnet 4**: Đã chứng minh khả năng hội thoại Socratic 5-7 vòng → Socratic Agent.


    ### Unit economics estimate (Year 1, conservative)

    | Metric | B2C (SV trực tiếp) | B2B (Trường y license) |
    |---|---|---|
    | ARPU | 50,000 VND/SV/tháng | 50M VND/trường/tháng |
    | CAC | 80,000 VND/user | 80M VND/trường |
    | Monthly churn | 8% | <2% |
    | LTV/CAC | ~3.5× | ~5-6× |


    ## 6. THE ASK

    **Bọn em đang raise vòng pre-seed: 2 tỷ VND (~$80,000)** để build MVP và validate qua pilot đầu tiên.

    ### Cụ thể cần

    | Resource | Số lượng | Mục đích |
    |---|---|---|
    | **Vốn** | 2 tỷ VND | 12 tháng runway |
    | **Pilot customer** | 1 trường y | Validate core hypothesis |
    | **Medical advisors** | 2-3 bác sĩ CĐHA senior | Content quality + credibility |
    | **Mentors** | 1 founder EdTech VN, 1 bác sĩ-CEO HealthTech | Strategic guidance |

    ## Phân bổ 2 tỷ:

    Team 1 tỷ (50%): Match với Fixed Cost ~170tr/tháng × 6 tháng MVP build
    Data 400tr (20%): annotate 100-150 cases với bác sĩ CĐHA
    Infrastructure 350tr (17.5%) — setup GPU + Supabase + HF Pro
    Markting 200tr (10%): Workshop, marketing, pilot ops
    Buffer 50tr (2.5%): compliance, contingency

    ### Milestones cam kết trong 12 tháng

    | Quarter | Milestone |
    |---|---|
    | **Quý 1** | MVP 3-agent pipeline live + 50 cases mẫu |
    | **Quý 2** | Đại học y pilot (60 SV, 8 tuần) để validate Aha Moment ≥ 40% cohort |
    | **Quý 3** | 200+ cases library; Sean Ellis Test ≥ 40%; bắt đầu B2B outreach các trường y công |
    | **Quý 4** | 500+ active users, ≥ 1 trường ký LOI, ready for seed round $300k-$500k |


    ## 6. References

    [1] World Health Organization Vietnam, "Health Workforce," WHO Vietnam, 2017. [Online]. Available: https://www.who.int/vietnam/vi/health-topics/health-workforce

    [2] Bộ Y tế, "Siết chất lượng đào tạo ngành y, đừng thả gà ra đuổi," Soha.vn, 2023. [Online]. Available: https://soha.vn/siet-chat-luong-dao-tao-nganh-y-dung-tha-ga-ra-duoi-198251201080812642.htm

    [3] Tuổi Trẻ, "Ngành y khoa Trường Đại học Y Hà Nội có điểm chuẩn 26.55 đến 28.27," Tuổi Trẻ Online, Aug. 2024. [Online]. Available: https://tuoitre.vn/nganh-y-khoa-truong-dai-hoc-y-ha-noi-co-diem-chuan-26-55-den-28-27-20240817170456523.htm

    [4] Đại biểu Nhân dân, "Điểm chuẩn năm 2024 của các trường Đại học Y Dược trên cả nước," Đại biểu Nhân dân Online, 2024. [Online]. Available: https://daibieunhandan.vn/diem-chuan-nam-2024-cua-cac-truong-dai-hoc-y-duoc-tren-ca-nuoc-10344232.html

    [5] Đại học Y Dược TP. Hồ Chí Minh, "Thành tựu — Chương trình đào tạo y đa khoa," UMP, 2024. [Online]. Available: https://ump.edu.vn/gioi-thieu/thanh-tuu

    [6] N. T. Nguyen et al., "Shortage of Radiologists in Vietnam: Current Status and Solutions," *Korean Journal of Radiology*, vol. 24, 2023. [Online]. Available: https://pmc.ncbi.nlm.nih.gov/articles/PMC10613840/

    [7] GlobeNewswire, "Online Radiology Education Platforms Market Set to Reach $3.35 Billion by 2030 as AI-Powered Training and CME Demand Drive Growth," GlobeNewswire, Mar. 2025. [Online]. Available: https://www.globenewswire.com/news-release/2025/03/21/3046900/28124/en/Online-Radiology-Education-Platforms-Market-Set-to-Reach-3-35-Billion-by-2030-as-AI-Powered-Training-and-CME-Demand-Drive-Growth.html

    [8] C. Straus et al., "Radiology Education in Medical School: A Survey of Current Practices," *Academic Radiology*, vol. 30, no. 10, pp. 2345–2352, Oct. 2023. [Online]. Available: https://www.sciencedirect.com/science/article/abs/pii/S1076633223005184

    [9] M. Gunderman and A. Siddiqui, "Case-Based Learning in Radiology: Impact on Confidence and Engagement," PMC, 2022. [Online]. Available: https://pmc.ncbi.nlm.nih.gov/articles/PMC9054973/

    [10] E. M. Rohren et al., "A Call to Action: National Survey of Teaching Radiology Curriculum to Medical Students," *Journal of Clinical Imaging Science*, vol. 12, 2022.

    [11] Bộ Y tế, "8 kết quả nổi bật ngành y tế năm 2024," Báo Chính phủ, 2024.

    [12] L. E. Gutierrez et al., "Improving the Relationship Between Confidence and Competence: Implications for Diagnostic Radiology Training From the Psychology and Medical Literature," *Academic Radiology*, vol. 28, no. 5, pp. 701–709, May 2021.


### Twitter Pitch Gốc
    Bọn em là Smart Radiology, gọi 2 tỷ VND với traction ARPU 50k/SV/tháng, LTV/CAC ~3.5x. Bọn em giúp 50,000 SV y Việt Nam phá thói quen đoán bệnh sớm khi đọc phim X-quang/CT/MRI, bằng AI 3-agent giáo dục chẩn đoán theo từng bước. Đây là cơ hội củng cố chất lượng của giáo dục y khoa Việt Nam qua chẩn đoán hình ảnh từng bước.

## AI Log:
    Alright. Coffee's cold, it's 4pm, you're pitch #51 this week. Let me put on the jaded partner hat and tear into this.

    ---

    ## 1. THE 8-SECOND TEST: **FAIL**

    Your first sentence is 47 words long, mixes Vietnamese and English, leads with "Bọn em là Smart Radiology" (who?), then dumps fundraise amount, ARPU, and LTV/CAC ratios before I know what you do. By word 30 I've already opened the next deck.

    **The problem:** You're trying to fit the entire memo into one sentence. A Twitter pitch isn't a compressed memo — it's a hook. You buried the actual product ("AI Socratic tutor for radiology") behind metrics I don't care about yet because I don't believe the company exists.

    Also: you said "traction ARPU 50k/SV/tháng" — that's not traction, that's a *price*. Traction is "300 paying students." You don't have traction. Don't claim it.

    Compare the energy: *"Vietnam has 50,000 med students and 2,000 radiologists. They learn to read X-rays by guessing. We built an AI that won't let them skip steps."* That earns 50 more seconds. Yours doesn't.

    ---

    ## 2. THE INSIGHT TEST: **B-, dressed up as A**

    Your stated insight: *"Sinh viên y không thiếu cases. Họ thiếu một người đủ kiên nhẫn để cắt ngang giữa lúc họ đang suy luận sai."*

    That's actually a decent insight — it reframes the problem from content supply (what Radiopaedia solves) to interruption-of-reasoning (what no one solves). I'll give you that.

    **But here's where it falls apart:** every AI tutoring startup this week claims "Socratic method, but scaled by AI." Khanmigo says it. MATHGPT says it. Three med-ed pitches I heard Tuesday said it. Your insight isn't *Socratic-at-scale* — that's table stakes now. Your *real* non-obvious insight, buried in Section 2, is:

    > "AI's unique value isn't diagnosis or answers — it's interrupting wrong reasoning before the error compounds."

    That's sharper. That's the *premature closure* angle. Lead with that. The cognitive-habit-formation framing is what makes this different from "ChatGPT but for radiology."

    **Skeptic pushback I'd hit you with:** How do you know students will tolerate being interrupted? Friction is the whole reason they avoid the textbook. Your product *is* friction. What's your evidence they'll choose pain over Radiopaedia?

    ---

    ## 3. THE OPENAI THREAT: **You haven't answered this. At all.**

    OpenAI ships "Study Mode for Medical Imaging" next Tuesday with GPT-5 Vision, multilingual including Vietnamese, free for students. What happens to you?

    Your memo's implicit answers:
    - *"Tiếng Việt native"* — OpenAI does Vietnamese fine. Weak.
    - *"Vietnamese doctors review ground truth"* — okay, this is real, but 100-150 cases is not a moat, it's a weekend project for a well-funded competitor.
    - *"Bias toward Vietnamese diseases (TB, dengue)"* — stronger, but you'd need to prove the dataset is meaningfully different, not just relabeled.

    **The honest moat you haven't articulated:**
    1. **Distribution into Vietnamese med schools** — relationships with HMU, UMP, Vingroup. OpenAI can't replicate this from SF.
    2. **Curriculum alignment** — if you become the official practice tool tied to Vietnamese board exams, switching cost is institutional, not individual.
    3. **Pedagogical IP** — the 6-step Observe→Conclusion framework, validated by Vietnamese radiology faculty, becomes the standard. This is defensible *if* you actually publish it and get adoption.

    You wrote none of this in the pitch. You wrote feature comparisons. **Features are not moats.** A B2B-into-institutions story is your moat. Tell it.

    ---

    ## 4. THE NUMBERS TEST: **Mostly fiction, and you know it**

    Let me go through these:

    **"ARPU 50k VND/SV/tháng"** — Based on what? You have zero paying users. This is a hypothesis, not a number. Vietnamese med students are price-sensitive; AMBOSS is ~$30/month and most of them pirate it. What's your evidence 50k sticks?

    **"LTV/CAC ~3.5x"** — With 8% monthly churn (also assumed), LTV ≈ 12.5 months × 50k = 625k. CAC of 80k gets you 7.8x, not 3.5x. Your own math doesn't agree with itself, *or* you're hiding gross margin assumptions. Either way, a partner will catch this in 30 seconds.

    **"50,000 SV y Việt Nam"** — TAM, fine. But your *serviceable* market in Year 1 is one pilot school = ~600 students. Don't wave the 50k number around like it's addressable.

    **"CAC 80k VND/user"** — How? Through what channel? Vietnamese med students are reachable through Facebook groups and university partnerships, sure, but 80k assumes organic + referral working at scale. You haven't run a single ad.

    **"B2B ARPU 50M VND/trường/tháng"** — This is the only number that could be real, and it's the one you should be obsessing over. One school = 1000 B2C users in revenue. Why is your pitch B2C-first?

    **What's defensible:** the macro stats (2,000 radiologists, 72% under-trained, $3.35B market by 2030 [citation 7]). Those are sourced.

    **What's not:** every unit economic number. Label them as **projections** or you lose credibility.

    ---

    ## 5. THE WEAKEST LINE

    > *"Bọn em là Smart Radiology, gọi 2 tỷ VND với traction ARPU 50k/SV/tháng, LTV/CAC ~3.5x."*

    Three failures in one sentence:
    1. **"Traction ARPU"** — these aren't traction.
    2. **Leading with the ask** — desperate, and tells me nothing about why the company should exist.
    3. **Acronyms before context** — LTV/CAC means nothing if I don't know what you sell.

    **Rewrite:**

    > *"Việt Nam có 50,000 sinh viên y nhưng chỉ 2,000 bác sĩ chẩn đoán hình ảnh. Sinh viên học đọc phim bằng cách đoán — và không ai sửa kịp trước khi thói quen này thành phản xạ. Smart Radiology là AI Socratic tutor ép họ giải thích từng bước, dừng họ lại đúng lúc họ sắp sai. Pilot với 1 trường y trong Q2. Raise 2 tỷ VND."*

    Same character budget. Problem first, insight second, product third, ask last. That's the order that earns 50 more seconds.

    ---

    ## The brutal summary

    You have a **real problem**, a **decent insight buried under jargon**, **no traction**, **fictional unit economics**, and **no articulated moat against OpenAI**. The bones are good — Vietnamese-market focus, institutional B2B path, pedagogical framework — but your pitch is selling the wrong things in the wrong order.

    Go fix the moat story. Stop calling projections "traction." And cut the first sentence in half.

    I'd take a second meeting if you came back with: *one signed LOI from a med school*, *honest labeling of projections vs. actuals*, and *a clear answer to "why can't OpenAI do this."* Without those three, this is a pass.

    Now get out of my office. Send the next founder in.

## Đã sửa trong các file pitch_memo.md và twitter_pitch.md

## Feedback mới:
    ## 1. THE 8-SECOND TEST

    **Did the first sentence earn another 50 seconds?**

    **Almost. But not quite.**

    Your first sentence has the right ingredients: big market, sharp constraint, local context.

    > “Việt Nam mình đang có 50,000 sinh viên y, nhưng chỉ có 2,000 bác sĩ chẩn đoán hình ảnh để dạy các em đọc phim.”

    That is a **good opening statistic**, but it still sounds like a generic “teacher shortage” pitch. I have heard this version 20 times this week:

    > “There are X learners and only Y experts, so we use AI to scale tutoring.”

    That alone does **not** make me lean forward.

    The better hook is actually the second part:

    > Students are not just underserved; they are forming a dangerous diagnostic habit: **looking at the image and jumping straight to a conclusion**.

    That is more specific, more painful, and more investable. Your memo says the core pain is not lack of cases, but lack of step-by-step feedback before premature closure becomes reflexive. That is the real wedge. 

    **Rewrite the opening:**

    > “Most radiology learning tools give students more cases. Our bet is that Vietnamese medical students don’t need more images first — they need to stop building the habit of jumping from image to diagnosis without reasoning.”

    Then bring in the 50,000 vs 2,000 number.

    Right now, your first sentence earns me maybe **20 more seconds**, not 50. The founder version sounds informed. The investor version needs sharper causality.

    ---

    ## 2. THE INSIGHT TEST

    **The one non-obvious insight:**

    > AI’s value here is not giving the answer. It is delaying the answer until the student has shown their reasoning.

    That is good.

    Your memo phrases it as:

    > “AI's unique value cho giáo dục y khoa không phải là trả lời nhanh hơn, mà là can thiệp đúng lúc trước khi sai số reasoning tích lũy thành kết luận sai.” 

    That is the strongest insight in the whole pitch.

    But you weaken it by surrounding it with obvious AI-founder language: “3-agent,” “Computer Vision Agent,” “LLM Agent,” “Socratic Agent,” “AI-powered training,” “multi-turn forced reasoning.” I do not care that it is 3 agents. Every weak AI pitch is now “multi-agent.”

    The actual insight is pedagogical, not technical:

    > Novices should not be allowed to behave like experts. Experts can pattern-match; students must reason step by step.

    That is non-obvious enough to be interesting.

    But the part that is still unproven is this:

    > “Students will choose being forced to explain over the convenience of ChatGPT.”

    That is a real hypothesis. Your memo admits this still needs validation in pilot. Good. Keep that honesty. 

    My pushback: **is this a company or just a feature inside a medical education platform?**

    If the insight is “force reasoning before answer,” then AMBOSS, Osmosis, Radiopaedia, ChatGPT Study Mode, or a university LMS could copy the workflow. Your insight is strong, but insight alone is not a moat.

    ---

    ## 3. THE OPENAI THREAT

    **If OpenAI shipped “Medical Imaging Study Mode” next week, what is your moat?**

    Your current answer is:

    > distribution + curriculum integration in Vietnam, localized pedagogy, Vietnamese case dataset, Vietnamese-native UX. 

    That is the correct category of answer. But it is still mostly aspirational.

    Here is how I would pressure-test you:

    **Question 1: What relationship do you actually have today?**
    Your memo says you are “building relationships” with lecturers and do not yet have LOIs, paying users, or committed radiologists.  So today, distribution is not a moat. It is a hope.

    **Question 2: Why can’t OpenAI or a local university partner copy the 6-step workflow?**
    Observe → Describe → Interpret → Hypothesis → DDx → Conclusion is useful, but not defensible by itself. If this is your “pedagogical IP,” I need evidence that it is uniquely validated, adopted, assessed, and embedded into exams or coursework.

    **Question 3: What data do you own that OpenAI cannot get?**
    “Vietnamese diseases like TB and dengue” is directionally interesting, but not enough. You need proprietary, reviewed, localized teaching cases with student reasoning traces: where students make mistakes, which prompts correct them, and what improves over time. The moat is not the image dataset. The moat is the **student misconception dataset**.

    **Question 4: What prevents students from using ChatGPT anyway?**
    If a student wants the answer, they will paste the case into GPT. Your product must win because teachers assign it, grade it, track progress, or integrate it into class. Otherwise, OpenAI wins B2C.

    Forced founder answer should be:

    > “If OpenAI ships this next week, we lose generic B2C tutoring. We only win if we become the assessment and practice layer for Vietnamese medical schools: local curriculum, lecturer dashboards, validated Vietnamese cases, and longitudinal student reasoning data. Our moat is not the model. It is institutional workflow plus proprietary mistake patterns from Vietnamese learners.”

    That is much stronger than “Vietnamese-native UX.”

    ---

    ## 4. THE NUMBERS TEST

    Your traction is honest, which I respect. But as an investor, I would hit the brakes hard.

    You currently have:

    * Technical prototype
    * Foundation models tested
    * Database schema
    * Early lecturer relationships
    * No paying users
    * No LOI
    * No committed radiologist reviewers
    * No pilot yet 

    That is not traction. That is **pre-traction build progress**.

    Do not call technical feasibility “traction.” Call it “build progress.” Investors punish founders who blur those.

    ### Pushbacks on the numbers

    **50,000 medical students**
    This is a TAM opening, not a buying market. How many are clinical-year students who actually need radiology? How many would pay monthly? How many universities can approve software? How many cases per month do they study?

    **2,000 radiologists**
    Good shortage stat, but I would ask: how many of them actually teach? If only a small subset are academic radiologists, the ratio may be even worse — or your number may be irrelevant to teaching capacity.

    **2–3 hours per case study**
    This feels weak unless measured. Where did this come from? Survey? Interview? Founder guess? If it is anecdotal, say so. Do not present it like a hard number.

    **50,000 VND/month B2C ARPU**
    Possible, but unvalidated. Medical students may say yes in interviews and churn after exam season. I would want willingness-to-pay tests, not benchmarks against AMBOSS/Osmosis, because those products serve different markets and purchasing power.

    **50M VND/school/month B2B**
    This is the shakiest number. Vietnamese universities paying 600M VND/year for an unproven education tool? Maybe, but you need procurement reality. Who signs? Department? Faculty? University? Hospital? Ministry? How long is the sales cycle?

    **80M VND CAC per school**
    This is a spreadsheet number. In institutional EdTech, CAC is not just workshops and relationships. It is pilots, admin cycles, custom requests, compliance, training, and long delays.

    **12-month milestones**
    Q2 pilot with 60 students is plausible. Q4 “500+ active users and ≥1 school LOI” is also plausible. But “200+ cases library” by Q3 with doctor review may be harder than you think if you do not yet have committed reviewers. 

    The number I would care about most is not user count. It is:

    > Can students improve systematic reasoning after using the product compared with normal self-study?

    Your pilot should measure:

    * completion rate per case
    * number of premature-closure attempts blocked
    * improvement from first to final answer
    * pre/post diagnostic reasoning score
    * lecturer-rated usefulness
    * repeat usage without being forced

    Without that, you have an AI demo, not a company.

    ---

    ## 5. THE WEAKEST LINE

    The line I would push back on hardest:

    > “Bài toán còn lại không phải ‘AI làm được không’ mà là ‘phương pháp sư phạm có hiệu quả với SV Việt Nam không’.” 

    This is too confident.

    AI “working” in a demo is not the same as working in medical education. Medical imaging is high-trust. If the AI gives subtly wrong feedback, students may learn bad habits faster. Your CV agent, case ground truth, hallucination control, and assessment reliability are not solved just because MedGemma, MedVLM-R1, GPT-4o, or Claude can run.

    **Investor reaction:**
    No. The AI feasibility risk is absolutely still alive.

    **Rewrite:**

    > “The first technical prototype shows the workflow is possible, but the real risk is whether AI feedback can be accurate, safe, and educationally useful enough for Vietnamese medical schools. The pilot is designed to validate that, not assume it.”

    That sounds much more mature.

    ---

    ## Brutal summary

    This is **not a bad pitch**. It is much better than “LLM for healthcare education.” The core insight is real: students need structured reasoning feedback, not faster answers.

    But right now, the pitch is overclaiming in three places:

    1. **Moat:** You do not have one yet. You have a plausible path to one.
    2. **Traction:** You have prototype progress, not traction.
    3. **Technical risk:** You are treating model availability as validation. It is not.

    The sharper pitch is:

    > “We are not building ChatGPT for radiology. We are building the reasoning-practice layer for Vietnamese medical schools, starting with radiology, where students must show their thinking before they can see the answer. The product becomes valuable if lecturers use it to see where students reason incorrectly — not just whether they got the diagnosis right.”

    That is the company. The rest is implementation.

