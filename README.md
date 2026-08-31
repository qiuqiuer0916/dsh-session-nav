# dsh-session-nav

钢琴键风格的**会话内**导航条 —— 为 DeepSeek Harness Web GUI 的单个会话提供多轮对话导航：
每根键锚定一条用户消息，悬停显示该轮「用户消息 + 模型回复」预览，点击平滑跳转到对应消息。
基于 DSH 官方双面插件机制（host + browser half），不侵入 DSH 源码。

> 效果：一根键 = 一条用户问题；悬停键变长变色并弹出该轮预览；点击自动翻页历史并精确定位。
> 参考：[KeLearns/dsh-navigation-bar](https://github.com/KeLearns/dsh-navigation-bar)（视觉规格与交互对齐，代码独立重写）。

## 功能

- **会话内导航**：一根键 = 一条用户消息（含 agent 运行中发送的 steering 消息），按时间正序；
  模型回复不单独占键，并入对应轮次的预览。
- **全量历史**：导航键数据来自 host 端按需读取的**完整会话日志**（`sessionPersistence.readFrom`），
  而非浏览器已加载的窗口 —— 长会话（上百轮）也能一屏看到全部用户问题；
  与实时快照合并时按消息 UUID 去重，不会出现重复键。
- **视觉规格**：键簇固定 10px 键距、2px 键高、6px 最短长、26px 悬停长（≈4.3×），
  在消息区内**垂直居中**；配色浅色 `#D2D3D3` / `#767779` / `#1A1C1F`，
  深色 `#454545` / `#A3A3A3` / `#FFFFFF`。
- **悬停阶梯**：悬停键变长变色，上下相邻 3 级阶梯（20 / 14 / 10px，≈77% / 54% / 38%），
  第 4 邻恢复最短，首/尾键悬停时阶梯自然单侧裁剪。
- **悬停气泡**：用户消息单行省略 + 对应模型回复最多 3 行（宽度模型 JS 截断 +
  `-webkit-line-clamp` 双保险，超出以 … 省略）；气泡与键垂直居中对齐；
  顶部带「第 N 轮」轮次徽标（v0.1.8+），长会话定位更直观。
- **当前位高亮**：非悬停时当前查看内容对应的键**仅变色**（长度不变），随滚动实时联动。
- **点击跳转**：目标消息已在加载窗口内时平滑滚动直达；在窗口外（虚拟列表未加载）时
  自动循环调用官方分页接口（与「加载更早」按钮同一通道）拉取历史，直到目标行渲染后
  精确定位到视口顶部。
- **深浅色主题自适应**（`data-ds-dark-theme` + prefers-color-scheme 兜底）。
- **自动隐藏官方回合导航**（v0.1.5+）：安装本插件即自动隐藏 DSH 官方「紧凑回合导航」
  （右侧竖排「跳转到第 N 轮」按钮），钢琴键导航是它的同位替代，避免双导航并存。
- **仅对话视图显示**（v0.1.5+）：钢琴键只在「对话」Tab 渲染，切到轨迹 / Agent 调度 /
  记忆系统等视图时自动隐藏，不干扰其他面板。

## 兼容性

- **适配 DSH 0.1.2+**（v0.1.11+）：0.1.2 重构了会话快照结构（`session.getSnapshot()`
  不再包含 `navigation` 投影），本插件已改用官方 `uiConversation` 服务的 chat 完整
  快照（`viewStore.get('chat')`）取回复文本，与官方「紧凑回合导航」同源；
  历史轮次回复由 host 端从磁盘日志提取，全量轮次均可预览。
- 0.1.2 之前版本：同样可用（自动回退旧快照路径）。

## 安装

### 方式一：从 GitHub Release 下载（推荐，无需 npm）

1. 到 [Releases](https://github.com/qiuqiuer0916/dsh-session-nav/releases) 下载 `dsh-session-nav-<版本>.tgz` 并解压（或 `git clone` 本仓库）
2. 把目录复制到 DSH 桌面版的插件目录：
   - Windows：`C:\Users\<你>\.dsh\profiles\desktop\node_modules\@qiuqiuer0916\dsh-session-nav`
   - macOS / Linux：`~/.dsh/profiles/desktop/node_modules/@qiuqiuer0916/dsh-session-nav`
   - （`dsh web` 用户把路径中的 `desktop` 换成 `web`；目录名需与 `package.json` 的 `name` 一致）
3. 编辑同 profile 目录下的 `package.json`：
   - `dependencies` 加 `"@qiuqiuer0916/dsh-session-nav": "*"`
   - `dsh.profile.bundles` 数组加 `"@qiuqiuer0916/dsh-session-nav"`
4. **重启 DSH Desktop**（或重启 `dsh web` 实例）再刷新页面。

> 若使用 `@kiligzzz/dsh-session-nav` 旧包名，目录名与 bundles 条目请保持 `@kiligzzz/dsh-session-nav`（以包内 `package.json` 的 `name` 为准）。

### 方式二：npm 通道（npm 包发布后可用）

```bash
dsh plugin --profile web add @qiuqiuer0916/dsh-session-nav
```

### 方式三：本地开发（link 方式）

```bash
# 本地开发（link 方式；改 lib/client.js 后刷新页面即生效）
dsh plugin --profile web add link:<本目录>
```

注意：插件名单在实例启动时加载 —— 新装插件后需重启 `dsh web` 实例再刷新页面。

## 卸载

从 profile `package.json` 的 `dsh.profile.bundles` 数组删掉本插件条目（可再删 `dependencies` 条目与包目录），重启 DSH。

## 结构

| 文件 | 说明 |
| --- | --- |
| `index.js` | host 半端：读取会话全量日志并暴露同源路由 `/_dsh/session-nav/questions` |
| `lib/client.js` | browser 半端（手写 bundle，无构建步骤；`window.__ModuleLoader__.load`） |
| `cordis.patch.yml` | bundle patch：把插件行插入 web profile 名单 |
| `package.json` | `dsh.bundle.patch` + `dsh.client`（platform web）声明 |

数据来源（全部官方 API）：
- `ctx.uiConversation.binding(currentId).viewStore.get('chat')` → chat 完整快照
  （含 `navigation`，0.1.2+；`useSyncExternalStore` 实时订阅）
- `ctx.sessions.binding(currentId).session` → `ConversationSnapshot`
  （0.1.2 前 / 无 uiConversation 时回退）
- `ctx.sessionPersistence.readFrom(sessionId, 0)` → 全量会话日志（host 端）
- DOM 锚点：滚动容器 `[data-conversation-scroll]`，消息行 `[data-chat-anchor-key]`
- 分页：`session.loadOlder()`（与官方「加载更早」按钮同一通道）

## 性能

事件驱动几何跟踪：scroll capture / resize / 惰性附加的 scrollport ResizeObserver →
rAF 合并重算；无常驻 MutationObserver、无定时器。锚点行走 `isConnected` 校验的缓存，
虚拟滚动回收重建不影响正确性。

## 开发

环境要求：Node.js >= 18。

```bash
pnpm install        # 开发依赖（vitest / eslint / prettier）
pnpm test           # 运行单元测试
pnpm lint           # eslint 检查
pnpm format         # prettier 格式化
```

> 本仓库暂未附带测试文件（`package.json` 的 test 脚本保留）；纯函数（文本提取、截断、
> 键身份、集群几何）集中在 `lib/shared.js`，host 与 browser 两端共用同一实现，便于补测。

结构说明：

- 纯函数（文本提取、截断、键身份、集群几何）放在 `lib/shared.js`，host 与 browser
  两端共用同一实现，测试只需覆盖一次。
- browser 半端是手写 bundle、无构建步骤：改 `lib/client.js` 刷新页面即可；host 端
  （`index.js`）改动需要重载插件。
- `window.__dssnNavDebug__` 暴露诊断信息（`entryCount`、`fullCount`、`stats`），
  便于 CDP 检查。

## License

[MIT](./LICENSE)
