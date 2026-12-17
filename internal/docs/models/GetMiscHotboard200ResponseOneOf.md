# uapi-sdk-csharp.Model.GetMiscHotboard200ResponseOneOf
默认模式 / 时光机模式

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**List** | [**List&lt;GetMiscHotboard200ResponseOneOfListInner&gt;**](GetMiscHotboard200ResponseOneOfListInner.md) | 热榜条目列表。 | [optional] 
**SnapshotTime** | **int** | 时光机模式返回的快照实际时间戳（毫秒）。当前热榜模式下通常不返回。 | [optional] 
**Type** | **string** |  | [optional] 
**UpdateTime** | **string** | 热榜更新时间，UTC 时间（ISO 8601 格式，以 Z 结尾）。时光机模式下对应返回快照的更新时间。 | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

