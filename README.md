# NOG — Notebook On Github

本地 Obsidian 写，GitHub 私有仓库存，push 后自动构建发布成网页；看一律走网页。

## 三个动作

- **写**：电脑 / 手机 Obsidian，本地 `.md`，离线也能写
- **传**：Obsidian Git 插件，写前 pull、写完 push（pull 只为避免覆盖，不是为了看）
- **看**：浏览器打开发布网址，不 pull、不依赖本地同步

## 分类

`00-收件箱` 随手记，定期归类到 `01-工作` / `02-生活` / `03-技术`，旧的进 `99-归档`。

## 发布规则

- `private/` 目录不发布，只留在本地和私有仓库
- `draft: true` 的笔记不发布（Quartz 默认过滤）
- 主页标题、排除规则见 `quartz.config.yaml`
