# uapi-sdk-csharp.Api.PoemApi

All URIs are relative to *https://uapis.cn*

| Method | HTTP request | Description |
|--------|--------------|-------------|
| [**GetSaying**](PoemApi.md#getsaying) | **GET** /saying | 一言 |
| [**GetSayingDaily**](PoemApi.md#getsayingdaily) | **GET** /saying/daily | 每日一言 |
| [**GetSayingList**](PoemApi.md#getsayinglist) | **GET** /saying/list | 一言语料库目录 |
| [**GetSayingMoment**](PoemApi.md#getsayingmoment) | **GET** /saying/moment | 按当前时段推荐一言 |
| [**GetSayingRandom**](PoemApi.md#getsayingrandom) | **GET** /saying/random | 一言（随机/每日/场景/此刻） |
| [**GetSayingRecommend**](PoemApi.md#getsayingrecommend) | **GET** /saying/recommend | 按场景推荐一言 |
| [**PostSayingMatch**](PoemApi.md#postsayingmatch) | **POST** /saying/match | 按文本关键词匹配一言 |

<a id="getsaying"></a>
# **GetSaying**
> GetSaying200Response GetSaying ()

一言

想在你的应用里每天展示一句不一样的话，给用户一点小小的惊喜吗？这个“一言”接口就是为此而生。  ## 功能概述 每次调用，它都会从我们精心收集的、包含数千条诗词、动漫台词、名人名言的语料库中，随机返回一条。你可以用它来做网站首页的Slogan、应用的启动语，或者任何需要灵感点缀的地方。


### Parameters
This endpoint does not need any parameter.
### Return type

[**GetSaying200Response**](GetSaying200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 请求成功！返回一条随机的语录。 |  -  |
| **500** | 当语料库为空或无法读取时。 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsayingdaily"></a>
# **GetSayingDaily**
> GetSayingDaily200Response GetSayingDaily (string source = null, string category = null, string tag = null)

每日一言

返回与当前日期及调用凭证绑定的确定性每日语料。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **source** | **string** | 语料库来源过滤，支持逗号分隔多个值。 | [optional]  |
| **category** | **string** | 语料分类过滤，支持逗号分隔多个值。 | [optional]  |
| **tag** | **string** | 语料标签过滤，支持逗号分隔多个值。 | [optional]  |

### Return type

[**GetSayingDaily200Response**](GetSayingDaily200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回每日语料 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsayinglist"></a>
# **GetSayingList**
> GetSayingList200Response GetSayingList (string source = null)

一言语料库目录

返回可用的语料库、分类与标签目录。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **source** | **string** | 按语料库来源过滤，支持逗号分隔多个值。 | [optional]  |

### Return type

[**GetSayingList200Response**](GetSayingList200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回语料库目录 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsayingmoment"></a>
# **GetSayingMoment**
> GetSayingMoment200Response GetSayingMoment (string source = null, string category = null, string tag = null)

按当前时段推荐一言

根据当前时间段自动推荐贴合心境的语料。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **source** | **string** | 语料库来源过滤，支持逗号分隔多个值。 | [optional]  |
| **category** | **string** | 语料分类过滤，支持逗号分隔多个值。 | [optional]  |
| **tag** | **string** | 语料标签过滤，支持逗号分隔多个值。 | [optional]  |

### Return type

[**GetSayingMoment200Response**](GetSayingMoment200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回当前时段推荐语料 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsayingrandom"></a>
# **GetSayingRandom**
> GetSayingRandom200Response GetSayingRandom (string mode = null, string scene = null, string source = null, string category = null, string tag = null)

一言（随机/每日/场景/此刻）

一言接口，返回一条随机语录。通过 `mode` 参数切换四种返回方式，并支持按来源、分类、标签过滤。  ## 四种模式（`mode`） - **`random`（默认）**：每次调用随机返回一条语录。 - **`daily`**：同一天内返回固定的同一条，适合每日打卡、签到等场景。 - **`recommend`**：配合 `scene` 参数，返回指定场景（如 `night`、`morning`）的语录。 - **`moment`**：根据请求时所处时段，自动返回应景语录。  ## 语言控制 语料分中英文两类，可通过 `source` 或 `category` 控制： - 需要中文：`source` 选「综合句子语料库 / 曹星宇句子集」，或 `category` 选中文分类（如 影视、文学、诗词）。 - 需要英文：`source` 选「Quotable / 英文历史名言」。  ## 使用须知 > [!NOTE] > - `source`、`category`、`tag` 支持多值，用英文逗号 `,` 或分号 `;` 分隔。 > - `scene` 仅在 `mode=recommend` 时生效且必填，其他模式下会被忽略。 > - 请求示例： >   - 随机：`GET /api/v1/saying/random` >   - 每日：`GET /api/v1/saying/random?mode=daily` >   - 场景：`GET /api/v1/saying/random?mode=recommend&scene=night` >   - 此刻：`GET /api/v1/saying/random?mode=moment`


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **mode** | **string** | 运行模式。不传或 random 为随机一言；可选 daily、recommend、moment。 | [optional] [default to random] |
| **scene** | **string** | 推荐场景。当 mode&#x3D;recommend 时必填，例如 night、morning、work 等。请从[支持的场景列表](#enum-list)中选择。 | [optional]  |
| **source** | **string** | 语料来源过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的来源列表](#enum-list)中选择。 | [optional]  |
| **category** | **string** | 分类过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的分类列表](#enum-list)中选择。 | [optional]  |
| **tag** | **string** | 标签过滤。支持重复传参，或使用逗号/分号分隔多个值。请从[支持的标签列表](#enum-list)中选择。 | [optional]  |

### Return type

[**GetSayingRandom200Response**](GetSayingRandom200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 请求成功。&#x60;random&#x60; 模式直接返回语录对象；&#x60;daily&#x60; / &#x60;recommend&#x60; / &#x60;moment&#x60; 模式返回带模式信息的包装对象，语录本体在 &#x60;item&#x60; 字段中。 |  -  |
| **400** | 参数无效。通常是由于指定的推荐场景不存在，或者过滤参数格式有误。 |  -  |
| **404** | 未找到满足当前过滤条件的语录数据。 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="getsayingrecommend"></a>
# **GetSayingRecommend**
> GetSayingRecommend200Response GetSayingRecommend (string scene = null, string source = null, string category = null, string tag = null)

按场景推荐一言

根据传入的场景参数（scene）推荐匹配的语料。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **scene** | **string** | 推荐场景标识。 | [optional]  |
| **source** | **string** | 语料库来源过滤，支持逗号分隔多个值。 | [optional]  |
| **category** | **string** | 语料分类过滤，支持逗号分隔多个值。 | [optional]  |
| **tag** | **string** | 语料标签过滤，支持逗号分隔多个值。 | [optional]  |

### Return type

[**GetSayingRecommend200Response**](GetSayingRecommend200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回场景推荐语料 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

<a id="postsayingmatch"></a>
# **PostSayingMatch**
> PostSayingMatch200Response PostSayingMatch (PostSayingMatchRequest postSayingMatchRequest)

按文本关键词匹配一言

按输入文本对语料库进行关键词匹配评分并返回最相关的语料列表。


### Parameters

| Name | Type | Description | Notes |
|------|------|-------------|-------|
| **postSayingMatchRequest** | [**PostSayingMatchRequest**](PostSayingMatchRequest.md) |  |  |

### Return type

[**PostSayingMatch200Response**](PostSayingMatch200Response.md)

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | 成功返回匹配结果 |  -  |

[[Back to top]](#) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to Model list]](../../README.md#documentation-for-models) [[Back to README]](../../README.md)

