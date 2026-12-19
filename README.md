# Đánh giá BrowserAct: có đáng tiền không? Chọn gói nào đủ dùng? Credits "đốt" nhanh cỡ nào? (Bảng giá đầy đủ và những giới hạn ít ai nhắc)

**BrowserAct** là nền tảng tự động hóa trình duyệt không cần code, cho phép bạn mô tả việc cần làm bằng ngôn ngữ tự nhiên rồi để AI tự tạo Bot chạy trên web thật. Điểm tổng hợp từ bên thứ ba nằm quanh mức 7–7,5/10 (SaaSPic 7.0, makerstack 7.0), G2 4.5/5 (13 bài đánh giá) và AppSumo 4.4/5 (57 người mua). Tóm lại: nó làm tốt phần khó của web scraping như qua CAPTCHA, đổi proxy, giữ phiên đăng nhập, nhưng hóa đơn theo credits khó đoán trước nếu bạn chạy nhiều và chạy nặng. Bài dưới đây tính sổ chi tiết để bạn biết trước khi swipe thẻ.

## Nên bắt đầu từ đâu

> Đa số người dùng cá nhân hoặc nhóm nhỏ chỉ cần **gói Basic, $29/tháng, 20.000 credits**. Bạn có hai cách thử không mất tiền: gói Free (200 credits đăng ký + 2 lần build Bot) và dùng thử 7 ngày trên gói trả phí. Nộp theo năm được giảm khoảng 20% (Basic còn $23/tháng quy đổi). Giá tính bằng USD.
>
> 👉 [Xem bảng giá hiện tại và mở dùng thử 7 ngày trên trang chính thức của BrowserAct](https://www.browseract.com/pricing?fpr=li-b77c3d)

## Bảng giá đầy đủ các gói

Đây là toàn bộ gói đang hiển thị trên trang chính thức của BrowserAct (cập nhật theo dữ liệu kiểm tra cuối tháng 11/2026):

| Gói | Giá tháng | Giá năm (quy đổi) | Credits & cấu hình chính | Link mua |
| --- | --- | --- | --- | --- |
| **Free** | $0 | $0 | 200 credits khi đăng ký, 2 lần build Bot, 2 task đồng thời, 5 trình duyệt local | [ Dùng miễn phí](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| **Basic** | $29/tháng | $23/tháng (thanh toán $276/năm) | 20.000 credits/tháng, 10 task đồng thời, tối đa 5 static proxy, 10 trình duyệt local | [ Chọn Basic](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| **Essential** | $70/tháng | $56/tháng (thanh toán $672/năm) | 50.000 credits/tháng, 20 task, 25 static proxy, 50 trình duyệt local | [ Chọn Essential](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| **Advanced** | $120/tháng | $96/tháng (thanh toán $1.152/năm) | 100.000 credits/tháng, 40 task, 50 static proxy, 100 trình duyệt local | [ Chọn Advanced](https://www.browseract.com/pricing?fpr=li-b77c3d) |
| **Premium / Ultra** | $200 / $400 | hiển thị trên dashboard | Ultra có 500.000 credits; cấu hình chi tiết xem trên dashboard tài khoản | [ Xem Premium & Ultra](https://www.browseract.com/pricing?fpr=li-b77c3d) |

Nộp theo năm tiết kiệm được tiền thật: Basic chênh $72/năm, Essential chênh $168/năm, Advanced chênh $288/năm. Phần lớn người đọc bài này sẽ chạy ổn ở Basic; bạn chỉ cần Essential hoặc Advanced khi có nhiều Bot chạy song song cả ngày hoặc đội nhóm cùng dùng một tài khoản.

Ngoài credits trong gói, một số mục tính thêm riêng (lưu ý mục static IP ở dưới):

- **Proxy residential xoay vòng**: 5.000 credits/GB, tương đương $4.00–$7.25/GB tùy gói, nộp năm có thể xuống thấp hơn (~$3.2/GB).
- **Static IP Mỹ**: 4.000 credits/tháng mỗi IP (khoảng $3.20–$5.80 tùy gói), **giá chỉ hiện ở trang thanh toán, không hiện trên bảng giá**. Traffic qua static IP không tính credits.
- **Thêm 1 trình duyệt local**: 100 credits/tháng mỗi cái.
- **Không tính phí theo giờ chạy browser**; cloud runtime và proxy động đang được miễn phí "trong thời hạn giới hạn", có thể tính phí sau.

Giá cuối cùng luôn theo trang thanh toán của BrowserAct, vì các đơn giá trên có thể thay đổi theo gói và theo đợt khuyến mãi.

## Tạo Bot không cần code có thật sự dễ?

Cách tạo Bot gồm bốn bước: bạn mô tả dữ liệu cần lấy và trang web, AI agent tự khám phá trang và trả về một Bot đã chạy thử; sau đó bạn chạy Bot theo yêu cầu hoặc theo lịch để nhận file; muốn thêm cột dữ liệu (ví dụ điểm đánh giá khách hàng) chỉ cần hỏi thêm; kết quả xuất ra CSV, JSON, API, webhook, Make, n8n, Zapier, Google Sheets, Airtable hoặc qua MCP.

Con số minh họa từ chính BrowserAct: một Bot theo dõi giá tai nghe tốn **320 credits để xây, nhưng chỉ ~20 credits mỗi lần chạy sau đó** — tức mỗi lần chạy tốn khoảng 6% chi phí xây. Điểm này được người dùng trên AppSumo xác nhận lại: một reviewer không biết code mô tả trải nghiệm chỉ cần gõ "lấy toàn bộ tên sản phẩm trên trang này" là xong, và người này từng thất bại với CSS selector trên các công cụ khác.

BrowserAct có hai loại Bot, và đây là chỗ tiết kiệm credits mà ít bài review nào nói kỹ:

- **Bot-Agent**: dùng AI tự thích ứng khi website thay đổi. Ngon nhưng "ăn" credits nhiều hơn.
- **Bot Workflow**: chạy theo các bước cố định, mỗi bước tốn 3 credits (theo dữ liệu cập nhật tháng 11/2026; số cũ từng ghi 5 credits/bước — hãy tra lại trang sản phẩm để chắc). Phù hợp tác vụ lặp đi lặp lại, kịch bản ổn định.

Ngoài ra có thư viện Bot Templates làm sẵn cho Amazon, Google Maps, LinkedIn, Reddit, YouTube, mỗi template ghi sẵn lượng credits ước tính, nên bạn biết trước giá trước khi chạy. Tính năng Skill Forge cho phép đóng gói một workflow chạy thành công thành "kỹ năng" dùng lại, hợp khi bạn có hàng chục tác vụ giống nhau.

## Qua CAPTCHA và chống phát hiện: đáng tiền ở đâu

Đây là lý do chính để trả tiền cho BrowserAct thay vì tự viết script Playwright. Nó xử lý tự động các dạng CAPTCHA phổ biến như reCAPTCHA, Cloudflare Turnstile, DataDome; mức thành công "trên 99%" là con số do chính BrowserAct công bố, chưa có bên độc lập xác nhận riêng. Người dùng AppSumo cho biết các trang có Cloudflare "Checking your browser" hầu hết đi qua được.

Mỗi phiên Chromium có fingerprint với hơn 30 thuộc tính giữ nhất quán, đi kèm proxy residential xoay vòng hoặc giữ cố định. Về địa lý: IP xoay vòng phủ 37 quốc gia (chọn theo quốc gia), IP tĩnh phủ 6 quốc gia (chọn theo thành phố), không có định vị tới mức ZIP code. Nếu bạn chỉ cần scrape ở Việt Nam không cần nhảygeo, gói Basic là đủ.

Có một tính năng mà các công cụ truyền thống không có: **human-in-the-loop**. Khi agent gặp bước bắt buộc phải có người (MFA, mã SMS, SSO doanh nghiệp, quét QR), phiên trình duyệt giữ nguyên trạng thái, bạn vào làm bước xác minh rồi trả quyền lại cho agent chạy tiếp, không phải chạy lại từ đầu. Ai từng chết vì một bước login ở giữa workflow sẽ hiểu giá trị của nó.

## Hóa đơn thật ra bao nhiêu: tính sổ từng con số

Câu hỏi khiến nhiều người ngại nhất là credits cháy nhanh cỡ nào. Dữ liệu tham khảo từ phía bên thứ ba:

- Bot đơn giản: xây tốn 300–500 credits, mỗi lần chạy 10–20 credits. Gói Basic 20.000 credits/tháng đủ cho khoảng **30–60 Bot đơn giản chạy mỗi ngày** (chưa tính chi phí xây).
- Bot phức tạp: xây 800–1.500 credits, chạy 20–30 credits mỗi lần.
- Một lần chạy cloud Bot 4 trang tốn khoảng $0.01 workflow credits trên Basic (theo bài kiểm tra tháng 11/2026).
- Phiên local 10 phút với 0.2 GB/h proxy xoay vòng quy ra khoảng $0.24 trên Basic.

Kết luận thực tế: nếu bạn scrape vài chục trang mỗi ngày, Basic chạy thoải mái. Nếu bạn cần kéo hàng nghìn trang mỗi ngày, cái ăn tiền lớn không phải credits chạy Bot mà là **traffic proxy**. Một bài tính tiền từ đối thủ cạnh tranh (nên đọc với con mắt nghiêng vì họ bán sản phẩm tương tự) đưa ví dụ 25 agent chạy trên IP residential xoay vòng với 880 GB/tháng: phần traffic đó trên BrowserAct tốn $3.520–$6.380/tháng, hoặc $1.760–$3.520 nếu tự mang proxy bên ngoài vào. Đó là quy mô doanh nghiệp, nhưng nó cho thấy đường cong giá đi lên thế nào khi traffic tăng.

Hai cái bẫy nhỏ khi mua:

1. **Static IP chỉ báo giá ở trang thanh toán.** Bạn thấy "4.000 credits/tháng" trên bảng giá, nhưng số tiền quy đổi ($3.20–$5.80) phải đến bước checkout mới thấy. Đừng bất ngờ khi đến bước đó.
2. **Credits dùng giữa chừng thì chạy đang dở vẫn hoàn thành bước hiện tại rồi mới tạm dừng**, không làm hỏng dữ liệu nửa chừng, nhưng Bot hôm đó coi như nghỉ. Đặt monitor lượng credits trong dashboard để không bị bất ngờ.

Nếu bạn muốn tự xem số liệu từng gói để tự quy đổi theo cách dùng của mình: 👉 [Bảng giá đầy đủ của BrowserAct trên trang chính thức](https://www.browseract.com/pricing?fpr=li-b77c3d)

## Hiệu năng và những giới hạn nằm trong tài liệu

Một bài kiểm tra độc lập từ bên thứ ba (tháng 11/2026, phiên bản `browser-act-cli` 1.6.4, chạy trên Apple M3 Mac và Linux container) đưa ra các con số sau. Xin nói rõ: bài này viết bởi một đối thủ cạnh tranh nên phần so sánh chi phí nghiêng về phía họ, nhưng các phép đo kỹ thuật riêng lẻ vẫn là dữ liệu thực tế hiếm có:

- Trình duyệt local mất trung bình **6.34 giây** để mở trang đầu tiên, trong đó ~2.6 giây dành cho tải cấu hình fingerprint từ server của BrowserAct.
- Một lần chạy cloud Bot 4 trang trung bình **41.2 giây**.
- Tài khoản mới mất ~63 giây từ trang chủ đến lúc copy được API key; lần chạy đầu tải về 170 MB trình duyệt.
- 8 trình duyệt local chạy song song chiếm 6.8 GB RAM.
- Giới hạn cloud: 2–200 task đồng thời tùy gói; **mỗi cloud task tối đa 7 giờ** (theo tài liệu API chính thức).

Vài giới hạn ít bài nào nhắc nhưng ảnh hưởng trực tiếp đến cách bạn dùng:

- **Phiên không di chuyển giữa các máy.** Session, fingerprint và cookie chỉ giữ trên đúng máy tạo ra chúng. Đưa code sang container Linux mới là mất phiên, fingerprint cũng đổi. Nếu workflow của bạn cần "đăng nhập một lần, dùng mãi", hãy giữ máy chạy ổn định.
- **Không có tính năng ghi lại session** (recording) trong API hay tài liệu. Cloud run có Live view, phiên local có remote assist (link xem trực tiếp có thể chia sẻ), nhưng muốn quay lại xem từng bước thì chưa có.
- Người dùng trên AppSumo phàn nàn scrape số lượng lớn khá chậm, và trang cần đăng nhập thì cấu hình hơi phiền (G2 cũng ghi nhận điểm này). Đội sản phẩm đã trả lời đang tối ưu tốc độ song song.

## Ba điều bảo mật nên biết trước khi chạy local

Phần này ít thấy trong các bài review, nhưng nếu bạn định chạy trình duyệt local trên máy chứa dữ liệu nhạy cảm, cần biết: theo cùng bài kiểm tra tháng 11/2026, trình duyệt local của BrowserAct lưu cookie **không mã hóa**, chạy Chromium 148 (tháng 5/2026) với **security sandbox bị tắt**, và mặc định gửi danh sách URL đã truy cập về telemetry của BrowserAct (có thể tắt bằng biến môi trường). Tác giả bài kiểm tra kết luận rằng trình duyệt local này nên được kiểm tra bảo mật độc lập. Nếu bạn chạy tác vụ nhạy cảm, cân nhắc dùng phiên cloud thay vì local, hoặc tắt telemetry ngay từ đầu.

## Ai không nên mua BrowserAct

Nói thẳng để bạn đỡ mất tiền:

- **Bạn cần hóa đơn cố định hàng tháng với lưu lượng lớn.** Mô hình credits qua bước chạy, proxy, browser cộng dồn khiến ngân sách khó đoán ở quy mô lớn. Đọc lại phần tính sổ ở trên; nếu các con số đó khiến bạn khó chịu, đây không phải công cụ cho bạn.
- **Bạn là developer muốn code tự kết nối browser từ xa qua CDP.** Tính đến tháng 11/2026, BrowserAct chưa cung cấp browser từ xa cho code của bạn; code chỉ điều khiển trình duyệt local qua CLI, và phiên không giữ khi đổi máy. Browserbase làm việc này tốt hơn về mặt kiến trúc (gói theo tháng, có session时长 trong gói, dễ dự toán nhưng giá khởi điểm cao hơn).
- **Bạn chỉ cần tự động hóa đơn giản trên trang không chặn bot.** Playwright miễn phí làm được, không tốn một credits nào. BrowserAct chỉ đáng tiền khi trang mục tiêu có CAPTCHA, Cloudflare, cần proxy hoặc cần giữ phiên đăng nhập.

Còn nếu bạn đang so sánh trực tiếp, đây là ba lựa chọn phổ biến nhất (thông tin tham khảo, giá theo dữ liệu cuối 2026):

| Công cụ | Phù hợp nhất | Giá khởi điểm | Điểm trừ chính |
| --- | --- | --- | --- |
| **Apify** | Người cần thư viện scraper dựng sẵn lớn, kiểm soát bằng code | Free có $5 usage/tháng, Starter $19/tháng + trả theo dùng | Giá từng Actor varies, cần bảo trì |
| **Browse AI** | Theo dõi trang, point-and-click, đẩy thay đổi vào bảng tính | Free 50 credits/tháng, Personal $19/tháng (nộp năm), hoàn tiền 60 ngày | Giới hạn credits và domain |
| **Axiom.ai** | Tự động hóa chạy ngay trong Chrome trên máy bạn | Tài khoản mới được 2 giờ runtime miễn phí, gói trả phí từ $15/tháng | Chạy trên máy cục bộ, ít tính năng cloud |

BrowserAct khác biệt ở chỗ gói một: không cần code, tự qua CAPTCHA, proxy và fingerprint có sẵn, và có phiên bản CLI cho developer gắn vào AI agent. Nếu bạn muốn đối chiếu trực tiếp với hai hướng dùng trên: 👉 [Thử BrowserAct miễn phí rồi quyết](https://www.browseract.com/pricing?fpr=li-b77c3d)

## Vài câu hỏi hay gặp

**Credits chạy hết giữa lúc Bot đang chạy thì sao?** Bước hiện tại chạy xong rồi lần chạy tạm dừng. Dữ liệu đã lấy đến bước đó không mất, nhưng lần chạy đó kết thúc; nạp thêm hoặc đợi tháng sau.

**Có thể scrape trang cần đăng nhập không?** Được. Bạn chọn chạy mỗi lần trong browser mới hoặc giữ profile đã đăng nhập cho trang yêu cầu login. Các bước xác minh khó (2FA, SMS, SSO) dùng remote assist để người hoàn thành rồi agent chạy tiếp. Nhắc lại: cấu hình cho trang login được người dùng đánh giá là hơi phiền.

**Có lên lịch chạy định kỳ không?** Theo dữ liệu cập nhật tháng 11/2026, BrowserAct đã có tính năng scheduled monitoring kèm cảnh báo email khi giá, tồn kho hoặc listing thay đổi. Trước đó người dùng phải ghép qua n8n, nên nếu đây là tính năng quyết định với bạn, hãy xác nhận lại trên trang sản phẩm hiện tại.

**Công ty đứng sau là ai, có đáng tin không?** Thông tin công khai còn mỏng: hồ sơ Trustpilot ghi địa chỉ liên hệ tại Trung Quốc, đội ngũ gần như không có thông tin công khai, còn đối tác hạ tầng được nêu gồm AWS, Microsoft Azure và Google Cloud. Sản phẩm có mặt trên AWS Marketplace và GitHub. Đây là điểm bạn nên cân nhắc nếu quy định dữ liệu của tổ chức bạn yêu cầu minh bạch nhà cung cấp.

## Chốt: chọn theo cách bạn dùng

- Chỉ scrape hoặc theo dõi giá vài chục lần mỗi ngày, trang có CAPTCHA → **Basic $29/tháng**, nộp năm để được $23/tháng quy đổi.
- Chạy nhiều Bot song song cả ngày hoặc cả team dùng chung → **Essential $70** hoặc **Advanced $120**.
- Developer gắn browser layer vào AI agent → bắt đầu với CLI miễn phí trên gói Free, xác nhận use case xong mới nộp tiền.
- Chỉ cần tự động hóa trên trang không chặn → dùng Playwright miễn phí, đừng mua gì cả.

Trước khi thanh toán, làm hai việc: chạy thử Bot trên chính trang web mục tiêu của bạn để xem lượng credits thực tế (con số 300–500 cho một lần xây chỉ là tham khảo), và xác nhận chính sách "miễn phí trong thời hạn giới hạn" cho cloud runtime với proxy động còn hiệu lực ở thời điểm bạn mua. Nếu hai điều đó ổn: 👉 [Mở trang chính thức của BrowserAct để dùng thử](https://browseract.com?fpr=li-b77c3d)
