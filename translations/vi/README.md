# AI Income Lab

**Open UBI — Xây dựng thu nhập tự động cá nhân bằng AI + Crypto**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Discussions](https://img.shields.io/github/discussions/koach08/ai-income-lab)](https://github.com/koach08/ai-income-lab/discussions)

---

## Vấn đề

AI đang thay thế việc làm. Không chỉ công việc nhà máy — mà cả phiên dịch, biên tập viên, nhà thiết kế, chuyên viên phân tích, trợ lý pháp lý, lập trình viên mới vào nghề. Làn sóng này đã ập đến rồi.

Câu trả lời thông thường là **Thu nhập Cơ bản Phổ quát (UBI)**: chính phủ đánh thuế những người hưởng lợi rồi phân phối lại. Nhưng UBI phụ thuộc vào ý chí chính trị, hạ tầng thuế, và quyết định tập trung từ trên xuống. Ở nhiều quốc gia, UBI có thể sẽ không bao giờ đến — hoặc đến quá muộn.

## Câu hỏi

Nếu mỗi cá nhân có thể tự xây dựng các nguồn thu nhập tự động, sử dụng chính những công nghệ đang lấy đi công việc của họ thì sao?

**AI tạo ra giá trị. Crypto chuyển tiền mà không cần bên trung gian. Kết hợp lại, chúng có thể trở thành nền tảng cho một nguồn thu nhập cơ bản phi tập trung, do chính mỗi người tự vận hành.**

Chúng tôi gọi đây là **Open UBI** — không phải chương trình nhà nước, mà là một bộ sưu tập mã nguồn mở gồm bản thiết kế, công cụ và mô hình mà bất kỳ ai cũng có thể sử dụng để xây dựng thu nhập tự động.

## Dự án này là gì

Đây không phải chiêu trò làm giàu nhanh. Đây không phải lừa đảo crypto. Đây không phải lời khuyên tài chính.

Đây là một **dự án nghiên cứu và kỹ thuật mang tính cộng đồng** nhằm tìm hiểu liệu có thể:

1. **Xác định các mô hình lặp lại** mà AI + crypto tạo ra thu nhập tự động bền vững
2. **Xây dựng công cụ mã nguồn mở** giúp hạ thấp rào cản gia nhập
3. **Ghi chép kết quả thực tế** — trung thực, kể cả những lần thất bại
4. **Làm cho các mô hình này dễ tiếp cận** với những người không chuyên về kỹ thuật

## Quan sát khởi nguồn

Một dịch vụ sandbox trên đám mây bọc các máy ảo giá rẻ ($2-3/tháng) trong giao diện AI tiện lợi rồi bán với giá $5/tháng. Người tạo ra nó hưởng lợi từ phần chênh lệch.

Đây là một mô hình: **bọc hạ tầng có sẵn trong giao diện chạy bằng AI, tính phí chênh lệch, tự động hóa quy trình bán hàng bằng thanh toán crypto.**

Câu hỏi là: mô hình này có thể khái quát hóa được không? Có thể mở mã nguồn để bất kỳ ai — không riêng lập trình viên — đều triển khai được phiên bản của riêng mình không?

## Bản thiết kế thu nhập

Mỗi bản thiết kế là một mô hình được tài liệu hóa để tạo thu nhập tự động:

| Bản thiết kế | Mô tả | Độ phức tạp | Trạng thái |
|--------------|-------|-------------|------------|
| [Bán lại API AI](blueprints/ai-api-resale/) | Bọc API AI trong giao diện chuyên biệt, tính phí theo lượt dùng | Trung bình | Bản nháp |
| [Micro SaaS](blueprints/micro-saas/) | Công cụ ngách chạy bằng AI với doanh thu thuê bao | Trung bình | Bản nháp |
| [Lợi suất DeFi](blueprints/defi-yield/) | Chiến lược lợi suất tự động (nói thẳng về giới hạn) | Cao | Bản nháp |
| [Kinh tế Agent](blueprints/agent-economy/) | Agent AI tự vận hành, cung cấp dịch vụ để nhận thanh toán | Cao | Bản nháp |

## Bài toán khó

Chúng tôi thừa nhận nghịch lý cốt lõi:

> **"Những người có khả năng xây dựng các hệ thống này lại chính là những người ít cần chúng nhất."**

Để giải quyết điều này, công cụ phải đủ đơn giản để người không biết lập trình cũng dùng được. Đây là phần khó nhất của dự án, và cũng là nơi chúng tôi cần đóng góp từ cộng đồng nhiều nhất.

## Đóng góp

Chúng tôi hoan nghênh mọi hình thức đóng góp:

- **Ý tưởng**: Mở một [Thảo luận](https://github.com/koach08/ai-income-lab/discussions)
- **Bản thiết kế**: Đề xuất một mô hình thu nhập mới
- **Mã nguồn**: Xây dựng công cụ triển khai một bản thiết kế
- **Nghiên cứu**: Chia sẻ dữ liệu, nghiên cứu tình huống, hoặc phân tích
- **Dịch thuật**: Giúp dự án tiếp cận được nhiều ngôn ngữ hơn

Xem [CONTRIBUTING.md](community/CONTRIBUTING.md) để biết hướng dẫn.

## Bản dịch

Dự án này hướng đến khả năng tiếp cận toàn cầu:

| Ngôn ngữ | README | Tuyên ngôn |
|-----------|--------|------------|
| [English](README.md) | This file | [manifesto/](manifesto/README.md) |
| [Japanese / ?????????](translations/ja/README.md) | Available | Available |
| [Arabic / ??????????????](translations/ar/README.md) | Available | Available |
| [Persian / ??????????](translations/fa/README.md) | Available | Available |
| [French / Francais](translations/fr/README.md) | Available | Available |
| [German / Deutsch](translations/de/README.md) | Available | Available |
| [Spanish / Espanol](translations/es/README.md) | Available | Available |
| [Portuguese / Portugues](translations/pt/README.md) | Available | Available |
| [Italian / Italiano](translations/it/README.md) | Available | Available |
| [Chinese / ????????????](translations/zh-CN/README.md) | Available | Available |
| [Thai / ?????????????????????](translations/th/README.md) | Available | Available |
| [Vietnamese / Tieng Viet](translations/vi/README.md) | Available | Available |
| [Indonesian / Bahasa Indonesia](translations/id/README.md) | Available | Available |
| [Filipino / Tagalog](translations/tl/README.md) | Available | Available |

## Nguyên tắc

1. **Trung thực trước hết** — Không phóng đại dự đoán. Ghi chép thất bại bên cạnh thành công.
2. **Mặc định mở** — Tất cả bản thiết kế và công cụ đều mã nguồn mở.
3. **Dễ tiếp cận** — Nếu chỉ lập trình viên mới dùng được, chúng tôi chưa giải quyết được vấn đề.
4. **Không chặn cửa** — Không token, không gói trả phí, không bản thiết kế "cao cấp".
5. **Góc nhìn toàn cầu** — Đây không phải dự án của Silicon Valley. Giải pháp phải hoạt động ở mọi nơi.

## Giấy phép

Giấy phép MIT. Dùng, fork, xây dựng tiếp — tùy bạn.

---

*Dự án này bắt đầu từ một quan sát đơn giản: những người xây dựng hạ tầng AI đang hưởng lợi từ nó, trong khi những người bị AI thay thế thì không. Chúng tôi đang cố gắng thu hẹp khoảng cách đó.*
