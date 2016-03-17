## 0.Trình tự:
* Tạo 1 project Laravel có sẵn 
* Setting homestead cho từng project

## 1. Tạo mới 1 project Laravel 
```
composer create-project --prefer-dist laravel/laravel  TÊN_PROJECT
```
với TÊN_PROJECT ở đây là tên dự án bạn muốn cài đặt 

## 2. Setting homestead cho project:
Require gói homestead:

```
//cd tới folder root  của project  và chạy lệnh dưới 

composer require laravel/homestead --dev
```
Tạo file config homestead cho project, với môi trường MAC/Linux
 
```
php vendor/bin/homestead make
```
Sau lệnh trên, 2 file `Homestead.yaml` và `Vagrantfile` được sinh ra 

Trong file  `Homestead.yaml`, có đoạn:
```
---
ip: "192.168.10.10"
memory: 2048
cpus: 1
```
Đây là thông số cấu hình máy ảo chạy project của bạn. Thông số `ip` chính là ip của máy ảo truy cập từ máy của bạn.

Ngoài ra,còn có thông tin dưới:

```
sites:
    - map: homestead.app
      to: "/home/vagrant/TÊN_PROJECT/public"
```
Thông tin `map: homestead.app` chính là domain của máy ảo vagrant đã thiết lập để truy cập vào ứng dụng.

Để truy cập vào ứng dụng bạn đã cài đặt, cần thiết lập thông tin domain trỏ vào ip của máy ảo trong file hosts của máy bạn. Trên MAC vs Linux thường là  `/etc/hosts`. Như ở ví dụ hiện tại, bạn cần thêm dòng dưới đây vào file hosts:
```
192.168.10.10 homestead.app
```

Khởi động máy ảo: 
```
vagrant up 
```
và browse ứng dụng của bạn qua browser:

```
http://homestead.app
```