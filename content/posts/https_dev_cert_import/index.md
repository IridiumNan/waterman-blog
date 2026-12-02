+++
date = '2026-11-17T21:37:14+08:00'
draft = true
title = 'Https_dev_cert_import'
+++

# 开发环境导入自签名证书

假设我们已经使用 `openssl` 命令行工具生成了对应的证书以及密钥。

使用本地的浏览器访问自己的本地网站。

因为证书是自签名的， 所以会显示不安全， 因为 ca (certificate authority) 并不被信任

这个时候我们可以手动导入证书， 之后对于这个证书就不会再出现警告。

这里介绍 firefox 浏览器的证书导入方式

settings > Privacy and security > Connection and software security > Advance settings > Certificates > Manage certificate

之后选择 import, 然后添加对应的证书， 勾选 Trust this CA to identify websites

然后点击 OK 即可完成导入。
