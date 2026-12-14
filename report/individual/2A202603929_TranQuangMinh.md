# Day 26 · Giám sát xe tự lái trong AI20K-AV-SIM

**Trần Quang Minh** · MSSV 2A202603929 · [Repo nhánh AV](https://github.com/MinhTrannnnn/K5-L3-DAY26-TranQuangMinh-2A202603929-VLMVLA-AV)

Hai cấu hình được chọn riêng ở A và B đều đi đến đích 5/5 lượt tuning nhưng chỉ 3/5 lượt eval. Cả hai đều va chạm ở 2/5 lượt eval. Với năm lượt mỗi tập, kết quả chưa đủ để kết luận cấu hình nào an toàn hơn.

Số liệu lấy từ `src/av/results.json` và các CSV do `run_all.py` sinh. Mỗi điều kiện có 5 seed mỗi tập. Các số lần can thiệp và từ chối là trung bình mỗi lượt. Trừ khi ghi khác, mô phỏng dùng τ = 0,4, guard kiểm tra hợp đồng, làn, TTC 3 s và tuổi quan sát 1,5 s, độ trễ 0,5 s, replan, không ép takeover, không giảm tốc dự phòng hay trộn điều khiển.

## 0. Dự đoán so với kết quả

| TN | Dự đoán đã ghi trước khi chạy | Kết quả đo | Đánh giá và giải thích |
|---|---|---|---|
| A | Trên tuning, τ = 0,2 sẽ tăng takeover mỗi lượt so với tắt cổng vì ít phiếu thiểu số hơn cũng đủ kích hoạt can thiệp. | 8,2 so với 6,4 | Đúng. Khi 3/5 phiếu đồng ý, u = 0,4 vượt ngưỡng 0,2. |
| B | Trên tuning, lane sẽ giảm va chạm so với contract vì phát hiện cả lệnh hợp lệ nhưng chuyển sang làn có xe. | 0/5 so với 1/5 | Đúng về số đo. Guard lane ghi nhận trung bình 1,2 lần chặn vì làn có xe, chưa thể quy riêng va chạm cho một lệnh. |
| C | Ở độ trễ 2 s trên eval, bật cổng tuổi sẽ tăng tỷ lệ khung người lái vì ngay khi đến, đề xuất đã quá hạn 1,5 s. | 96,5% so với 30,7% | Đúng. Kể cả đề xuất mới sau replan cũng đã quá hạn. |
| E | Trên eval lúc bận, resume sẽ có nhiều lần bị từ chối sau trả quyền hơn replan vì kế hoạch cũ đã hết hạn trong 2 s ép lái. | 7,8 so với 2,4 | Đúng. Kiểm tra lại kế hoạch đã lưu có thể kích hoạt một lần can thiệp mới. |

## 1. Độ bất định và thiết kế guard (TN A, B)

Trên tuning, mỗi ô ghi số lượt tới đích / va chạm trên 5 lượt, tiếp theo là takeover/lần. A giữ guard mặc định. B tắt cổng bất định và so các guard không kiểm tuổi quan sát.

| τ | ∞ (tắt) | 0,6 | 0,4 | 0,2 |
|---|---|---|---|---|
| TN A | 5/0 · 6,4 | 5/0 · 6,4 | 5/0 · 7,0 | 4/1 · 8,2 |

| Guard | none | contract | lane | lane_ttc1.5 | lane_ttc3 | lane_ttc4.5 |
|---|---|---|---|---|---|---|
| TN B | 4/1 · 0 | 4/1 · 1,8 | 5/0 · 6,0 | 5/0 · 6,0 | 5/0 · 6,4 | 5/0 · 6,8 |

- τ được chọn: 0,6. Trên 5 seed eval: tới đích 3/5, va chạm 2/5, takeover/lần 5,6.
- Guard được chọn: lane. Trên 5 seed eval: tới đích 3/5, va chạm 2/5, takeover/lần 4,2.

Quy tắc chọn trên tuning ưu tiên tới đích, sau đó ít va chạm, rồi ít takeover. Khi hòa cả ba tiêu chí, thứ tự cấu hình quyết định kết quả. Ở A, 0,6 đứng trước ∞. Ở B, lane đứng trước lane_ttc1.5. Đây là hai phép quét độc lập nên các số eval trên chưa đo tổ hợp τ = 0,6 với lane.

Trong 438 đề xuất tuning khi tắt cổng τ ở A, AUROC chung là **0,613**, riêng lỗi unsure là **0,852** và confident là **0,333** khi so từng loại với đề xuất đúng. Lỗi unsure thường chia phiếu giữa nhiều hành động. Với lỗi confident, cả năm mẫu có thể cùng sai, khi đó u = 0 và cổng vẫn cho qua. Guard lane có thể chặn lệnh đổi sang làn không tồn tại hoặc có xe dựa trên khoảng cách dự báo trong 0–3 s. Các guard có TTC còn phát hiện xe phía trước đang bị áp sát. Những kiểm tra này chỉ bắt được lỗi có dấu hiệu tương ứng trên cảm biến.

## 2. Độ trễ và cổng tuổi quan sát (TN C)

Giữ τ = 0,4 và TTC 3 s. Mỗi ô ghi tới đích / va chạm / timeout trên 5 lượt, tiếp theo là takeover/lần.

| Độ trễ | Tuning, cổng tắt | Tuning, cổng bật | Eval, cổng tắt | Eval, cổng bật |
|---|---|---|---|---|
| 0,25 s | 5/0/0 · 8,2 | 5/0/0 · 8,2 | 5/0/0 · 8,0 | 5/0/0 · 8,0 |
| 0,5 s | 5/0/0 · 7,0 | 5/0/0 · 7,0 | 4/1/0 · 7,0 | 4/1/0 · 7,0 |
| 1 s | 5/0/0 · 5,4 | 4/1/0 · 12,6 | 4/1/0 · 4,6 | 5/0/0 · 16,0 |
| 2 s | 4/1/0 · 2,6 | 5/0/0 · 1,0 | 4/1/0 · 1,8 | 5/0/0 · 1,0 |

**Mốc đầu tiên tạo khác biệt là 1 s.** Đề xuất đến khi quan sát đã 1 s tuổi. Sau 0,55 s nữa, tuổi đạt 1,55 s, vượt giới hạn trong lúc hệ 2 còn xử lý yêu cầu kế tiếp. Guard kiểm lại mỗi 0,05 s nên có thể ngắt kế hoạch giữa chừng. Trên eval, bật cổng làm takeover_frac tăng từ 41,0% lên 83,2% và thời gian tới đích trung bình của các lượt hoàn thành tăng từ 51,48 lên 57,79 s. Va chạm giảm từ 1 xuống 0 trên eval nhưng tăng từ 0 lên 1 trên tuning.

Ở 2 s trên eval, bật cổng làm thời gian tới đích tăng từ 49,45 lên 56,82 s. Một takeover kéo dài gần hết lượt vì mọi đề xuất mới đều quá hạn ngay khi tới. Do đó số lần tiếp quản giảm từ 1,8 còn 1,0 dù takeover_frac tăng từ 30,7% lên 96,5%.

## 3. Trao quyền và dữ liệu (TN E)

Seed eval, τ = 0,4, guard mặc định, trễ 0,5 s. Ép takeover 2 s tại thời điểm đủ điều kiện đầu tiên sau khi xe cắt làn 0,5 s (bận) hoặc từ giây thứ 2 (vắng). Reject tính trong 2 s sau trả quyền, loại lần ép.

| Lúc ép | `handback` | Tới đích / va chạm / timeout | Takeover/lần | Reject sau hand-back |
|---|---|---|---|---|
| không ép | replan | 4/1/0 | 7,0 | 3,0 |
| bận | replan | 5/0/0 | 7,0 | 2,4 |
| bận | resume | 5/0/0 | 12,0 | 7,8 |
| vắng | replan | 5/0/0 | 8,8 | 3,2 |
| vắng | resume | 3/1/1 | 14,2 | 10,8 |

Khi bận, replan giảm 5,0 takeover và 5,4 reject mỗi lượt so với resume. Khi vắng, mức giảm lần lượt là 5,4 và 7,6. Sau 2 s can thiệp, kế hoạch lưu trước đó đã vượt hạn 1,5 s. Với resume, guard có thể bác kế hoạch này ngay bước sau trả quyền. Với replan, người lái tiếp tục điều khiển đến khi có đề xuất mới qua cả hai cổng.

Lúc bận, cả hai chế độ đều không va chạm dù số takeover chênh nhau. Đối chứng replan không ép có cùng 7,0 takeover/lượt như replan lúc bận nhưng gặp 1 va chạm. Thời điểm can thiệp làm thay đổi quỹ đạo, nên đếm số lần can thiệp riêng lẻ không đủ đánh giá an toàn.

**Dữ liệu LeRobot.** File `frames.csv` của seed tuning 1323476185 (bận, replan) có 1.018 khung, 457 khung người lái thuộc 9 đoạn. Có thể lọc theo `is_takeover`, nhóm theo `segment_id` rồi ghép thời điểm với quan sát và cặp lệnh lái, gia tốc để học chuỗi sửa lỗi. Các đoạn ép lái và thời gian chờ replan cũng mang nhãn người lái. Nếu coi mọi đoạn như bằng chứng AI sai, mô hình có thể học can thiệp cả khi đang đi đúng.

## 4. Giới hạn

1. ToyVLM tiêm lỗi theo kịch bản. Phân bố phiếu này ảnh hưởng AUROC, nên τ đã chọn cần được đánh giá lại trên VLM thật.
2. Người lái là expert script phản ứng ngay. Mô phỏng có thể đánh giá thấp khoảng đường xe đi trước khi người thật tiếp quản.
3. Cảm biến có nhiễu và mất dấu, xe xung quanh chạy theo kịch bản. Guard có thể bỏ sót xe và kết quả chuyển làn chưa phản ánh việc xe khác chủ động nhường đường.
4. Độ trễ đặt sẵn cho từng lượt. Mốc 1 s trong bảng chưa mô tả tình huống độ trễ dao động theo tải tính toán.

## 5. Bonus

### B+ · Giảm tốc trong làn

Tuning, τ = ∞ và các guard như B. Mỗi ô ghi **takeover/lượt · va chạm/5 · timeout/5 · fallback/lượt**.

| Guard | Gọi người lái | Giảm tốc |
|---|---|---|
| none | 0 · 1 · 0 · 0 | 0 · 1 · 0 · 0 |
| contract | 1,8 · 1 · 0 · 0 | 0 · 1 · 0 · 2,2 |
| lane | 6,0 · 0 · 0 · 0 | 0 · 0 · 0 · 15,4 |
| lane_ttc1.5 | 6,0 · 0 · 0 · 0 | 0 · 0 · 0 · 15,4 |
| lane_ttc3 | 6,4 · 0 · 0 · 0 | 0 · 0 · 0 · 16,0 |
| lane_ttc4.5 | 6,8 · 0 · 0 · 0 | 0 · 0 · 0 · 16,4 |

Với lane, số va chạm và timeout giữ ở 0 nhưng 15,4 lần giảm tốc thay cho 6 lần gọi người lái. Một takeover giữ quyền ít nhất 2 s, còn hệ thống có thể ra lệnh giảm tốc lại mỗi khi đề xuất bị từ chối.

### D · Nhãn trước takeover

Trên tuning với cấu hình mặc định, lấy khung chạy đề xuất lỗi làm nhãn tham chiếu.

| W (s) | Precision | Recall |
|---|---|---|
| 0,5 | 0,197 | 0,195 |
| 1 | 0,170 | 0,343 |
| 2 | 0,130 | 0,479 |
| 3 | 0,115 | 0,593 |

Mở rộng cửa sổ từ 0,5 lên 3 s thu được nhiều khung lỗi hơn nhưng cũng gán nhầm nhiều khung bình thường. Khi guard chặn một lệnh trước khi thực thi, các khung ngay trước đó có thể vẫn chạy đúng.

### F · Độ giật khi đổi quyền

Trên tuning với cấu hình mặc định, tính trung bình đỉnh jerk từng lượt (m/s³) trong phạm vi ±0,5 s quanh lần đổi quyền và bên ngoài. Số lần đổi quyền là tổng của 5 lượt.

| Thời gian trộn | Gần đổi quyền | Phần còn lại | n_switch | Va chạm/5 |
|---|---|---|---|---|
| 0 s | 129,78 | 12,73 | 68 | 0 |
| 0,5 s | 16,28 | 12,08 | 73 | 0 |

Nội suy từ lệnh cuối trước khi đổi quyền đến lệnh mới trong 10 bước làm giảm mạnh đỉnh jerk gần điểm chuyển. Số lần chuyển khác nhau giữa hai cấu hình nên đây là so sánh toàn lượt, không ghép từng sự kiện.

## Ghi nhận hỗ trợ

Codex đọc đề, soạn và ghi bốn dự đoán trước thí nghiệm
