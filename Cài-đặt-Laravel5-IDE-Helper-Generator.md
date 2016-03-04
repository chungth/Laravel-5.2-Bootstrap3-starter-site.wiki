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
![autocomplete](https://3.bp.blogspot.com/-8jgBxFlQ9XM/Vtjp9HKrw0I/AAAAAAAAD-o/tgFpTFEDFd0/s1600/%25E3%2582%25B9%25E3%2582%25AF%25E3%2583%25AA%25E3%2583%25BC%25E3%2583%25B3%25E3%2582%25B7%25E3%2583%25A7%25E3%2583%2583%25E3%2583%2588%2B2016-03-04%2B10.45.00.png)

## Tự động Autocomplete
```
"scripts":{
    "post-update-cmd": [
        "php artisan clear-compiled",
        "php artisan ide-helper:generate",
        "php artisan optimize"
    ]
},
```