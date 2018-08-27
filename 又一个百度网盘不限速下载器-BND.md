## BND

BND（Baidu Netdisk Downloader）是一款图形界面的百度网盘不限速下载器，支持 Windows、Linux、Mac。

BND 由 [B3log 开源社区](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fb3log)负责维护，项目地址 [https://github.com/b3log/baidu-netdisk-downloaderx](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fb3log%2Fbaidu-netdisk-downloaderx)好用记得给颗星！

### 特性

*   简单友好的图形用户界面
*   支持 Windows、Mac、Linux
*   通过 Cookie [BDUSS] 登录，无需担心密码泄漏
*   通过数据分片并结合 Aria2 突破百度云限速
*   支持断点续传

![](http://patza2heh.bkt.clouddn.com/e/38bd8faad59c413caa121e5dbc08b383.jpeg)

### 用法

1.  [下载发布包](https://hacpai.com/forward?goto=https%3A%2F%2Fshare.weiyun.com%2F57zViCm)
2.  在浏览器登录百度网盘，获取 BDUSS Cookie 值（**注意拷贝完整**）
    ![](http://patza2heh.bkt.clouddn.com/e/2e5d38df9c20463c9d65739aef57d5b6.jpeg)
3.  登录成功后显示主界面，选择需要下载的文件后点击下载即可

### 常见问题

#### 如何获取 BDUSS？

请参考[这里](https://hacpai.com/forward?goto=https%3A%2F%2Fwww.baidu.com%2Fs%3Fwd%3D%E5%A6%82%E4%BD%95%E8%8E%B7%E5%8F%96BDUSS)。

#### 文件列表显示不全？

1.  只显示最新的 10 个文件（夹）
2.  可在网盘中将你要下载的文件复制到根目录
3.  然后在 BND 中刷新就可以看到了

#### Mac/Linux 下如何粘贴 BDUSS？

Mac/Linux 下在输入 BDUSS 时请使用鼠标右键的下拉菜单，不支持快捷键粘贴。

### 反馈

*   [报告问题](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fb3log%2Fbaidu-netdisk-downloaderx%2Fissues)
*   [论坛发帖](https://hacpai.com/tag/BND)

### 更新日志

请看[这里](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fb3log%2Fbaidu-netdisk-downloaderx%2Fblob%2Fmaster%2FCHANGE_LOGS.md)。

### 鸣谢

*   [aria2](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Faria2%2Faria2)：超高速的下载引擎
*   [BaiduPCS-Go](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fiikira%2FBaiduPCS-Go)：百度网盘客户端 - Go 语言编写
*   [andlabs/ui](https://hacpai.com/forward?goto=https%3A%2F%2Fgithub.com%2Fandlabs%2Fui)：跨平台的 Go GUI 库
