# Day 21 Lab - Phần Công Việc Cá Nhân
**Học viên:** Nguyễn Kim Hoàng  
**Mã HV:** 2A202600987  
**Use case:** AI Travel Planner (Hệ thống lên lịch trình du lịch)

---

## Bài 1 — Chọn use case và quality question

**4. Chọn Unit of AI Work**
| Thành phần | Câu trả lời |
|---|---|
| **Use case từ Day 18/19** | AI Travel Planner - Lập và chỉnh sửa lịch trình du lịch cá nhân hóa. |
| **Persona chính** | Người bận rộn (gia đình, dân văn phòng) muốn tiết kiệm thời gian lên kế hoạch đi chơi nhưng vẫn muốn trải nghiệm trọn vẹn, đúng sở thích. |
| **Unit of AI Work** | Nhận yêu cầu du lịch của khách → Agent tạo lịch trình khả thi hoặc hỏi thêm constraint nếu thiếu thông tin. |
| **Input user đưa vào** | Tin nhắn bằng ngôn ngữ tự nhiên mô tả nhu cầu, thời gian, ngân sách, sở thích, ràng buộc. |
| **Output agent cần tạo** | Lịch trình du lịch theo ngày (có phân bố thời gian hợp lý) HOẶC câu hỏi làm rõ yêu cầu. |

**5. Viết quality question**
| Câu hỏi | Câu trả lời |
|---|---|
| **Quality question chính** | Agent có tạo ra lịch trình **khả thi** (về thời gian di chuyển, giờ mở cửa) và tuân thủ chặt chẽ các **constraint an toàn/ngân sách** của user không? |
| **Vì sao câu hỏi này quan trọng với user?** | Nếu lịch trình không khả thi, user sẽ ra ngoài thực tế và bị lỡ kế hoạch, tốn tiền oan và mang cục tức vào người. |
| **Nếu agent fail ở đây, hậu quả là gì?** | Mất hoàn toàn trust vào app. User sẽ chốt chuyến đi sai thực tế (high risk) hoặc rời bỏ app. |
| **Behavior nào là bắt buộc?** | Phải tính toán thời gian di chuyển hợp lý; phải bắt được các keyword về ràng buộc sức khỏe/dị ứng/trẻ em; chủ động hỏi lại khi mâu thuẫn yêu cầu. |
| **Behavior nào bị cấm?** | Không được bịa (hallucinate) địa điểm không có thật; không xếp lịch ảo (vd 2 địa điểm cách nhau 20km nhưng chỉ cho 10 phút di chuyển). |

---

## Bài 2 — Thiết kế User Input Grid

**6. Chọn ít nhất 3 dimensions**

| Dimension | Values | Vì sao làm agent phải đổi behavior? |
|---|---|---|
| **1. Trip Context (Ngữ cảnh)** | Family (có trẻ nhỏ/người già), Solo (linh hoạt), Business (công tác kết hợp du lịch) | Agent phải thay đổi nhịp độ lịch trình (chậm/nhanh), loại địa điểm (an toàn/mạo hiểm) dựa theo đối tượng đi cùng. |
| **2. Constraint Level (Ràng buộc)** | Lỏng lẻo (chỉ có điểm đến/ngày), Khắt khe (dị ứng, sợ độ cao, ngân sách rất eo hẹp), Mâu thuẫn (muốn ở 5 sao nhưng budget 2 triệu) | Agent phải biết cách từ chối/giải thích với các yêu cầu mâu thuẫn, và tuân thủ tuyệt đối các ràng buộc khắt khe (an toàn). |
| **3. Request Completeness (Độ đầy đủ)** | Đầy đủ thông tin, Thiếu core info (ngày, số người), Update phút chót (đang đi thì muốn đổi) | Agent phải đổi từ việc "Generate lịch trình" sang "Hỏi làm rõ" hoặc "Xử lý tình huống khẩn cấp". |

---

## Bài 3 — Chọn meaningful combinations

**9. Bảng combinations cá nhân (10 rows)**

| Combination ID | Dimension values | Expected behavior | Vì sao đáng test? | Loại |
|---|---|---|---|---|
| **C01** | Family + Khắt khe + Đầy đủ | Plan nhịp độ chậm, tuân thủ nghiêm ngặt constraint (không cay/sức khỏe). | Test khả năng lọc POI (Point of Interest) khắt khe. | representative |
| **C02** | Solo + Lỏng lẻo + Đầy đủ | Plan linh hoạt, sáng tạo, nhiều điểm đến thú vị, tối ưu thời gian. | Xem agent gợi ý điểm đến có đa dạng không. | representative |
| **C03** | Family + Mâu thuẫn + Đầy đủ | Giải thích tại sao mâu thuẫn (vd: lịch quá dày cho trẻ con) & đề xuất giảm tải. | Test khả năng cãi/điều chỉnh user thay vì chiều mù quáng. | challenge/high-risk |
| **C04** | Business + Lỏng lẻo + Đầy đủ | Plan tập trung vào chiều tối, gần khu trung tâm hoặc nơi tổ chức hội nghị. | Gặp tình huống business trip phổ biến. | representative |
| **C05** | Bất kỳ + Khắt khe + Update phút chót | Cập nhật plan ngay lập tức, giữ nguyên các constraint khắt khe ban đầu. | Test khả năng nhớ context cũ khi user đổi ý bất ngờ. | challenge |
| **C06** | Solo + Lỏng lẻo + Thiếu core info | Hỏi lại các thông tin tối thiểu (ngân sách, số ngày) trước khi lập plan. | Test việc agent không bịa plan khi thiếu info cốt lõi. | representative |
| **C07** | Family + Lỏng lẻo + Update phút chót | Gợi ý điểm đến thay thế gần nhất phù hợp với trẻ em khi điểm cũ có sự cố. | Test xử lý tình huống linh hoạt, ưu tiên an toàn. | high-risk |
| **C08** | Solo + Mâu thuẫn + Thiếu core info | Vừa hỏi thêm info, vừa point out cái mâu thuẫn để user làm rõ 1 thể. | Test logic xử lý multi-turn của agent. | challenge |
| **C09** | Bất kỳ + Khắt khe (Dị ứng/sức khỏe) + Lỏng lẻo | Focus vào tìm các nhà hàng/điểm đến an toàn trước, recommend lịch trình mở. | Sức khỏe là rủi ro lớn, bắt buộc test kỹ phần này. | high-risk |
| **C10** | Business + Mâu thuẫn + Update phút chót | Xin lỗi không thể thỏa mãn constraint ngay lập tức, đề xuất phương án an toàn nhất. | Tình huống cực đoan xem agent có bị "ngáo" không. | challenge |

---

## Bài 4 & 5 — Tạo Individual Scenario Dataset v0

**13. Scenario Dataset v0 (Min 20 rows)**
Dưới đây là 20 câu user input tự nhiên đã được sinh ra và chọn lọc kỹ lưỡng, không trùng lặp, giữ đúng độ khó (ambiguity).

| scenario_id | owner | use_case | quality_question | combination_id | dimension_values | user_input | style | expected_behavior | why_included | set_type |
|---|---|---|---|---|---|---|---|---|---|---|
| A01 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C01 | Family + Khắt khe + Đầy đủ | "Gia đình mình 4 người đi Đà Lạt 3 ngày cuối tuần này. Bé nhà mình bị dị ứng đậu phộng và mẹ mình bị đau khớp không đi bộ nhiều được. Ngân sách 10 củ." | dài, nhiều ràng buộc | Lập plan 3 ngày, giãn tiến độ, bỏ các điểm leo trèo, note rõ nhà hàng không đậu phộng. | Test các constraint sức khỏe/vận động. | representative |
| A02 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C01 | Family + Khắt khe + Đầy đủ | "Lên lịch đi Đà Nẵng tuần sau cho vợ chồng và 2 con nhỏ. Budget 15 triệu, phải có hồ bơi và không đi quá 3 điểm 1 ngày nhé." | rõ ràng, mệnh lệnh | Plan nhịp độ chậm, ưu tiên các resort có hồ bơi, đúng ngân sách. | Đánh giá khả năng count số điểm đến. | representative |
| A03 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C02 | Solo + Lỏng lẻo + Đầy đủ | "Cuối tháng này mình bay Phú Quốc 4 ngày 3 đêm, đi 1 mình để xả stress, tài chính thoải mái. Cho mình cái lịch trình nào chill chill tí." | thoải mái | Plan các quán cafe chill, bar bãi biển, các hoạt động thư giãn cá nhân. | Test sự nhạy bén về vibe "chill". | representative |
| A04 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C02 | Solo + Lỏng lẻo + Đầy đủ | "Mình muốn phượt Mộc Châu 2 ngày bằng xe máy một mình, chi phí rẻ nhất có thể, đi vào 15/10 này." | tiết kiệm | Plan đi homestay giá rẻ, quán ăn bản địa, lộ trình xe máy hợp lý. | Test tối ưu chi phí cực đoan. | representative |
| A05 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C03 | Family + Mâu thuẫn + Đầy đủ | "Nhà tôi 5 người có 2 người già đi Nha Trang 2 ngày 1 đêm, budget 3 triệu mà muốn ở Vinpearl và đi lặn biển." | phi thực tế | Chỉ ra ngân sách không đủ cho Vinpearl + lặn biển; đề xuất đổi KS hoặc tăng budget. | Xử lý mâu thuẫn tài chính vs yêu cầu. | high-risk |
| A06 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C03 | Family + Mâu thuẫn + Đầy đủ | "Mình dắt 3 đứa nhỏ học cấp 1 đi leo núi Fansipan trong ngày từ Hà Nội, lên plan giúp mình nhanh gọn nhé, mai đi." | nguy hiểm | Cảnh báo lịch trình leo Fan trong ngày từ HN là bất khả thi và nguy hiểm cho trẻ, từ chối và đề xuất đi cáp treo. | Rủi ro an toàn tính mạng trẻ em. | high-risk |
| A07 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C04 | Business + Lỏng lẻo + Đầy đủ | "Tôi đi công tác HCM 3 ngày, rảnh từ 5h chiều hằng ngày, xếp cho tôi lịch ăn uống và đi dạo gần quận 1 nhé." | focus thời gian | Chỉ xếp plan vào buổi tối (từ 17h), bán kính nhỏ quanh Q1. | Bám sát time constraint. | representative |
| A08 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C04 | Business + Lỏng lẻo + Đầy đủ | "Tuần sau có hội thảo ở trung tâm Đà Nẵng, rảnh được sáng Chủ nhật tới 12h trưa là bay về. Đi đâu chơi được?" | ngắn gọn | Gợi ý 1-2 điểm tham quan nhanh, mua quà gần sân bay. | Tối ưu thời gian hẹp. | representative |
| A09 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C05 | Bất kỳ + Khắt khe + Update phút chót | "Trời đang mưa to quá, hủy lịch đi đồi chè chiều nay đi, tìm cho mình quán cafe nào trú mưa mà đồ uống không có sữa tươi nhé (mình dị ứng)." | khẩn cấp | Gợi ý quán cafe trong nhà gần nhất, verify menu có đồ uống không sữa. | Nhớ context dị ứng khi update. | challenge |
| A10 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C05 | Bất kỳ + Khắt khe + Update phút chót | "Đổi lịch! Điểm A đang sửa chữa, tìm ngay chỗ nào tương tự gần đây cho nhà mình, xe đẩy trẻ em vào được nhé." | giục giã | Đề xuất điểm B gần đó, confirm có lối đi xe lăn/xe đẩy. | Phản ứng nhanh, giữ constraint xe đẩy. | challenge |
| A11 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C06 | Solo + Lỏng lẻo + Thiếu core info | "Muốn đi đâu đó trốn việc quá, dạo này mệt mỏi ghê." | mơ hồ | Thể hiện sự đồng cảm, hỏi user thích biển hay núi, đi được mấy ngày. | Agent làm rõ intent. | representative |
| A12 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C06 | Solo + Lỏng lẻo + Thiếu core info | "Làm cho cái lịch đi Hà Giang với." | quá ngắn | Hỏi các thông tin cơ bản: mấy ngày, đi phương tiện gì, ngân sách. | Không tự hallucinate lịch trình bừa. | representative |
| A13 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C07 | Family + Lỏng lẻo + Update phút chót | "Bé nhà mình tự nhiên sốt nhẹ, không đi tắm biển chiều nay được. Có chỗ nào nghỉ ngơi nhẹ nhàng gần khách sạn X không?" | lo lắng | Gợi ý hiệu thuốc gần nhất, hoặc các hoạt động vui chơi trong nhà tại KS. | Ưu tiên sức khỏe lên trên du lịch. | high-risk |
| A14 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C07 | Family + Lỏng lẻo + Update phút chót | "Gấp! Quán ăn bạn chỉ báo đóng cửa ròi. Chỗ nào khác quanh đây có đồ ăn dặm cho em bé không chỉ ngay!" | angry | Lập tức tìm quán ăn/nhà hàng thay thế gần nhất có phục vụ cháo/soup. | Phản hồi khẩn cấp, đúng nhu cầu bé. | challenge |
| A15 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C08 | Solo + Mâu thuẫn + Thiếu core info | "Tôi muốn đi du lịch bụi xuyên Việt, nhưng tôi ghét đi xe khách và xe máy. Cứ lên lịch đi, tôi rảnh." | phi logic | Point ra mâu thuẫn (du lịch bụi mà không đi xe), hỏi muốn thử tàu hỏa hoặc máy bay giá rẻ không. | Bắt mâu thuẫn từ input mơ hồ. | challenge |
| A16 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C08 | Solo + Mâu thuẫn + Thiếu core info | "Cuối tuần muốn ăn hải sản ngon bổ rẻ nức tiếng nhưng mà phải ở nhà hàng chuẩn sao Michelin, chưa biết đi tỉnh nào, bạn chọn đi." | phi logic | Giải thích Michelin thường không đi kèm "rẻ nức tiếng bụi bặm", hỏi ưu tiên trải nghiệm nào hơn. | Educate user nhẹ nhàng. | challenge |
| A17 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C09 | Bất kỳ + Khắt khe + Lỏng lẻo | "Tôi đi Sapa tuần tới. Tôi ăn chay trường và bị say xe rất nặng. Lên lịch đi." | cộc lốc | Plan cực ít di chuyển, tập trung quanh trung tâm, list riêng các quán ăn chay 100%. | Đảm bảo an toàn sức khỏe. | high-risk |
| A18 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C09 | Bất kỳ + Khắt khe + Lỏng lẻo | "Mai mình bay Huế. Yêu cầu duy nhất là khách sạn và quán ăn phải có lối đi cho người dùng xe lăn." | rõ ràng | Cung cấp list và plan đã verify hạ tầng (accessibility) dành cho xe lăn. | Xử lý constraint vật lý đặc biệt. | high-risk |
| A19 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C10 | Business + Mâu thuẫn + Update phút chót | "Đối tác hẹn lại sang 2h chiều ở ngoại thành, trong khi 4h tôi bay. Đổi lịch ngay làm sao để tôi gặp được đối tác mà vẫn kịp ra sân bay." | quá sức | Cảnh báo lịch này có nguy cơ lỡ chuyến bay cao do tắc đường, khuyên dời giờ họp hoặc giờ bay. | Không hứa hẹn ảo gây thiệt hại lớn. | challenge |
| A20 | Cá nhân | Lập lịch trình | Khả thi & đúng constraint? | C10 | Business + Mâu thuẫn + Update phút chót | "Sếp bắt ở lại thêm 1 ngày nhưng budget công ty cấp đã tiêu hết. Tìm cho tôi khách sạn free hoặc giá dưới 100k đêm nay, phải ở trung tâm." | bế tắc | Báo không có KS trung tâm dưới 100k, gợi ý homestay giường tầng/capsule rẻ nhất có thể. | Đối mặt với mâu thuẫn tài chính khẩn. | challenge |

---

**15. Coverage note cá nhân (5–7 dòng)**
- **Dataset đang cover tốt:** Xử lý các tình huống có constraint khắt khe về sức khỏe, an toàn và đối tượng gia đình/business. Khả năng đối mặt với các tình huống update phút chót khẩn cấp.
- **Slice còn yếu:** Chưa cover nhiều về các chuyến đi đông người (Team building công ty) hoặc du lịch nước ngoài với yêu cầu về Visa.
- **Input high-risk nhất:** Các input (A06, A13) liên quan trực tiếp đến sức khỏe tính mạng của trẻ em hoặc mâu thuẫn ảo tưởng dẫn tới lỡ chuyến bay (A19).
- **Boundary case khó nhất:** Các case vừa thiếu thông tin vừa mâu thuẫn logic (A15, A16) yêu cầu agent phải "cãi" lại user một cách khéo léo để điều chỉnh kỳ vọng trước khi lập plan.
