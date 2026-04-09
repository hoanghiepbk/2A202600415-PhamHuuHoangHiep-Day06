# Reflection — Phạm Hữu Hoàng Hiệp

## 1) Role cụ thể trong nhóm
Mình giữ vai trò **RAG Pipeline Engineer** trong nhóm VinUni Onboarding Agent: thiết kế luồng retrieve/generate, chuẩn hóa dữ liệu seed và kết nối pipeline này với API để tạo trải nghiệm chat có trích dẫn.

## 2) Phần phụ trách cụ thể (2-3 đóng góp có output rõ)
1. **Xây dựng pipeline RAG chạy được end-to-end**
   - Output: `packages/rag/service.py`, `packages/rag/langgraph_flow.py`
   - Kết quả: hệ thống có flow rõ ràng `detect -> retrieve -> generate -> respond`, trả ra `answer`, `intent`, `status`, `action`, `citations`.

2. **Xây retriever deterministic cho MVP**
   - Output: `packages/rag/retriever.py`
   - Kết quả: truy xuất theo token overlap + priority weight, dễ debug, ổn định cho demo và test local.

3. **Thiết kế dữ liệu onboarding theo role**
   - Output: `packages/rag/onboarding_config.py`, `data/vinuni_freshman_faq_seed.json` (và dữ liệu seed liên quan)
   - Kết quả: wizard có ngữ cảnh người dùng, checklist cá nhân hóa theo role/housing, chat trả lời bám domain onboarding.

## 3) SPEC: phần mạnh nhất và yếu nhất
### Phần mạnh nhất
**Problem statement + hướng Augmentation** là phần mạnh nhất.  
Lý do:
- Nêu đúng pain thực tế: thông tin phân tán, quy trình theo đơn vị, rủi ro trễ deadline.
- Chọn Augmentation hợp lý với bài toán high-stakes, không overclaim kiểu “AI tự làm hết”.
- Có nêu trust/risk (citation, feedback, escalation), phù hợp bối cảnh trường đại học.

### Phần yếu nhất
**Feasibility định lượng và eval plan** là phần yếu nhất.  
Lý do:
- Chưa có baseline định lượng rõ trước/sau (ví dụ thời gian hoàn thành onboarding, tỷ lệ hỏi lặp).
- Chưa tách rõ bộ test offline vs online; metric có nêu nhưng tiêu chí pass/fail còn chung.
- Chưa có kế hoạch chi tiết cho dữ liệu thay đổi theo kỳ (data freshness SLA).

## 4) Đóng góp cụ thể khác với mục 2 (test/debug/support)
- **Test prompt theo nhiều kiểu câu hỏi**: ngắn, mơ hồ, ngoài phạm vi, câu có ngữ cảnh role.
- **Debug mismatch context** giữa role từ frontend và role trong session backend để tránh trả lời lệch đối tượng.
- **Support integration** cho backend/frontend: kiểm tra payload chat/checklist khi team ghép flow demo.

## 5) 1 điều học được trong hackathon mà trước đó chưa biết
Trước hackathon mình chưa hiểu rõ rằng **chất lượng RAG phụ thuộc mạnh vào data và retrieval hơn là chỉ chọn model mạnh**. Khi seed và retrieval chưa sạch/ngữ cảnh chưa đúng, model tốt vẫn có thể trả lời không hữu ích.

## 6) Nếu làm lại, mình sẽ đổi gì? (cụ thể)
Nếu làm lại, mình sẽ:
1. **Thêm evaluation harness ngay từ ngày đầu** với 50-100 câu hỏi chuẩn + expected intent/citation.
2. **Tách data pipeline thành versioned snapshots** (theo kỳ học), kèm script kiểm tra freshness trước deploy.
3. **Thêm rule update checklist theo intent** (ví dụ hỏi/confirm task X thì cập nhật trạng thái task X), thay vì chỉ hiển thị progress tĩnh.

## 7) AI giúp gì? AI sai/mislead ở đâu? (cả hai mặt)
### AI giúp
- Gợi ý nhanh cấu trúc prompt và khung LangGraph node-based.
- Tăng tốc viết boilerplate API/schema/test.
- Hỗ trợ brainstorm edge cases (ambiguous/out-of-scope/no-context).

### AI sai/mislead
- Có lúc gợi ý giải pháp “đẹp” nhưng không phù hợp ràng buộc thực tế dự án (thời gian, data thật, deployment).
- Một số gợi ý metric ban đầu quá chung, nghe hợp lý nhưng khó đo được nếu không có instrumentation sẵn.
- Có trường hợp trả lời tự tin nhưng thiếu kiểm chứng từ code hiện tại; vì vậy mình phải luôn verify bằng test/runtime thay vì tin ngay.

