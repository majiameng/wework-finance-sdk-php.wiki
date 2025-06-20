<h1 align="center">tinymeng/wework-finance-sdk</h1>
<p align="center">
<a href="https://scrutinizer-ci.com/g/majiameng/wework-finance-sdk-php/?branch=master"><img src="https://scrutinizer-ci.com/g/majiameng/wework-finance-sdk-php/badges/quality-score.png?b=master" alt="Scrutinizer Code Quality"></a>
<a href="https://scrutinizer-ci.com/g/majiameng/wework-finance-sdk-php/build-status/master"><img src="https://scrutinizer-ci.com/g/majiameng/wework-finance-sdk-php/badges/build.png?b=master" alt="Build Status"></a>
<a href="https://packagist.org/packages/tinymeng/wework-finance-sdk"><img src="https://poser.pugx.org/tinymeng/wework-finance-sdk/v/stable" alt="Latest Stable Version"></a>
<a href="https://github.com/majiameng/wework-finance-sdk-php/tags"><img src="https://poser.pugx.org/tinymeng/wework-finance-sdk/downloads" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/tinymeng/wework-finance-sdk"><img src="https://poser.pugx.org/tinymeng/wework-finance-sdk/v/unstable" alt="Latest Unstable Version"></a>
<a href="https://github.com/majiameng/wework-finance-sdk-php/blob/master/LICENSE"><img src="https://poser.pugx.org/tinymeng/wework-finance-sdk-php/license" alt="License"></a>
</p>

# 微信会话内容存档

## 使用要求
* 需要PHP扩展 ext-wxwork_finance_sdk 或者 ext-ffi，二选一
* 1.ext-wxwork_finance_sdk 安装详见: https://github.com/pangdahua/php7-wxwork-finance-sdk
* 2.ext-ffi PHP编译安装时 `—with-ffi`
* [安装PHP扩展教程 wxwork_finance_sdk、ffi](https://github.com/majiameng/wework-finance-sdk-php/wiki/installed-extension)


## 您可以在网站上找到tinymeng/wework-finance-sdk。查看“使用文档”页面以获取快速概述。

* [使用文档](https://github.com/majiameng/wework-finance-sdk-php/wiki/Home)
* [安装PHP扩展教程 wxwork_finance_sdk、ffi](https://github.com/majiameng/wework-finance-sdk-php/wiki/installed-extension)
* [实例文件](https://github.com/majiameng/wework-finance-sdk-php/blob/master/example/wx.php)
* [企业微信官方文档-获取会话内容](https://developer.work.weixin.qq.com/document/path/91774)


## 安装
```
composer require tinymeng/wework-finance-sdk
```

## 使用
```
## 企业配置
$corpConfig = [
    'corpid'       => 'xxxx',
    'secret'       => 'xxxx',
    'path'         => '/tmp',//文件存储路径
    'private_keys' => [
        '密钥版本号' => '私钥',
    ],
    /**
     * includePath（使用php-ffi扩展时）
     * 可选 ：默认使用组件内SDK（默认SDK只支持Liunx），如果想使用其他版本SDK，请填写对应SDK路径
     * 官网下载SDK https://developer.work.weixin.qq.com/document/path/91774
     */
    'includePath' => '',
];

## 包配置
$srcConfig = [
    'default'   => 'php-ext',// 两种方式的切换： php-ext 或 php-ffi
    'providers' => [
        'php-ext' => [
            'driver' => \tinymeng\WeWorkFinanceSDK\Provider\PHPExtProvider::class,
        ],
        'php-ffi' => [
            'driver' => \tinymeng\WeWorkFinanceSDK\Provider\FFIProvider::class,
        ],
    ],
];

## 1、实例化
$sdk = \tinymeng\WeWorkFinanceSDK\WxFinanceSDK::init($corpConfig, $srcConfig);

## 获取聊天记录
$chatData = $sdk->getDecryptChatData($seq, $limit);

## 下载媒体资源media
$medium = $sdk->getDownloadMediaData($object, $msgType)
```

## 测试

请查看 [实例文件](https://github.com/majiameng/wework-finance-sdk-php/blob/master/example/wx.php)

* php ./example/wx.php

## 聊天记录、媒体资源如下

![image](https://github.com/user-attachments/assets/9a1abda2-5912-4240-b2dc-6923497c01a6)

![1750413252318](https://github.com/user-attachments/assets/618651d6-b358-4c39-9155-0729b1dae43c)


## FFI 预加载
* 可自己行修改 php-ffi.driver，独立C的头文件到 `opcache.preload`
