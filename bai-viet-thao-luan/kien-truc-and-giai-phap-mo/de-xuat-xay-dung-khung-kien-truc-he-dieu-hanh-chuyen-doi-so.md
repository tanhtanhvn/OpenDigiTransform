---
description: TS. Tạ Tuấn Anh, Công ty Cổ phần FDS
---

# Đề xuất xây dựng Khung kiến trúc hệ điều hành chuyển đổi số

Bài báo đề xuất xây dựng Khung kiến trúc hệ điều hành chuyển đổi số (DX-OS) nhằm giải quyết triệt để sự phân mảnh hệ thống và các "ốc đảo dữ liệu" được tạo ra từ cách tiếp cận truyền thống lấy ứng dụng làm trung tâm. Ý tưởng cốt lõi của nghiên cứu là chuyển dịch toàn bộ hạ tầng công nghệ thành một "Nhà cung cấp đám mây nội bộ" vận hành theo mô hình “Tháp 3 tầng” rành mạch, tuân thủ nguyên lý “Nền tảng dày - Ứng dụng mỏng”.

### Đặt vấn đề

Hiện nay, nhiều tổ chức và doanh nghiệp (DN) đang gặp khó khăn trong quá trình chuyển đổi số (CĐS) do tư duy đầu tư công nghệ thường rơi vào hai thái cực. Thái cực thứ nhất là mua sắm vô số phần mềm độc lập, rời rạc cho từng phòng ban, dẫn đến hệ thống bị phân mảnh, tạo ra các “ốc đảo dữ liệu”. Thái cực thứ hai là nỗ lực mua một hệ thống phần mềm nguyên khối (monolithic) đồ sộ, cồng kềnh, khó nâng cấp và khiến tổ chức trở thành “con tin” của một nhà cung cấp duy nhất. Cả hai thực trạng này đều vô tình tạo ra gánh nặng kỹ thuật nặng nề, cản trở tiến trình CĐS \[1].

Kiến trúc hệ điều hành CĐS (DX-OS) được thiết kế và xây dựng chính là để giải quyết triệt để vấn đề này. Kiến trúc DX-OS được xây dựng dựa trên sự phát triển tự nhiên của năng lực quản trị trong tổ chức thông qua mô hình chuỗi tiến hóa H-P-D-I \[2]. Mô hình này mô tả 4 không gian số tương ứng với mức độ trưởng thành của tổ chức trong quá trình chuyển giao quyền lực điều hành - từ các thao tác thủ công của con người sang sự tự động hóa thông minh của hệ thống, cụ thể như sau:

\[H] Human (Con người số) - Xây dựng môi trường số: Khởi điểm của CĐS là khởi tạo môi trường làm việc số nhằm kết nối toàn diện nguồn nhân lực. Tổ chức trang bị các công cụ giao tiếp, cộng tác đa kênh và quản trị mục tiêu trên không gian mạng, từng bước hình thành kỷ luật vận hành và văn hóa làm việc số.

\[P] Process (Quy trình số) - Chuẩn hóa luồng nghiệp vụ: Các hoạt động tác nghiệp mang tính tự phát dần được đưa vào khuôn khổ bằng các quy trình chuẩn (SOP) và luồng thủ tục rành mạch. Hệ thống thiết lập các rào chắn kỹ thuật số nhằm ngăn ngừa sai sót, số hóa toàn diện hồ sơ tài liệu và tự động hóa quy trình phối hợp liên phòng ban.

\[D] Data (Dữ liệu số) - Quản trị dựa trên dữ liệu thực chứng: Khi quy trình vận hành trơn tru và nhất quán, dữ liệu sinh ra đạt độ sạch, chuẩn hóa và toàn vẹn cao. Cấp quản lý dựa trên các trung tâm điều hành và bảng phân tích số liệu thời gian thực để ra quyết định quản trị chính xác dựa trên dữ liệu thực chứng thay vì cảm tính.

\[I] Intelligence (Trí tuệ số) - Tự động hóa thông minh bằng trí tuệ nhân tạo: Ở bậc thang trưởng thành cao nhất, tổ chức ứng dụng trí tuệ nhân tạo (AI) và các tác tử thông minh (AI Agents) vào việc tự động phân tích dữ liệu, dự báo xu hướng và hỗ trợ ra quyết định tự động, biến tổ chức thành một cơ quan số phản ứng linh hoạt và thích ứng liên tục.

<figure><img src="https://ictv.1cdn.vn/2026/11/19/1.jpg" alt="1.jpg"><figcaption><p>Kiến trúc hệ điều hành CĐS (DX-OS) được thiết kế và xây dựng giúp các tổ chức, doanh nghiệp thực hiện chuyển đổi số. Ảnh: PV.</p></figcaption></figure>

### Khung kiến trúc hệ điều hành chuyển đổi số

Kiến trúc DX-OS được thiết kế xây dựng theo mô hình tháp 3 tầng tuân thủ nguyên tắc “phân tách mối quan tâm”. Ranh giới được phân định rạch ròi giữa phần kỹ thuật chạy ngầm (dịch vụ nền tảng số), lớp đệm năng lực số hóa quản trị (khung H-P-D-I) và phần ứng dụng nghiệp vụ đa ngành chuyên sâu (hình 1). Kiến trúc này giúp cho tổ chức có thể linh hoạt thay đổi nghiệp vụ kinh doanh ở tầng trên mà luôn bảo đảm giữ vững tính ổn định của hệ thống nền tảng nằm ở các tầng thấp hơn.

<figure><img src="https://ictv.1cdn.vn/2026/11/19/2.png" alt="2.png"><figcaption><p>Hình 1: Tháp 3 tầng trong Khung kiến trúc hệ điều hành chuyển đổi số (DX-OS). Nguồn: Tác giả tổng hợp.</p></figcaption></figure>

#### _Tầng nền tảng dịch vụ lõi số_

Tầng nền tảng dịch vụ lõi số gồm 7 cấu phần, đóng vai trò là “trái tim” kỹ thuật cấp DN, cung cấp toàn bộ các dịch vụ số cơ sở dưới dạng nền tảng như một dịch vụ (PaaS). Nền tảng vận hành hoàn toàn ngầm theo cơ chế không giao diện (Headless), không phục vụ trực tiếp người dùng đầu cuối mà tập trung trừu tượng hóa độ phức tạp của hạ tầng kỹ thuật. Đây là tập hợp các dịch vụ số dùng chung bắt buộc cho mọi ứng dụng vận hành ở quy mô DN \[3]:

i) Nhóm định danh, bảo mật và an toàn thông tin cung cấp cơ chế quản trị danh tính tập trung, xác thực đa yếu tố người dùng (SSO/MFA); tạo két sắt mật mã quản lý vòng đời khóa và bí mật hệ thống; dịch vụ quét mã độc, xử lý an toàn tệp tin; và cung cấp chữ ký số/mã hóa chuyên trách (PKI/HSM).

ii) Nhóm đa thuê ước, biên mạng và cá thể hóa là cửa ngõ API kiểm soát dịch vụ biên mạng áp dụng mô hình bảo mật không tín nhiệm (Zero-Trust); kiểm soát tự động che giấu thông tin định danh cá nhân (PII); hỗ trợ quản lý theo phân vùng đảm bảo cách ly dữ liệu giữa các đơn vị; cá thể hóa tùy chọn và dịch thuật đa ngôn ngữ \[4].

iii) Nhóm quản trị dữ liệu có cấu trúc và giao dịch cho phép xử lý dữ liệu giao dịch (OLTP) một cách toàn vẹn, tin cậy và nhất quán; tự động tạo lập các giao diện lập trình (API) từ cơ sở dữ liệu và tích hợp cơ chế phân quyền tới cấp độ dòng; quản lý đầy đủ phiên bản và lịch sử biến động dữ liệu; hỗ trợ tính toán, đóng băng số liệu thống kê theo chuỗi thời gian; và cung cấp dịch vụ khai thác dữ liệu tổng hợp theo ngữ nghĩa với tốc độ cao.

iv) Nhóm quản trị dữ liệu phi cấu trúc và hồ sơ hình thành động cơ lưu trữ tệp dữ liệu theo chuẩn đối tượng; quản lý hồ sơ và văn bản nghiệp vụ phục vụ trực tiếp cho các quy trình phê duyệt; thực hiện đánh chỉ mục toàn văn bản phục vụ tìm kiếm siêu tốc; và tự động sinh các biểu mẫu, báo cáo động từ dữ liệu có cấu trúc.

v) Nhóm quy trình và tự động hóa cung cấp cỗ máy quản lý trạng thái luồng phê duyệt và quy trình nghiệp vụ (BPMN); tạo môi trường thực thi kịch bản tự động hóa ngầm (Serverless); cùng API thu nhận, chuẩn hóa và nạp dữ liệu khối lượng lớn theo lô \[5].

vi) Nhóm vận hành, giám sát và kiểm toán cho phép thu thập nhật ký truy vết phân tán và kiểm toán hành vi bất biến; thiết lập trục truyền phát sự kiện thời gian thực (Streaming); tạo cơ chế triển khai hạ tầng tự động bằng mã (GitOps); và cung cấp dịch vụ sao lưu, khôi phục thảm họa tự động.

vii) Nhóm truyền thông và giao vận dữ liệu hỗ trợ định tuyến và phân phối tin nhắn đa kênh; bảo đảm duy trì kết nối truyền thông với người dùng theo thời gian thực; và quản lý hàng đợi, giao vận dữ liệu bất đồng bộ đảm bảo chống chối bỏ trong hệ thống phân tán.

#### _Tầng không gian năng lực số_

Tầng không gian năng lực số là lớp đệm ứng dụng số hóa toàn bộ các hoạt động quản trị tổ chức, cung cấp môi trường giao diện người dùng cuối và hệ thống các cổng dịch vụ nghiệp vụ dùng chung. Tầng này được cấu trúc chặt chẽ theo 4 không gian năng lực tiến hóa H-P-D-I:

i) Không gian năng lực con người số \[H] cung cấp trải nghiệm người dùng cá nhân hóa thông qua các tiện ích như cổng giao tiếp điện tử tập trung; ổ lưu trữ dữ liệu đám mây; kho quản trị tri thức; siêu ứng dụng số trên thiết bị di động.

ii) Không gian năng lực quy trình số \[P] cung cấp các ứng dụng được sử dụng chung trong cơ quan như quản lý văn phòng điện tử (e-Office); quản trị nhân sự và KPIs; quản lý dự án và kế hoạch công việc; các dịch vụ tiện ích cơ bản khác bao gồm thanh toán điện tử và đối soát dòng tiền, phát hành hóa đơn điện tử, thiết kế trực quan biểu mẫu, quy trình BPMN động.

iii) Không gian năng lực dữ liệu số \[D] được tổ chức phân tầng theo nhiệt độ của dữ liệu gồm kho dữ liệu ấm cung cấp năng lực khai thác, phân tích và điều hành thời gian thực thông qua cổng dữ liệu ngữ cảnh (NGSI-LD); kho dữ liệu tổng hợp (Lakehouse) và trung tâm điều hành thông minh (IOC/BI); kho dữ liệu lạnh cung cấp năng lực lưu trữ lịch sử, đóng băng và bảo toàn tính pháp lý của dữ liệu.

iv) Không gian năng lực trí tuệ số \[I] tích hợp công cụ tìm kiếm toàn văn và tìm kiếm ngữ nghĩa véc-tơ; cung cấp dịch vụ quản trị và giám sát các tác tử trí tuệ nhân tạo; hỗ trợ nhận dạng và bóc tách văn bản (OCR); cùng với trợ lý ảo đa năng vận hành trên cơ sở tri thức nội bộ (RAG) \[6].

#### _Tầng nền tảng kinh doanh số_

Tầng nền tảng kinh doanh số là tầng trên cùng chứa các ứng dụng nghiệp vụ chuyên ngành thực chiến, vận hành theo cơ chế cắm-rút linh hoạt và được quy hoạch thành 4 nhóm mô hình kinh doanh cốt lõi: i) Quản trị dòng chảy hàng hóa (bán lẻ, thương mại điện tử, logistics); ii) Quản trị thời gian và dự án (dịch vụ sáng tạo, công nghệ, xây dựng); iii) Quản trị trải nghiệm và thuê bao (viễn thông, tài chính, giáo dục, y tế, du lịch); và iv) Quản trị tài sản và không gian (sản xuất, bất động sản, tiện ích đô thị).

### Hệ sinh thái Flex DX-OS: Một giải pháp kiến trúc lõi công nghệ mở

Để hiện thực hóa khung kiến trúc tổng quát nêu trên, mô hình tham chiếu Flex DX-OS đã được nghiên cứu và phát triển. Đây là một bộ giải pháp công nghệ hoàn chỉnh bao gồm 5 nền tảng thành phần: FlexCore (Nền tảng dịch vụ lõi số - Enterprise PaaS), FlexWork (Nền tảng làm việc số - Không gian \[H]), FlexApp (Nền tảng ứng dụng số - Không gian \[P]), FlexData (Nền tảng dữ liệu số - Không gian \[D]) và FlexAI (Nền tảng trí tuệ số - Không gian \[I]). Toàn bộ công nghệ cốt lõi cấu thành Flex DX-OS được tuyển chọn kỹ lưỡng từ các giải pháp mã nguồn mở hàng đầu hiện nay, đáp ứng tốt các tiêu chuẩn về độ tin cậy và an toàn ở cấp độ DN.

Danh mục phần mềm nguồn mở trong hệ sinh thái Flex DX-OS được quy hoạch theo 7 lớp chức năng công nghệ cốt lõi (Bảng 1). Nhờ cơ chế tích hợp đồng bộ và vận hành trên một nền tảng dữ liệu thống nhất, các công nghệ này kết nối nhịp nhàng với nhau để tạo nên một cỗ máy phần mềm hoạt động trơn tru, bảo mật cao, có khả năng mở rộng không giới hạn và giải phóng hoàn toàn tổ chức khỏi sự phụ thuộc vào các giải pháp phần mềm độc quyền.

Bảng 1: Danh mục công nghệ nguồn mở trong hệ sinh thái Flex DX-OS.

<table data-header-hidden><thead><tr><th valign="top"></th><th valign="top"></th><th valign="top"></th><th valign="top"></th></tr></thead><tbody><tr><td valign="top">Lớp công nghệ<br></td><td valign="top">Công nghệ lựa chọn<br></td><td valign="top">Vai trò kiến trúc<br></td><td valign="top">Giá trị vận hành<br></td></tr><tr><td valign="top">Lớp 1: Trải nghiệm và giao diện đa kênh<br></td><td valign="top">Nuxt 3/Vue 3, Flutter, Centrifugo, Tailwind CSS<br></td><td valign="top">Bóc tách giao diện đa nền tảng (Web, Mobile App); duy trì truyền phát trạng thái thời gian thực qua WebSocket.<br></td><td valign="top">Trải nghiệm người dùng mượt mà, đồng nhất trên mọi thiết bị; cập nhật dữ liệu thời gian thực không độ trễ.<br></td></tr><tr><td valign="top">Lớp 2: Biên mạng, Cửa ngõ &#x26; An toàn thông tin<br></td><td valign="top">Apache APISIX, Keycloak, HashiCorp Vault, ClamAV &#x26; Coraza WAF<br></td><td valign="top">Lưới bảo mật không tín nhiệm (Zero Trust) vòng ngoài, xác thực đăng nhập một lần (SSO) và đa yếu tố (MFA), bảo vệ khóa bí mật và kiểm dịch mã độc.<br></td><td valign="top">Chống tấn công mạng hiệu quả; triệt tiêu rủi ro lộ mật khẩu; bảo vệ an toàn tuyệt đối cho hệ thống lõi.<br></td></tr><tr><td valign="top">Lớp 3: Tác nghiệp, logic và trạng thái thực thể<br></td><td valign="top">Hasura GraphQL, PostgreSQL (+PostGIS), MongoDB, Orion Context Broker<br></td><td valign="top">Xử lý dữ liệu giao dịch (OLTP); tự động sinh API; đồng bộ và chia sẻ dữ liệu ngữ cảnh thực thể theo chuẩn NGSI-LD.<br></td><td valign="top">Bảo đảm xử lý tác nghiệp liên tục, nhất quán; duy trì trạng thái bản sao số (digital twin) thời gian thực.<br></td></tr><tr><td valign="top">Lớp 4: Tự động hóa, Quy trình &#x26; DevSecOps<br></td><td valign="top">ArgoCD và GitLab CI, Flowable (quy trình nghiệp vụ - BPMN) &#x26; n8n, Kestra, Velero<br></td><td valign="top">Triển khai hạ tầng tự động bằng mã (GitOps); số hóa luồng phê duyệt và kịch bản ngầm; sao lưu và khôi phục thảm họa.<br></td><td valign="top">Loại bỏ thao tác thủ công dễ gây lỗi; linh hoạt điều chỉnh quy trình nghiệp vụ mà không cần sửa mã nguồn.<br></td></tr><tr><td valign="top">Lớp 5: Dữ liệu siêu hội tụ, truyền phát và Sổ cái<br></td><td valign="top">Redpanda, Apache Iceberg, MinIO, ImmuDB<br></td><td valign="top">Trục truyền phát sự kiện tốc độ cao; lưu trữ đối tượng và dữ liệu lịch sử lâu dài (Lakehouse); niêm phong mật mã bất biến.<br></td><td valign="top">Hội tụ dữ liệu khổng lồ an toàn; bảo đảm tính chống chối bỏ và giá trị pháp lý vững chắc cho dữ liệu.<br></td></tr><tr><td valign="top">Lớp 6: Phục vụ phân tích, không gian và trí tuệ<br></td><td valign="top">Trino &#x26; DuckDB, GeoServer, Metabase &#x26; Cube.dev, Ollama / vLLM<br></td><td valign="top">Truy vấn dữ liệu phân tán tốc độ cao; xử lý dữ liệu không gian địa lý (GIS); trực quan hóa báo cáo và thực thi mô hình AI (LLM).<br></td><td valign="top">Cung cấp báo cáo điều hành thông minh tức thì; triển khai các ứng dụng AI tự hành bảo mật ngay trong nội bộ.<br></td></tr><tr><td valign="top">Lớp 7: Quản trị, tìm kiếm và giám sát hệ thống<br></td><td valign="top">Vector &#x26; Parseable, OpenMetadata, Meilisearch &#x26; Qdrant, Prometheus/Grafana<br></td><td valign="top">Định tuyến và lưu trữ nhật ký kiểm toán (Log); quản lý phả hệ dữ liệu; tìm kiếm toàn văn và tìm kiếm ngữ nghĩa véc-tơ; giám sát 360<sup>o</sup>.<br></td><td valign="top">Duy trì hệ thống hoạt động ổn định 24/7; hỗ trợ người dùng tra cứu thông tin nhanh chóng, chính xác.<br></td></tr></tbody></table>

Nguồn: Tác giả tổng hợp.

### Khuyến nghị triển khai

Quá trình dịch chuyển sang mô hình Hệ điều hành CĐS (DX-OS) được khuyến nghị thực hiện theo lộ trình 3 giai đoạn tiệm tiến nhằm giảm thiểu rủi ro vận hành: (i) Giai đoạn 1 - Thiết lập tầng 1 (Nền tảng dịch vụ lõi số) để hoàn thiện hạ tầng dữ liệu và các dịch vụ số dùng chung, bảo đảm kết nối an toàn với hệ thống di sản hiện có; (ii) Giai đoạn 2 - Xây dựng tầng 2 (Không gian H-P-D-I) nhằm chuẩn hóa quy trình tác nghiệp, tạo lập môi trường làm việc số đa kênh và tổ chức hồ dữ liệu phục vụ báo cáo thời gian thực; (iii) Giai đoạn 3 - Hoàn thiện tầng 3 (Nền tảng kinh doanh số) thông qua việc lắp ghép các ứng dụng chuyên ngành dọc và kích hoạt các mô hình AI để tự động hóa phân tích, ra quyết định.

Trong chiến lược này, ưu tiên sử dụng mã nguồn mở cấp DN là yêu cầu bắt buộc để bảo vệ chủ quyền số. Tránh xa bẫy lệ thuộc nhà cung cấp của các nền tảng đóng, kiến trúc lõi mở như Flex DX-OS mang lại sự tự chủ công nghệ toàn diện. Giải pháp này giúp loại bỏ gánh nặng chi phí bản quyền định kỳ, cho phép tổ chức chủ động kiểm soát mã nguồn, tùy biến sâu và rà soát an ninh mạng độc lập.

Thành công của CĐS không đến từ việc mua sắm phần mềm rời rạc, mà từ việc kiến tạo một nền tảng hội tụ thống nhất. Khung kiến trúc DX-OS chính là nền móng cốt lõi giúp các tổ chức phát triển bền vững, tối ưu chi phí và linh hoạt thích ứng với mọi biến động của nền kinh tế số.

### TÀI LIỆU THAM KHẢO

\[1] N. Dragoni, S. Giallorenzo, A.L. Lafuente, et al. (2017), _Microservices: Yesterday, Today, and Tomorrow,_ Present and Ulterior Software Engineering, pp.195-216.

\[2] T.T. Anh, “Xây dựng Hệ điều hành Doanh nghiệp số: Từ tư duy đến hành động (DX-OS in Action)”, [https://opendigitransform.gitbook.io/dx-os](https://opendigitransform.gitbook.io/dx-os), truy cập ngày 05/09/2026.

\[3] M. Alliance (2020), _MACH architecture: Microservices, API-first, Cloud-native SaaS, and Headless,_ MACH Alliance Technical Whitepaper.

\[4] S. Rose, O. Borchert, S. Mitchell, et al. (2020), “Zero trust architecture”, [DOI: 10.6028/NIST.SP.800-207](https://doi.org/10.6028/NIST.SP.800-207).

\[5] P. Castro, V. Ishakian, V. Muthusamy, et al. (2019), "The rise of serverless computing", _Communications of the ACM_, 62(12), pp.44-54.

\[6] E. Tabassi (2023), “Artificial Intelligence Risk Management Framework (AI RMF 1.0)”, _NIST AI 100-1,_ [DOI: 10.6028/NIST.AI.100-1](https://doi.org/10.6028/NIST.AI.100-1).



_Bài đăng Tạp chí Khoa học Công nghệ và Công nghệ, tháng 11/2026_

[https://vjst.vn/de-xuat-xay-dung-khung-kien-truc-he-dieu-hanh-chuyen-doi-so-104296.html](https://vjst.vn/de-xuat-xay-dung-khung-kien-truc-he-dieu-hanh-chuyen-doi-so-104296.html)
