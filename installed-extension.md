### 安装php7-wxwork-finance-sdk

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

