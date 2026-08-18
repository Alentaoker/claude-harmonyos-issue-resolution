# HarmonyOS Issue Resolution for Claude Code

一个面向 HarmonyOS/OpenHarmony 问题单的 Claude Code 插件。适用于电脑无法复现、需要结合代码和 HiLog 日志定位，并通过“添加诊断日志 → 真机编译安装 → 回传新日志”多轮闭环解决的问题。

## 安装

在 Claude Code 中依次执行：

```text
/plugin marketplace add Alentaoker/claude-harmonyos-issue-resolution
/plugin install harmonyos-issue-resolution@alentaoker-claude-plugins
```

如果 Claude Code 提示需要重新加载，再执行：

```text
/reload-plugins
```

## 使用

插件可根据 HarmonyOS 问题单和日志分析任务自动触发，也可以显式调用：

```text
/harmonyos-issue-resolution:resolve 问题单在 docs/issues/1234.md，日志在 logs/device.log
```

也可以直接粘贴问题内容、测试步骤和日志路径。Claude 会先分析代码与现有日志；证据不足时，会添加最小化诊断日志并给出真机测试和日志采集要求。将新日志放入仓库或粘贴回同一会话后，继续分析即可。

## 本地开发验证

从本仓库根目录运行：

```powershell
claude plugin validate .
claude plugin validate ./plugins/harmonyos-issue-resolution
claude --plugin-dir ./plugins/harmonyos-issue-resolution
```

然后在测试会话中调用：

```text
/harmonyos-issue-resolution:resolve <问题单或日志路径>
```

## 工作边界

- 插件不会把电脑侧测试通过当作真机问题已经解决。
- 插件不会在证据不足时猜测性修改业务逻辑。
- 插件不会在真机按原流程回归前声称问题已关闭。
- 诊断日志应遵循项目规范并避免泄露敏感信息。

## License

MIT
