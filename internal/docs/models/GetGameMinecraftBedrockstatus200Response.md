# uapi-sdk-csharp.Model.GetGameMinecraftBedrockstatus200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Edition** | **string** | 服务端类型标识，MCPE 代表基岩版，MCEE 代表教育版。 | [optional] 
**Gamemode** | **string** | 服务器的默认游戏模式。 | [optional] 
**Ip** | **string** | 服务器域名解析后的 IP 地址。 | [optional] 
**LatencyMs** | **int** | 云端接口服务器到目标服务器的网络测速耗时（毫秒）。 | [optional] 
**MaxPlayers** | **int** | 服务器配置的最大玩家容量（大型服务器常伪造此数值以显示热度）。 | [optional] 
**MotdClean** | **string** | 第一行 MOTD 的纯文本格式。 | [optional] 
**MotdHtml** | **string** | 第一行 MOTD 的 HTML 渲染格式，内置的颜色码已被转为内联样式，可直接在前端渲染展示。 | [optional] 
**Online** | **bool** | 服务器当前是否在线。为 false 时其余字段均不会被返回。 | [optional] 
**Players** | **int** | 当前在线的玩家数量。 | [optional] 
**Port** | **int** | 实际查询的基岩版端口。 | [optional] 
**PortV4** | **int** | 服务端广播的 IPv4 端口（部分服务器可能不返回此字段）。 | [optional] 
**PortV6** | **int** | 服务端广播的 IPv6 端口（部分服务器可能不返回此字段）。 | [optional] 
**Protocol** | **int** | 基岩版底层的网络协议版本号。 | [optional] 
**ServerGuid** | **string** | 服务端唯一的 GUID（以字符串格式返回，防止 JavaScript 大整数精度丢失）。 | [optional] 
**SubMotdClean** | **string** | 第二行 MOTD 的纯文本格式。 | [optional] 
**SubMotdHtml** | **string** | 基岩版特有的第二行 MOTD 的 HTML 渲染格式（部分服务器此字段可能为空）。 | [optional] 
**VarVersion** | **string** | 服务端上报的版本字符串。注意：部分服务器可能会将此字段修改为任意的广告文本。 | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

