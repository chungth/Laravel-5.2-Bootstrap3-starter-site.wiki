Package : https://github.com/barryvdh/laravel-ide-helper

## Cài đặt 
###1. Require package 
```
composer require barryvdh/laravel-ide-helper
```
###2. Add service provider vào providers array trong `config/app.php`
```
Barryvdh\LaravelIdeHelper\IdeHelperServiceProvider::class,
```

### 3 phpDoc generate cho Laravel Facades
```
php artisan ide-helper:generate
```
Bạn có thể gặp lỗi dưới: 
```
Error generating IDE Helper: first delete your compiled file (php artisan clear-compiled)
```
Lý do là bạn cần clear file bootstrap/complied.php trước, vì vậy cần chạy lệnh 
```
php artisan clear-complied
```
trước khi chạy lệnh `php artisan ide-helper:generate` 

Sau khi chạy lệnh  generate ide-helper xong bạn sẽ thấy file `_ide_helper.php` được sinh ra, và ide của bạn có thể autocomplete được như hình dưới: 
![autocomplete](https://1.bp.blogspot.com/-RvfE6CFDPFY/VueVvdEqXKI/AAAAAAAAD_U/gsYJldEZyK4FWKJDOQF2epdp0Ch4Jl_4A/s640/test.gif)

## Tự động cập nhật IDE helper code
Trong file  `composer.json`, bạn sửa đoạn script  `post-update-cmd` như bên dưới. Mục đích là để sau khi cài đặt thêm các package, ide-helper sẽ được generate ứng với thay đổi của project. 

```
"scripts":{
    "post-update-cmd": [
        "php artisan clear-compiled",
        "php artisan ide-helper:generate",
        "php artisan optimize"
    ]
},
```