# Welcome to the AspNetCore.Weixin wiki!
---
## News / Announcements
"Watching" me, and Readme!

## Roadmap
### NEXT VERSION
* 以服务方式提供API接口...

### Version 2.1.508 (Current version based on .NET Core 2.1)
* bugs fixed: 在“微信公众平台测试号”中发送消息，显示“该公众号提供的服务出现故障，请稍后再试”。

### Version 2.1.507
* 实现消息加解密接口：IWeixinMessageEncryptor, WeixinMessageEncryptor
* 支持消息加解密密钥EncodingAESKey及安全模式

### Version 2.1.505
* 微信AccessToken服务优化：MemoryCachedAccessToken

### Version 2.1.301
* Upgraded to .NET Core 2.1

### Initial Version
* 封装微信API接口:被动回复用户消息，客服消息，模板消息接口，用户管理，账号管理，微信连Wi-Fi，微信扫一扫
* 提供微信AccessToken服务：AddWeixinAccessToken，IWeixinAccessToken
* 实现微信签名算法：Signature
* 提供事件机制来处理微信公众号消息和事件（接收普通消息，接收事件推送）：AddWeixinWelcomePage/UseWeixinWelcomePage，WeixinEventSink
* 封装微信JSSDK及其签名算法