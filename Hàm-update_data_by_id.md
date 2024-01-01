Hàm **update_data_by_id** dùng để cập nhật dữ liệu của khóa **key** tương ứng với **id** được đề cập

*Cú pháp:*
```twig
update_data_by_id(key, id, data)
```

Trong đó:
  + key (varchar): bắt buộc, khóa key của dữ liệu
  + id (int): id của khóa dữ liệu
  + data (array): dữ liệu được cập nhật, quy cách tương tự hàm save_data

*Ví dụ:*
```twig
{{update_data_by_id(key, 1, {
    'content': 'Chào mừng các bạn đến với DorewSite phiên bản kỷ niệm dành cho Wap4.co! Shoutbox này là một ví dụ để trình bày cách thực thao tác với dữ liệu, và dưới đây là một số câu lệnh cơ bản:'
})}}
```