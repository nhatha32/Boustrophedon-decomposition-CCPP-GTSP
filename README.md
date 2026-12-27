# Nhóm CCPPG — Boustrophedon decomposition & CCPP như bài toán GTSP

> **Bài tập lớn môn Giải thuật Nâng cao (Advanced Algorithms) — Chủ đề 5**
> Nhóm **CCPPG** (Complete Coverage Path Planning Group)

Pipeline hoàn chỉnh, lõi thuật toán **tự cài** bằng Python 3.10+:
phân rã boustrophedon đa giác có lỗ → sinh đường phủ mỗi tế bào (nhiều hướng quét) →
mô hình **GTSP / E-GTSP** (tối ưu đồng thời thứ tự tế bào và hướng quét) → quy dẫn **Noon–Bean** sang ATSP →
bộ giải (DP chính xác, heuristic NN + local search, baseline TSP, metaheuristic LNS/ACO) → đo metric chuẩn
(coverage, độ dài, số lần quay, overlap, thời gian).

## 0. Thành viên & phân công

| Thành viên | MSSV | Vai trò / phần phụ trách chính | % đóng góp |
|---|---|---|---|
| Lê Phước Đạt (Nhóm trưởng) | 2670266 | Điều phối & nộp bài; tích hợp và tái lập toàn bộ từ README; Noon–Bean và bộ giải GTSP (DP chính xác, heuristic, LNS/ACO), baseline TSP (`gtsp.py`, `tsp.py`, `pipeline.py`); unit test (`tests/`); thực nghiệm, thống kê Wilcoxon, ablation, optimality gap, profiling (`scripts/`, `stats.py`). Báo cáo: Mục 3.4–3.6, 4.2–4.5, 5.3–5.4, 6–7. Video: Phần 2 (12:00–23:00). | 100% |
| Nguyễn Nhật Hạ | 2670276 | Mô hình GTSP (`gtsp.py`); phân rã boustrophedon + rotating calipers (`decomposition.py`, `geometry.py`); sinh đường phủ + metric rasterize (`coverage.py`, `metrics.py`). Báo cáo: Mục 1, 2, 3.1–3.3, 4.1, 5.1–5.2. Video: Phần 1 (0:00–12:00). | 100% |

> Mỗi thành viên đóng góp 100% (cả nhóm thống nhất và xác nhận trước khi nộp).

## 1. Cấu trúc repo

```
src/bccpp/          # thư viện lõi (tự cài, không dùng shapely/cgal)
  geometry.py       #   đa giác có lỗ, diện tích, point-in-polygon, convex hull, rotating calipers, giao tuyến quét
  generator.py      #   sinh đa giác có lỗ ngẫu nhiên (seed cố định) + bộ benchmark/scaling
  decomposition.py  #   boustrophedon cell decomposition (sweep-line, active edges)
  coverage.py       #   sinh đường phủ lawnmower theo hướng quét, entry/exit/turns
  tsp.py            #   TSP: greedy NN + 2-opt, Held–Karp chính xác
  gtsp.py           #   GTSP: mô hình W, Noon–Bean -> ATSP, DP chính xác, heuristic, LNS, ACO
  metrics.py        #   coverage/overlap rasterize, độ dài polyline
  pipeline.py       #   ghép pipeline: baseline TSP, GTSP, đo metric
  stats.py          #   Wilcoxon signed-rank, Mann–Whitney U, CI95, median/IQR (tự cài)
tests/              # 30 unit test cho các thành phần lõi
scripts/
  run_experiments.py  # chạy toàn bộ thí nghiệm -> results/*.csv
  make_figures.py     # sinh biểu đồ -> results/figures/*.png
  build_report.py     # dựng bản xem trước report/report.html -> report/BaoCao_ChuDe5_Boustrophedon_GTSP.pdf (báo cáo chính thức soạn trên Overleaf)
results/            # CSV kết quả, 8 biểu đồ PNG, profiling.txt
config.yaml         # cấu hình thí nghiệm (swath, seed, số lần chạy, ...)
requirements.txt
```

> Báo cáo chính thức được soạn bằng Overleaf (LaTeX), xuất ra `BaoCao_ChuDe5_Boustrophedon_GTSP.pdf`.
> `scripts/build_report.py` chỉ là công cụ phụ trợ để dựng bản xem trước HTML/PDF từ kết quả
> (thư mục `report/` do script sinh ra khi chạy, chưa có sẵn trong repo).

## 2. Cài đặt & tái lập

Yêu cầu: Python 3.10+ (đã kiểm trên 3.13). Chỉ cần thư viện tiện ích, **không** cần thư viện hình học ngoài
(chi tiết trong `requirements.txt`).

```bash
pip install -r requirements.txt

python -m pytest tests -q                 # 30 unit test cho thành phần lõi
python scripts/run_experiments.py         # sinh results/*.csv (hoặc: exp1 exp4 ... để chạy lẻ)
python scripts/make_figures.py            # sinh results/figures/*.png
python scripts/build_report.py            # sinh report/BaoCao_ChuDe5_Boustrophedon_GTSP.pdf (cần Chrome/Edge)
```

> `build_report.py` in PDF bằng Chrome/Edge headless nên không cần LaTeX. Nếu không có trình duyệt,
> mở `report/report.html` và in thủ công.
> Mọi cấu hình thí nghiệm (swath = 8, `base_seed = 1000`, 30 instance, 30 lần chạy LNS/ACO, ...)
> nằm trong `config.yaml` để tái lập cho kết quả giống hệt.

## 3. Đối chiếu yêu cầu đề bài (mục 5.3 & rubric 6.2)

| Yêu cầu đề bài | Đáp ứng trong repo |
|---|---|
| README chạy lại được toàn bộ kết quả | Mục 2 — 4 lệnh từ cài đặt đến sinh kết quả/báo cáo |
| `requirements` / environment | `requirements.txt` (Python 3.10+) |
| File config + script sinh bảng, đồ thị | `config.yaml`; `scripts/*.py` sinh CSV, hình, báo cáo |
| Unit test cho thành phần lõi | `tests/` — 30 test (geometry, decomposition, coverage, TSP/GTSP, pipeline) |
| Seed cố định, tách tuning/báo cáo | `config.yaml` (`base_seed = 1000`, n = 30 instance, seed riêng cho từng lần chạy) |
| Ghi nguồn code từ repo công khai | Mục 7 — nêu rõ phần tự cài và mã tham chiếu |
| Khai báo sử dụng công cụ AI | Mục 7 — phạm vi AI hỗ trợ |
| Mọi thành viên có commit riêng | Lưu ý: mỗi thành viên commit bằng tài khoản Git riêng (đối chiếu bảng đóng góp) |
| Sản phẩm nộp: báo cáo PDF + video 20–25' + mã nguồn | Mục 6 |

## 4. Kết quả chính (30 đa giác có lỗ, seed cố định, swath = 8)

| Phương pháp | Độ dài (median) | Số lần quay (median) | Coverage | Overlap |
|---|---|---|---|---|
| TSP-fixed (baseline) | 5236 | 37.5 | 99.76% | 32.8% |
| TSP + chọn hướng | 4940 | 52.5 | 99.82% | 28.5% |
| **GTSP (đề xuất)** | **4800** | 50.0 | 99.79% | 25.6% |

- GTSP giảm **9.6%** độ dài so với TSP-fixed (Wilcoxon p < 1e-5, thắng 30/30).
- Bộ giải heuristic đạt optimality gap trung bình **0.005%** so với DP chính xác (instance nhỏ ≤ 8 tế bào).
- Noon–Bean (GTSP→ATSP) trùng khớp tuyệt đối với DP GTSP chính xác (`results/exp8_noonbean.csv`).
- Scaling: thời gian phân rã ~ n^1.09 (≈ O(n log n)); giải GTSP heuristic ~ m^3.
- Kết quả chi tiết + biểu đồ: `results/`, phân tích trong báo cáo PDF.

## 5. Thí nghiệm (`scripts/run_experiments.py`)

| Mã | Nội dung | File kết quả |
|---|---|---|
| exp1 | So sánh TSP-fixed / TSP-reopt / GTSP-heuristic + Wilcoxon | `exp1_methods.csv`, `exp1_summary.csv`, `exp1_tests.csv` |
| exp2 | Scaling (thời gian phân rã theo n, giải theo số tế bào) | `exp2_scaling.csv`, `exp2_fits.csv` |
| exp3 | Ablation: chế độ hướng quét, độ nhạy swath, 2-opt | `exp3_*.csv` |
| exp4 | Optimality gap: GTSP heuristic/TSP so với DP chính xác | `exp4_gap.csv` |
| exp5 | Metaheuristic LNS vs ACO (30 lần chạy) | `exp5_summary.csv`, `exp5_metaheuristic_runs.csv` |
| exp6 | Profiling thời gian các thành phần | `exp6_profiling.csv`, `profiling.txt` |
| exp7 | Số tế bào theo số lỗ/đỉnh | `exp7_cells.csv` |
| exp8 | Kiểm chứng Noon–Bean vs DP | `exp8_noonbean.csv` |

Quy chuẩn thực nghiệm (mục 3.3): cố định seed, tách tập chỉnh tham số / tập báo cáo, thuật toán ngẫu nhiên
(LNS, ACO) chạy **≥ 30 lần/instance**, báo cáo median + IQR / CI95, kiểm định phi tham số Wilcoxon.

## 6. Sản phẩm nộp (mục 6.1)

| Sản phẩm | Trạng thái | Ghi chú |
|---|---|---|
| Báo cáo PDF | Soạn bằng Overleaf (LaTeX) | `BaoCao_ChuDe5_Boustrophedon_GTSP.pdf` |
| Video thuyết trình 20–25 phút | (ghi link / tên file khi hoàn tất) | Mỗi thành viên ≥ 4 phút, có tên người trình bày trên màn hình |
| Mã nguồn (Git repo) + README | Repo này | Nộp qua LMS |

## 7. Liêm chính học thuật, nguồn tham khảo & khai báo AI

- Lõi thuật toán (phân rã, sinh đường, GTSP/ATSP, TSP, metric, thống kê) **tự cài**; thư viện ngoài
  (numpy / matplotlib / pytest / ortools) chỉ dùng cho mảng, biểu đồ, kiểm thử, thử nghiệm ILP — không dùng cho lõi.
- Mã tham chiếu (không dùng trực tiếp, chỉ đối chiếu thuật toán): `ethz-asl/polygon_coverage_planning`
  (Bähnemann et al., FSR 2019) và các paper trong báo cáo (Choset 2000; Galceran & Carreras 2013; ...).
- **Khai báo sử dụng AI:** dùng công cụ AI hỗ trợ soạn thảo mã, tài liệu và kiểm tra lỗi; mọi thành viên
  hiểu, giải thích được mã nguồn và phân tích độ phức tạp của phần mình trình bày (đúng mục 5.4 của đề).
