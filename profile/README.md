<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/techcraft-org-banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/techcraft-org-banner-light.svg" />
  <img alt="TechCraft — Engineering Education Platform" src="./assets/techcraft-org-banner-dark.svg" width="100%" />
</picture>

# TechCraft — Engineering Education Platform

Nền tảng giáo dục kỹ thuật phần mềm dành cho Software Engineer muốn hiểu **bản chất bên dưới**, **trade-off thực tế** và cách xử lý bài toán **Production** một cách có căn cứ.

- `Truth > Virality`
- `Understanding > Memorization`
- `Decision Making > Definitions`
- `Production > Theory`
- `Long-term Thinking > Short-term Trends`

**[TechCraft Web Hub (techcraft-official.github.io)](https://techcraft-official.github.io/?lang=vi)** · **[Danh bạ 101 Repo (Awesome Engineering)](https://techcraft-official.github.io/awesome-engineering/?lang=vi)** · **[Dev Insider (Miễn phí P01–P05)](https://dub.sh/cta-insider)** · **[Khóa học Udemy (Đang có ưu đãi)](https://techcraft-official.github.io/?lang=vi#udemy)**

## Bộ 6 Repository Cốt Lõi

| Repository | Vai trò | Nội dung chính |
|---|---|---|
| [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) | **Lộ trình học** | `5` giai đoạn Backend & Internals (Networking, Database, Caching, Distributed Systems, Observability) |
| [`database-internals`](https://github.com/techcraft-official/database-internals) | **Đào sâu DB** | `6` chuyên đề cốt lõi: Storage/B+Tree, MVCC, WAL, Isolation Levels, `EXPLAIN` & Zero-Downtime Migration |
| [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized) | **Sơ đồ kiến trúc** | `8` sơ đồ System Design (Mermaid) kèm bảng trade-off & cạm bẫy Production |
| [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook) | **Xử lý sự cố** | `8` playbook chẩn đoán Production + mẫu Blameless Post-mortem 1 trang |
| [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns) | **Độ tin cậy** | `6` pattern hệ thống phân tán: Idempotency, Outbox, Retry Jitter, Circuit Breaker, Saga & Fencing Tokens |
| [`engineering-cheatsheets`](https://github.com/techcraft-official/engineering-cheatsheets) | **Tra cứu nhanh** | `6` cheat sheet: PostgreSQL, Redis, HTTP/Timeouts, Kubernetes Shutdown, Code Review & SQL |

## Thứ tự đọc gợi ý

1. Bắt đầu từ [`backend-engineering-roadmap`](https://github.com/techcraft-official/backend-engineering-roadmap) để định hình bức tranh tổng thể.
2. Song song tra cứu [`engineering-cheatsheets`](https://github.com/techcraft-official/engineering-cheatsheets) khi review PR hoặc kiểm tra Production.
3. Khi gặp bài toán thiết kế hoặc sự cố cụ thể, mở [`system-design-visualized`](https://github.com/techcraft-official/system-design-visualized), [`distributed-systems-patterns`](https://github.com/techcraft-official/distributed-systems-patterns) hoặc [`production-incident-handbook`](https://github.com/techcraft-official/production-incident-handbook).
4. Muốn nắm vững tầng lưu trữ dữ liệu, đi trọn `6` mô-đun của [`database-internals`](https://github.com/techcraft-official/database-internals).

## Thư viện 101 Repo Tuyển Chọn (English · Global Directory)

- **[`awesome-engineering`](https://github.com/techcraft-official/awesome-engineering)** — Danh bạ **`101` repository đáng đọc nhất** về System Design, Database Internals, Backend/API Security, SRE, DevOps/K8s, Clean Code, CS & AI Engineering — luôn chỉ rõ **Start Here** và **tình huống Production**.
- **Web tra cứu tương tác (GitHub Pages · hỗ trợ `EN | VI`):** [techcraft-official.github.io/awesome-engineering](https://techcraft-official.github.io/awesome-engineering/?lang=vi)

## Cách học sâu hơn cùng TechCraft (Từ GitHub → Dev Insider & Udemy)

```mermaid
flowchart LR
  GH["GitHub Open-Source (Miễn phí - 6 Core + 101 Awesome)"] --> DI["TechCraft Dev Insider (Patreon - Mở đọc thử P01-P05)"]
  DI --> UD["Khóa học Video trên Udemy (3 lộ trình - Đang ưu đãi)"]
```

| Tầng học tập | Bạn nhận được gì | Điểm bắt đầu |
|---|---|---|
| **GitHub (Miễn phí · đang xem)** | Bản đồ lộ trình, sơ đồ kiến trúc tổng quan, cheat sheet & khung playbook chẩn đoán nhanh | 6 repository được ghim bên trên |
| **TechCraft Dev Insider (Patreon)** | Chuỗi bài chuyên sâu `20–41` phần/series kèm sơ đồ, Audio/Video và bài thực hành Production có lời giải đối chiếu *(nhiều series mở đọc thử miễn phí `P01–P05`)* | [Trang chủ Dev Insider](https://dub.sh/cta-insider) · [Backend Internals](https://www.patreon.com/collection/2114789) · [Database Internals](https://www.patreon.com/collection/2115129) · [Production DB Design](https://www.patreon.com/collection/2489303) · [Database Optimization](https://www.patreon.com/collection/2555584) · [Data Architecture](https://www.patreon.com/collection/2451327) · [Event Sourcing & CQRS](https://www.patreon.com/collection/2388709) |
| **Khóa học Video trên Udemy *(cả 3 khóa đang có ưu đãi)*** | Lộ trình video đóng gói trọn bộ từ nền tảng tới quyết định Production thực tế *(có xem trước miễn phí ở các bài đầu)* | [Backend Engineering](https://dub.sh/backend-udemy) · [Database Internals](https://dub.sh/database-udemy) · [Production Database Design](https://dub.sh/db-design-udemy) |

## Kết nối hệ sinh thái TechCraft (8 kênh chính thức)

| Kênh | Địa chỉ | Nội dung chính |
|---|---|---|
| **TechCraft Web Hub** | [techcraft-official.github.io](https://techcraft-official.github.io/?lang=vi#channels) | Cổng chính hệ sinh thái, điều hướng theo bài toán & `awesome-engineering` |
| **Patreon · Dev Insider** | [dub.sh/cta-insider](https://dub.sh/cta-insider) | Series chuyên sâu `20–41` phần kèm Audio/Video & bài lab *(mở đọc thử `P01–P05`)* |
| **YouTube** | [@TechCraftOfficial](https://www.youtube.com/@TechCraftOfficial?source=github) | Video giải thích trực quan dài & Shorts ngắn |
| **Facebook Page** | [techcraft.official](https://www.facebook.com/techcraft.official?source=github) | Case study Production, tư duy hệ thống & chia sẻ repo GitHub |
| **TikTok** | [@techcraft.official](https://www.tiktok.com/@techcraft.official) | Video 60 giây cô đọng về bản chất backend & lỗi thực tế |
| **Instagram** | [@techcraft7.official](https://www.instagram.com/techcraft7.official/) | Carousel kiến trúc trực quan, checklist & Reels |
| **Threads** | [@techcraft7.official](https://www.threads.com/@techcraft7.official) | Câu hỏi tình huống Production & tranh luận kỹ thuật hằng ngày |
| **LinkedIn** | [techcraft-vn](https://www.linkedin.com/in/techcraft-vn/) | Phân tích quyết định kiến trúc & phát triển sự nghiệp kỹ thuật |
