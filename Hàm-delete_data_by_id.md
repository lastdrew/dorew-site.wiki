Hàm **delete_data_by_id** dùng xóa row dữ liệu của khóa **key** theo id được đề cập

*Cú pháp:*
```twig
delete_data_by_id(key, id)
```
*Ví dụ:*
```twig
{% set key = 'chat' %}
{% if get_get('delete_data_by_key')|lower == key %}
{% do delete_data_by_key(key) %}
{{redirect('/')}}
{% endif %}
```