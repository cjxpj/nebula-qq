# qq_sandbox_run

面板事件：用合成消息执行账号词库，返回 `{"status":"ok","msg_id":…,"messages":[{type,content,msg_id}]}`。`section` 指定机器人账号节，各账号使用独立沙箱节与测试账号，可同时测试互不干扰。

```text
qq_sandbox_run {"section":"<机器人账号节>","dic_file":"<词库>","msg":…,"private":…,"group_id":…,"user":{…},"images":[…],"reply_id":…}
               → 合成消息执行词库，返回 {"status":"ok","msg_id":…,"messages":[{type,content,msg_id}]}
qq_sandbox_run 另加 "func":"<函数名>","args":["…"] → 走 $执行词库函数$，args 按序传入 %参数1%…
```

`qq_funcs {"dic":"<词库>"}`（兼容 `dic_file`）返回 `[{"name":…,"rule":…}]`，见 [qq_funcs](qq_funcs.md)。
