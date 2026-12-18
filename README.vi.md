<div align="center">

# Tiểu Luận Quản Lý & Quản Trị Doanh Nghiệp FPT

**Tiểu luận nghiên cứu học thuật về Quản lý, Quản trị công ty và Tác động của Trí tuệ Nhân tạo (AI) tại Tập đoàn FPT.**

[![LaTeX](https://img.shields.io/badge/LaTeX-2e-008080?logo=latex&logoColor=white)](https://www.latex-project.org/)
[![Build PDF](https://github.com/Tuannll/fpt-management-governance-essay/actions/workflows/build-pdf.yml/badge.svg)](https://github.com/Tuannll/fpt-management-governance-essay/actions/workflows/build-pdf.yml)
[![View PDF](https://img.shields.io/badge/PDF-Xem_Online-red.svg)](https://github.com/Tuannll/fpt-management-governance-essay/blob/pdf/main.pdf)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)]()
[![Team](https://img.shields.io/badge/Team-2_Members-blue.svg)]()
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[English](README.md) | **Tiếng Việt**

**[📄 Xem trực tiếp PDF](https://github.com/Tuannll/fpt-management-governance-essay/blob/pdf/main.pdf) • [📥 Tải PDF (Release)](https://github.com/Tuannll/fpt-management-governance-essay/releases/latest/download/main.pdf) • [🚀 Quick Start](#quick-start) • [✨ Cấu trúc bài tiểu luận](#essay-structure) • [❓ FAQ](#faq)**

</div>

---

<a id="essay-structure"></a>
## ✨ Cấu trúc bài tiểu luận

Nội dung tiểu luận bám sát yêu cầu chương trình môn "Khoa học Quản lý và Quản trị":

| Phần | Chủ đề | Nội dung cốt lõi |
|---|---|---|
| **Phần Mở đầu** | Mở đầu, Lời cảm ơn & Danh mục | Lời cảm ơn, Mục lục, Danh mục bảng biểu/hình ảnh, Từ viết tắt, Lý do, Mục tiêu, Phương pháp, Phạm vi & Kết cấu. |
| **Chương 1** | Cơ sở lý luận | Khái niệm tổ chức, quản lý, quản trị công ty, phân biệt Quản trị vs Quản lý, mô hình cơ cấu tổ chức, 4 chức năng quản lý, OECD & Vietnam CG Code. |
| **Chương 2** | Thực trạng tại Công ty Cổ phần FPT | Tổng quan FPT, cơ cấu sở hữu (7 công ty con, 3 liên kết), bộ máy quản trị (ĐHĐCĐ, HĐQT, BKS), bộ máy quản lý 7 cấp, mô hình Mẹ -- Con kết hợp Ma trận, tác động AI & Đánh giá chung. |
| **Chương 3** | Đề xuất giải pháp | Định hướng DC5 đến 2030, 5 nhóm giải pháp nâng cao hiệu quả quản trị & quản lý, lộ trình thực hiện và kiến nghị. |
| **Kết luận & Phụ lục** | Kết luận, Tài liệu tham khảo & Phụ lục | Tổng kết nghiên cứu, 9 tài liệu tham khảo, Phụ lục 1 (mốc lịch sử 1988--2026) và Phụ lục 2 (nhân sự chủ chốt). |

---

<a id="quick-start"></a>
## 🚀 Quick Start

### Yêu cầu môi trường

Cài đặt bản phân phối TeX hỗ trợ font tiếng Việt (T5/UTF-8):
- **Windows**: [MiKTeX](https://miktex.org/) hoặc [TeX Live](https://www.tug.org/texlive/)
- **Trình soạn thảo**: [VS Code](https://code.visualstudio.com/) kèm extension LaTeX Workshop, [TeXstudio](https://www.texstudio.org/), hoặc [Overleaf](https://www.overleaf.com/)

### Biên dịch tài liệu

```bash
# 1. Clone repository
git clone https://github.com/Tuannll/fpt-management-governance-essay.git
cd fpt-management-governance-essay

# 2. Biên dịch bằng pdflatex
pdflatex -synctex=1 -interaction=nonstopmode main.tex
pdflatex -synctex=1 -interaction=nonstopmode main.tex
```

> [!TIP]
> Biên dịch lệnh `pdflatex` 2 lần để hệ thống cập nhật đúng Mục lục (`main.toc`).

---

<a id="project-structure"></a>
## 📁 Cấu trúc thư mục

```text
├── main.tex           # File mã nguồn LaTeX chính (khung bìa + mục lục)
├── references.bib     # Danh mục tài liệu tham khảo BibTeX
├── figures/           # Chứa sơ đồ tổ chức, hình ảnh minh họa
├── chapters/          # Các chương nội dung dạng mô-đun
│   ├── 00_phan_mo_dau.tex
│   ├── 01_co_so_ly_luan.tex
│   ├── 02_thuc_trang_fpt.tex
│   ├── 03_giai_phap.tex
│   └── 04_ket_luan_phu_luc.tex
├── .gitignore         # Bộ lọc bỏ qua file rác sinh ra khi biên dịch LaTeX
├── README.md          # Tài liệu dự án (Tiếng Anh)
└── README.vi.md       # Tài liệu dự án (Tiếng Việt)
```

---

<a id="faq"></a>
## ❓ FAQ

<details>
<summary><b>1. Tại sao lại chọn Tập đoàn FPT làm đối tượng nghiên cứu?</b></summary>
<br/>

FPT là tập đoàn công nghệ quy mô lớn nhất Việt Nam, có dữ liệu công khai minh bạch qua các Báo cáo thường niên và Báo cáo quản trị (HOSE: FPT), đồng thời tiên phong đầu tư AI (hợp tác NVIDIA, AI Factory).
</details>

<details>
<summary><b>2. Nhóm 2 người nên phân chia công việc như thế nào?</b></summary>
<br/>

Thành viên 1 phụ trách Tổng quan, Phân tích Quản lý (Management), thiết lập khung LaTeX. Thành viên 2 phụ trách Quản trị (Governance), Tác động AI, và tổng hợp tài liệu tham khảo.
</details>

<details>
<summary><b>3. Có thể viết trực tiếp trên Overleaf không?</b></summary>
<br/>

Được. Đẩy mã nguồn lên GitHub, sau đó kết nối repo trực tiếp vào Overleaf để 2 thành viên cùng soạn thảo theo thời gian thực.
</details>

---

<a id="tech-stack"></a>
## 🛠️ Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| **LaTeX (pdfLaTeX)** | Soạn thảo và định dạng văn bản học thuật |
| **TikZ** | Tạo khung viền trang bìa chuẩn quy định |
| **Git / GitHub** | Quản lý phiên bản và phối hợp nhóm |

---

<a id="license"></a>
## 📄 Giấy phép (License)

Phát hành theo giấy phép mã nguồn mở MIT License.
