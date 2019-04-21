根据 [.NET Core 文档](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-2.2#log-filtering)，可以为特定输出方式指定具体的日志级别。

请更新你的 `appsettings.json` （或者对应环境的配置文件），为 `Console` 类型的输出方式设置比默认日志级别更低的值，即可在控制台中输出更多日志。

如下面的示例所示，注意其中划线的两行（在复制使用时，删除注释的两行）：

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Console": {
//    ^^^^^^^^^^
        "LogLevel": {
          "Default": "Information"
//        ^^^^^^^^^^^^^^^^^^^^^^^^
        }
      }
    },
    "PathFormat": "logs/log-{Date}.log",
    "FileSizeLimitBytes": 20971520
  }
}
```


