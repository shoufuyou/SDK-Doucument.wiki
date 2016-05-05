Welcome to the SDK-Doucument wiki!

首付游系统为商户和用户提供旅游、商旅行业提供信用消费解决方案，为方便商户接入首付游系统，特制定本文档。<br  /><br  />

 __本文档主要描述了：__ <br  /><br  />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游消费交易业务流程和应用示例<br  /><br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;商户服务器和首付游服务器交互接口的请求和应答规范<br  /><br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游接口的公共参数，和每个业务接口的参数细节<br  /><br  />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;首付游标识应用规范[（点击下载）](https://www.tapd.cn/20019531/attachments/download/1120019531001000237/wiki)<br  /><br  />


 __本文档包含以下内容：__ <br  /><br  />




- [应用案例](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000700)
- [名词解释](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000709)
- [业务流程](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000702)
- [请求响应报文格式说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000703)
 &nbsp;- [收单请求参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000737)
&nbsp;- [首付游收单接口](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000707)
&nbsp;- [收单请求参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000708)
&nbsp;- [收单响应参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000718)
- [交易查询接口](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000711)
&nbsp;- [查询请求参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000717)
&nbsp;- [查询响应参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000719)
- [放款查询接口](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000714)
&nbsp;- [放款请求参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000715)
&nbsp;- [放款响应参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000720)
- [退款查询接口](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000721)
&nbsp;- [退款请求参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000722)
&nbsp;- [退款响应参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000723)
- [首付游业务结果码对照表](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000724)
&nbsp;- [基本返回码](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000725)
&nbsp;- [收单结果码](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000726)
&nbsp;- [交易查询结果码](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000727)
&nbsp;- [放款请求结果码](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000728)
&nbsp;- [退款请求结果码](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000729)
- [服务器异步通知说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000733)
&nbsp;- [异步通知参数说明](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000734)
&nbsp;- [异步通知特性](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000735)
&nbsp;- [异步通知触发条件](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000736)
- [测试环境](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000730)
- [线上环境](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000731)
- [测试用例示意](https://www.tapd.cn/20019531/markdown_wikis/view/#1120019531001000732)<br  /><br  />



此外，首付游会提供相关开发语言的Demo[(PHP语言下载)](https://www.tapd.cn/20019531/attachments/download/1120019531001000243/wiki)、[(JAVA语言下载)](https://www.tapd.cn/20019531/attachments/download/1120019531001000242/wiki)或者SDK，里面提供相关安全机制和编解码的Library，这里不再赘述。