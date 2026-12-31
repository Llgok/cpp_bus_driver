# 提交说明约定

提交说明的标题和正文统一使用英文，采用以下格式：

```text
<type>(<scope>): <summary>

- <change description>
- <change description>
```

- `scope` 可选；省略时同时省略括号，格式为 `feat: <summary>`。
- `summary` 简洁描述本次提交的主要改动，使用英文动词原形开头，不加句号。
- 标题与正文之间空一行，正文使用 `- ` 开头的英文列表，每项描述一项实际改动，使用英文动词原形开头。
- 提交说明应与当前提交的实际范围一致。库和应用层分别提交时，应分别编写说明，不混入其他仓库或未包含在该提交中的改动。

## `type` 类型说明

`type` 参照 Conventional Commits 约定选择，务必反映改动是否对用户或调用方可见：

| `type` | 适用场景 | 对外可见 |
| --- | --- | --- |
| `feat` | 新增用户或调用方可感知的功能、接口 | 是 |
| `fix` | 修复缺陷、异常行为或兼容性问题 | 是 |
| `perf` | 不改变功能但带来明显性能、启动、内存或体积改善 | 是 |
| `refactor` | 不改变外部行为的内部代码结构调整 | 否 |
| `docs` | 仅修改文档或注释 | 否 |
| `style` | 代码格式、空白、命名风格调整（不影响逻辑） | 否 |
| `test` | 新增或修改测试 | 否 |
| `build` | 构建脚本、依赖或打包配置调整 | 否 |
| `ci` | CI/CD 工作流配置调整 | 否 |
| `chore` | 其他不归入上述类别的日常维护 | 否 |
| `revert` | 回滚先前的提交 | 视原提交而定 |

- 破坏性变更：在 `type` 或 `type(scope)` 后加 `!`（如 `feat!:`、`feat(api)!:`），用于移除或修改不兼容的公开接口/行为。
- 避免误标：若重构同时带来了明显提速/瘦身、缺陷修复或新功能，应使用 `perf`、`fix` 或 `feat`，不要统一写成 `refactor` 或 `chore`。
- 纯内部工程修复（如文档、构建脚本、CI）优先使用 `docs` / `build` / `ci`，避免混标为 `fix(docs)` / `fix(build)` / `fix(ci)`。

## 示例

```text
feat: add RTC power-loss detection support

- Read the voltage-low flag during initialization
- Expose a helper to report whether the time may be invalid
- Log a warning when clock state needs recovery
```

带可选范围的标题示例：

```text
feat(rtc): add power-loss detection support
```

示例仅用于展示格式，提交时应按实际改动填写。
