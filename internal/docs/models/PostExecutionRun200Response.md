# uapi-sdk-csharp.Model.PostExecutionRun200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Cached** | **bool** | 是否命中执行缓存（当前总是为 false）。 | [optional] 
**CompileMs** | **int** | 编译耗时（毫秒）。解释型语言通常为 0。 | [optional] 
**Error** | **string** | 环境层面的简短错误原因。无额外错误时为 null。 | [optional] 
**ExitCode** | **int** | 进程退出码。若进程未正常产生退出码则返回 null。 | [optional] 
**Language** | **string** | 执行环境实际使用的语言名称。 | [optional] 
**RunMs** | **int** | 用户程序实际运行的耗时（毫秒）。 | [optional] 
**SecurityMode** | **string** | 执行环境的安全策略说明，主要用于诊断回溯。 | [optional] 
**Signal** | **int** | 导致进程终止的信号编号（非信号终止时为 null）。 | [optional] 
**Status** | **string** | 用户程序的最终状态。 | [optional] 
**Stderr** | **string** | 程序的标准错误或编译器诊断信息。 | [optional] 
**StderrTruncated** | **bool** | 标准错误是否因为超出限制被截断。 | [optional] 
**Stdout** | **string** | 程序的标准输出。 | [optional] 
**StdoutTruncated** | **bool** | 标准输出是否因为超出限制被截断。 | [optional] 
**TimedOut** | **bool** | 是否因超过 timeout_ms 限制被终止。 | [optional] 
**TotalMs** | **int** | 执行环境内部调度的总耗时（毫秒）。 | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

