Hàm **get_data** dùng để lấy toàn bộ dữ liệu được lưu với khóa **key**

*Cú pháp:*
```twig
get_data(key, per_page, page, order)
```

Trong đó:
  + key (varchar): bắt buộc, khóa key của dữ liệu
  + per_page, page, order: tùy chọn
    - per_page (int): số row trên 1 trang
    - page (int): số trang
    - order: lọc theo trường dữ liệu, mặc định là lọc theo **id**
  + Trả về: array