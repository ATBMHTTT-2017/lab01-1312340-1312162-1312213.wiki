# Mỗi dự án trong công ty có các mức độ nhạy cảm được đánh dấu bao gồm “Thông thường”, “Giới hạn”, “Bí mật”, “Bí mật cao”. Mỗi dự án có thể thuộc quyền quản lý của tổng công ty hoặc của 1 trong 3 chi nhánh “Tp.Hồ Chí Minh”, “Hà Nội”, “Đà Nẵng”. Mỗi dự án có thể liên quan đến các phòng ban: “Nhân sự”, “Kế toán”, “Kế hoạch” (OLS).
	Ta sử dụng user sysadmin để quản lý function_ols
-	Cần cấp cho sysaddmin một số quyền cơ bản sau:
-	quyền tạo ra các thành phần của lable:
GRANT EXECUTE ON SA_COMPONENTS TO SYSADMIN;
-	Quyền tạo ra các lable:
GRANT EXECUTE ON SA_LABLE_ADMIN TO SYSADMIN;
-	Quyền gán POLICY CHO CAC BANG:
GRANT EXECUTE ON SA_POLICY_ADMIN TO SYSADMIN;
-	Quyền gán lable cho tài khoản:
GRANT EXECUTE ON SA_USER_ADMIN TO SYSADMIN;
-	Chuyển chuỗi thành số của lable:
GRANT EXECUTE ON CHAR_TO_LABEL TO SYSADMIN;
-	Tạo chính sách OLS:
o	EXECUTE SA_SYSDBA.CREATE_POLICY ('TRUYXUAT_DA','OLS_DA');
-	Sau đó gắn quyền truy xuất cho SYSADMIN:
o	GRANT TRUYXUAT_DA TO SYSADMIN;
-	Tạo level: ta sẽ chia làm 3 level tương ứng với Quản Lý, Nhân Viên, Trưởng Phòng:
o	Level Quản Lý:
EXEC SA_COMPONENENTS.CREATE_LEVEL('TRUYXUAT_DA',9000, 'QUANLY', ‘Quản Lý’);
o	Level Trưởng Phòng: tương tự nhưng thấp hơn quản lý.
o	Level Nhân Viên: tương tự nhưng thấp hơn Trưởng phòng
-	Tạo COMPARMENT: ta sẽ chia ra làm 3 compartment tương ứng với Hà Nội, Đà Nẵng, TP.HCM
o	--CP HÀ NỘi
o	EXEC SA_COMPONENENTS.CREATE_COMPARMENT('TRUYXUAT_DA',3000, 'HN', 'HÀ NỘI');
o	--CP ĐÀ NẴNG: tương tự.
o	--CP TP.HCM : tương tự.
-	Tạo GROUP: Ta sẽ tạo 3 group tương ứng với phòng ban có thể liên quan đó là :Nhân sự , Kế Toán ,Kế Hoạch và 1 group lớn nhất là CONGTY bao gồm 3 Group trên:
o	GR CÔNG TY
EXEC SA_COMPONENENTS.CREATE_GROUP('TRUYXUAT', 1, 'CT', 'CÔNG TY', NULL);
o	GR NHÂN SỰ: tương tự.
o	GR KẾ TOÁN: tương tự.
o	GR KẾ HOẠCH: tương tự.
-	Tạo nhãn: 
o	Nhãn chỉ chứa level :
EXEC SA_LABLE_ADMIN.CREATE_LABLE('TRUYXUAT_DA',1 , 'HS');
o	Nhãn chứa level và comparment – bảo mật
EXEC SA_LABLE_ADMIN.CREATE_LABLE('TRUYXUAT_DA',300 , 'HS:HN,DN,TPHCM');
o	Nhãn  chứa level, compartment, group
EXEC SA_LABLE_ADMIN.CREATE_LABLE('TRUYXUAT_DA',300 , 'HS:HN,NS');
-	Gán chính sách cho các bảng:
o	EXEC SA_POLICY_ADMIN.APPLY_TABLE_POLICY(
'TRUYXUAT' ,'SYSADMIN','USER_DATA1.DUAN_162_169','NO_CONTROL' );
-	Gán dữ liệu cho bảng: 
o	cấp quyền cho SYSADMIN
GRANT SELECT,INSERT,UPDATE ON USER_DATA1 TO SYSADMIN;
o	gán nhãn cho dòng giữ liệu đã tạo:
UPDATE SYSADMIN.DUAN
SET OLS_DUAN = CHAR_TO_LABLE('TRUYXUAT','HS');
o	Gán các nhãn cho những tài khoản
SA_USER_ADMIN.SET_LEVELS('TRUYXUAT', 'QUANLY', 
                     	 'NV001',  
'NV002',                                          
                          );
SA_USER_ADMIN.SET_LEVELS('TRUYXUAT', 'NHANVIEN', 
                          'NV006',                      
                          ) ;                         
SA_USER_ADMIN.SET_LEVELS('TRUYXUAT', 'TRUONGPHONG', 
                          'NV004',                      
                          )  ;                       
o	Gán compartment cho tài khoản:
SA_USER_ADMIN.SET_COMPARTMENT('TRUYXUAT',
                             'HN',
                          'TRUONGPHONG’,
                          );
