# PathFinding HCMC — Kịch bản thuyết trình tiếng Việt (HW1)

**Nhóm 7 · CC01**  
**Môn học:** Nhập môn Trí tuệ Nhân tạo (CO3061)  
**Giảng viên hướng dẫn:** TS. Nguyễn Quốc Minh  
**Đề tài:** Định tuyến A* thích ứng giao thông tại TP.HCM (Bộ slide PPTX 13 trang)

## Kế hoạch trình bày (Khung 20 phút chung của nhóm)

- **Phân bổ thời gian:** HW1 (**9:00**) + chuyển tiếp (**0:40**) + HW2 (**9:20**) = **19:00**, còn **1:00 đệm an toàn** trong giới hạn **20 phút** (và nằm gọn trong mốc `10 phút/Topic`).
- **Phần hỏi đáp (Q&A):** Dành riêng **10 phút** chung cho cả hai đề tài — không đọc phần Q&A trong lúc thuyết trình chính.
- Chỉ đọc thành tiếng các đoạn dưới mục **Lời nói**. Các dòng trong ngoặc vuông `[...]` là chỉ dẫn thao tác/trỏ slide.

---

## Slide 1 — Trang bìa: Traffic-aware A* routing in Ho Chi Minh City

**Mục tiêu: 0:00–0:20**

**Lời nói**

Chào thầy và các bạn, tụi mình là Nhóm 7 lớp CC01. Đề tài đầu tiên của nhóm là **định tuyến A-star thích ứng giao thông tại TP.HCM**, kết hợp mạng đường OpenStreetMap với tốc độ lịch sử Kaggle trên **44.178 đỉnh giao lộ**, **103.810 cạnh có hướng**, **150 địa điểm (POI)**, cùng **5 hàm heuristic** được chứng minh tối ưu và khớp Dijkstra **20/20** tuyến.

---

## Slide 2 — 01 · Problem Statement

**Mục tiêu: 0:20–0:50**

**Lời nói**

Bài toán đặt ra là tìm lộ trình ô tô **nhanh nhất** giữa hai địa điểm tại TP.HCM. Đầu vào gồm điểm đầu, điểm cuối đã gắn vào nút đường gần nhất, cùng một hồ sơ giao thông lịch sử cố định vào khung cao điểm sáng ngày thường (`08:00–08:29`). Đầu ra là chuỗi đỉnh có tổng thời gian di chuyển nhỏ nhất tính bằng giây, chiều dài tuyến và thống kê tìm kiếm — với yêu cầu bắt buộc là phải chứng minh được tính tối ưu và mở rộng ít đỉnh hơn Dijkstra trên vùng bán kính 10 km quanh trung tâm thành phố.

---

## Slide 3 — 02 · Data

**Mục tiêu: 0:50–1:30**

**Lời nói**

Đây là bản đồ đồ thị thực tế gồm **44.178 đỉnh**, **103.810 cạnh có hướng** và **150 POI** thuộc 15 nhóm (được gắn vào 147 nút đường). Màu đường thể hiện tốc độ lịch sử lúc 8 giờ sáng: phần lớn đường nội đô chạy khoảng 20–29 km/h, còn các trục đại lộ, cầu màu xanh đạt từ 29 km/h trở lên. Dữ liệu giao thông lấy từ Kaggle giai đoạn tháng 7/2020 đến tháng 4/2021, được làm sạch từ **90.938 dòng** xuống còn **62.432 quan sát** hợp lệ.

[Trỏ vào các trục đường xanh và các chấm tròn POI trên bản đồ.]

---

## Slide 4 — 03 · Cost Model

**Mục tiêu: 1:30–2:15**

**Lời nói**

Chi phí mỗi cạnh là thời gian đi tính bằng giây: $c(e) = 3,6 \times \text{length\_m}(e) / \text{speed\_kph}(e)$. Ví dụ, một đoạn đường dài 350 m chạy ở vận tốc trung vị 21 km/h sẽ tốn 60 giây.

Để gán tốc độ khi dữ liệu cảm biến bị thiếu, hệ thống dùng **5 tầng ưu tiên** (mỗi tầng cần ít nhất 3 quan sát hợp lệ để lấy trung vị): tầng 1 cùng tên đường và khung giờ (491 cạnh), tầng 2 cùng tên đường mọi khung giờ (4.494 cạnh), tầng 3 cùng cấp đường và khung giờ — chiếm **98.691 cạnh**, tương đương ~95% đồ thị — và hai tầng dự phòng cuối cùng theo cấp đường và profile mặc định.

[Trỏ vào thanh mức 3 (`98,691`) được tô viền cam bên phải.]

---

## Slide 5 — 04 · Algorithm

**Mục tiêu: 2:15–3:00**

**Lời nói**

Thuật toán A-star tự cài đặt sắp xếp các đỉnh theo $f(n) = g(n) + h(n)$: đẩy đỉnh xuất phát vào min-heap, lấy đỉnh có $f$ nhỏ nhất cho tới khi gặp đích, duyệt các cạnh đi ra (chọn cạnh song song rẻ nhất) và cho phép mở lại đỉnh nếu tìm thấy đường có $g$ tốt hơn.

Ở ví dụ chạy thực tế từ `POI 132 -> 121`: cả hai thuật toán đều tìm ra đúng tuyến **14,09 km**, **1.999 giây**. Tuy nhiên, Dijkstra ($h=0$) loang tròn hết **25.962 đỉnh**, còn A-star với Safe heuristic hướng thẳng về đích nên chỉ mở rộng **19.003 đỉnh**, giảm được **27%**.

[Trỏ vào vùng loang cam của Dijkstra bên trái và vùng loang xanh tập trung của A* Safe bên phải.]

---

## Slide 6 — 05 · Heuristic Theory

**Mục tiêu: 3:00–3:45**

**Lời nói**

Để đảm bảo không bao giờ ước lượng quá mức, hàm **Safe heuristic** chia khoảng cách chim bay Haversine cho cận trên tốc độ $V = 1,001 \times \text{max speed} = \mathbf{74,07\text{ km/h}}$ nhằm tránh sai số làm tròn dấu phẩy động.

Theo bất đẳng thức tam giác trên khoảng cách Haversine và thực tế chi phí cạnh đường thật luôn lớn hơn hoặc bằng cận đường thẳng ở tốc độ $V$, bất đẳng thức $h(u) \le c(u,v) + h(v)$ thỏa mãn trên mọi cạnh — chứng minh heuristic **Consistent**, suy ra **Admissible** và đảm bảo tối ưu tuyệt đối.

[Trỏ theo cạnh cong thực $c(u, v)$ và hai đường nét đứt trên tam giác $(u, v, t)$.]

---

## Slide 7 — 06 · Five Heuristics

**Mục tiêu: 3:45–4:25**

**Lời nói**

Nhóm so sánh **5 hàm heuristic nhất quán** trên cùng một engine A-star: **Zero** (tương đương Dijkstra), **Safe** dùng cận tốc độ $V$, **Edge-local traffic** (thay cho công thức nhân kẹt xe cũ bằng cách nhìn trước 1 cạnh thật: lấy $\min[c(n,v) + h_{\mathrm{safe}}(v)]$), **Joint ALT** dùng 8 landmark trên tổng thời gian $c$, và **Separate ALT** dựng riêng 8 landmark cho thời gian chạy thoáng và thời gian trễ. Vì cả 5 đều nhất quán trên snapshot cố định, tất cả đều trả về cùng một lộ trình tối ưu.

---

## Slide 8 — 07 · ALT Theory

**Mục tiêu: 4:25–5:15**

**Lời nói**

**ALT** — dựa trên công trình của Goldberg và Harrelson (2005) — siết chặt cận dưới nhờ tiền xử lý khoảng cách Dijkstra xuôi và ngược tới **8 điểm mốc (landmarks)**. Nhờ bất đẳng thức tam giác có hướng, thời gian còn lại từ $n$ tới $t$ luôn lớn hơn hoặc bằng hiệu khoảng cách qua từng mốc $L$, lấy giá trị lớn nhất qua hai chiều và 0.

Với **Separate ALT**, mỗi cạnh được tách thành thời gian chạy thoáng `free(e)` cộng thời gian trễ `delay(e)`, rồi cộng hai cận ALT độc lập — do từng thành phần đều là cận dưới trên cùng một lộ trình nên tổng của chúng vẫn hợp lệ.

[Trỏ vào tam giác `L-n-t` bên trái và công thức `free(e) + delay(e)` bên phải.]

---

## Slide 9 — 08 · Experimental Setup

**Mục tiêu: 5:15–5:55**

**Lời nói**

Quy trình thực nghiệm nạp đồ thị OSM và 62.432 dòng tốc độ Kaggle vào snapshot 8 giờ sáng ngày thường, sau đó chạy song song **Custom A-star** (5 heuristic, 8 landmark lấy mẫu xa nhất) và **NetworkX Dijkstra** làm chuẩn đối chiếu độc lập.

Nhóm kiểm toán toàn diện **12 điểm đích** trên toàn bộ **44.021 đỉnh khác đích** và **103.810 cạnh** bằng Reverse Dijkstra để lấy giá trị chính xác $h^*$, đồng thời benchmark **20 cặp POI ngẫu nhiên** (seed 42), cố định mọi đầu vào bằng mã băm SHA-256.

---

## Slide 10 — 09 · Result: Heuristic Audit

**Mục tiêu: 5:55–6:40**

**Lời nói**

Kết quả kiểm toán cho thấy cả **5/5 heuristic** đạt **0 vi phạm Admissibility** và **0 vi phạm Consistency**, đồng thời **0 / 103.810 cạnh** vi phạm điều kiện biên Safe (biên an toàn nhỏ nhất `0,065 s`).

Xét độ chặt $h / h^*$: Safe chỉ đạt **0,271** vì đường chim bay ở tốc độ 74 km/h khá lạc quan so với đường phố thực tế. Edge-local nhích nhẹ lên **0,277**, Separate ALT nhảy lên **0,631**, còn **Joint ALT đạt tới 0,867** và chặt hơn Separate ALT trên **99,0%** trong số 528.252 cặp đỉnh–đích.

[Trỏ vào ô `0.867` trong bảng và con số `99.0%` bên dưới.]

---

## Slide 11 — 10 · Result: Route Benchmark (20 Pairs)

**Mục tiêu: 6:40–7:35**

**Lời nói**

Trên 20 tuyến đường thử nghiệm, cả 5 phương pháp đều khớp chi phí tối ưu 20/20 lần. Số đỉnh mở rộng trung bình giảm mạnh từ **9.605** (Dijkstra), xuống **5.176** (Safe), **5.085** (Edge-local), **1.669** (Separate ALT), và chỉ còn **378 đỉnh** ở **Joint ALT** — giảm **96%**.

Thời gian truy vấn giảm **10 lần** từ **55,7 ms** xuống **5,2 ms**. Đáng chú ý, Edge-local chỉ giảm được 2% số đỉnh so với Safe nhưng lại chạy chậm gấp đôi (**90,6 ms** so với **43,4 ms**) vì phải quét toàn bộ cạnh đi ra tại mỗi đỉnh. Bảng Joint ALT tốn 2,8 giây tiền xử lý và 9 MB bộ nhớ, và sẽ **hòa vốn sau khoảng 55 truy vấn**.

[Trỏ vào thanh `378` và dòng `5.2 ms / 2.8 s` của Joint ALT.]

---

## Slide 12 — 11 · Conclusion

**Mục tiêu: 7:35–8:20**

**Lời nói**

Tóm lại, nhóm đã mô hình hóa chi phí thời gian từ dữ liệu lịch sử, chứng minh và kiểm toán đủ 5 heuristic với 0 vi phạm và 20/20 tuyến tối ưu; trong đó **Joint ALT** là phương pháp vượt trội nhất (378 đỉnh, 5,2 ms), còn look-ahead 1 bước làm chậm gấp đôi mà không siết cận được nhiều.

Nhóm cũng ghi nhận 4 giới hạn trung thực: dữ liệu là hồ sơ lịch sử tĩnh, chỉ ~5% cạnh có tốc độ theo tên đường, bảng ALT phải dựng lại khi đổi snapshot, và khoảng cách đi bộ vào POI chưa cộng vào chi phí tuyến.

---

## Slide 13 — 12 · Future Work

**Mục tiêu: 8:20–9:00**

**Lời nói**

Hướng phát triển tiếp theo giải quyết trực tiếp từng giới hạn trên: tích hợp dữ liệu giao thông real-time kèm kiểm tra biên, khớp hình học để nâng tỷ lệ phủ tên đường vượt 5%, mở rộng ALT và Edge-local cho bài toán phụ thuộc giờ xuất phát, thử nghiệm 16–32 landmark theo mật độ truy vấn hoặc Contraction Hierarchies, tối ưu look-ahead bằng cấu trúc mảng phẳng hoặc memoize theo truy vấn, và mở rộng đánh giá trên mọi khung giờ kèm đoạn nối POI. Cảm ơn thầy và các bạn, nhóm xin chuyển sang đề tài thứ hai.

---

## Q&A — Gợi ý trả lời nhanh (20–35 giây/câu)

### 1. Tại sao dùng dữ liệu lịch sử tĩnh thay vì giao thông real-time?
Dữ liệu real-time biến đổi liên tục và phụ thuộc API bên thứ ba, khiến việc so sánh 5 thuật toán không thể tái lập công bằng. Cố định khung `weekday 08:00–08:29` giúp mọi heuristic và NetworkX Dijkstra chạy trên cùng một bộ trọng số. (**Slide 2, Slide 12**)

### 2. Tại sao độ chặt của Safe trên đồ thị TP.HCM chỉ đạt `0,271`?
Vì $V_{\mathrm{upper}}$ phải lớn hơn tốc độ nhanh nhất toàn thành phố (`74,07 km/h`), trong khi tốc độ trung vị nội đô chỉ khoảng `25 km/h`. Đo đường chim bay ở vận tốc 74 km/h vì thế lạc quan hơn gần 4 lần so với thời gian chạy thực tế. (**Slide 6, Slide 10**)

### 3. Tại sao Edge-local mở rộng ít đỉnh hơn Safe 2% nhưng lại chạy chậm gấp đôi (`90,6 ms` vs `43,4 ms`)?
Edge-local chỉ tăng độ chặt từ `0,271` lên `0,277` (tiết kiệm trung bình 91 đỉnh), nhưng mỗi lần tính $h(n)$ phải lặp qua tất cả cạnh đi ra của $n$ để tính $h_{\mathrm{safe}}(v, t)$. Lưu ý là $h_{\mathrm{edge}}(n, t)$ phụ thuộc vào đích $t$, nên để tăng tốc cần dùng mảng kề phẳng hoặc memoize trong từng truy vấn chứ không thể cache cố định theo từng node cho mọi đích. (**Slide 11, Slide 13**)

### 4. Tại sao Joint ALT thắng Separate ALT ở 99,0% cặp và chạy nhanh hơn?
Joint ALT áp dụng bất đẳng thức tam giác trực tiếp lên tổng thời gian $c_S$, chỉ cần 1 bộ bảng 8 landmark (`9,0 MB`, `2,8 s` tiền xử lý). Separate ALT tách thành 2 bộ bảng (`free` và `delay`, `17,9 MB`, `4,6 s`) mà đường tối ưu của hai thành phần có thể khác nhau, làm cận tổng bị lỏng hơn. (**Slide 8, Slide 10, Slide 11**)

### 5. ALT xử lý đường một chiều và đỉnh không tới được như thế nào để tránh $\infty - \infty$?
Trên đồ thị có hướng, nhiều đỉnh không thể đi tới hoặc không đi ra được từ landmark $L$. Trong `src/alt.py`, các khoảng cách thiếu được thay đồng loạt bằng cận hữu hạn $M_F, M_R$ (giá trị hữu hạn lớn nhất trong bảng), vừa tránh phép trừ $\infty - \infty$ vừa bảo toàn bất đẳng thức tam giác có hướng. (**Slide 8**)

### 6. Tại sao chỉ có ~5% cạnh mang tốc độ cấp tên đường?
Dữ liệu Kaggle chủ yếu phủ các trục đường lớn và việc khớp theo tên đường chưa bắt hết các hẻm/đường nhánh trong OSM (`491 + 4.494 = 4.985` cạnh, ~4,8%). Các cạnh còn lại dùng trung vị theo `cấp đường + khung giờ` (`98.691` cạnh). (**Slide 4, Slide 12, Slide 13**)

### 7. Khi nào thì chi phí tiền xử lý `2,8 giây` của Joint ALT hòa vốn?
Mỗi truy vấn Joint ALT tiết kiệm được `50,5 ms` so với Dijkstra (`55,7 - 5,2 ms`) và `38,2 ms` so với Safe (`43,4 - 5,2 ms`). So với Dijkstra, chỉ cần khoảng `55` truy vấn trên cùng snapshot là đã bù xong `2,8 giây` tiền xử lý. (**Slide 11**)

---

## Mẹo rút gọn nhanh nếu tập nói bị lố giờ

- **Slide 4:** Bỏ qua ví dụ số `350 m / 21 km/h = 60 s`; chỉ nêu công thức và nhấn mức 3 (~95%).
- **Slide 8:** Nói ngắn gọn ALT dùng khoảng cách xuôi/ngược tới 8 landmark và Separate ALT cộng `free + delay`; không cần đọc từng thành phần trong hàm `max(...)`.
- **Slide 13:** Gom 6 thẻ thành 2 nhóm lớn: cải thiện dữ liệu/độ phủ bản đồ, và mở rộng thuật toán theo giờ xuất phát/tối ưu tốc độ.
