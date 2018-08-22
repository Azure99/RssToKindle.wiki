# 配置说明
此文档将向您详细介绍RssToKindle的配置文件。<br/>
Config.json是RssToKindle的配置文件，为[JSON](https://en.wikipedia.org/wiki/JSON "JSON")格式，其中保存了配置信息，文档末尾是一个配置文件模板。<br/>

## 各个部分说明
1. **SendTime**，每天推送新闻的时间，为二十四小时制。每天到达此时间后，程序会自动抓取新闻并推送到Kindle。

2. **Rss**，您的订阅地址，只有在此添加了订阅，才会推送。这是一个二维数组。其中保存了订阅的链接和名称，您可以按照个人喜好添加订阅。[Reabble](http://reabble.com/help "Reabble")有许多优秀的资源。**注意，请确保您的订阅已在ParseRules.json(解析规则)文件中配置了对应规则，否则将使用低体验的文本提取**。如果在**url前**加#，则可以**屏蔽**此订阅
3. **DynamicTitle**，是否启用动态标题，这有助于避免推送被当做垃圾邮件。
4. **MaxDescriptionLength**，最大描述长度，新闻都会有一段简介，此字段限制最大简介长度。
5. **ReceiverAddress**，接收推送邮件的地址(Kindle邮箱)，您可以在**Amazon官网-内容与设备-设置-个人文档设置-SendToKindle设置**中找到它。([中区直达](https://www.amazon.cn/hz/mycd/myx#/home/settings/payment "中国直达"))([美区直达](https://www.amazon.com/hz/mycd/myx#/home/settings/payment "美区直达"))
6. **SenderAddress**，推送新闻邮件的发件地址，程序会使用此邮箱向kindle推送文档。强烈建议您使用[Outlook](https://outlook.live.com/ "Outlook")邮箱。
7. **SenderPassword**，发件邮箱的密码，填写您的Outlook邮箱密码。
8. **EmailServer**，邮箱smtp地址，若使用Outlook，保持默认。
9. **EmailPort**，smtp端口，若使用Outlook，保持默认。
10. **EnableSSL**，是否启用SSL，通常情况下，不启用SSL端口为25，启用端口为465或587，若使用Outlook，保持默认。
11. **LastSendTime**，用于记录上次推送的时间。此字段完全由程序维护，正常情况下，您不应该修改此项。
```json
{
  "SendTime": "8:00",
  "Rss": [
    [
      "http://feedmaker.kindle4rss.com/feeds/zhihu-daily.xml",
      "知乎日报"
    ],
    [
      "http://feedmaker.kindle4rss.com/feeds/hot.infzm.com.xml",
      "南方周末"
    ],
    [
      "http://feedmaker.kindle4rss.com/feeds/cnbeta.xml",
      "CnBeta"
    ]
  ],
  "DynamicTitle": true,
  "MaxDescriptionLength": 80,
  "ReceiverAddress": "xxx@kindle.com",
  "SenderAddress": "xxx@outlook.com",
  "SenderPassword": "123456",
  "EmailServer": "smtp.outlook.com",
  "EmailPort": 587,
  "EnableSSL": true,
  "LastSendTime": "0001-01-01T00:00:00"
}
```