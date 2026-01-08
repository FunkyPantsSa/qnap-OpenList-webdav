# OpenList for QNAP
### OpenList webdav for QNAP
A file list program that supports multiple storage, powered by Gin and Solidjs.



## 介绍
基于[OpenList](https://github.com/OpenListTeam/OpenList/)  封装一款qnap插件。支持多种网络存储、挂载本地存储、阿里云盘、百度网盘、OneDrive、Google Drive 等,支持网页浏览和 WebDAV 的文件列表程序。



## 安装注意
 * 默认用户：`admin`,默认密码：`A4P5x0tW`
 * 安装前先去【控制台】→【应用程序】→【Web服务器】→【☑️启用Web服务器】，不要更改默认80端口
 * 忘记密码，进入shell，运行命令 `$(getcfg openlist Install_Path -f /etc/config/qpkg.conf)/openlist --force-bin-dir admin set 123456`
 * 设置用户admin的新密码为123456
 * 安装后请及时修改默认密码

 ## v4.1.9
 * 基于[OpenList](https://github.com/OpenListTeam/OpenList/) 4.1.9版本构建



## 如何使用
在QNAP系统，通过App Center手动安装 ***.qpkg*** 后辍程序。

* 支持 x86_64 构架的QNAP存储设备【x86_64】
* 支持 aach64 构架的QNAP存储设备 【arm_64】

## WebDAV 存储支持
| 存储类型| 	列出文件/文件夹	| 下载文件| 	创建目录| 	重命名| 	移动| 	复制| 	上传文件/文件夹| 
| :--------:   | :--------:  | :--------:  |:--------:  |:--------:  |:--------:  |:--------: |:--------: |
| 本地存储|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 阿里云盘|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| Onedrive|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 天翼云盘|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| GoogleDrive|	✅|	✅|	✅|	✅|	✅|	❌|	✅|
| 123pan|	✅|	✅|	✅|	✅|	✅|	❌|	✅|
| FTP|	✅|	✅|	✅|	✅|	✅|	❌|	✅|
| SFTP|	✅|	✅|	✅|	✅|	✅|	❌|	✅|
| PikPak|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| S3|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| USS|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| WebDAV|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| Teambition|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 分秒帧|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 和彩云|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| YandexDisk|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 百度网盘|	✅|	✅|	✅|	✅|	✅|	✅|	✅|
| 夸克网盘|	✅|	✅|	✅|	✅|	✅|	✅|	✅|

## 注意
* 如何挂载网盘：https://doc.oplist.org/guide/drivers/common


## 配置示意图 
 | 类型| 	配置	|
| :--------:   | :--------:  |
| 默认用户名|admin|
| 默认密码|A4P5x0tW|
|访问Url|http://Nas-ip:5244|
| webdav用户名|同上|
| webdav密码|同上|
| webdav根目录 Url|http://localhost:5244/dav/|

* 注意：威联通HBS3挂载的名称必须为英文，不能挂载/dav/根目录，要带网盘的挂载路径
* 例如阿里云盘的alist挂载目录名称是aliyundrive
* 挂载URL：http://127.0.0.1:5244/dav/aliyundrive


## todo

 * 默认图标修改
 * 增加更优雅的数据库初始化方式。
 * 构建教程
 * 自动打包


## 开源声明
 1. 本软件为免费开源项目，无任何形式的盈利行为。
 2. 本软件服务于各种网盘，旨在让各大网盘功能更强大。如有侵权，请与我联系，会及时处理。
 3. 本软件皆调用官方接口实现，无任何“Hack”行为，无破坏官方接口行为。
 4. 本软件仅做流量转发，不拦截、存储、篡改任何用户数据。
 5. 严禁使用本软件进行盈利、损坏官方、散落任何违法信息等行为。
 6. 本软件不作任何稳定性的承诺，如因使用本软件导致的文件丢失、文件破坏等意外情况，均与本软件无关。

## 贡献者

 * 衷心感谢原项目 [AlistGo/alist](https://github.com/AlistGo/alist) 的作者 [Xhofe](https://github.com/Xhofe) 及所有其他贡献者。 
 * 衷心感谢OpenList项目 [OpenList](https://github.com/OpenListTeam/OpenList/) 
 * 衷心感谢qnap-alist-webdav项目 [qnap-alist-webdav](https://github.com/iranee/qnap-alist-webdav) 

