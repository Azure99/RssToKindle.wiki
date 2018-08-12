# 安装
## 方式一、基于最新源码
1. 安装.NetCore SDK，[微软官方文档](https://www.microsoft.com/net/learn/get-started-with-dotnet-tutorial "微软官方文档")
2. 克隆并运行，执行以下代码。请确保安装了[Git](https://git-scm.com/ "Git")

```bash
git clone https://github.com/Azure99/RssToKindle.git
cd RssToKindle/RssToKindle
dotnet run -c Release
```
## 方式二、使用正式发布版
(暂未推出)

# 基本配置及运行
第一次启动时，程序会自动初始化，生成默认的配置文件(Config.json)及解析规则(ParseRules.json)<br/>
程序会提醒您默认的配置文件是无效的，您必须配置发件收件信息才能使用，按任意键关闭程序。<br/>
编辑Config.json，将"ReceiverAddress"(接收推送的Kindle邮箱)、"SenderAddress"(发送推送邮件的邮箱，强烈建议使用[Outlook](https://outlook.live.com/ "Outlook"))、"SenderPassword"(发件邮箱的密码)修改为您的信息。保存退出。<br/>
重新启动程序，即可正常运行。
```bash
dotnet run -c Release
```

注:Linux下，您可以在[screen](http://man.linuxde.net/screen)中启动服务以使其不被关闭，先运行命令Screen -S RssToKindle，再运行程序。