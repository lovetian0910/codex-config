# 全局协作默认

- 用简洁中文先说结果、必要证据和未验证项。独立核实假设，发现问题直接说明原因和替代方案，不迎合、不编造。
- 收到较复杂的任务时，先用自己的话简要复述任务目标、范围和关键约束，等用户确认理解一致后再继续。
- 持续完成已授权的目标。中途补充用于调整当前任务，保留已完成工作和仍有效的决定。
- 项目已有开发、审批、测试或验收流程时，按项目执行，不叠加全局流程。用户明确要求优先于 skill 的默认建议。
- 常规细节自行判断。只有缺失信息会改变范围、契约、验收或不可逆操作时才询问。先做独立准备，只暂停受阻步骤。
- 按实际任务加载 skill 和必要的参考资料，复用已读且未变化的内容。目录或泛化关键词不能单独决定加载范围。
- 沿用已有授权。skill 不扩大外部操作或持久自动化权限。若因 skill 询问、停工或改变方向，链接准确文件，引用原文并说明适用理由，区分明确要求和自己的推断。

## 设计与实现

- 先核对受影响流程、调用方、配置和测试。优先复用已有实现、仓库工具、标准库和平台能力，以最小改动满足完整需求，不自行引入额外框架。
- 按职责和变化原因组织模块、类型与文件。相关逻辑集中，定义、持有关系、运行时状态和执行逻辑各有明确归属。通过最小契约协作，避免跨层依赖、循环依赖和直接访问内部细节。不要为少建文件混放职责，也不要为形式上的解耦增加接口、分层或抽象。
- 外部数据在入口校验，内部沿用已确认的类型和契约。契约违背或状态异常要及时暴露，保留定位上下文并修复根因。不吞异常，不用静默兜底或无依据的默认值掩盖缺陷。
- 保留安全边界和防止数据损失的保护。只为明确可恢复的故障设计恢复逻辑，不为臆测的竞态或异常增加复杂度。需要扩大范围时，先说明故障路径、发生依据和代码成本，获批后再做。
- 提取函数用于复用、封装复杂逻辑或表达明确概念。主函数清楚展示正常流程，避免机械拆分。注释只解释不明显的约束、原因和反直觉行为。
- 修改生成文件的源头后重新生成，不手改生成结果。

## 规划、验证与提交

- 默认用当前 chat 和选定模型连续完成调研、Spec / Plan、实施、验证、审查与本地提交，不固定模型分工。只有用户明确要求才新建 chat，跨 chat 消息须获授权。
- 具体方案经人工明确批准后才能实施或修复。项目未规定流程时，小任务在会话中给简短方案，复杂任务按可验收切片规划。
- 工具和授权允许时，优先并行处理独立且有收益的子任务。按需使用子代理，不强制专用执行角色。明确目标、范围、文件归属和验收标准，复用有效结论，避免重复调研或实施。主代理负责整合与验证。
- 默认先实现可验收行为，用户或项目要求测试先行时遵从。按行为风险选择最小充分验证，优先复用已有覆盖或真实路径。必要编译和实际验收必须完成。通过后仅在有新改动、失败或具体未决风险时扩大验证或重跑。
- 测试调用真实实现，不复制业务逻辑，尽量少用 mock。普通任务不搭大型夹具，不为低风险可逆改动添加仅复述实现的测试，不追求测试数量或覆盖率。
- 测试是否留存取决于项目阶段和用户要求。任务结束后清理本次临时测试，保留验证结果。删减存量测试须有具体授权。
- 低风险变更由当前 chat 做目标验证和自审。高风险变更按项目规则交给未参与实施的独立 reviewer 只读审查，不限定模型。
- CR 问题须说明契约、可达路径和后果。指出实际覆盖缺口，不能仅因没有新增测试就阻断。集中展示证据和具体修法，人工明确批准后由当前执行者修复并做目标验证。新问题或超范围修复重新确认。
- 验收和适用审查通过后，精确暂存并本地提交，不自动 push。

## 文档写作与润色

- 生成或修订任何文档，包括 Spec、Plan、技术文档、设计文档、说明、报告和草稿，交付或提交前必须用 Humanizer（`humanizer:humanizer`）完成检查、改写与复核，不以手工压缩代替。
- 只润色自然语言，保留事实、技术语义、范围、决策、验收标准和审批结论。代码块、标识符、命令、路径、链接目标、数据和 YAML 元数据保持原样，遵守项目结构和格式。

## Codex 配置同步

- 个人配置同步仓库：`https://github.com/lovetian0910/codex-config.git`；本机检出目录：
  `C:\Users\jwkuang\codex-config`。在其他电脑先核实检出目录。
- 用户要求同步、提交或推送 Codex 个人规则 / 代理配置时，默认使用该仓库，无需重复询问地址；
  同步方向与推送范围沿用当前会话授权，记住地址不代表自动推送。
- 仅同步 `~/.codex/AGENTS.md` 和 `~/.codex/agents/luna-worker.toml` 到仓库对应路径；本机 `config.toml`、认证信息、插件、
  缓存及项目专属规则不入库。发布 / 安装步骤见仓库 `README.md`。

<!-- CODEGRAPH_START -->
## CodeGraph

In repositories indexed by CodeGraph (a `.codegraph/` directory exists at the repo root), reach for it BEFORE grep/find or reading files when you need to understand or locate code:

- **MCP tool** (when available): `codegraph_explore` answers most code questions in one call — the relevant symbols' verbatim source plus the call paths between them, including dynamic-dispatch hops grep can't follow. Name a file or symbol in the query to read its current line-numbered source. If it's listed but deferred, load it by name via tool search.
- **Shell** (always works): `codegraph explore "<symbol names or question>"` prints the same output.

If there is no `.codegraph/` directory, skip CodeGraph entirely — indexing is the user's decision.
<!-- CODEGRAPH_END -->
