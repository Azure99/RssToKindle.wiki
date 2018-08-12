# 简单适配教程
以[少数派](http://sspai.com/feed "少数派")为例<br/>
如图为少数派RSS
![少数派RSS](https://raw.githubusercontent.com/Azure99/RssToKindle/master/Images/AdaptSspai1.png "少数派RSS")
1. 我们找到link节点(指向文章页面)，并打开这个链接。<br/>
2. 在文章页面按下**F12键**，查看网页元素。<br/>
3. 找到文章所在的节点，如图，**class**为**article-content**的div包含了全文。(点击左上角鼠标按钮可快速定位)<br/>
![元素](https://raw.githubusercontent.com/Azure99/RssToKindle/master/Images/AdaptSspai2.png "元素")
4. 编写[xPath](http://www.w3school.com.cn/xpath/xpath_syntax.asp "xPath")来解析页面，只要能确定文章所在位置即可，少数派可以根据**id=article-content**或**class=article-content**来确定。
因此xPath为:
```
//div[@class='article-content']
或
//div[@id='article-content']
```
5. 在ParseRules.json规则文件中添加。**Domain**指域名，**xPath**指规则。
![添加规则](https://raw.githubusercontent.com/Azure99/RssToKindle/master/Images/AdaptSspai3.png "添加规则")

注意: xPath支持多选，使用 | 分隔，如
```
//div[@class='article-head']|//div[@class='article-content']
```
可以选择**class**为**article-head**和**article-content**的节点