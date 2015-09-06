### 服务端
* 环境路径说明:
  * 运行环境目录: /home/admin/workspace/
  * 数据目录: /mnt/wishlink

* 服务器端工具: SSH/FTP
  * 地址:  121.41.162.102
  * 用户:  admin/1q2w3e4r

* 应用服务：NodeJS
  * 地址：TBD
  * 版本：0.12.7

* 分词服务：Python
  * 地址：121.41.162.102:30003
  * 版本：
	* Python 3.4.3
	* Django 1.8.4  https://github.com/django/django/tree/1.8.4
	* 结巴分词jieba 0.37 https://pypi.python.org/pypi/jieba/

* 支付服务：Tomcat/Java
  * alipay callback：http://121.41.162.102/wishlink-payment/alipay/callback
  * wechat callback: http://121.41.162.102/wishlink-payment/wechat/callback

* 数据库服务：MongoDB
  * 地址: 121.41.162.102
  * 端口: 30002
  * 用户名: wishlink
  * 密码: wishlink@mongo
  * 数据库: wishlink
  * 数据文件路径: /mnt/wishlink/mongodb/db
  * 版本：3.0.5

* CDN 加速服务
  * 地址：TBD

### 客户端
* iOS
  * 语言：Swift
  * 支持版本：iOS 7+
  * 支持机型：iPhone 5+

* Android
  * 支持版本：TBD

* 移动端网页
  * 支持环境：Safari，微信浏览器，QQ浏览器，微博浏览器