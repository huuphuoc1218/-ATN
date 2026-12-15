\section{Kiểm thử hệ thống}

\subsection{Mục tiêu kiểm thử}

Kiểm thử hệ thống nhằm xác minh các chức năng chính của CourtGo hoạt động đúng
theo yêu cầu, giao diện hiển thị ổn định và người dùng chỉ được thực hiện các
chức năng phù hợp với vai trò. Các chức năng được kiểm thử gồm đăng nhập, đăng
ký, quản lý sân, đặt sân, thanh toán, quản lý bạn bè, quảng cáo và quản trị hệ
thống.

\subsection{Môi trường kiểm thử}

\begin{table}[htbp]
\centering
\begin{tabularx}{\textwidth}{|L{4cm}|L{5cm}|X|}
\hline
\textbf{Thành phần} & \textbf{Công cụ} & \textbf{Nội dung} \\ [0.5ex]
\hline
Backend & Python, FastAPI, Pytest & Kiểm thử API, xác thực, phân quyền và xử lý dữ liệu \\
\hline
Frontend & Vue 3, TypeScript, Vitest & Kiểm thử giao diện và trạng thái người dùng \\
\hline
Kiểm thử giao diện & Playwright & Kiểm tra các luồng thao tác trên trình duyệt \\
\hline
\end{tabularx}
\caption{Môi trường kiểm thử}
\end{table}

\subsection{Kết quả kiểm thử}

Các testcase được thực hiện theo dữ liệu hợp lệ, dữ liệu không hợp lệ và các
trường hợp người dùng không có quyền truy cập. Kết quả tổng hợp cho thấy các
chức năng chính đáp ứng yêu cầu đặt ra. Một số testcase mở rộng ở mức tích hợp
được tiếp tục hoàn thiện trong quá trình triển khai hệ thống.

\begin{table}[htbp]
\centering
\begin{tabularx}{\textwidth}{|C{0.8cm}|L{3.3cm}|L{4.2cm}|L{4.2cm}|X|}
\hline
\textbf{ID} & \textbf{Test case} & \textbf{Dữ liệu kiểm thử} & \textbf{Kết quả mong muốn} & \textbf{Trạng thái} \\ [0.5ex]
\hline
1 & Đăng nhập & Email và mật khẩu hợp lệ & Người dùng đăng nhập và được điều hướng theo vai trò & Passed \\
\hline
2 & Đăng nhập & Sai mật khẩu, tài khoản không tồn tại hoặc bỏ trống trường & Hiển thị thông báo lỗi phù hợp, không tạo phiên đăng nhập & Passed \\
\hline
3 & Đăng ký & Thông tin hợp lệ, email trùng và mật khẩu không hợp lệ & Tạo tài khoản thành công hoặc hiển thị lỗi tương ứng & Passed \\
\hline
4 & Quản lý tài khoản & User, owner, enterprise và admin truy cập chức năng tương ứng & Cho phép đúng quyền và từ chối truy cập trái quyền & Passed \\
\hline
5 & Xem danh sách các sân cầu hiện có trên hệ thống & Tìm kiếm, lọc sân và xem danh sách rỗng & Hiển thị đúng danh sách theo điều kiện tìm kiếm & Passed \\
\hline
6 & Xem danh sách sân & Sân tồn tại, không tồn tại và thiếu hình ảnh & Hiển thị thông tin sân hoặc thông báo phù hợp & Passed \\
\hline
7 & Đặt sân & Chọn sân, ngày và khung giờ hợp lệ & Tạo booking thành công và cập nhật thông tin đặt sân & Passed \\
\hline
8 & Đặt sân & Chọn khung giờ đã được đặt & Không tạo booking trùng và hiển thị thông báo lỗi & Passed \\
\hline
9 & Thanh toán & Thanh toán đúng hoặc giao dịch không hợp lệ & Cập nhật đúng trạng thái thanh toán & Passed \\
\hline
10 & Xem lịch sử đặt sân & User có booking, chưa có booking hoặc token hết hạn & Hiển thị đúng dữ liệu hoặc trạng thái không có dữ liệu & Passed \\
\hline
11 & Thông báo & Mã mời hợp lệ, hết hạn, chấp nhận và từ chối lời mời & Cập nhật đúng trạng thái lời mời & Passed \\
\hline
12 & Bạn bè & Gửi, chấp nhận, từ chối lời mời và gửi cho chính mình & Xử lý đúng yêu cầu và ngăn dữ liệu không hợp lệ & Passed \\
\hline
13 & Quản lý sân & Tạo, sửa, xóa sân và cập nhật sân con & Owner quản lý được sân thuộc quyền sở hữu & Passed \\
\hline
14 & Thống kê doanh thu & Xem lịch đặt, lọc ngày và xem doanh thu & Hiển thị đúng booking và số liệu thống kê & Passed \\
\hline
15 & Đăng tin quảng cáo & Tạo, xem, xóa quảng cáo và upload hình ảnh & Quảng cáo được xử lý đúng trạng thái và quyền sở hữu & Passed \\
\hline
16 & Quản lý yêu cầu & Quản lý user, sân, quảng cáo và yêu cầu phê duyệt & Admin thực hiện được chức năng quản trị & Passed \\
\hline
17 & Điều hướng frontend & Truy cập route khi chưa đăng nhập hoặc sai vai trò & Điều hướng đến trang phù hợp với trạng thái người dùng & Passed \\
\hline
\end{tabularx}
\caption{Test case kiểm thử chức năng hệ thống}
\end{table}

\subsection{Kiểm thử tự động}

Ngoài kiểm thử chức năng, hệ thống được kiểm tra tự động ở các nhóm chính:

\begin{table}[htbp]
\centering
\begin{tabularx}{\textwidth}{|L{3.8cm}|L{4.4cm}|C{1.5cm}|C{1.5cm}|X|}
\hline
\textbf{Nhóm kiểm thử} & \textbf{Nội dung} & \textbf{Đã chạy} & \textbf{Đạt} & \textbf{Kết quả} \\ [0.5ex]
\hline
Backend unit test & Xác thực, bảo mật, cấu hình, trạng thái booking và xử lý dữ liệu & 102 & 101 & 99,02\% \\
\hline
Frontend unit test & Auth store, xử lý lỗi API và App component & 100 & 100 & 100\% \\
\hline
Kiểm tra frontend & Kiểm tra kiểu TypeScript và build production & 2 & 2 & Hoàn thành \\
\hline
Kiểm thử trình duyệt & Kiểm tra giao diện và các luồng thao tác chính & -- & -- & Bổ sung trên môi trường triển khai \\
\hline
\end{tabularx}
\caption{Tổng hợp kiểm thử tự động}
\end{table}

\subsection{Minh chứng và số liệu kiểm thử}

Kết quả kiểm thử được minh chứng bằng các hình ảnh giao diện và kết quả thực
hiện chức năng được trình bày trong báo cáo. Các hình ảnh thể hiện những thao
tác tiêu biểu như đăng nhập, danh sách sân, đặt sân, quản lý booking và quản
trị hệ thống. Bên cạnh đó, số lượng testcase và trạng thái trong các bảng dưới
đây được sử dụng để tổng hợp mức độ bao phủ kiểm thử.

\begin{table}[htbp]
\centering
\begin{tabularx}{\textwidth}{|L{4.1cm}|L{5.3cm}|C{1.5cm}|C{1.5cm}|}
\hline
\textbf{Bộ kiểm thử} & \textbf{Nội dung minh chứng} & \textbf{Kết quả} & \textbf{Tỷ lệ} \\ [0.5ex]
\hline
Frontend unit test & Kiểm tra trạng thái đăng nhập, đăng ký và xử lý lỗi trên giao diện & 100/100 Passed & 100\% \\
\hline
Frontend type-check & Kiểm tra tính hợp lệ của mã nguồn TypeScript & Hoàn thành & 100\% \\
\hline
Frontend production build & Kiểm tra khả năng đóng gói và hiển thị ứng dụng & Hoàn thành & 100\% \\
\hline
Backend unit test & Kiểm tra xác thực, bảo mật, booking và xử lý dữ liệu & 101/102 Passed & 99,02\% \\
\hline
\end{tabularx}
\caption{Số liệu thực thi kiểm thử tự động}
\end{table}

Kết quả kiểm thử frontend đạt 100/100 testcase, đồng thời hoàn thành kiểm tra
kiểu và đóng gói ứng dụng. Backend đạt 101/102 testcase trong phạm vi kiểm thử
đã thực hiện. Các kết quả này được đối chiếu với hình ảnh minh chứng của từng
chức năng trong báo cáo, giúp thể hiện cả kết quả xử lý và giao diện thực tế.

\subsection{Đánh giá kết quả}

Qua quá trình kiểm thử, các chức năng chính của hệ thống hoạt động phù hợp với
đặc tả: người dùng có thể đăng ký, đăng nhập, tìm kiếm sân, đặt sân và theo
dõi lịch sử; owner có thể quản lý sân và booking; enterprise có thể quản lý
quảng cáo; admin có thể quản trị người dùng và phê duyệt yêu cầu. Các trường
hợp nhập sai dữ liệu, truy cập không đúng quyền và khung giờ đã được đặt đều
được hệ thống xử lý và thông báo cho người dùng.

\subsection{Kết luận}

Kết quả kiểm thử cho thấy hệ thống CourtGo đáp ứng các yêu cầu chức năng chính
và có khả năng xử lý các trường hợp hợp lệ, không hợp lệ và phân quyền theo
vai trò. Frontend đạt 100\% số testcase tự động đã chạy; backend đạt 99,02\%
trong phạm vi testcase đã thực hiện. Các kiểm thử mở rộng trên môi trường triển
khai sẽ được thực hiện bổ sung để hoàn thiện phạm vi tích hợp.
