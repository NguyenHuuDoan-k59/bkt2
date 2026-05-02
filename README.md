# BÀI KIỂM TRA SỐ 2 – HỆ QUẢN TRỊ CSDL SQL SERVER

**Họ và tên:** Nguyễn Hữu Doan

**Mã sinh viên:** K235480106008

**Lớp:** K59KMT.K01

**Đề tài:** Quản lý sách thư viện

---

## PHẦN MỞ ĐẦU

### 1. Thông tin và định hướng bài làm

Bài làm này được thực hiện trên **SQL Server** với đề tài **quản lý sách thư viện**. Mục tiêu là xây dựng một cơ sở dữ liệu phục vụ việc quản lý danh mục sách, độc giả và quá trình mượn trả sách.

Trình bày theo đúng cấu trúc yêu cầu của đề bài, gồm 5 phần:

1. Thiết kế và khởi tạo cấu trúc dữ liệu.
2. Xây dựng Function.
3. Xây dựng Stored Procedure.
4. Trigger và xử lý logic nghiệp vụ.
5. Cursor và duyệt dữ liệu.

### 2. Tóm tắt yêu cầu đầu bài

- Thực hiện toàn bộ bài trên **SQL Server**.
- Mỗi bước cần có **ảnh chụp màn hình** gồm cả câu lệnh SQL và kết quả thực thi.
- Ảnh cần có **chú thích rõ ràng**: làm gì, giải quyết vấn đề gì, kết quả nói lên điều gì.
- Sản phẩm nộp gồm:
  - `README.md`: trình bày bài làm, code và ảnh minh họa.
  - `baikiemtra2.sql`: chứa toàn bộ mã nguồn SQL.
- Cần đặt tên đúng quy chuẩn, logic đúng và có lịch sử commit trên GitHub.

### 3. Giới thiệu ngắn về đề tài

Đề tài **quản lý sách thư viện** mô phỏng hoạt động của một thư viện nhỏ hoặc trung bình. Hệ thống tập trung vào các nghiệp vụ chính sau:

- Quản lý thể loại sách.
- Quản lý thông tin sách.
- Quản lý độc giả.
- Quản lý phiếu mượn và trả sách.
- Theo dõi sách đang mượn, quá hạn và tiền phạt dự kiến.

### 4. Tên cơ sở dữ liệu sử dụng

```sql
QuanLySach_K235480106008
```


# PHẦN 1: THIẾT KẾ VÀ KHỞI TẠO CẤU TRÚC DỮ LIỆU

## 1.1 Mô tả logic thiết kế

Em chọn bài toán **quản lý sách thư viện**. Cơ sở dữ liệu gồm 4 bảng chính:

- `[TheLoai]`: lưu danh mục thể loại sách.
- `[Sach]`: lưu thông tin từng đầu sách.
- `[DocGia]`: lưu thông tin độc giả.
- `[PhieuMuon]`: lưu thông tin mượn và trả sách.

### Mối quan hệ giữa các bảng

- Một **thể loại** có thể có nhiều **sách** → quan hệ 1-N.
- Một **độc giả** có thể có nhiều **phiếu mượn** → quan hệ 1-N.
- Một **sách** có thể xuất hiện trong nhiều **phiếu mượn** theo thời gian → quan hệ 1-N.

### Sơ đồ quan hệ đơn giản

```
[TheLoai] 1 ---- N [Sach] 1 ---- N [PhieuMuon] N ---- 1 [DocGia]
```

## 1.2 Mô tả các bảng dữ liệu

### Bảng `[TheLoai]`

| Tên cột | Kiểu dữ liệu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| [MaTheLoai] | INT | PK, IDENTITY(1,1) | Mã thể loại |
| [TenTheLoai] | NVARCHAR(100) | NOT NULL, UNIQUE | Tên thể loại |
| [MoTa] | NVARCHAR(300) | NULL | Mô tả ngắn |
| [NgayTao] | DATE | DEFAULT GETDATE() | Ngày tạo |
| [TongSoSach] | INT | DEFAULT 0, CHECK >= 0 | Tổng số đầu sách thuộc thể loại |

### Bảng `[Sach]`

| Tên cột | Kiểu dữ liệu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| [MaSach] | INT | PK, IDENTITY(1,1) | Mã sách |
| [TenSach] | NVARCHAR(200) | NOT NULL | Tên sách |
| [TacGia] | NVARCHAR(150) | NOT NULL | Tác giả |
| [NamXuatBan] | INT | CHECK >= 1900 | Năm xuất bản |
| [GiaNhap] | DECIMAL(18,2) | NOT NULL, CHECK > 0 | Giá nhập |
| [SoLuongTon] | INT | NOT NULL, DEFAULT 0, CHECK >= 0 | Số lượng sách còn trong thư viện |
| [MaTheLoai] | INT | FK | Mã thể loại |
| [TrangThai] | NVARCHAR(30) | DEFAULT N'ConPhucVu' | Trạng thái sách |

### Bảng `[DocGia]`

| Tên cột | Kiểu dữ liệu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| [MaDocGia] | INT | PK, IDENTITY(1,1) | Mã độc giả |
| [HoTen] | NVARCHAR(150) | NOT NULL | Họ tên |
| [NgaySinh] | DATE | NOT NULL | Ngày sinh |
| [SoDienThoai] | VARCHAR(15) | NULL | Số điện thoại |
| [Email] | VARCHAR(100) | NULL | Email |
| [NgayDangKy] | DATE | DEFAULT GETDATE() | Ngày đăng ký |
| [TrangThai] | NVARCHAR(20) | DEFAULT N'HoatDong' | Trạng thái độc giả |

### Bảng `[PhieuMuon]`

| Tên cột | Kiểu dữ liệu | Ràng buộc | Ý nghĩa |
|---|---|---|---|
| [MaPhieuMuon] | INT | PK, IDENTITY(1,1) | Mã phiếu mượn |
| [MaDocGia] | INT | FK | Độc giả mượn |
| [MaSach] | INT | FK | Sách được mượn |
| [NgayMuon] | DATE | NOT NULL | Ngày mượn |
| [HanTra] | DATE | NOT NULL | Hạn trả |
| [NgayTraThucTe] | DATE | NULL | Ngày trả thực tế |
| [SoLuongMuon] | INT | NOT NULL, CHECK > 0 | Số lượng mượn |
| [TienDatCoc] | MONEY | DEFAULT 0 | Tiền đặt cọc |
| [TrangThaiPhieu] | NVARCHAR(20) | DEFAULT N'DangMuon' | Đang mượn / Đã trả / Quá hạn |

## 1.3 Tạo database

```sql
CREATE DATABASE [QuanLySach_K235480106008];
GO

USE [QuanLySach_K235480106008];
GO
```

<img width="1917" height="1079" alt="image" src="https://github.com/user-attachments/assets/851ce263-de0a-4ae4-bf34-f629eac479d1" />

Em đã tạo database đúng tên theo yêu cầu có gắn mã sinh viên.

## 1.4 Tạo bảng

### Tạo bảng `[TheLoai]`

```sql
CREATE TABLE [TheLoai]
(
    [MaTheLoai] INT IDENTITY(1,1) NOT NULL,
    [TenTheLoai] NVARCHAR(100) NOT NULL,
    [MoTa] NVARCHAR(300) NULL,
    [NgayTao] DATE NOT NULL DEFAULT GETDATE(),
    [TongSoSach] INT NOT NULL DEFAULT 0,

    CONSTRAINT [PK_TheLoai] PRIMARY KEY ([MaTheLoai]),
    CONSTRAINT [UQ_TheLoai_TenTheLoai] UNIQUE ([TenTheLoai]),
    CONSTRAINT [CK_TheLoai_TongSoSach] CHECK ([TongSoSach] >= 0)
);
GO
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/1d8bdb3e-3a86-4903-ba3a-a6acbf8e4917" />

 Ảnh này cho thấy bảng thể loại đã được tạo thành công, có PK và ràng buộc CHECK.

### Tạo bảng `[Sach]`

```sql
CREATE TABLE [Sach]
(
    [MaSach] INT IDENTITY(1,1) NOT NULL,
    [TenSach] NVARCHAR(200) NOT NULL,
    [TacGia] NVARCHAR(150) NOT NULL,
    [NamXuatBan] INT NOT NULL,
    [GiaNhap] DECIMAL(18,2) NOT NULL,
    [SoLuongTon] INT NOT NULL DEFAULT 0,
    [MaTheLoai] INT NOT NULL,
    [TrangThai] NVARCHAR(30) NOT NULL DEFAULT N'ConPhucVu',

    CONSTRAINT [PK_Sach] PRIMARY KEY ([MaSach]),
    CONSTRAINT [FK_Sach_TheLoai] FOREIGN KEY ([MaTheLoai]) REFERENCES [TheLoai]([MaTheLoai]),
    CONSTRAINT [CK_Sach_NamXuatBan] CHECK ([NamXuatBan] >= 1900 AND [NamXuatBan] <= YEAR(GETDATE())),
    CONSTRAINT [CK_Sach_GiaNhap] CHECK ([GiaNhap] > 0),
    CONSTRAINT [CK_Sach_SoLuongTon] CHECK ([SoLuongTon] >= 0),
    CONSTRAINT [CK_Sach_TrangThai] CHECK ([TrangThai] IN (N'ConPhucVu', N'NgungPhucVu'))
);
GO
```
<img width="1887" height="1079" alt="image" src="https://github.com/user-attachments/assets/d2ead509-34a1-48fd-832c-8a1893c9a28e" />

Ảnh này cho thấy bảng sách đã có PK, FK liên kết tới bảng thể loại và các ràng buộc CK.

### Tạo bảng `[DocGia]`

```sql
CREATE TABLE [DocGia]
(
    [MaDocGia] INT IDENTITY(1,1) NOT NULL,
    [HoTen] NVARCHAR(150) NOT NULL,
    [NgaySinh] DATE NOT NULL,
    [SoDienThoai] VARCHAR(15) NULL,
    [Email] VARCHAR(100) NULL,
    [NgayDangKy] DATE NOT NULL DEFAULT GETDATE(),
    [TrangThai] NVARCHAR(20) NOT NULL DEFAULT N'HoatDong',

    CONSTRAINT [PK_DocGia] PRIMARY KEY ([MaDocGia]),
    CONSTRAINT [CK_DocGia_TrangThai] CHECK ([TrangThai] IN (N'HoatDong', N'KhoaThe'))
);
GO
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/917f24a9-51ec-4c8e-bf1c-6141adb9b008" />

Ảnh này cho thấy bảng độc giả đã được tạo thành công với kiểu dữ liệu ngày tháng và chuỗi.

### Tạo bảng `[PhieuMuon]`

```sql
CREATE TABLE [PhieuMuon]
(
    [MaPhieuMuon] INT IDENTITY(1,1) NOT NULL,
    [MaDocGia] INT NOT NULL,
    [MaSach] INT NOT NULL,
    [NgayMuon] DATE NOT NULL,
    [HanTra] DATE NOT NULL,
    [NgayTraThucTe] DATE NULL,
    [SoLuongMuon] INT NOT NULL,
    [TienDatCoc] MONEY NOT NULL DEFAULT 0,
    [TrangThaiPhieu] NVARCHAR(20) NOT NULL DEFAULT N'DangMuon',

    CONSTRAINT [PK_PhieuMuon] PRIMARY KEY ([MaPhieuMuon]),
    CONSTRAINT [FK_PhieuMuon_DocGia] FOREIGN KEY ([MaDocGia]) REFERENCES [DocGia]([MaDocGia]),
    CONSTRAINT [FK_PhieuMuon_Sach] FOREIGN KEY ([MaSach]) REFERENCES [Sach]([MaSach]),
    CONSTRAINT [CK_PhieuMuon_SoLuongMuon] CHECK ([SoLuongMuon] > 0),
    CONSTRAINT [CK_PhieuMuon_TienDatCoc] CHECK ([TienDatCoc] >= 0),
    CONSTRAINT [CK_PhieuMuon_TrangThaiPhieu] CHECK ([TrangThaiPhieu] IN (N'DangMuon', N'DaTra', N'QuaHan')),
    CONSTRAINT [CK_PhieuMuon_HanTra] CHECK ([HanTra] >= [NgayMuon]),
    CONSTRAINT [CK_PhieuMuon_NgayTraThucTe] CHECK ([NgayTraThucTe] IS NULL OR [NgayTraThucTe] >= [NgayMuon])
);
GO
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c552debf-66fc-416b-8ed0-0e0c1eac9f96" />

Ảnh này cho thấy bảng phiếu mượn đã có đủ PK, 2 FK và các ràng buộc nghiệp vụ.

## 1.5 Giải thích PK, FK, CK

- **PK**:
  - `[TheLoai].[MaTheLoai]`
  - `[Sach].[MaSach]`
  - `[DocGia].[MaDocGia]`
  - `[PhieuMuon].[MaPhieuMuon]`

- **FK**:
  - `[Sach].[MaTheLoai]` tham chiếu `[TheLoai].[MaTheLoai]`
  - `[PhieuMuon].[MaDocGia]` tham chiếu `[DocGia].[MaDocGia]`
  - `[PhieuMuon].[MaSach]` tham chiếu `[Sach].[MaSach]`

- **CK tiêu biểu**:
  - `[SoLuongTon] >= 0` để số lượng sách không âm.
  - `[GiaNhap] > 0` để giá sách hợp lệ.
  - `[SoLuongMuon] > 0` để không thể mượn 0 cuốn.
  - `[HanTra] >= [NgayMuon]` để thời gian mượn hợp lệ.
  - `[TrangThaiPhieu]` chỉ nhận một trong các giá trị quy định.

## 1.6 Chèn dữ liệu mẫu

### Dữ liệu bảng `[TheLoai]`

```sql
INSERT INTO [TheLoai] ([TenTheLoai], [MoTa], [TongSoSach])
VALUES
(N'Công nghệ thông tin', N'Sách về lập trình, dữ liệu và hệ thống', 0),
(N'Kinh tế', N'Sách về quản trị, tài chính, kinh doanh', 0),
(N'Văn học', N'Tiểu thuyết, truyện ngắn, tác phẩm văn học', 0),
(N'Khoa học', N'Sách khoa học tự nhiên và ứng dụng', 0);
GO
```

### Dữ liệu bảng `[Sach]`

```sql
INSERT INTO [Sach]
([TenSach], [TacGia], [NamXuatBan], [GiaNhap], [SoLuongTon], [MaTheLoai], [TrangThai])
VALUES
(N'Cơ sở dữ liệu', N'Nguyễn Văn A', 2021, 95000, 12, 1, N'ConPhucVu'),
(N'Lập trình Python', N'Trần Minh B', 2022, 120000, 10, 1, N'ConPhucVu'),
(N'Kinh tế vi mô', N'Lê Thu C', 2020, 88000, 8, 2, N'ConPhucVu'),
(N'Quản trị học', N'Phạm Hải D', 2019, 91000, 6, 2, N'ConPhucVu'),
(N'Truyện Kiều', N'Nguyễn Du', 2018, 70000, 15, 3, N'ConPhucVu'),
(N'Dế Mèn phiêu lưu ký', N'Tô Hoài', 2020, 65000, 9, 3, N'ConPhucVu'),
(N'Vũ trụ trong hạt dẻ', N'Stephen Hawking', 2017, 150000, 5, 4, N'ConPhucVu'),
(N'Khám phá khoa học', N'Hoàng Anh E', 2023, 110000, 7, 4, N'ConPhucVu');
GO
```

### Dữ liệu bảng `[DocGia]`

```sql
INSERT INTO [DocGia]
([HoTen], [NgaySinh], [SoDienThoai], [Email], [NgayDangKy], [TrangThai])
VALUES
(N'Nguyễn Thị Mai', '2004-03-12', '0912345678', 'mai@gmail.com', '2026-01-10', N'HoatDong'),
(N'Trần Văn Nam', '2003-11-20', '0988123456', 'nam@gmail.com', '2026-01-15', N'HoatDong'),
(N'Lê Minh Quân', '2004-07-08', '0977666555', 'quan@gmail.com', '2026-02-01', N'HoatDong'),
(N'Phạm Thu Hà', '2005-05-01', '0966888777', 'ha@gmail.com', '2026-02-10', N'HoatDong');
GO
```

### Dữ liệu bảng `[PhieuMuon]`

```sql
INSERT INTO [PhieuMuon]
([MaDocGia], [MaSach], [NgayMuon], [HanTra], [NgayTraThucTe], [SoLuongMuon], [TienDatCoc], [TrangThaiPhieu])
VALUES
(1, 1, '2026-04-01', '2026-04-10', '2026-04-09', 1, 20000, N'DaTra'),
(2, 2, '2026-04-05', '2026-04-12', NULL, 1, 30000, N'DangMuon'),
(3, 5, '2026-04-07', '2026-04-14', '2026-04-16', 1, 15000, N'DaTra'),
(1, 7, '2026-04-10', '2026-04-17', NULL, 1, 50000, N'QuaHan'),
(4, 3, '2026-04-11', '2026-04-20', NULL, 1, 20000, N'DangMuon');
GO
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/2acd25f5-7002-4986-805c-dd45067f68d0" />

Ảnh này cho thấy dữ liệu đã được thêm thành công để phục vụ kiểm thử các function, procedure, trigger và cursor.

---

# PHẦN 2: XÂY DỰNG FUNCTION

## 2.1 SQL Server có những loại built-in function nào?

Trong SQL Server có nhiều nhóm hàm dựng sẵn, ví dụ:

- Hàm chuỗi: `LEN`, `UPPER`, `LOWER`, `CONCAT`, `LEFT`, `RIGHT`
- Hàm ngày giờ: `GETDATE`, `DATEDIFF`, `DATEADD`, `YEAR`, `MONTH`
- Hàm số học: `ROUND`, `ABS`, `CEILING`, `FLOOR`
- Hàm tổng hợp: `SUM`, `AVG`, `COUNT`, `MIN`, `MAX`
- Hàm chuyển kiểu: `CAST`, `CONVERT`, `TRY_CONVERT`
- Hàm hệ thống: `DB_NAME`, `SUSER_NAME`, `NEWID`, `@@VERSION`

## 2.2 Một vài system function em tìm hiểu được

```sql
SELECT DB_NAME() AS TenCoSoDuLieu;
SELECT SUSER_NAME() AS TenNguoiDangNhap;
SELECT GETDATE() AS ThoiGianHeThong;
SELECT @@VERSION AS ThongTinPhienBanSQLServer;
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/8fe81de6-10d8-42a1-a0c2-2290fb1557ec" />

Ảnh này cho thấy các hàm hệ thống dùng để lấy tên database, tài khoản đăng nhập và thông tin hệ thống.

## 2.3 Khai thác built-in function trong đề tài quản lý sách

```sql
SELECT
    [TenSach],
    LEN([TenSach]) AS DoDaiTenSach,
    UPPER([TacGia]) AS TacGiaVietHoa,
    ROUND([GiaNhap], -3) AS GiaNhapLamTron
FROM [Sach];

SELECT
    [MaPhieuMuon],
    [NgayMuon],
    [HanTra],
    DATEDIFF(DAY, [NgayMuon], [HanTra]) AS SoNgayDuocMuon
FROM [PhieuMuon];
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/94c14488-ad8a-4a62-a442-084810190a2c" />

Ảnh này minh họa cách dùng hàm chuỗi, số học và ngày giờ trong bài toán quản lý sách.

## 2.4 Hàm do người dùng tự viết dùng để làm gì?

Hàm do người dùng tự viết giúp:

- Đóng gói logic xử lý để tái sử dụng nhiều lần.
- Làm câu lệnh SQL dễ đọc hơn.
- Phù hợp với các nghiệp vụ riêng của hệ thống mà hàm có sẵn không mô tả trực tiếp.

### Các loại User-defined Function

- **Scalar Function**: trả về một giá trị.
- **Inline Table-Valued Function**: trả về một bảng từ một câu `SELECT`.
- **Multi-statement Table-Valued Function**: trả về một bảng sau nhiều bước xử lý.

Mặc dù SQL Server có nhiều system function, vẫn cần tự viết function riêng vì bài toán thực tế có logic nghiệp vụ đặc thù, ví dụ tính số ngày quá hạn, phân loại trạng thái mượn trả hoặc thống kê theo yêu cầu riêng của thư viện.

## 2.5 Scalar Function

### Yêu cầu bài toán

Viết hàm tính **số ngày quá hạn** của một phiếu mượn. Nếu sách chưa quá hạn thì trả về 0.

```sql
CREATE OR ALTER FUNCTION [dbo].[fn_TinhSoNgayQuaHan]
(
    @MaPhieuMuon INT  -- Mã phiếu mượn cần tính số ngày quá hạn
)
RETURNS INT
AS
BEGIN
    -- Khai báo các biến cần dùng
    DECLARE @HanTra DATE;            -- Ngày hạn trả sách
    DECLARE @NgayTraThucTe DATE;     -- Ngày trả thực tế (có thể NULL nếu chưa trả)
    DECLARE @SoNgayQuaHan INT;       -- Kết quả: số ngày quá hạn

    -- Lấy thông tin hạn trả và ngày trả thực tế từ bảng PhieuMuon
    SELECT
        @HanTra = [HanTra],
        @NgayTraThucTe = [NgayTraThucTe]
    FROM [PhieuMuon]
    WHERE [MaPhieuMuon] = @MaPhieuMuon;

    -- Nếu không có hạn trả → không xác định được quá hạn → trả về NULL
    IF @HanTra IS NULL
        RETURN NULL;

    -- Nếu chưa trả sách (NgayTraThucTe NULL)
    -- thì lấy ngày hiện tại để tính số ngày quá hạn
    IF @NgayTraThucTe IS NULL
        SET @NgayTraThucTe = CAST(GETDATE() AS DATE);

    -- Tính số ngày quá hạn:
    -- DATEDIFF = Ngày trả thực tế - Hạn trả
    SET @SoNgayQuaHan = DATEDIFF(DAY, @HanTra, @NgayTraThucTe);

    -- Nếu kết quả âm (trả trước hạn) → không tính quá hạn → gán = 0
    IF @SoNgayQuaHan < 0
        SET @SoNgayQuaHan = 0;

    -- Trả về số ngày quá hạn
    RETURN @SoNgayQuaHan;
END;
GO
```

### Khai thác hàm

```sql
-- Truy vấn danh sách phiếu mượn kèm số ngày quá hạn
SELECT
    [MaPhieuMuon],   -- Mã phiếu mượn (khóa chính)
    [MaDocGia],      -- Mã độc giả mượn sách
    [MaSach],        -- Mã sách được mượn
    [HanTra],        -- Ngày hạn trả sách
    [NgayTraThucTe], -- Ngày trả thực tế (NULL nếu chưa trả)

    -- Gọi hàm tự định nghĩa để tính số ngày quá hạn
    -- Truyền vào MaPhieuMuon để hàm xử lý logic
    [dbo].[fn_TinhSoNgayQuaHan]([MaPhieuMuon]) AS SoNgayQuaHan

FROM [PhieuMuon]; -- Bảng chứa thông tin phiếu mượn
```
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/f1a492d0-ecab-4ce6-bdd1-be4bab7ef633" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a92d4003-8821-41a6-89a8-3bf6db6b7084" />

Ảnh này cho thấy hàm đã tính được số ngày quá hạn của từng phiếu mượn.

## 2.6 Inline Table-Valued Function

### Yêu cầu bài toán

Viết hàm trả về danh sách sách theo từng thể loại.

```sql
CREATE OR ALTER FUNCTION [dbo].[fn_DanhSachSachTheoTheLoai]
(
    @MaTheLoai INT  -- Mã thể loại cần lọc danh sách sách
)
RETURNS TABLE
AS
RETURN
(
    -- Truy vấn danh sách sách theo thể loại
    SELECT
        s.[MaSach],        -- Mã sách (khóa chính)
        s.[TenSach],       -- Tên sách
        s.[TacGia],        -- Tác giả
        s.[NamXuatBan],    -- Năm xuất bản
        s.[GiaNhap],       -- Giá nhập sách
        s.[SoLuongTon],    -- Số lượng sách còn trong kho

        tl.[TenTheLoai],   -- Tên thể loại (lấy từ bảng TheLoai)

        -- Xác định trạng thái tồn kho dựa vào số lượng
        CASE
            WHEN s.[SoLuongTon] = 0 THEN N'HetSach'   -- Hết hàng
            WHEN s.[SoLuongTon] <= 2 THEN N'SapHet'   -- Sắp hết (cảnh báo)
            ELSE N'ConSach'                           -- Còn hàng
        END AS TrangThaiTon

    FROM [Sach] s
    -- Kết nối bảng thể loại để lấy tên thể loại
    INNER JOIN [TheLoai] tl 
        ON s.[MaTheLoai] = tl.[MaTheLoai]

    -- Lọc theo mã thể loại được truyền vào
    WHERE s.[MaTheLoai] = @MaTheLoai
);
GO
```

### Khai thác hàm

```sql
SELECT *
FROM [dbo].[fn_DanhSachSachTheoTheLoai](1)
ORDER BY [SoLuongTon] ASC, [TenSach] ASC;
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/0d8ab40f-b8a7-4956-80a5-845450e7f30e" />

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a4352910-950b-41ae-95d2-221bf71364ef" />

Ảnh này cho thấy hàm trả về danh sách sách theo thể loại và tình trạng tồn sách.

## 2.7 Multi-statement Table-Valued Function

### Yêu cầu bài toán

Viết hàm thống kê tình hình mượn sách của một độc giả, gồm số ngày mượn, số ngày quá hạn và tiền phạt dự kiến.

```sql
CREATE OR ALTER FUNCTION [dbo].[fn_ThongKeMuonSachTheoDocGia]
(
    @MaDocGia INT  -- Mã độc giả cần thống kê
)
RETURNS @KetQua TABLE
(
    [MaPhieuMuon] INT,            -- Mã phiếu mượn
    [TenSach] NVARCHAR(200),      -- Tên sách
    [NgayMuon] DATE,              -- Ngày mượn sách
    [HanTra] DATE,                -- Hạn trả sách
    [NgayTraThucTe] DATE,         -- Ngày trả thực tế (có thể NULL)
    [SoNgayMuon] INT,             -- Tổng số ngày đã mượn
    [SoNgayQuaHan] INT,           -- Số ngày quá hạn
    [TienPhatDuKien] MONEY,       -- Tiền phạt dự kiến
    [TrangThaiDanhGia] NVARCHAR(50) -- Đánh giá tình trạng trả sách
)
AS
BEGIN
    -- Chèn dữ liệu thống kê vào bảng kết quả trả về
    INSERT INTO @KetQua
    SELECT
        pm.[MaPhieuMuon],   -- Lấy mã phiếu mượn
        s.[TenSach],        -- Lấy tên sách từ bảng Sach
        pm.[NgayMuon],      -- Ngày mượn
        pm.[HanTra],        -- Hạn trả
        pm.[NgayTraThucTe], -- Ngày trả thực tế

        -- Tính số ngày mượn:
        -- Nếu chưa trả (NULL) thì dùng ngày hiện tại (GETDATE)
        DATEDIFF(
            DAY, 
            pm.[NgayMuon], 
            ISNULL(pm.[NgayTraThucTe], CAST(GETDATE() AS DATE))
        ) AS SoNgayMuon,

        -- Gọi hàm tính số ngày quá hạn dựa trên MaPhieuMuon
        [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) AS SoNgayQuaHan,

        -- Tiền phạt dự kiến:
        -- Mỗi ngày quá hạn phạt 5000
        [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) * 5000 AS TienPhatDuKien,

        -- Đánh giá tình trạng trả sách
        CASE
            -- Không quá hạn
            WHEN [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) = 0 
                THEN N'DungHan'

            -- Quá hạn nhẹ (<= 3 ngày)
            WHEN [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) <= 3 
                THEN N'QuaHanNhe'

            -- Quá hạn nhiều (> 3 ngày)
            ELSE N'QuaHanNhieu'
        END AS TrangThaiDanhGia

    FROM [PhieuMuon] pm

    -- JOIN bảng sách để lấy thông tin tên sách
    INNER JOIN [Sach] s 
        ON pm.[MaSach] = s.[MaSach]

    -- Lọc theo độc giả cần thống kê
    WHERE pm.[MaDocGia] = @MaDocGia;

    -- Trả kết quả
    RETURN;
END;
GO
```

### Khai thác hàm

```sql
SELECT *
FROM [dbo].[fn_ThongKeMuonSachTheoDocGia](1)
ORDER BY [NgayMuon] DESC;
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/c0192621-7184-4cb0-8f56-24a29291475e" />

Ảnh này cho thấy hàm đã thống kê được lịch sử mượn sách và tiền phạt dự kiến của một độc giả.

---

# PHẦN 3: XÂY DỰNG STORED PROCEDURE

## 3.1 Một vài system stored procedure trong SQL Server

Một số stored procedure hệ thống thường dùng:

- `sp_help`: xem cấu trúc đối tượng.
- `sp_helpconstraint`: xem ràng buộc của bảng.
- `sp_spaceused`: xem dung lượng bảng.

```sql
EXEC sp_help 'Sach';
EXEC sp_helpconstraint 'PhieuMuon';
EXEC sp_spaceused 'DocGia';
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/8bce0faa-3585-4488-9fbb-fa724d80159f" />

Ảnh này minh họa cách dùng stored procedure hệ thống để khảo sát cấu trúc bảng và ràng buộc.

## 3.2 Stored Procedure 1: thêm phiếu mượn có kiểm tra logic

### Yêu cầu bài toán

Khi lập phiếu mượn sách cần kiểm tra:

- Độc giả có tồn tại và còn hoạt động hay không.
- Sách có còn phục vụ hay không.
- Số lượng tồn có đủ để cho mượn hay không.
- Hạn trả phải lớn hơn hoặc bằng ngày mượn.

```sql
CREATE OR ALTER PROCEDURE [dbo].[sp_ThemPhieuMuon]
    @MaDocGia INT,        -- Mã độc giả thực hiện mượn sách
    @MaSach INT,          -- Mã sách được mượn
    @NgayMuon DATE,       -- Ngày mượn sách
    @HanTra DATE,         -- Hạn trả sách
    @SoLuongMuon INT,     -- Số lượng sách mượn
    @TienDatCoc MONEY = 0 -- Tiền đặt cọc (mặc định = 0)
AS
BEGIN
    -- Tắt thông báo số dòng ảnh hưởng (giúp tối ưu hiệu năng)
    SET NOCOUNT ON;

    -- Kiểm tra độc giả có tồn tại và đang hoạt động không
    IF NOT EXISTS
    (
        SELECT 1
        FROM [DocGia]
        WHERE [MaDocGia] = @MaDocGia
          AND [TrangThai] = N'HoatDong'
    )
    BEGIN
        -- Báo lỗi nếu độc giả không hợp lệ hoặc bị khóa
        RAISERROR(N'Độc giả không tồn tại hoặc đã bị khóa thẻ.', 16, 1);
        RETURN;
    END;

    -- Kiểm tra sách có tồn tại và còn phục vụ không
    IF NOT EXISTS
    (
        SELECT 1
        FROM [Sach]
        WHERE [MaSach] = @MaSach
          AND [TrangThai] = N'ConPhucVu'
    )
    BEGIN
        -- Báo lỗi nếu sách không hợp lệ hoặc ngừng phục vụ
        RAISERROR(N'Sách không tồn tại hoặc đã ngừng phục vụ.', 16, 1);
        RETURN;
    END;

    -- Kiểm tra logic ngày: hạn trả phải >= ngày mượn
    IF @HanTra < @NgayMuon
    BEGIN
        -- Báo lỗi nếu ngày không hợp lệ
        RAISERROR(N'Hạn trả phải lớn hơn hoặc bằng ngày mượn.', 16, 1);
        RETURN;
    END;

    -- Kiểm tra số lượng tồn kho có đủ để cho mượn không
    IF EXISTS
    (
        SELECT 1
        FROM [Sach]
        WHERE [MaSach] = @MaSach
          AND [SoLuongTon] < @SoLuongMuon
    )
    BEGIN
        -- Báo lỗi nếu không đủ sách
        RAISERROR(N'Số lượng sách tồn không đủ để cho mượn.', 16, 1);
        RETURN;
    END;

    -- Thêm mới phiếu mượn vào bảng PhieuMuon
    INSERT INTO [PhieuMuon]
    (
        [MaDocGia],       -- Mã độc giả
        [MaSach],         -- Mã sách
        [NgayMuon],       -- Ngày mượn
        [HanTra],         -- Hạn trả
        [NgayTraThucTe],  -- Ngày trả thực tế (NULL vì chưa trả)
        [SoLuongMuon],    -- Số lượng mượn
        [TienDatCoc],     -- Tiền đặt cọc
        [TrangThaiPhieu]  -- Trạng thái phiếu
    )
    VALUES
    (
        @MaDocGia,
        @MaSach,
        @NgayMuon,
        @HanTra,
        NULL,             -- Chưa trả sách
        @SoLuongMuon,
        @TienDatCoc,
        N'DangMuon'       -- Trạng thái: đang mượn
    );
END;
GO
```

### Khai thác procedure

```sql
-- Gọi stored procedure để thêm mới một phiếu mượn sách
EXEC [dbo].[sp_ThemPhieuMuon]
    @MaDocGia = 2,           -- Mã độc giả (phải tồn tại và đang hoạt động)
    @MaSach = 4,             -- Mã sách (phải tồn tại và còn phục vụ)
    @NgayMuon = '2026-05-01',-- Ngày bắt đầu mượn sách
    @HanTra = '2026-05-10',  -- Hạn trả (phải >= Ngày mượn)
    @SoLuongMuon = 1,        -- Số lượng sách muốn mượn (phải <= tồn kho)
    @TienDatCoc = 20000;     -- Số tiền đặt cọc
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/5ae80f15-677b-4d2a-99b6-d5e9269bfcf7" />

<img width="1912" height="1079" alt="image" src="https://github.com/user-attachments/assets/0105dc8c-10c2-4289-8ee7-78cf6d304608" />

Ảnh này cho thấy procedure đã kiểm tra logic trước khi thêm phiếu mượn.

## 3.3 Stored Procedure 2: dùng OUTPUT để trả về giá trị tính toán

### Yêu cầu bài toán

Viết procedure tính **tổng tiền phạt dự kiến** của một độc giả.

```sql
CREATE OR ALTER PROCEDURE [dbo].[sp_TinhTongTienPhatDocGia]
    @MaDocGia INT,              -- Mã độc giả cần tính tổng tiền phạt
    @TongTienPhat MONEY OUTPUT -- Biến OUTPUT để trả về tổng tiền phạt
AS
BEGIN
    -- Tắt thông báo số dòng ảnh hưởng để tối ưu hiệu năng
    SET NOCOUNT ON;

    -- Tính tổng tiền phạt của tất cả phiếu mượn thuộc độc giả
    SELECT 
        @TongTienPhat = 
            ISNULL(  -- Nếu kết quả SUM bị NULL thì thay bằng 0
                SUM(
                    -- Tiền phạt = số ngày quá hạn * 5000
                    [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) * 5000
                ), 
                0
            )
    FROM [PhieuMuon] pm

    -- Lọc theo độc giả cần tính
    WHERE pm.[MaDocGia] = @MaDocGia;
END;
GO
```

### Khai thác procedure

```sql
DECLARE @TongPhat MONEY;

EXEC [dbo].[sp_TinhTongTienPhatDocGia]
    @MaDocGia = 1,
    @TongTienPhat = @TongPhat OUTPUT;

SELECT @TongPhat AS TongTienPhatCuaDocGia;
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/8cd30715-c50e-478f-93fc-2288b7532d07" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7beb49e6-b517-4dcb-97b1-2b27139f29b8" />

> Chú thích: Ảnh này cho thấy procedure đã trả về giá trị tính toán thông qua tham số OUTPUT.

## 3.4 Stored Procedure 3: trả về result set sau khi join nhiều bảng

### Yêu cầu bài toán

Viết procedure lập báo cáo danh sách phiếu mượn theo khoảng thời gian.

```sql
CREATE OR ALTER PROCEDURE [dbo].[sp_BaoCaoMuonTra]
    @TuNgay DATE,  -- Ngày bắt đầu lọc dữ liệu
    @DenNgay DATE  -- Ngày kết thúc lọc dữ liệu
AS
BEGIN
    -- Tắt thông báo số dòng ảnh hưởng để tối ưu hiệu năng
    SET NOCOUNT ON;

    -- Truy vấn báo cáo danh sách mượn/trả sách trong khoảng thời gian
    SELECT
        pm.[MaPhieuMuon],   -- Mã phiếu mượn
        dg.[HoTen],         -- Họ tên độc giả
        s.[TenSach],        -- Tên sách
        tl.[TenTheLoai],    -- Tên thể loại

        pm.[NgayMuon],      -- Ngày mượn
        pm.[HanTra],        -- Hạn trả
        pm.[NgayTraThucTe], -- Ngày trả thực tế

        pm.[SoLuongMuon],   -- Số lượng mượn
        pm.[TrangThaiPhieu],-- Trạng thái phiếu (Đang mượn / Đã trả)

        -- Tính số ngày quá hạn bằng hàm đã xây dựng
        [dbo].[fn_TinhSoNgayQuaHan](pm.[MaPhieuMuon]) AS SoNgayQuaHan

    FROM [PhieuMuon] pm

    -- JOIN bảng độc giả để lấy thông tin người mượn
    INNER JOIN [DocGia] dg 
        ON pm.[MaDocGia] = dg.[MaDocGia]

    -- JOIN bảng sách để lấy thông tin sách
    INNER JOIN [Sach] s 
        ON pm.[MaSach] = s.[MaSach]

    -- JOIN bảng thể loại để lấy tên thể loại
    INNER JOIN [TheLoai] tl 
        ON s.[MaTheLoai] = tl.[MaTheLoai]

    -- Lọc các phiếu mượn trong khoảng thời gian yêu cầu
    WHERE pm.[NgayMuon] BETWEEN @TuNgay AND @DenNgay

    -- Sắp xếp kết quả theo ngày mượn giảm dần (mới nhất trước)
    ORDER BY pm.[NgayMuon] DESC;
END;
GO
```

### Khai thác procedure

```sql
-- Gọi stored procedure để lấy báo cáo mượn/trả sách theo khoảng thời gian
EXEC [dbo].[sp_BaoCaoMuonTra]
    @TuNgay = '2026-04-01', -- Ngày bắt đầu (lọc từ ngày này)
    @DenNgay = '2026-05-02';-- Ngày kết thúc (lọc đến ngày này)
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/e19cb0a4-85b5-4532-9f2f-2aa93fa1c44a" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/17852536-13a1-4619-ba94-e03b3aac187e" />

> Chú thích: Ảnh này cho thấy procedure đã join nhiều bảng để tạo báo cáo mượn trả chi tiết.

---

# PHẦN 4: TRIGGER VÀ XỬ LÝ LOGIC NGHIỆP VỤ

## 4.1 Trigger 1: khi thêm phiếu mượn thì cập nhật số lượng sách

### Logic nghiệp vụ

Khi phát sinh phiếu mượn mới ở bảng `[PhieuMuon]`, số lượng tồn trong bảng `[Sach]` phải tự động giảm đi tương ứng.

```sql
CREATE OR ALTER TRIGGER [trg_PhieuMuon_Insert_CapNhatSach]
ON [PhieuMuon]
AFTER INSERT
AS
BEGIN
    -- Tắt thông báo số dòng bị ảnh hưởng để tối ưu hiệu năng
    SET NOCOUNT ON;

    -- Kiểm tra xem có trường hợp nào số lượng sách tồn không đủ để cho mượn không
    IF EXISTS
    (
        SELECT 1
        FROM [Sach] s
        INNER JOIN inserted i 
            ON s.[MaSach] = i.[MaSach]  -- Ghép với dữ liệu vừa được INSERT

        -- Nếu tồn kho < số lượng mượn → không hợp lệ
        WHERE s.[SoLuongTon] < i.[SoLuongMuon]
    )
    BEGIN
        -- Báo lỗi nếu không đủ sách
        RAISERROR(N'Không đủ số lượng sách để mượn.', 16, 1);

        -- Hủy toàn bộ transaction INSERT
        ROLLBACK TRANSACTION;

        RETURN;
    END;

    -- Nếu hợp lệ → cập nhật lại số lượng tồn kho
    UPDATE s
    SET 
        -- Giảm số lượng tồn theo số lượng đã mượn
        s.[SoLuongTon] = s.[SoLuongTon] - i.[SoLuongMuon]
    FROM [Sach] s

    -- Ghép với bảng inserted để biết số lượng vừa mượn
    INNER JOIN inserted i 
        ON s.[MaSach] = i.[MaSach];
END;
GO
```

### Khai thác trigger

```sql
-- Bước 1: Kiểm tra số lượng tồn kho ban đầu của sách có MaSach = 2
SELECT [MaSach], [TenSach], [SoLuongTon]
FROM [Sach]
WHERE [MaSach] = 2;
-- 👉 Dùng để xem trước khi mượn thì còn bao nhiêu sách

------------------------------------------------------

-- Bước 2: Thực hiện thêm một phiếu mượn (INSERT)
INSERT INTO [PhieuMuon]
(
    [MaDocGia],        -- Mã độc giả mượn sách
    [MaSach],          -- Mã sách được mượn
    [NgayMuon],        -- Ngày mượn
    [HanTra],          -- Hạn trả
    [NgayTraThucTe],   -- Ngày trả thực tế (NULL vì chưa trả)
    [SoLuongMuon],     -- Số lượng mượn
    [TienDatCoc],      -- Tiền đặt cọc
    [TrangThaiPhieu]   -- Trạng thái phiếu
)
VALUES
(
    1, 
    2, 
    '2026-05-02', 
    '2026-05-09', 
    NULL, 
    1, 
    20000, 
    N'DangMuon'
);

-- 👉 Sau khi INSERT:
-- Trigger trg_PhieuMuon_Insert_CapNhatSach sẽ tự động chạy
-- ✔️ Kiểm tra tồn kho
-- ✔️ Nếu đủ → trừ SoLuongTon
-- ✔️ Nếu không đủ → rollback toàn bộ INSERT

------------------------------------------------------

-- Bước 3: Kiểm tra lại số lượng tồn kho sau khi mượn
SELECT [MaSach], [TenSach], [SoLuongTon]
FROM [Sach]
WHERE [MaSach] = 2;
-- 👉 Nếu thành công: SoLuongTon sẽ giảm đi đúng bằng SoLuongMuon (ở đây là -1)
```

<img width="1911" height="1079" alt="image" src="https://github.com/user-attachments/assets/c6d21890-0d61-4ed2-8686-84f228e6b529" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/a95063bb-7e08-44dc-97aa-88d972d7901b" />

> Chú thích: Ảnh này cho thấy khi thêm phiếu mượn thì số lượng tồn của sách đã tự động giảm.

## 4.2 Trigger 2: khi cập nhật trả sách thì cộng lại số lượng tồn

### Logic nghiệp vụ

Khi một phiếu chuyển từ trạng thái đang mượn sang đã trả, hệ thống phải cộng lại số lượng sách vào bảng `[Sach]`.

```sql
CREATE OR ALTER TRIGGER [trg_PhieuMuon_Update_TraSach]
ON [PhieuMuon]
AFTER UPDATE
AS
BEGIN
    -- Tắt thông báo số dòng ảnh hưởng để tối ưu hiệu năng
    SET NOCOUNT ON;

    -- Cập nhật lại số lượng tồn kho khi sách được trả
    UPDATE s
    SET 
        -- Cộng lại số lượng sách đã mượn vào tồn kho
        s.[SoLuongTon] = s.[SoLuongTon] + i.[SoLuongMuon]
    FROM [Sach] s

    -- JOIN với bảng inserted (dữ liệu sau khi UPDATE)
    INNER JOIN inserted i 
        ON s.[MaSach] = i.[MaSach]

    -- JOIN với bảng deleted (dữ liệu trước khi UPDATE)
    INNER JOIN deleted d 
        ON i.[MaPhieuMuon] = d.[MaPhieuMuon]

    -- Điều kiện:
    WHERE 
        -- Trước đó đang mượn
        d.[TrangThaiPhieu] = N'DangMuon'

        -- Sau khi update đã chuyển sang "Đã trả"
        AND i.[TrangThaiPhieu] = N'DaTra';

    -- 👉 Chỉ khi chuyển trạng thái từ "Đang mượn" → "Đã trả"
    -- thì mới cộng lại tồn kho
END;
GO
```

### Khai thác trigger

```sql
UPDATE [PhieuMuon]
SET
    [NgayTraThucTe] = '2026-05-02',
    [TrangThaiPhieu] = N'DaTra'
WHERE [MaPhieuMuon] = 2;
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/984fa6ca-d69e-4b5d-a23c-35fe70ffc9fe" />
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/90f97e26-f54b-4eac-ac48-01ff13ce4280" />

> Chú thích: Ảnh này cho thấy khi cập nhật trạng thái trả sách thì số lượng tồn đã được cộng lại.

## 4.3 Mô phỏng trigger đệ quy giữa hai bảng

### Tình huống yêu cầu đề bài

Thử tạo trigger trên bảng A cập nhật bảng B, rồi trigger trên bảng B lại cập nhật bảng A để quan sát phản ứng của hệ thống.

Ở đây em mô phỏng như sau:

- Bảng A: `[Sach]`
- Bảng B: `[TheLoai]`

```sql
-- Bật chế độ cho phép trigger gọi lẫn nhau (đệ quy)
ALTER DATABASE CURRENT SET RECURSIVE_TRIGGERS ON;
GO

-- Xóa trigger nếu đã tồn tại (tránh lỗi khi CREATE lại)
IF OBJECT_ID('trg_Sach_UpdateTheLoai', 'TR') IS NOT NULL
    DROP TRIGGER trg_Sach_UpdateTheLoai;
GO

IF OBJECT_ID('trg_TheLoai_UpdateSach', 'TR') IS NOT NULL
    DROP TRIGGER trg_TheLoai_UpdateSach;
GO

------------------------------------------------------

-- Trigger 1: Khi bảng Sach bị UPDATE
CREATE TRIGGER trg_Sach_UpdateTheLoai
ON [Sach]
AFTER UPDATE
AS
BEGIN
    -- Mỗi lần cập nhật sách → tăng tổng số sách trong thể loại
    UPDATE tl
    SET tl.[TongSoSach] = tl.[TongSoSach] + 1
    FROM [TheLoai] tl

    -- Lấy thể loại liên quan từ dữ liệu vừa UPDATE
    INNER JOIN inserted i 
        ON tl.[MaTheLoai] = i.[MaTheLoai];
END;
GO

------------------------------------------------------

-- Trigger 2: Khi bảng TheLoai bị UPDATE
CREATE TRIGGER trg_TheLoai_UpdateSach
ON [TheLoai]
AFTER UPDATE
AS
BEGIN
    -- Mỗi lần cập nhật thể loại → tăng giá nhập tất cả sách thuộc thể loại đó
    UPDATE s
    SET s.[GiaNhap] = s.[GiaNhap] + 1000
    FROM [Sach] s

    -- Lấy các sách thuộc thể loại vừa bị UPDATE
    INNER JOIN inserted i 
        ON s.[MaTheLoai] = i.[MaTheLoai];
END;
GO

------------------------------------------------------

-- Thực hiện UPDATE trên bảng Sach
UPDATE [Sach]
SET [GiaNhap] = [GiaNhap] + 500
WHERE [MaSach] = 1;
GO
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d9c82a37-3f81-4073-a266-5baa812e8444" />

> Chú thích: Ảnh này cho thấy trigger giữa hai bảng có thể gây vòng lặp và phát sinh lỗi lồng nhau vượt mức cho phép.
### Nhận xét

Khi thực hiện mô hình này, SQL Server có thể phát sinh lỗi kiểu:

```
Maximum stored procedure, function, trigger, or view nesting level exceeded (limit 32).
```

### Kết luận

- Trigger cập nhật chéo giữa 2 bảng rất dễ gây vòng lặp đệ quy.
- Hệ thống sẽ dừng khi vượt quá mức nesting cho phép.
- Trong thực tế cần tránh thiết kế trigger cập nhật qua lại thiếu điều kiện dừng.


---

# PHẦN 5: CURSOR VÀ DUYỆT DỮ LIỆU

## 5.1 Bài toán dùng CURSOR

Yêu cầu: duyệt từng phiếu mượn chưa trả, tính số ngày quá hạn và tiền phạt dự kiến cho từng phiếu.

Bài toán này phù hợp để minh họa CURSOR vì cần xử lý từng bản ghi một cách tuần tự.

```sql
-- Khai báo các biến dùng để chứa dữ liệu từng dòng
DECLARE
    @MaPhieuMuon INT,        -- Mã phiếu mượn
    @HoTen NVARCHAR(150),    -- Tên độc giả
    @TenSach NVARCHAR(200),  -- Tên sách
    @HanTra DATE,            -- Hạn trả
    @SoNgayQuaHan INT,       -- Số ngày quá hạn
    @TienPhat MONEY;         -- Tiền phạt dự kiến

-- Khai báo CURSOR duyệt danh sách phiếu mượn có thể quá hạn
DECLARE cur_QuaHan CURSOR
FOR
SELECT
    pm.[MaPhieuMuon],  -- Mã phiếu
    dg.[HoTen],        -- Tên độc giả
    s.[TenSach],       -- Tên sách
    pm.[HanTra]        -- Hạn trả
FROM [PhieuMuon] pm

-- JOIN để lấy thông tin chi tiết
INNER JOIN [DocGia] dg 
    ON pm.[MaDocGia] = dg.[MaDocGia]

INNER JOIN [Sach] s 
    ON pm.[MaSach] = s.[MaSach]

-- Chỉ lấy các phiếu đang mượn hoặc đã quá hạn
WHERE pm.[TrangThaiPhieu] IN (N'DangMuon', N'QuaHan');

-- Mở CURSOR
OPEN cur_QuaHan;

-- Lấy dòng đầu tiên
FETCH NEXT FROM cur_QuaHan 
INTO @MaPhieuMuon, @HoTen, @TenSach, @HanTra;

-- Lặp qua từng dòng dữ liệu
WHILE @@FETCH_STATUS = 0
BEGIN
    -- Tính số ngày quá hạn:
    -- Ngày hiện tại - Hạn trả
    SET @SoNgayQuaHan = DATEDIFF(
        DAY, 
        @HanTra, 
        CAST(GETDATE() AS DATE)
    );

    -- Nếu chưa quá hạn (âm) → gán = 0
    IF @SoNgayQuaHan < 0
        SET @SoNgayQuaHan = 0;

    -- Tính tiền phạt: mỗi ngày 5000
    SET @TienPhat = @SoNgayQuaHan * 5000;

    -- In thông tin ra màn hình
    PRINT 
        N'Mã phiếu: ' + CAST(@MaPhieuMuon AS NVARCHAR)
        + N' | Độc giả: ' + @HoTen
        + N' | Sách: ' + @TenSach
        + N' | Số ngày quá hạn: ' + CAST(@SoNgayQuaHan AS NVARCHAR)
        + N' | Tiền phạt dự kiến: ' + CAST(@TienPhat AS NVARCHAR);

    -- Lấy dòng tiếp theo
    FETCH NEXT FROM cur_QuaHan 
    INTO @MaPhieuMuon, @HoTen, @TenSach, @HanTra;
END;

-- Đóng CURSOR
CLOSE cur_QuaHan;

-- Giải phóng bộ nhớ
DEALLOCATE cur_QuaHan;
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/b967f36f-dc54-4fad-b07c-568ded35fcc1" />

Ảnh này cho thấy CURSOR duyệt từng phiếu mượn chưa trả và tính tiền phạt riêng cho từng bản ghi.

## 5.2 Giải bài toán không dùng CURSOR

Cùng bài toán trên, có thể giải bằng truy vấn set-based như sau:

```sql
-- Truy vấn set-based: tính số ngày quá hạn và tiền phạt cho toàn bộ phiếu mượn
SELECT
    pm.[MaPhieuMuon],  -- Mã phiếu mượn
    dg.[HoTen],        -- Tên độc giả
    s.[TenSach],       -- Tên sách
    pm.[HanTra],       -- Hạn trả

    -- Tính số ngày quá hạn:
    -- Nếu ngày hiện tại < hạn trả → chưa quá hạn → trả 0
    -- Ngược lại → số ngày trễ = ngày hiện tại - hạn trả
    CASE
        WHEN DATEDIFF(DAY, pm.[HanTra], CAST(GETDATE() AS DATE)) < 0 
            THEN 0
        ELSE DATEDIFF(DAY, pm.[HanTra], CAST(GETDATE() AS DATE))
    END AS SoNgayQuaHan,

    -- Tính tiền phạt dự kiến:
    -- Nếu chưa quá hạn → 0
    -- Nếu quá hạn → số ngày quá hạn * 5000
    CASE
        WHEN DATEDIFF(DAY, pm.[HanTra], CAST(GETDATE() AS DATE)) < 0 
            THEN 0
        ELSE DATEDIFF(DAY, pm.[HanTra], CAST(GETDATE() AS DATE)) * 5000
    END AS TienPhatDuKien

FROM [PhieuMuon] pm

-- JOIN bảng độc giả để lấy thông tin người mượn
INNER JOIN [DocGia] dg 
    ON pm.[MaDocGia] = dg.[MaDocGia]

-- JOIN bảng sách để lấy thông tin sách
INNER JOIN [Sach] s 
    ON pm.[MaSach] = s.[MaSach]

-- Chỉ lấy các phiếu đang mượn hoặc đã quá hạn
WHERE pm.[TrangThaiPhieu] IN (N'DangMuon', N'QuaHan');
```

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/d7391711-5ffc-494e-b244-1e45804abb73" />

Ảnh này cho thấy cùng bài toán có thể xử lý theo kiểu set-based mà không cần duyệt từng dòng.

## 5.3 So sánh tốc độ giữa CURSOR và không dùng CURSOR

Để so sánh, có thể bật thống kê thời gian:

```sql
SET STATISTICS TIME ON;

-- Chạy truy vấn dùng CURSOR
-- Chạy truy vấn không dùng CURSOR

SET STATISTICS TIME OFF;
```

### Nhận xét

- Nếu dữ liệu lớn, cách **không dùng CURSOR** thường nhanh hơn.
- CURSOR xử lý từng dòng nên chậm hơn và tốn tài nguyên hơn.
- Set-based tận dụng tốt bộ máy tối ưu truy vấn của SQL Server.

<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/195ba33b-7217-4e44-a249-9daefe3afc37" />

 Ảnh này cho thấy phương pháp set-based có thời gian xử lý tốt hơn so với CURSOR trong cùng một bài toán.

## 5.4 Nếu vẫn làm được không cần CURSOR thì nghĩ bài toán khác

Một bài toán mà CURSOR phù hợp hơn là:

**Duyệt từng độc giả quá hạn để gửi thông báo riêng qua email hoặc sinh nội dung thông báo cá nhân hóa cho từng người.**

Lý do:

- Mỗi độc giả có nội dung thông báo khác nhau.
- Có thể cần gọi thủ tục gửi mail cho từng người.
- Cần xử lý tuần tự, theo từng bản ghi, dễ kiểm soát lỗi từng lần gửi.

Trong tình huống đó, CURSOR hợp lý hơn truy vấn set-based thuần túy.

---

# KẾT LUẬN

Qua bài làm này, em đã xây dựng một cơ sở dữ liệu quản lý sách trên SQL Server với đầy đủ:

- Thiết kế bảng và ràng buộc dữ liệu.
- Function dựng sẵn và function tự viết.
- Stored Procedure xử lý nghiệp vụ.
- Trigger tự động cập nhật dữ liệu.
- Cursor và cách thay thế bằng truy vấn set-based.

