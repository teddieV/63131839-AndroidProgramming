<p align="center">
  <img src="docs/images/banner.png" width="100%" alt="Lập trình Android, Trần Văn Việt Anh, 63CNTT, Đại học Nha Trang">
</p>

<p align="center">
  Bài tập và đồ án môn Lập trình thiết bị di động, 2025<br>
  <b>Java</b> · <b>Android Studio</b> · <b>minSdk 24</b>
</p>

<p align="center">
  <a href="#sleep-calculator">Sleep Calculator</a> ·
  <a href="#giao-diện-và-sự-kiện">Giao diện và sự kiện</a> ·
  <a href="#chuyển-màn-hình-với-intent">Intent</a> ·
  <a href="#listview-và-fragment">ListView và Fragment</a> ·
  <a href="#luyện-thêm">Luyện thêm</a>
</p>

## Sleep Calculator

Đồ án cuối kỳ: ứng dụng gợi ý giờ đi ngủ và giờ thức dậy theo chu kỳ ngủ khoảng 90 phút, có cộng thêm 15 phút để vào giấc.

<p align="center">
  <img src="docs/images/app-splash.png" width="30%" alt="Màn hình mở đầu của Sleep Calculator">
  <img src="docs/images/app-main.png" width="30%" alt="Màn hình chọn giờ muốn thức dậy">
  <img src="docs/images/app-result.png" width="30%" alt="Màn hình kết quả với các mốc giờ đi ngủ">
</p>

- **Tính giờ đi ngủ:** chọn giờ muốn thức dậy, app gợi ý 6 mốc đi ngủ, từ 6 chu kỳ xuống 1 chu kỳ.
- **Tính giờ thức dậy:** nếu đi ngủ ngay bây giờ, app gợi ý 6 mốc thức dậy.
- **Giải thích từng mốc:** mỗi lựa chọn có ghi chú ngắn về số chu kỳ ngủ.

Mã nguồn: [`Sleep_Calculator`](Sleep_Calculator)

### Cách chạy

```bash
git clone https://github.com/teddieV/63131839-AndroidProgramming.git
```

1. Mở thư mục `Sleep_Calculator` bằng Android Studio (mở đúng thư mục này, không mở cả repo).
2. Chờ Gradle đồng bộ xong.
3. Chạy trên máy ảo hoặc điện thoại Android 7.0 (API 24) trở lên.

Các bài tập bên dưới cũng chạy theo cách này.

<details>
<summary>Xem thêm mockup</summary>
<br>
<img src="Morkup/3.png" width="100%" alt="Tổng quan các màn hình">
<img src="Morkup/6.png" width="100%" alt="Màn hình onboarding">
<img src="Morkup/8.png" width="100%" alt="Màn hình kết quả">
</details>

## Giao diện và sự kiện

<table>
  <tr>
    <td width="33%" valign="top"><a href="Ex1_Hello/HelloWorld"><img src="docs/images/ex1.png" width="230" alt="Ex1"></a><br><b><a href="Ex1_Hello/HelloWorld">Ex1 Hello</a></b><br>Tạo máy ảo, chạy ứng dụng đầu tiên</td>
    <td width="33%" valign="top"><a href="Ex2_LinearLayout"><img src="docs/images/ex2.png" width="230" alt="Ex2"></a><br><b><a href="Ex2_LinearLayout">Ex2 LinearLayout</a></b><br>Bố cục màn hình với LinearLayout</td>
    <td width="33%" valign="top"><a href="Ex3_SimpleSumApp"><img src="docs/images/ex3.png" width="230" alt="Ex3"></a><br><b><a href="Ex3_SimpleSumApp">Ex3 Tính tổng</a></b><br>ConstraintLayout, bắt sự kiện bằng <code>onClick</code> trong XML</td>
  </tr>
  <tr>
    <td valign="top"><a href="Ex4_AddSubMulDiv_Onclick"><img src="docs/images/ex4.png" width="230" alt="Ex4"></a><br><b><a href="Ex4_AddSubMulDiv_Onclick">Ex4 Cộng trừ nhân chia</a></b><br>Xử lý bằng <code>android:onClick</code></td>
    <td valign="top"><a href="Ex5_AddSubMulDiv_Anynomou"><img src="docs/images/ex5-anonymous.png" width="230" alt="Ex5 với bộ lắng nghe ẩn danh"></a><br><b><a href="Ex5_AddSubMulDiv_Anynomou">Ex5 Listener ẩn danh</a></b><br>Viết lại Ex4 bằng bộ lắng nghe ẩn danh</td>
    <td valign="top"><a href="Ex5_AddSubMulDiv_Var"><img src="docs/images/ex5-var.png" width="230" alt="Ex5 với biến lắng nghe"></a><br><b><a href="Ex5_AddSubMulDiv_Var">Ex5 Listener là biến</a></b><br>Dùng một biến kiểu <code>OnClickListener</code></td>
  </tr>
</table>

## Chuyển màn hình với Intent

<table>
  <tr>
    <td width="33%" valign="top"><a href="Ex6_IntentDonGian"><img src="docs/images/ex6.png" width="230" alt="Ex6"></a><br><b><a href="Ex6_IntentDonGian">Ex6 Intent đơn giản</a></b><br>Mở màn hình khác từ màn hình chính</td>
    <td width="67%" valign="top"><a href="Ex7_IntentLogin"><img src="docs/images/ex7.png" width="480" alt="Ex7, ba màn hình"></a><br><b><a href="Ex7_IntentLogin">Ex7 Đăng nhập</a></b><br>Chuyển sang màn hình đăng nhập, rồi hiện lời chào theo tên người dùng</td>
  </tr>
</table>

## ListView và Fragment

<table>
  <tr>
    <td width="33%" valign="top"><a href="Ex_ListViewNNLT"><img src="docs/images/listview-nnlt.png" width="230" alt="ListView ngôn ngữ lập trình"></a><br><b><a href="Ex_ListViewNNLT">Ngôn ngữ lập trình</a></b><br>ListView đơn giản</td>
    <td width="33%" valign="top"><a href="Ex_ListViewDanhSachTinhThanh"><img src="docs/images/listview-tinh.png" width="230" alt="ListView tỉnh thành"></a><br><b><a href="Ex_ListViewDanhSachTinhThanh">Danh sách tỉnh thành</a></b><br>ListView với danh sách dài</td>
    <td width="33%" valign="top"><a href="Ex_FragmentStatic"><img src="docs/images/fragment-static.png" width="230" alt="Fragment tĩnh"></a><br><b><a href="Ex_FragmentStatic">Fragment tĩnh</a></b><br>Khai báo fragment trong layout</td>
  </tr>
  <tr>
    <td colspan="2" valign="top"><a href="Ex_THS_Replacing_Fragments_Dynamically"><img src="docs/images/fragment-replace.png" width="480" alt="Thay fragment, ba màn hình"></a><br><b><a href="Ex_THS_Replacing_Fragments_Dynamically">Thay fragment khi đang chạy</a></b><br>Bấm nút để đổi giữa fragment 1, 2 và 3</td>
    <td valign="top"><b><a href="Ex_THS_FragmentDynamic">Fragment động</a></b><br>Thêm fragment bằng <code>FragmentManager</code> trong Java (chưa có ảnh)</td>
  </tr>
</table>

## Luyện thêm

<table>
  <tr>
    <td width="33%" valign="top"><a href="LT1_CTTinh_BMI"><img src="docs/images/lt1.png" width="230" alt="Tính BMI"></a><br><b><a href="LT1_CTTinh_BMI">LT1 Tính BMI</a></b><br>Tính và xếp loại chỉ số BMI</td>
    <td width="33%" valign="top"><a href="LT2_DoiDonViNhietDo"><img src="docs/images/lt2.png" width="230" alt="Đổi nhiệt độ"></a><br><b><a href="LT2_DoiDonViNhietDo">LT2 Đổi nhiệt độ</a></b><br>Đổi qua lại giữa °C và °F</td>
    <td width="33%" valign="top"><b>Bài chưa có ảnh</b><br><br><a href="LuyenTap1">LuyenTap1</a>: tính BMI và danh sách bài hát<br><br><a href="LoginPage">LoginPage</a>: kiểm tra đăng nhập đơn giản<br><br><a href="VD_Firebase">VD_Firebase</a>: ghi và đọc Realtime Database<br><br><a href="thigk2.TranVanVietAnh">Thi giữa kỳ</a>: tính điểm trung bình, danh sách môn học</td>
  </tr>
</table>
