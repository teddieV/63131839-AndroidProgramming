<p align="center">
  <img src="docs/images/banner.svg" width="100%" alt="Lập trình Android, Trần Văn Việt Anh, 63CNTT, Đại học Nha Trang">
</p>

<p align="center">
  Bài tập và đồ án môn Lập trình thiết bị di động<br>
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

### Cách app tính

<p align="center">
  <img src="docs/images/sleep-cycles.png" width="100%" alt="Ví dụ muốn dậy lúc 06:30: ngủ lúc 21:15 được 6 chu kỳ, 22:45 được 5, 00:15 được 4, 01:45 được 3, 03:15 được 2, 04:45 được 1">
</p>

- **Tính giờ đi ngủ:** chọn giờ muốn thức dậy, app gợi ý 6 mốc đi ngủ, từ 6 chu kỳ xuống 1 chu kỳ.
- **Tính giờ thức dậy:** nếu đi ngủ ngay bây giờ, app gợi ý 6 mốc thức dậy.
- **Giải thích từng mốc:** mỗi lựa chọn có ghi chú ngắn về số chu kỳ ngủ.

Mã nguồn: [`Sleep_Calculator`](Sleep_Calculator)

### Luồng màn hình

```mermaid
flowchart LR
  A[SplashActivity<br>chờ 3 giây] --> B[OnboardingActivity<br>giới thiệu]
  B --> C[MainActivity<br>chọn giờ]
  C -->|giờ muốn dậy| D[ResultActivity<br>6 mốc giờ]
  C -->|ngủ ngay bây giờ| D
  D -->|quay lại| C
```

<details>
<summary>Xem thêm mockup</summary>
<br>
<img src="Morkup/3.png" width="100%" alt="Tổng quan các màn hình">
<img src="Morkup/6.png" width="100%" alt="Màn hình onboarding">
<img src="Morkup/8.png" width="100%" alt="Màn hình kết quả">
</details>

## Giao diện và sự kiện

Bấm vào thẻ để mở mã nguồn của bài.

<p align="center">
  <a href="Ex1_Hello/HelloWorld"><img src="docs/images/ex1.png" width="256" alt="Ex1 Hello: tạo máy ảo và chạy ứng dụng đầu tiên"></a>
  <a href="Ex2_LinearLayout"><img src="docs/images/ex2.png" width="256" alt="Ex2 LinearLayout: xếp màn hình bằng LinearLayout"></a>
  <a href="Ex3_SimpleSumApp"><img src="docs/images/ex3.png" width="256" alt="Ex3 Tính tổng: ConstraintLayout, sự kiện onClick trong XML"></a>
  <a href="Ex4_AddSubMulDiv_Onclick"><img src="docs/images/ex4.png" width="256" alt="Ex4 Cộng trừ nhân chia: xử lý nút bằng android:onClick"></a>
  <a href="Ex5_AddSubMulDiv_Anynomou"><img src="docs/images/ex5-anonymous.png" width="256" alt="Ex5 Listener ẩn danh: viết lại Ex4 bằng bộ lắng nghe ẩn danh"></a>
  <a href="Ex5_AddSubMulDiv_Var"><img src="docs/images/ex5-var.png" width="256" alt="Ex5 Listener là biến: dùng một biến kiểu OnClickListener"></a>
</p>

## Chuyển màn hình với Intent

<p align="center">
  <a href="Ex6_IntentDonGian"><img src="docs/images/ex6.png" width="256" alt="Ex6 Intent đơn giản: mở màn hình khác từ màn hình chính"></a>
  <a href="Ex7_IntentLogin"><img src="docs/images/ex7.png" width="516" alt="Ex7 Đăng nhập: chuyển sang màn hình đăng nhập, rồi hiện lời chào theo tên người dùng"></a>
</p>

## ListView và Fragment

<p align="center">
  <a href="Ex_ListViewNNLT"><img src="docs/images/listview-nnlt.png" width="256" alt="ListView ngôn ngữ lập trình"></a>
  <a href="Ex_ListViewDanhSachTinhThanh"><img src="docs/images/listview-tinh.png" width="256" alt="ListView danh sách tỉnh thành"></a>
  <a href="Ex_FragmentStatic"><img src="docs/images/fragment-static.png" width="256" alt="Fragment tĩnh: khai báo fragment ngay trong layout"></a>
  <a href="Ex_THS_Replacing_Fragments_Dynamically"><img src="docs/images/fragment-replace.png" width="516" alt="Thay fragment khi đang chạy: bấm nút để đổi giữa fragment 1, 2 và 3"></a>
  <a href="Ex_THS_FragmentDynamic"><img src="docs/images/fragment-dynamic.png" width="256" alt="Fragment động: thêm fragment bằng FragmentManager"></a>
</p>

## Luyện thêm

<p align="center">
  <a href="LT1_CTTinh_BMI"><img src="docs/images/lt1.png" width="256" alt="LT1 Tính BMI: tính và xếp loại chỉ số BMI"></a>
  <a href="LT2_DoiDonViNhietDo"><img src="docs/images/lt2.png" width="256" alt="LT2 Đổi nhiệt độ: đổi qua lại giữa độ C và độ F"></a>
  <a href="VD_Firebase"><img src="docs/images/firebase.png" width="256" alt="Firebase: ghi và đọc Realtime Database"></a>
</p>

Các bài khác:

- [LuyenTap1](LuyenTap1): tính BMI và danh sách bài hát
- [LoginPage](LoginPage): kiểm tra đăng nhập đơn giản
- [Thi giữa kỳ](thigk2.TranVanVietAnh): tính điểm trung bình, danh sách môn học
