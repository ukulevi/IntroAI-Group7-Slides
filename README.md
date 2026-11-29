# IntroAI — Group 7 (CC01) Presentation Slides

Kho lưu trữ slide thuyết trình và kịch bản cho môn **Introduction to Artificial Intelligence (CO3061)** — **HCMUT · VNU-HCM**.

- **HW1** sử dụng file PowerPoint (`hw1/Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx`).
- **HW2** sử dụng source LaTeX Beamer (`hw2/main.tex`, biên dịch bằng XeLaTeX).

Mỗi khi có commit/PR vào `main`, **GitHub Actions** sẽ tự động đóng gói HW1 (`.pptx` + `.pdf`) và biên dịch HW2 (`.pdf`) vào Release `latest`.

## 1. Tải Slide mới nhất (1-Click)

- **HW1 — Traffic-aware A* Routing in HCMC (`9:00`):**
  - PowerPoint: [Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx](hw1/Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx) (hoặc [Release `.pptx`](https://github.com/ukulevi/IntroAI-Group7-Slides/releases/download/latest/Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx))
  - PDF (auto-converted): [IntroAI-HW1-Path-Find-Slide.pdf](https://github.com/ukulevi/IntroAI-Group7-Slides/releases/download/latest/IntroAI-HW1-Path-Find-Slide.pdf)
- **HW2 — Wizard's Chess (`9:20`):** [IntroAI-HW2-WizChess-Slide.pdf](https://github.com/ukulevi/IntroAI-Group7-Slides/releases/download/latest/IntroAI-HW2-WizChess-Slide.pdf)
- Xem lịch sử các lần build: tab **Actions** hoặc **Releases → `latest`**.

## 2. Phân bổ thời lượng thuyết trình (20 phút + 10 phút Q&A)

| Phần | Nội dung | Thời lượng | Source & Kịch bản |
| :--- | :--- | :---: | :--- |
| **Topic 1 (HW1)** | Traffic-aware A* Routing in HCMC (13 slides PPTX: Cover + 01–12) | **9:00** | `hw1/Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx` · `hw1/script_short_en.md` · `hw1/script_short_vi.md` |
| **Chuyển tiếp** | Đổi người nói / chuyển deck | **0:40** | — |
| **Topic 2 (HW2)** | Wizard's Chess — Alpha-Beta vs MCTS (12 slide chính + 6 Q&A backup) | **9:20** | `hw2/main.tex` · `hw2/script_short_en.md` |
| **Tổng nói chính** | Đệm an toàn 1:00 trong khung 20:00 | **19:00** | — |
| **Q&A chung** | Hỏi đáp cho cả HW1 và HW2 | **10:00** | Xem mục Q&A trong từng file script |

## 3. Cách thành viên chỉnh sửa slide

1. **Với HW1 (PowerPoint `.pptx`):**
   - Tải và chỉnh sửa `hw1/Traffic-aware-A-Routing-in-Ho-Chi-Minh-City.pptx` bằng Microsoft PowerPoint hoặc Google Slides, sau đó commit & push qua **GitHub Desktop**.
2. **Với HW2 (LaTeX `hw2/main.tex`):**
   - Bấm `.` trên GitHub để mở **github.dev**, chỉnh `hw2/main.tex`, commit & push — Actions sẽ tự biên dịch PDF mới sau ~1–2 phút.
3. **Mời đủ 8 thành viên:** Chủ repo vào **Settings → Collaborators → Add people** (GitHub Free cho phép không giới hạn collaborator trên repo Private, kèm 2,000 phút Actions/tháng).
