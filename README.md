# 与灵 Marketplace

说出性别、出生时间和城市，就能临时排八字、看紫微。也可以查看已授权的命盘、查黄历或起奇门局。与灵提供只读的 Markdown 排盘资料，你的 AI 助手结合盘面为你分析运势。

| 插件 | 安装标识 | 远程 MCP |
| --- | --- | --- |
| [与灵](plugins/yuling/) | `yuling@yuling` | `https://mcp.yuling999.com/mcp` |

## Codex 安装与授权

在终端执行以下命令。

```sh
codex plugin marketplace add https://github.com/jiulongyuanqing/yuling_marketplace.git --ref main
codex plugin add yuling@yuling
```

1. 安装后试着说“请用与灵查上海今天的黄历”。需要登录时，助手会尝试打开与灵授权页。若未自动打开，请在 Codex 的插件或 MCP 设置中找到与灵（`yuling`），点击连接或登录，核对域名和回调地址。
2. 只勾选需要的档案。也可以留空，直接查黄历、起奇门局或临时排盘。
3. 看到 `Authentication complete` 后可以关闭该页，回到助手继续。若工具未加载，刷新连接或新建会话。授权命盘后，可以问“请结合我的八字和紫微命盘，帮我分析今年的运势。”没选档案也可以问“帮我查查今天上海的黄历，有哪些宜忌？”

如果遇到 `403 invalid Host header`，请保留连接并反馈错误文字，不用重复登录。官网的「管理授权」用于查看和撤销已连接应用。

插件直接连接远程服务，无需在电脑上运行与灵后端。每个人使用自己的账号授权。请勿在聊天中粘贴密码、令牌或授权回调链接。

## 直接说生辰，临时排盘

登录并授权连接即可，档案可以留空。提供公历或农历、出生日期、当地时间或时辰、性别和出生城市。例句见文末。无需姓名、详细住址或经纬度。

与灵按 App 城市库匹配出生时区和坐标。区县按所属城市计算，地点不明时请补充省市或国家。可指定使用真太阳时或钟表时。查询时区取决于本次查询地点，可以与出生地不同。

接着可以问“再看这张盘明年的大运和流年”。多人比较时分别提供经本人同意的资料，用称谓区分。每张临时盘只在当前授权下有效，15 分钟后需重新排盘，不写入与灵档案。

### 地名有歧义时

如果你只记得“朝阳区”，助手可以先查候选城市。确认是北京或长春后，再按对应城市排盘。地点查询只需要中文地名，不需要提供姓名、详细住址或生日。区县名称库有覆盖范围和时间限制，请以你确认的城市为准。

## 免费使用与额度

所有用户免费。同一个与灵账号在各助手间共享额度，默认每分钟 30 次、每小时 150 次、每天 500 次工具调用，最多同时处理 2 次请求。一个问题可能需要调用多个工具。

每天可临时排 20 份不同生辰。同一份资料重复排盘仍占用工具调用次数，不重复占用当日生辰名额。查询候选地点、追问有效临时盘或读取已有档案不占新增生辰名额。每日额度按北京时间零点重置。遇到限流请按提示稍后再试。

## 随包技能

| Skill | 适用场景 |
| --- | --- |
| [yuling-use](plugins/yuling/skills/yuling-use/SKILL.md) | 连接、选择命盘和组合查询 |
| [yuling-bazi](plugins/yuling/skills/yuling-bazi/SKILL.md) | 临时排盘、八字本命、大运、流年、流月及流日 |
| [yuling-ziwei](plugins/yuling/skills/yuling-ziwei/SKILL.md) | 紫微本命、四化与运限 |
| [yuling-almanac](plugins/yuling/skills/yuling-almanac/SKILL.md) | 单日黄历、时辰和月历 |
| [yuling-qimen](plugins/yuling/skills/yuling-qimen/SKILL.md) | 按当前或指定的当地时间起时家拆补局 |

## 更新与排查

通过 Git 安装的用户可执行以下命令。使用本地发行包时，请先用新版替换原市场目录，再执行第二条命令。

```sh
codex plugin marketplace upgrade yuling
codex plugin add yuling@yuling
```

用 `codex plugin list` 查看安装状态。若工具未出现，请重新加载插件或新建会话。若能看到工具但无法读取命盘，请检查当前连接以及授权时选中的档案。

## 其他客户端

WorkBuddy、豆包工作、Kimi、ChatGPT 等助手可按发行版文末的平台说明添加远程连接。云端回调须由服务方预先登记。不同版本、地区及工作区权限可能限制接入。请从宿主发起 OAuth 授权，切勿复制登录凭据。

## 隐私与撤销

四柱和运限可能透露出生信息。出生年份、年龄及精确交运时间需要额外勾选授权。临时盘引用 15 分钟后失效。可在与灵官网的「管理授权」弹窗中撤销授权，已交付给助手的内容需在对应客户端管理。

## 各平台安装指令

选择所用助手，复制对应内容。若助手不能修改设置，请按指令手动连接。云端回调需要服务方提前登记。

### Codex · GitHub 插件

安装前检查是否已连接同一服务。若已连接，直接验证即可。 [平台说明](https://developers.openai.com/codex/mcp/)

```text
帮我安装与灵 Plugin，让我能在 Codex 里用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

1. 添加与灵插件目录，执行
codex plugin marketplace add https://github.com/jiulongyuanqing/yuling_marketplace.git --ref main

2. 安装与灵插件，执行
codex plugin add yuling@yuling

3. 检查与灵连接，已授权就直接复用。需要登录时，请通过插件的 MCP 连接自动打开与灵授权页。无法自动打开时，告诉我在哪里点击连接。插件未加载时提醒我新建任务。

已有连接请勿重复添加。请勿索取密码、验证码、令牌或回调链接。
授权后请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### WorkBuddy · 自定义连接器

需要当前版本支持自定义服务的 OAuth。只有密钥输入框时请停止，勿粘贴令牌。 [平台说明](https://www.workbuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Connector)

```text
帮我在 WorkBuddy 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
打开「专家·技能·连接器」中的「连接器」，选择「自定义连接器」，添加远程 MCP 服务，传输选 streamableHttp。保存后点击连接。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "type": "streamableHttp",
      "url": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### 豆包工作 · 自定义连接器

需开放自定义连接器和 OAuth 的工作版。普通豆包的插件商店需另行发布，无法通过聊天直接安装。 [平台说明](https://open.doubao.com/document/plugin-docs-center/02-mcp/01-mcp-server/configuration-and-examples)

```text
帮我在 豆包工作 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
进入「插件·技能」→「添加」→「新建自定义连接器」，填写远程 MCP 地址。若支持 OAuth，选择浏览器授权并连接。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Kimi · 自定义插件

入口依账号和版本开放。如果没有 OAuth 选项，请先确认当前版本是否支持自定义授权。 [平台说明](https://www.kimi.com/resources/mcp-client)

```text
帮我在 Kimi 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Kimi Web 或 Kimi Work 的插件页创建自定义插件，选择从现有 MCP 服务连接，填写地址，选择 OAuth 并启用。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### ChatGPT · 自定义 MCP

需要账号及工作区允许添加自定义 MCP。旧版入口在设置的 Apps 中。风险提示和网页授权需本人确认。 [平台说明](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt)

```text
帮我在 ChatGPT 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在网页端 Plugins → ＋ → Add custom MCP server 输入地址，认证选 OAuth，若可选则使用动态注册。核对风险提示后创建插件并扫描工具。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Claude Code · 远程 MCP

以上设置对当前用户生效。若只想在当前项目使用，请将 user 改为 local。 [平台说明](https://code.claude.com/docs/en/mcp)

```text
帮我在 Claude Code 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

在终端执行下列命令。
claude mcp add --transport http --scope user yuling https://mcp.yuling999.com/mcp
回到 Claude Code 输入 /mcp，选择 yuling 并授权。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Gemini · 待接通

与灵正在准备 Gemini 的授权回调。Google 目前仅向美国境内年满 18 岁、开启历史记录的个人账号开放此功能，首次连接需使用英文网页版。 [平台说明](https://support.google.com/gemini/answer/17209137?hl=en)

```text
帮我在 Gemini 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
请先确认账号有 Custom apps 入口。连接开放后，在 Gemini 英文网页端进入 Settings → Connected Apps → Custom apps，填写服务地址，点击 Next 并按提示授权。若提示回调未登记，请停止并等待接入开放。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Antigravity · 远程 MCP

也可在 mcp_config.json 中使用 serverUrl 配置远程服务。无需填写密钥或额外请求头。 [平台说明](https://antigravity.google/docs/mcp/)

```text
帮我在 Antigravity 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Antigravity 的 Plugins → Installed → MCP Servers 中选择 Add MCP Server → + Custom。输入服务地址，点击 Continue。名称填 yuling，OAuth client 保持 Automatic，点击 Add。选择 Authenticate，在与灵网页确认授权。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "serverUrl": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### Kimi Code · 远程 MCP

适用于提供 /mcp-config 的版本。手动配置时请合并到已有 mcpServers。 [平台说明](https://moonshotai.github.io/kimi-code/en/customization/mcp.html)

```text
帮我在 Kimi Code 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Kimi Code 中输入 /mcp-config，添加远程 HTTP 服务。再输入 /mcp-config login yuling，完成后输入 /mcp 查看连接。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "url": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### CodeBuddy · 远程 MCP

安装后可能需要手动发起连接。请保留文件中的其他服务。 [平台说明](https://www.codebuddy.cn/docs/ide/User-guide/MCP)

```text
帮我在 CodeBuddy 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 CodeBuddy IDE 的 MCP 设置中添加 HTTP 服务，或将配置合并到 ~/.codebuddy/mcp.json 的 mcpServers。出现「需要认证」后点击「连接」。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "url": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### Cursor · 远程 MCP

需支持 HTTP 和浏览器 OAuth 的版本。若出现旧版专有回调，请先升级客户端。 [平台说明](https://cursor.com/docs/context/mcp)

```text
帮我在 Cursor 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Cursor 的 Tools & MCP 设置中添加远程服务，或将配置合并到 ~/.cursor/mcp.json。启用 yuling，点击 Connect。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "url": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### Qwen Code · 远程 MCP

本地默认使用 7777 端口。远程开发机需另行配置可达的回调地址。 [平台说明](https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/)

```text
帮我在 Qwen Code 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Qwen Code 的 settings.json 中将 yuling 合并到 mcpServers，使用 httpUrl 设置地址，并启用 oauth.enabled。重新加载会话，按 /mcp 提示授权。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

```json
{
  "mcpServers": {
    "yuling": {
      "oauth": {
        "enabled": true
      },
      "httpUrl": "https://mcp.yuling999.com/mcp"
    }
  }
}
```

### OpenClaw · 远程 MCP

需要管理员权限。网关部署在远端时应先由管理员登记公网回调地址。 [平台说明](https://docs.openclaw.ai/tools/mcp)

```text
帮我在 OpenClaw 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 Control UI 的 Settings → MCP 添加 Streamable HTTP 服务，认证设置为 oauth，选择 Sign in。完成后运行 openclaw mcp doctor yuling --probe。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Hermes · 远程 MCP

如已配置连接，可使用 hermes mcp login yuling 重新授权。 [平台说明](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/reference/cli-commands.md)

```text
帮我在 Hermes 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

执行以下命令并完成网页授权。
hermes mcp add yuling --url https://mcp.yuling999.com/mcp --auth oauth
再运行 hermes mcp test yuling 检查工具。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### TRAE Work · 尝试接入

自定义服务的 OAuth 能力待平台验证。只有静态请求头或 SSE 入口时请停止。 [平台说明](https://docs.trae.cn/work_mcp-overview)

```text
帮我在 TRAE Work 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
在 MCP 管理页检查是否能添加远程 HTTP 服务。仅当支持 OAuth 和 PKCE 时，填写地址、保存并授权。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### Qoder · 待平台发布

独立连接器需服务方先配置回调、完成联调并发布。当前未确认上架。 [平台说明](https://docs.qoder.com/developers/connectors/oauth)

```text
帮我在 Qoder 里连接与灵 Remote MCP。我想用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
检查连接器列表中是否已有与灵。若已发布，选择连接并通过 OAuth 授权。若未发布且无自定义 OAuth 入口，请告知我暂不可用。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

### 其他助手 · 尝试接入

仅支持本地 stdio、旧 SSE 或固定密钥的工具暂时无法接入。请勿向聊天发送凭据。 [平台说明](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization)

```text
帮我连接与灵 Remote MCP。我想在这里用生辰和出生城市临时排盘，或查看已授权的八字和紫微命盘，查黄历、起奇门局。之后请你结合盘面分析我的运势。

服务名称为 yuling，连接地址为 https://mcp.yuling999.com/mcp
先确认支持 Streamable HTTP、OAuth 动态注册与 PKCE S256，再在 MCP 管理中添加远程服务，保存后发起授权。

请复用已有连接。需要登录时，请从助手自动打开与灵授权页。如果无法代为操作，请告诉我在哪里点击连接。请勿索取密码、验证码、令牌或回调链接。
授权后，请确认工具列表中有 get_almanac 和 calculate_bazi，再告诉我可以开始了。暂时不用读取我的档案。如果无法连接，请说明原因。

我提供生辰时，请用 calculate_bazi 临时排盘，出生城市填 birth_place。地名有歧义时先用 resolve_birth_place 查询候选并让我确认。多人分别排盘，追问沿用各自的引用，不读取默认档案。遇到限流请告诉我恢复时间，不要自动重试。 看到 Authentication complete 后提醒我返回助手。遇到 403 请保留连接，不要重复登录。
```

## 连接后试一试

临时排盘可不选档案。请按需替换示例资料。

> 请用与灵按这组示例临时排盘，男，公历 1992 年 9 月 18 日 13:30，出生于北京市朝阳区，使用真太阳时。按上海时区查询，结合八字和紫微分析事业，不读取已有档案。

已授权命盘时，可以问“请用与灵查看我已授权的八字和紫微命盘，结合大运和流年，帮我分析今年的事业运势。”

未选择档案时，也可以问“帮我查查今天上海的黄历，有哪些宜忌？”
