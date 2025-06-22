# 需要PHP扩展（二选一）
* ext-wxwork_finance_sdk（部分版本支持：亲测支持版本7.4、8.0）
* ext-ffi （推荐）


### 一、安装php7-wxwork-finance-sdk

扩展下载地址: https://github.com/pangdahua/php7-wxwork-finance-sdk

#### 执行以下命令进行安装
```
~# cd /www
/www# git clone https://github.com/pangdahua/php7-wxwork-finance-sdk.git
/www# wget https://wwcdn.weixin.qq.com/node/wework/images/sdk_20200401.zip
```
![image](https://github.com/user-attachments/assets/242fe22a-e60b-4c82-8e06-764139d979f8)

```
/www# unzip sdk_20200401.zip
```

![image](https://github.com/user-attachments/assets/06f73a47-db2b-45e1-945a-c0eb59721545)

```
/www# cd php7-wxwork-finance-sdk
/www/php7-wxwork-finance-sdk# /www/server/php/74/bin/phpize
/www/php7-wxwork-finance-sdk# ./configure --with-php-config=/www/server/php/74/bin/php-config --with-wxwork-finance-sdk=/www/sdk_20200401/C_sdk
/www/php7-wxwork-finance-sdk# make && make install
```
![img](https://github.com/user-attachments/assets/940c8f0a-57db-4ff1-b570-25c02f75bb64)

![image](https://github.com/user-attachments/assets/f9ba7adf-8a39-4b2f-85fe-8c061df86631)

#### 宝塔面板->软件商店->PHP-7.4->配置文件->最后面添加以下配置并保存
```
[wxwork_finance_sdk]
extension=wxwork_finance_sdk.so
```
![image](https://github.com/user-attachments/assets/5da004df-0391-4e8f-a0a5-2a02fb9fc6ec)



#### wxwork_finance_sdk常见问题

> 1.如果出现php扩展安装后启动不了，或报错 wxwork_finance_sdk出现 free():invalid pointer Aborted (core dumped)

> 1.1 建议在编译安装php-7.4.28时加上“--disable-intl”，去掉“--enable-intl”，然后优先安装wxwork_finance_sdk，再安装swoole。

> 1.2 [解决宝塔安装wxwork_finance_sdk出现free():invalid pointer Aborted (core dumped)
](https://blog.csdn.net/qq_37639246/article/details/143293218?spm=1001.2014.3001.5501)


> 2.部分php版本扩展安装成功实例化wxwork_finance_sdk类时报错 Segmentation fault (core dumped)
[请下载php7-wxwork-finance-sdk 1.2.0版本] (https://github.com/pangdahua/php7-wxwork-finance-sdk/tree/1.2.0)

> 3.部分因php版本不能使用wxwork_finance_sdk扩展请使用ffi扩展方式。

### 二、安装ffi扩展

#### ext-ffi PHP编译安装时 `--with-ffi` 

修改php.ini 找到或添加以下行：
```
ffi.enable=true
```
