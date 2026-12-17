# uapi-sdk-csharp.Api.StatusApi

All URIs are relative to *https://uapis.cn*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetStatusInfo**](StatusApi.md#getstatusinfo) | **GET** /status/info | 获取应用版本信息 |
| [**GetStatusOverview**](StatusApi.md#getstatusoverview) | **GET** /status/overview | 获取公开状态概览 |
| [**GetStatusRatelimit**](StatusApi.md#getstatusratelimit) | **GET** /status/ratelimit | 限流状态 |
| [**GetStatusUsage**](StatusApi.md#getstatususage) | **GET** /status/usage | 获取API端点使用统计 |

<a id="getstatusinfo"></a>
# **GetStatusInfo**
> GetStatusInfo200Response GetStatusInfo ()

获取应用版本信息

获取 UAPI 后端服务的版本号、Go 版本及运行平台等公开基本信息。


### Parameters
This endpoint does not need any parameter.
### Return type

[**GetStatusInfo200Response**](GetStatusInfo200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回应用信息 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getstatusoverview"></a>
# **GetStatusOverview**
> GetStatusOverview200Response GetStatusOverview (int days = null)

获取公开状态概览

获取系统整体健康状态、服务状态、接口分类与可用性历史。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **days** | **int** | 历史天数（1-90，默认 90）。 | [optional] [default to 90] |

### Return type

[**GetStatusOverview200Response**](GetStatusOverview200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回公开状态概览 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getstatusratelimit"></a>
# **GetStatusRatelimit**
> GetStatusRatelimit200Response GetStatusRatelimit (string authorization)

限流状态

想了解当前服务的运行状态吗？这个接口可以返回关键监控指标。  ## 功能概述 此接口用于查看当前服务状态，包括并发请求数、当前限制值、系统负载等信息，适合管理员排查运行情况。  > [!IMPORTANT] > 此接口为管理接口，需要提供有效的管理员级别API密钥才能访问。  ### 认证方式 请在请求头中添加 `Authorization: Bearer <你的API密钥>`。  > 注意：该接口在 `uapipro` 中属于 `ManagementStatus` 权限，仅限管理密钥（`Authorization: Bearer <management_key>`）调用，普通用户 API Key 无法访问。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **authorization** | **string** | Bearer类型的API密钥认证头。例如：&#x60;Bearer sk-xxx&#x60; |  |

### Return type

[**GetStatusRatelimit200Response**](GetStatusRatelimit200Response.md)

### Authorization

[BearerAuth](../README.md#BearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 查询成功，返回限流器的详细状态数据。 |  -  |
| **401** | 未授权 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getstatususage"></a>
# **GetStatusUsage**
> GetStatusUsage200Response GetStatusUsage (string path = null)

获取API端点使用统计

想知道哪个API接口最受欢迎吗？这个接口提供了详细的“账单”。  ## 功能概述 此接口用于获取每个API端点（Endpoint）的使用情况统计。你可以查询所有端点的列表，也可以通过 `path` 参数指定查询某一个特定端点。返回信息包括调用次数和平均处理时长


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **path** | **string** | （可选）如果你想查询某个特定的端点，请提供它的路径，例如 &#39;/api/v1/image/motou&#39;。如果留空，则返回所有端点的统计列表。 | [optional]  |

### Return type

[**GetStatusUsage200Response**](GetStatusUsage200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 查询某条路径时 |  -  |
| **404** | 未找到 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

