#  APICredential

目录

<!-- TOC -->

- [概念](#概念)
- [交易所账号](#交易所账号)
- [APIKey/APISecret](#apikeyapisecret)
    - [APIKey](#apikey)
    - [APISecret](#apisecret)
- [获取交易所 APIKey/APISecret](#获取交易所-apikeyapisecret)
- [添加 APICredential](#添加-apicredential)
- [APICredential 的字段](#apicredential-的字段)

<!-- /TOC -->

***

<a id="markdown-概念" name="概念"></a>
## 概念
`APICredential` 即 API 密钥，是[交易所](Concepts#sp)提供给开发者使用其 API 的“钥匙”，在提供 API 功能的同时保证用户数据的安全性。

用户在 BladeHub 系统中添加的 [APIKey/APISecret](#apikeyapisecret) 信息，只会保存在运行 BladeHub 系统的本地设备，系统服务器不会保存这些信息。因此用户不必担心密钥信息被泄漏。

*** 

<a id="markdown-交易所账号" name="交易所账号"></a>
## 交易所账号
通过 APICredential 使用交易所 API 需要注册相应的交易所账号。根据交易所要求可能需要进行手机号绑定、谷歌两步验证、资金密码、身份认证等。

大多数交易所在中国访问需要科学上网。

***

<a id="markdown-apikeyapisecret" name="apikeyapisecret"></a>
## APIKey/APISecret
APICredential 通常包含一组 APIKey/APISecret 信息。

<a id="markdown-apikey" name="apikey"></a>
### APIKey
不同交易所显示的名称可能存在差异，常见的名称有：ID、Key、Access Key、Public Key 等。


<a id="markdown-apisecret" name="apisecret"></a>
### APISecret
不同交易所显示的名称可能存在差异，常见的名称有：Secret、Secret Key、Private Key 等。

<a id="markdown-获取交易所-apikeyapisecret" name="获取交易所-apikeyapisecret"></a>
## 获取交易所 APIKey/APISecret
* 注册并登录[交易所账号](#交易所账号)
* 通过交易所 **API 密钥管理**界面添加 API 密钥
* 记录下 APIKey/APISecret 信息（交易所不会保存 APISecret 信息，只会保存 APIKey 和名称、备注信息）

***

<a id="markdown-添加-apicredential" name="添加-apicredential"></a>
## 添加 APICredential
* [登录](User-Guide#注册登录) [BladeHub 系统](http://terminal.bladehub.io/credential)
* 进入 [密钥管理](User-Guide#密钥管理)
* 添加密钥
* 设备上添加过的密钥使用时可以在系统中直接选择，比如在 [[Executor]] 中可以通过 [APICredential 类型的 OptionDefinition](OptionDefinition#apicredential-类型) 来选择添加过的 APICredential 或者添加新 APICredential

***

<a id="markdown-apicredential-的字段" name="apicredential-的字段"></a>
## APICredential 的字段
BladeHub 系统中的 APICredential 包含以下字段：

* `sp`
交易所

* `name`
名称

* `key`
[APIKey](#APIKey)

* `secret`
[#APISecret](#APISecret)

* `note`
备注说明


