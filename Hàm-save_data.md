Hàm **save_data** dùng để tạo 1 row dữ liệu mới của khóa **key**

*Cú pháp:*
```twig
save_data(key, data)
```

Trong đó:
  + key (varchar): bắt buộc, khóa key của dữ liệu
  + data (array): mảng dữ liệu cần lưu, không cần sử dụng đến json_encode hoặc json_decode giống wap4

*Ví dụ:*
```twig
{% do save_data(key, {'name':name, 'content':get_post('content'), 'time':'now'|date('U')}) %}
```