# uapi-sdk-csharp.Model.PostExecutionRunRequestNetwork
沙盒的网络访问策略。未提供时默认采用 offline 断网模式。

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AllowHosts** | **List&lt;string&gt;** | public 模式下允许访问的主机列表（限纯域名或IP）。最多 16 项。 | [optional] 
**AllowPorts** | **List&lt;int&gt;** | public 模式下允许访问的目标端口。未提供时默认为 80 和 443。 | [optional] 
**Mode** | **string** | offline: 完全断网；public: 受控公网访问；internal: 自由访问网络。 | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

