# Pitch Memo - Smart Radiology

**AI Socratic tutor cho sinh viên y Việt Nam: ép giải thích từng bước khi đọc phim X-quang/CT/MRI, dừng lại đúng lúc sai trước khi thói quen đoán bệnh sớm thành phản xạ.**

Việt Nam có 50,000 sinh viên y nhưng chỉ ~2,000 bác sĩ chẩn đoán hình ảnh. Sinh viên học đọc phim bằng cách đoán và không ai sửa kịp trước khi thói quen này thành phản xạ. Smart Radiology xây AI tutor 3-agent ép sinh viên đi qua 6 bước reasoning có hệ thống, can thiệp ngay khi suy luận lệch hướng. Bọn em đang ở giai đoạn pre-seed với prototype kỹ thuật và đang tìm 2 tỷ VND để build MVP + chạy pilot đầu tiên.

---

## 1. THE PROBLEM

**Sinh viên y Việt Nam đang luyện đọc phim sai cách và không ai nói cho họ biết.**

Concrete numbers:

- 72% SV y báo cáo nhận quá ít đào tạo chẩn đoán hình ảnh trong toàn bộ chương trình 6 năm [10], gap được xác nhận bởi khảo sát quốc gia tại Mỹ và phản ánh đúng thực trạng tại Việt Nam.
- Việt Nam chỉ có ~2,000 bác sĩ chẩn đoán hình ảnh trên cả nước, tỷ lệ thấp nhất ASEAN [6], dẫn đến mỗi giảng viên CĐHA tại HMU, UMP phải kèm 30-50 sinh viên/lớp [3], [4].
- **2-3 giờ/case study** là thời gian sinh viên bỏ ra để đọc 1 case một mình khi không có ai review, không có feedback theo từng bước.
- Đào tạo truyền thống tại VN vẫn passive learning [8]: SV ngồi nghe giảng case → tự về luyện → lên lớp lại nghe giảng. Loop này không có chỗ nào để giảng viên thấy SV đang suy luận sai ở bước nào.
- Kiến thức chẩn đoán hình ảnh rời rạc giữa các môn lâm sàng, dẫn đến SV phải tự tổng hợp lại khi đi lâm sàng.

**Pain point cốt lõi:**

Khi không có feedback tức thì, SV hình thành thói quen tư duy nguy hiểm: nhìn ảnh → đoán bệnh ngay (premature closure), bỏ qua quy trình systematic reading. Y văn ghi nhận rõ: mối quan hệ giữa confidence và competence của SV CĐHA bị lệch nghiêm trọng khi thiếu cơ chế feedback chuẩn [12]. Đến khi đứng trước bệnh nhân thật, thói quen này không tự sửa được.

**Tại sao đây là vấn đề economic, không chỉ educational:**

- Việt Nam có >50,000 sinh viên y đang theo học → demand đào tạo chất lượng cao là khổng lồ.
- Bộ Y tế đã chính thức cảnh báo về chất lượng đào tạo ngành y [2], đây là vấn đề cấp quốc gia.
- Mỗi bác sĩ ra trường thiếu kỹ năng dẫn đến chi phí xã hội kéo dài qua nhiều năm residency.

Vấn đề không phải "thiếu cases" mà là **thiếu cơ chế feedback từng bước**. Không sản phẩm tiếng Việt nào hiện đang giải quyết.

---

## 2. THE INSIGHT

**"AI's unique value cho giáo dục y khoa không phải là trả lời nhanh hơn, mà là can thiệp đúng lúc trước khi sai số reasoning tích lũy thành kết luận sai."**

Khi một sinh viên đọc một phim X-quang ngực mà không có ai bên cạnh, họ đi theo lối tắt tự nhiên của não bộ: nhìn → nhận diện → kết luận. Lối tắt này hiệu quả với người đã thành thạo, nhưng tai hại với người mới học. Sinh viên không bao giờ luyện được systematic reading vì không ai bắt họ phải giải thích từng bước. Đến năm thứ 6, thói quen đã ăn sâu và gần như không thể sửa.

**Vì sao competitor không giải bài toán này:**

- **Radiopaedia, AMBOSS, Osmosis** tối ưu *input* (nhiều case hơn, annotation tốt hơn). Bọn em cho rằng cách này đã chạm trần, đọc 100 case không khác gì đọc 10 case nếu cấu trúc tư duy không thay đổi.
- **ChatGPT/Gemini** trả lời ngay khi được hỏi. Sinh viên dùng để lấy đáp án, không phải để học cách suy luận. Default behavior của LLM là *give the answer*, ngược với mục tiêu giáo dục.
- **Socratic method cổ điển** đã được chứng minh hiệu quả [9] nhưng không scale: 1 bác sĩ chỉ kèm 1-2 SV cùng lúc. Việt Nam: 50,000 SV / 2,000 BS CĐHA → toán không khả thi.

**Đây là chỗ AI tạo ra giá trị duy nhất không thể thay thế:** không phải để chẩn đoán, không phải để trả lời, mà để *scale phương pháp Socratic* tới từng SV, 24/7, ở chi phí khả thi.

**Non-obvious bet:** Sinh viên sẽ chọn việc bị AI ép giải thích hơn tiện nghi (ChatGPT cho đáp án) nếu được thiết kế giống thi vấn đáp với giảng viên giỏi. Đây là giả thuyết bọn em sẽ validate trong pilot.

---

## 3. THE SOLUTION

**Smart Radiology là gì:**

Web app AI 3-agent dẫn SV y qua từng bước trong pipeline chẩn đoán hình ảnh, không cho phép skip bước, không cho phép chẩn đoán ngay theo thói quen.

### Kiến trúc 3-agent

| Agent | Vai trò | Khi nào activate |
|---|---|---|
| **Computer Vision Agent** | Nhận diện ảnh y tế (X-quang, CT, MRI), xác định bất thường để tạo chuẩn tham khảo | Khi SV upload/select case |
| **Socratic Agent** | Dẫn SV qua 6 bước: Observe → Describe → Interpret → Hypothesis → DDx → Conclusion | Suốt quá trình SV đọc case |
| **LLM Agent** | Đối chiếu reasoning của SV với ground truth, chỉ ra chỗ sai, giải thích | Sau mỗi bước Socratic + cuối case |

### MVP scope (12 tháng tới)

- **20-30 cases** phổ biến nhất theo khoa: Pneumonia, Pleural effusion, Pneumothorax (Hô hấp); Fracture, Dislocation (Cơ-xương-khớp); Brain tumor, Stroke (Thần kinh); Acute abdomen findings (Tiêu hóa).
- Mỗi case được bác sĩ CĐHA Việt Nam review ground truth là human-validated, không phải AI hallucination.
- Web-first (laptop/tablet trong giờ học), mobile-friendly cho luyện ngoài giờ.

### Differentiator

| Feature | ChatGPT/Gemini | Radiopaedia | AMBOSS | **Smart Radiology** |
|---|---|---|---|---|
| Step-by-step Socratic forcing | Trả lời ngay | Static text | MCQ-based | Multi-turn forced reasoning |
| CV agent nhận diện ảnh | General | Không có | Không có | Specialized medical CV |
| Tiếng Việt native | Có (translation) | Tiếng Anh | Tiếng Anh/Đức | Có (native UX) |
| Bác sĩ Việt review ground truth | Không | Cộng đồng global | Không | Mỗi case |
| Bệnh phổ biến VN (lao, sốt xuất huyết) | Bias dataset Mỹ | Có nhưng ít | Hiếm | Focus chính |

**Smart Radiology KHÔNG phải:**

- Không phải tool chẩn đoán cho bác sĩ thật, đây là EdTech, không phải Medtech lâm sàng.
- Không thay thế giảng viên, chỉ hỗ trợ thực hành ngoài giờ.

---

## 4. WHY NOW

**1. Cost của medical vision AI giảm 10× chỉ trong 12 tháng.**

- 2024: GPT-4 Vision $0.01-0.03/image, không có model medical vision open-source khả dụng.
- 2026: GPT-4o Vision $0.003/image; **MedVLM-R1 + MedGemma open-source self-hostable trên ZeroGPU**. Cost/case session ước tính từ $0.50-1.00 xuống $0.10.

→ **Hệ quả:** Unit economics cho EdTech medical AI lần đầu khả thi ở mức SV Việt Nam có thể chi trả. Nếu pitch này được pitch năm 2023, không khả thi về mặt cost.

**2. Thị trường online radiology education đang bùng nổ.**

Theo GlobeNewswire, thị trường nền tảng giáo dục CĐHA online toàn cầu sẽ đạt $3.35 tỷ vào 2030, được thúc đẩy bởi AI-powered training và CME demand [7]. Việt Nam là một trong những thị trường có growth rate cao nhất ASEAN nhưng **chưa có ai làm local**.

**3. Bộ Y tế VN đặt cải thiện chất lượng đào tạo y khoa thành ưu tiên quốc gia [11].**

Báo cáo "8 kết quả nổi bật ngành y tế năm 2024" nêu rõ định hướng tăng cường ứng dụng công nghệ trong đào tạo và khám chữa bệnh, tạo cửa cho integration AI giáo dục y khoa vào chương trình chính thống.

---

## 5. TRACTION

Bọn em đang ở giai đoạn pre-seed. Không có user trả tiền, không có pilot đang chạy. Đây là những gì bọn em **thực sự có**:

**Đã có:**

- **Technical prototype** của 3-agent pipeline (Computer Vision + Socratic + LLM Agent) chạy trên FastAPI backend + React frontend.
- **Foundation models đã verify hoạt động:** MedGemma + MedVLM-R1 deploy thành công trên Hugging Face Spaces với ZeroGPU. GPT-4o + Claude Sonnet 4 đã test được khả năng hội thoại Socratic 5-7 vòng.
- **Database schema** 11-table Supabase/PostgreSQL cho case library multi-image.
- **Quan hệ ban đầu** với một số giảng viên tại trường y Việt Nam đang xây dựng để làm pilot Q2.

**Chưa có (và bọn em không giả vờ có):**

- Chưa có user trả tiền.
- Chưa có LOI từ trường y nào.
- Chưa có bác sĩ CĐHA commit review cases (đang outreach).
- Các con số ARPU/CAC/LTV ở Section 6 là **projection dựa trên benchmark thị trường**, không phải số đo được.

### Technical feasibility validated

Foundation models cần đều đã tồn tại và open-source:
- **MedGemma** (Google DeepMind, 2024): Vision-language model cho radiology, self-host trên ZeroGPU → CV Agent.
- **GPT-4o + Claude Sonnet 4**: Đã test được Socratic 5-7 vòng → Socratic Agent.

→ Bài toán còn lại không phải "AI làm được không" mà là "phương pháp sư phạm có hiệu quả với SV Việt Nam không", đây là cái bọn em sẽ test trong pilot.

---

## 6. PROJECTED UNIT ECONOMICS (assumptions, không phải số đo được)

Tất cả số dưới đây là **projection** dựa trên benchmark thị trường, sẽ được validate qua pilot:

| Metric | B2C (SV trực tiếp) | B2B (Trường y license) |
|---|---|---|
| Target ARPU | 50,000 VND/SV/tháng | 50M VND/trường/tháng |
| Estimated CAC | 80,000 VND/user (qua FB groups SV y + giảng viên) | 80M VND/trường (qua relationship + workshop) |
| Assumed monthly churn | 8% (B2C), <2% (B2B) | |
| Implied LTV/CAC | ~7-8× (B2C), ~5-6× (B2B) | |

**Pricing reference:** AMBOSS ~$30/tháng (~750k VND), Osmosis ~$25/tháng. Bọn em pricing 50k VND để vào ngách affordability của SV Việt, đây là giả thuyết cần test, có khả năng thật sự sẽ thấp hơn.

**B2B-first thinking:** 1 trường y = ~600-1000 SV = doanh thu tương đương ~1000 B2C user. Bọn em dự định ưu tiên kênh B2B sau pilot, ARPU cao hơn, churn thấp hơn, switching cost institutional, và là moat thật vs OpenAI.

---

## 7. MOAT — AI ANSWER OPENAI THREAT

**Câu hỏi:** Nếu OpenAI ship "Study Mode for Medical Imaging" trong 6 tháng tới, gì giữ được Smart Radiology?

Bọn em không nghĩ moat nằm ở model hay UI, những thứ đó OpenAI làm tốt hơn. Moat của bọn em là **distribution + curriculum integration ở Việt Nam**:

1. **Quan hệ với trường y Việt Nam.** Bọn em đang xây quan hệ với giảng viên cụ thể. Nếu Smart Radiology trở thành tool tích hợp trong curriculum chính thống, switching cost là của trường, không phải cá nhân sinh viên.

2. **Pedagogical IP localized.** Framework 6 bước (Observe → Conclusion) bọn em sẽ co-design với bác sĩ CĐHA Việt và publish. Mục tiêu: trở thành tham khảo cho cách dạy CĐHA tại VN, gắn với chuẩn thi tốt nghiệp/board exam.

3. **Dataset bệnh phổ biến VN.** Lao phổi, sốt xuất huyết, các finding ít gặp ở dataset Mỹ, đây là gap thực sự của model global. Mỗi case có annotation Vietnamese-language + bác sĩ VN review. 100-150 cases là MVP, không phải moat, moat là *quy trình* annotate + relationship với bác sĩ.

4. **Vietnamese-native UX, không phải translation.** Cách giảng viên Việt giảng giải khác cách giảng viên nước ngoài, ví dụ, scenario lâm sàng đều dịch tự động sâu hơn.

**Honest acknowledgement:** Nếu OpenAI quyết định build Vietnamese medical edu seriously với budget $50M, họ sẽ thắng B2C. Nhưng B2B-into-institutions là cuộc chơi local relationships, đó là nơi bọn em chọn đứng.

---

## 8. THE ASK

**Bọn em đang raise pre-seed: 2 tỷ VND (~$80,000)** để build MVP và validate qua pilot đầu tiên.

> **Disclosure:** Đây là số bọn em đang chuẩn bị approach investors. Chưa có conversation chính thức nào, chưa có soft commit. Bọn em đang ở giai đoạn build deck + outreach.

### Cụ thể cần

| Resource | Số lượng | Mục đích |
|---|---|---|
| **Vốn** | 2 tỷ VND | 12 tháng runway |
| **Pilot customer** | 1 trường y | Validate core hypothesis |
| **Medical advisors** | 2-3 bác sĩ CĐHA senior | Content quality + credibility |
| **Mentors** | 1 founder EdTech VN, 1 bác sĩ-CEO HealthTech | Strategic guidance |

### Phân bổ 2 tỷ

- **Team 1 tỷ (50%):** Fixed cost ~170tr/tháng × 6 tháng MVP build
- **Data 400tr (20%):** Annotate 100-150 cases với bác sĩ CĐHA
- **Infrastructure 350tr (17.5%):** GPU + Supabase + HF Pro
- **Marketing 200tr (10%):** Workshop, marketing, pilot ops
- **Buffer 50tr (2.5%):** Compliance, contingency

### Milestones cam kết trong 12 tháng

| Quarter | Milestone | Validation question |
|---|---|---|
| **Quý 1** | MVP 3-agent pipeline live + 50 cases mẫu | Technical feasibility hoàn chỉnh? |
| **Quý 2** | Đại học y pilot (60 SV, 8 tuần) | Aha Moment ≥ 40% cohort? |
| **Quý 3** | 200+ cases library; Sean Ellis Test ≥ 40% | PMF signal đủ mạnh? |
| **Quý 4** | 500+ active users, ≥ 1 trường ký LOI | Sẵn sàng raise seed $300k-$500k? |

**Nếu pilot Quý 2 fail (Aha Moment < 25%):** Bọn em sẽ pivot phương pháp sư phạm, không pivot thị trường. Việt Nam vẫn là thị trường đúng, câu hỏi là cách dạy nào hiệu quả nhất.

---

## 9. REFERENCES

[1] World Health Organization Vietnam, "Health Workforce," WHO Vietnam, 2017. https://www.who.int/vietnam/vi/health-topics/health-workforce

[2] Bộ Y tế, "Siết chất lượng đào tạo ngành y, đừng thả gà ra đuổi," Soha.vn, 2023. https://soha.vn/siet-chat-luong-dao-tao-nganh-y-dung-tha-ga-ra-duoi-198251201080812642.htm

[3] Tuổi Trẻ, "Ngành y khoa Trường Đại học Y Hà Nội có điểm chuẩn 26.55 đến 28.27," Tuổi Trẻ Online, Aug. 2024.

[4] Đại biểu Nhân dân, "Điểm chuẩn năm 2024 của các trường Đại học Y Dược trên cả nước," 2024.

[5] Đại học Y Dược TP. Hồ Chí Minh, "Thành tựu — Chương trình đào tạo y đa khoa," UMP, 2024.

[6] N. T. Nguyen et al., "Shortage of Radiologists in Vietnam: Current Status and Solutions," *Korean Journal of Radiology*, vol. 24, 2023.

[7] GlobeNewswire, "Online Radiology Education Platforms Market Set to Reach $3.35 Billion by 2030," Mar. 2025.

[8] C. Straus et al., "Radiology Education in Medical School: A Survey of Current Practices," *Academic Radiology*, vol. 30, no. 10, Oct. 2023.

[9] M. Gunderman and A. Siddiqui, "Case-Based Learning in Radiology: Impact on Confidence and Engagement," PMC, 2022.

[10] E. M. Rohren et al., "A Call to Action: National Survey of Teaching Radiology Curriculum to Medical Students," *Journal of Clinical Imaging Science*, vol. 12, 2022.

[11] Bộ Y tế, "8 kết quả nổi bật ngành y tế năm 2024," Báo Chính phủ, 2024.

[12] L. E. Gutierrez et al., "Improving the Relationship Between Confidence and Competence: Implications for Diagnostic Radiology Training," *Academic Radiology*, vol. 28, no. 5, May 2021.