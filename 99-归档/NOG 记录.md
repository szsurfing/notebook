# NOG 记录

> NOG = Notebook On Github。本文是这套体系的配置与使用速查，2026-12-22 定稿。
> 与 `C:\0_disk3\DIYnotebook` 完全独立：那套是本地 Python 服务 + VPS 反向隧道，NOG 一概不参与。

## 一、定位与来源

起于 4D4Y 论坛《WorkBuddy几分钟就把Obsidian+Quartz部署到GitHub，变成了网站》一帖：Obsidian 本地写、GitHub 自动构建、网页随时看，典型的**数字花园**。

选它的理由不是免费，而是**全部使用常见、公开、主流工具**：Obsidian、GitHub、Quartz 都有海量用户与社区验证，不需要自己维护后端、不需要自有设备常开，可靠性远比自搓 + 自建隧道强。

## 二、架构

```
电脑 Obsidian 写 ─┐
                  ├→ push → GitHub 仓库（public, main）
手机 Obsidian 写 ─┘              │
                    push 触发 GitHub Actions 跑 Quartz
                                 ▼
                        GitHub Pages 静态网站
                                 │
              电脑 / 手机浏览器 ─┘ 看
```

**三个动作各走各的路：**

| 动作 | 走哪 | 说明 |
|---|---|---|
| 写 | 本地 Obsidian App | 电脑、手机都能写，离线可写 |
| 传 | Obsidian Git 插件 | 写前 `Pull`、写完 `Commit-and-sync`；pull 只为避免覆盖，**不为离线看** |
| 看 | 浏览器开发布网址 | 不 pull、不装 App、不依赖本地同步 |

## 三、关键地址与账号

| 项         | 值                                                                                                                            |
| --------- | ---------------------------------------------------------------------------------------------------------------------------- |
| 本地 vault  | `C:\0_disk3\NotebookOnGithub`（既是 vault 根也是 git 仓库根）                                                                          |
| GitHub 账号 | `szsurfing`                                                                                                                  |
| 仓库        | `https://github.com/szsurfing/notebook`（**public**，默认分支 `main`）                                                              |
| 发布网页      | `https://szsurfing.github.io/notebook`                                                                                       |
| 电脑提交署名    | `wy_win10 <**>`                                                                                                              |
| 手机提交署名    | `szsurfing`                                                                                                                  |
| 手机 PAT    | 名称 `**`，fine-grained，仅授权 `notebook` 单仓 + Contents 读写（Metadata 只读为 GitHub 强制附带），到期 2027-01-21；明文不记在此，存于手机 Obsidian 的 Secret 中 |

## 四、资源清单（全部公共免费，无自有 VPS / 隧道 / 域名参与）

| 组件 | 作用 | 性质 |
|---|---|---|
| Obsidian（电脑 + Android） | 编辑、分类 | 个人使用免费（闭源软件，但笔记是裸 `.md`） |
| Obsidian Git（作者 Vinzent） | pull / commit / push | 开源免费插件，市场里名字叫 **Git**，ID `obsidian-git`，版本 2.45.0 |
| GitHub 仓库 | 存储、备份、触发构建 | 免费 |
| GitHub Actions | 云端跑 Quartz，不占本机资源 | 免费额度 |
| Quartz | `.md` 编译成带目录树/双链/搜索的静态网页 | 开源免费（`quartz-community/action@v1`） |
| GitHub Pages | 托管静态网页 | 公开仓库免费 |

## 五、配置文件

| 文件 | 内容 |
|---|---|
| `quartz.config.yaml` | `extends: default`、`pageTitle: NOG`、`baseUrl: szsurfing.github.io/notebook`；`ignorePatterns` 排除 `private`、`templates`、`.obsidian`、`.github`、`README.md` |
| `.github/workflows/deploy.yml` | Quartz 官方单仓库 workflow：push 到 main 后构建并部署到 GitHub Pages |
| `.gitignore` | 忽略 `.obsidian/workspace.json`、`workspace-mobile.json`、`cache`、`plugins/*/data.json`、系统垃圾文件 |
| `.obsidian/community-plugins.json` | `["obsidian-git"]` |
| `.obsidian/plugins/obsidian-git/data.json` | 电脑端：`autoPullOnBoot: true`、`autoPullInterval: 30`、`autoSaveInterval: 30`、`pullBeforePush: true`、`disablePush: false`（即启动先 pull、每 30 分钟自动 pull + commit-and-sync） |

## 六、两端设置

**电脑（Windows）**
- Obsidian → Open folder as vault → 选 `C:\0_disk3\NotebookOnGithub`
- 装 Git 插件（市场搜 `Git`，作者 Vinzent）；目录已有 `.git`，系统 Git 凭据已通，不用另填 token
- 命令面板 `Ctrl+P`：`Pull`、`Commit-and-sync`

**手机（Android）**
- 装 Obsidian + 同款 Git 插件
- 由于仓库是 public，**clone 不用 token**；push 需要在插件设置页 `Identity` 分组填：
  - `Username on your Git server` → `szsurfing`
  - `Git server password or access token` → Create a new secret，粘贴 `**` 那串 PAT
  - `Repository author name` 可填 `wy_android` 便于区分
- `Push on commit-and-sync` 默认开启
- 命令面板：`Pull`、`Commit-and-sync`；Android 后台定时会被系统杀，以手动同步为主

## 七、使用纪律

1. **别同时改同一篇**：两端不并发写同一篇即可，几乎不会冲突；真撞上 Git 会停下并留冲突标记，不会静默覆盖。
2. **看一律开网页**：Obsidian 里是上次 pull 的版本，不是网页最新版；写前 pull 只是为下一次写做准备。
3. **看不到更新就强刷**：GitHub Pages 返回 `Cache-Control: max-age=600`（10 分钟缓存），`Ctrl+F5` 或网址后加 `?t=1` 绕过。
4. **空目录不显示在网页**：Quartz 只为含 `.md` 笔记的文件夹生成目录节点；只有 `.gitkeep` 的分类在 GitHub 上能看到，网页侧边栏不会出现，写了第一篇笔记后自动出现。
5. **隐私内容不进发布**：放 `private/` 目录或被 `ignorePatterns` 排除；`draft: true` 的笔记 Quartz 默认也不发布。
6. **分类结构**：`00-收件箱` 随手记 → 定期归类到 `01-工作` / `02-生活` / `03-技术` → 旧的进 `99-归档`。传统分门别类，不搞标签体系和复杂插件。

## 八、实测与踩坑（2026-12-22）

- **同步速度**：push → Actions 构建成功约 50 秒（Quartz 构建本身约 16 秒）→ 网页 1 分钟内更新。
- **GitHub Free 私有仓库不能直接开 Pages**：曾设计过「私有 `notebook` + 公开 `notebook-site` + PAT」的双仓库方案，后改为把 `notebook` 设为 public、单仓库 + 官方 Quartz workflow，不再需要第二个仓库和 PAT。
- **Pages 启用**：仓库 Settings → Pages → Source 选 **GitHub Actions**；不启用时 deploy 步骤失败、站点 404。
- **网页显示 RSS XML**：空库没有笔记时 Quartz 不生成 `index.html`，Pages 把 `index.xml` 当目录索引输出；补 `index.md` 并显式设 `baseUrl` 后解决。
- **插件名字**：官方社区目录里 `id: obsidian-git`，显示名是 **Git**，作者 Vinzent，不是 "Obsidian Git"。
- **编辑器自动回退**：那是 DIYnotebook 自搓前端的 bug，与 NOG 无关。

## 九、可选项（暂未启用）

- **网页口令**：Quartz v5 内置按页加密（encrypted pages），需要时可直接开，不用另写脚本；目前未配置。
- **手机端扩展**：iOS/安卓其他 Git 客户端（如 GitSync）仅在 Obsidian Git 反复不稳时才考虑。
