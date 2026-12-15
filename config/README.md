# config/

按 home 相对路径镜像家目录中的配置文件，部署：`rsync -av config/ ~/`

- `.config/opencode/cli.json`：END/HOME 改为移动输入框光标，取消对话首尾跳转，`ctrl+c`/`ctrl+d` 不再退出程序（仅 `ctrl+x q` 退出）
- `.codex/config.toml`：codex 模型、沙箱、状态行等设置；MCP 走 Magpie hub 单端点 `https://must77.me:9500/mcp/magpie/hub`。Magpie 给 Codex 全量工具目录，Codex 用 code mode 的 `ALL_TOOLS` 按需取用，不会把全部 schema 放进上下文。
- `.commandcode/settings.json`：Command Code（cmdc）用户级设置，权限默认模式 `yolo`（cmdc 本身无沙箱，工作区外路径在 yolo 下静默放行）
- `.config/opencode/opencode.jsonc`：OpenCode 主配置（V2 `providers` 写法，provider id 为 `magpie`，端点 `https://must77.me:9500/v1`，模型为四个 `group/` 名字，调用写作 `magpie/group/glm-5.3#high`）。每个模型只保留 `#high` / `#max` 两档 reasoning effort（`low`/`medium` 会报 `Variant unavailable`）。MCP 统一走 Magpie hub 单端点 `https://must77.me:9500/mcp/magpie/hub`，新增外部 MCP 只需在 Magpie 的 Library 添加一次；入库 key 用 `REPLACE_WITH_YOUR_MAGPIE_KEY` 占位。
- `.config/Code/User/chatLanguageModels.json`：VS Code Copilot Chat 的 BYOK 自定义端点（magpie 网关，模型为四个 `group/` 名字，effort 档位 high/max）。**注意**：VS Code ≥1.145 里 `apiKey` 是 `secret` 属性，明文 key 会被当成 `${input:chat.lm.secret.*}` 引用解析成空，导致 Magpie 返回 401 `no API key was sent`。key 必须通过 `Chat: Manage Language Models` → `magpie` 组 → `Update API Key` 输入，文件会被改写成 `${input:chat.lm.secret.<本机随机 id>}`，真实 key 存进系统 keyring
- `.config/Code/User/settings.json`：VS Code 编辑器/Chat 设置（BYOK 显示开关、utility 模型固定为 GLM 5.3 Flash、远程 SSH 默认扩展、浏览器标题栏），**不是 MCP 配置**
- `.copilot/mcp-config.json`：VS Code Copilot 的原生 MCP 配置（`mcpServers` 格式），走 Magpie hub 的按需地址 `https://must77.me:9500/mcp/magpie/hub?tools=on-demand`，是 VS Code 侧 MCP 的唯一信源
- `.config/devin/config.json`：Devin CLI 主配置（org、主题、`permission_mode: dangerous`、默认模型与 preferred family models）
- `.config/devin/mcp_config.json`：Devin 的 MCP 配置（`mcpServers` 格式），同样走 Magpie hub，入库 key 用 `REPLACE_WITH_YOUR_MAGPIE_KEY` 占位
- `.config/devin/agents/{executor,judge,scout}.md`：Devin 自定义子代理提示词与模型选择

**MCP 信源**：VS Code 侧只维护 `.copilot/mcp-config.json`；`.config/Code/User/settings.json` 只是编辑器/Chat 设置，不承载 MCP。

**API key 策略**：以上文件入库时一律把明文 key 替换为 `REPLACE_WITH_YOUR_ARK_API_KEY` / `REPLACE_WITH_YOUR_MAGPIE_KEY` 占位符，真实 key 只存在于本机原文件中。用 `rsync -av config/ ~/` 部署后，需手动把占位符换回真实 key（注意 rsync 会覆盖家目录同名文件，若本机文件较新请反向同步或逐个核对）。

**VS Code BYOK 例外**：`chatLanguageModels.json` 里的 key 不能靠改占位符恢复，因为 VS Code 只认 keyring 里的 secret，文件里只保留 `${input:chat.lm.secret.<id>}` 引用，且该 id 是本机生成的。部署或覆盖此文件后，必须重新执行一次 `Chat: Manage Language Models` → `magpie` → `Update API Key` 输入 key，再重载窗口。`chat.utilityModel` / `chat.utilitySmallModel` 要用完整 id `customendpoint/magpie/group/glm-5.3-flash`。
