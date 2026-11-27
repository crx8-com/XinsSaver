# XinsSaver 后续迭代清单 (Roadmap)

本文档记录 v1.0 为保持轻量与快速过审而暂缓实现的进阶功能，以及上架与开源前的收尾事项，方便后续按实测反馈排期迭代。

---

## 一、v1.1 候选功能（按优先级排序）

### 1. Instagram DASH 音视频分离混流（P1）
* **背景**：Instagram 少数 1080p 高码率 Reels / 视频采用 DASH 音视频分离流（`video_dash_manifest`），若 `video_versions` 无合并直链，下载的视频可能缺声音或清晰度略低。
* **实现参考**：`references/Instagram-Downloader`（MIT 协议）的 `src/js/muxer/dash.js` + `lib/mp4box/` 端侧混流方案，按需懒加载，避免影响首屏体积。

### 2. 多图轮播「单张下载」与「ZIP 打包」（P2）
* **背景**：v1.0 点击下载会按顺序保存整条轮播的全部媒体到平台子目录；当轮播有 10 张图而用户只想要其中 1 张、或希望整体归档为一个压缩包时，可增加交互选择。
* **思路**：悬浮/长按按钮弹出轻量菜单（仅存当前页 / 全部保存 / 打包 ZIP），ZIP 可引入轻量无依赖打包库。

### 3. Instagram Stories 批量保存全部（P2）
* **背景**：v1.0 点击「保存 Story」保存当前正在查看的这一条；后续可增加「保存该用户今日全部 Stories / 整组 Highlights」选项。

### 4. X 平台 `Copy link` / `Post video` 源推文核验（P2）
* **背景**：v1.0 直接基于当前 DOM 推文拼接 `/video/1` 链接；对于少数嵌套转发/引用他人视频的推文，可参考 `xSave` 在点击时先通过 FxTwitter 解析真实源推文的 `author` 与 `statusId`。

### 5. 自定义命名模板与历史重置（P2）
* **思路**：在 Popup 增加轻量设置项：
  * 自定义文件名模板（如 `{platform}_{date}_{author}_{id}`）；
  * 是否按平台自动建子目录开关；
  * 一键清空本地已下载记录（`downloadedIds`）。

---

## 二、上架与转开源收尾 Checklist

- [ ] **打包清理**：上传 Chrome Web Store / Edge Add-ons 前，排除 `logo-design/concepts/` 临时草图，仅保留运行所需源码与 `assets/` 图标。
- [ ] **填入评价链接**：上架通过后，将真实商店评价 URL 填入 `common/ui-button.js` 顶部的 `STORE_REVIEW_URL`，自动激活「满 10 次下载温和好评引导」。
- [ ] **多语言扩展**：按需补齐 `ja`、`zh_TW`、`es` 等高转化出海语种的 `_locales` 与 `Store-Listing.md` 文案。
- [x] **双仓库冷启动**：公开仓 `crx8-com/XinsSaver`（接 Issues / 攒 Star）+ 私有源码仓 `crx8-com/XinsSaver-private`（GPL-3.0）。

---

## 三、后期「私有仓无缝合并到公开仓」转开源操作手册

当前采用双仓库模式：
* 公开仓（主页 & Issues）：`https://github.com/crx8-com/XinsSaver`
* 私有仓（完整源码）：`https://github.com/crx8-com/XinsSaver-private`

当用户量达标、准备正式开源时，只需在本地 `xins-downloader/` 源码目录下执行以下 **4 步**（**100% 保留公开仓所有 Star、Issues、Discussions 与网址**）：

```bash
# 1. 添加公开仓库为第二个远程源（命名为 public）
git remote add public https://github.com/crx8-com/XinsSaver.git

# 2. 拉取公开仓的 Issue 模板等文件（保留公开仓的 .github/ISSUE_TEMPLATE）
git fetch public main
git merge public/main --allow-unrelated-histories -m "chore: 合并公开仓库配置准备正式开源"
# （若 README.md 或 ROADMAP.md 有冲突，保留本地最新版后 git add . && git commit）

# 3. 将完整源码推送到公开仓的 main 分支
git push public main

# 4. 将本地默认 origin 切换为公开仓，并归档或删除旧私有仓
git remote remove origin
git remote rename public origin
# 确认公开仓代码无误后，归档旧私有仓（安全起见先 archive，不急着 delete）：
gh repo archive crx8-com/XinsSaver-private --yes
```

> **提示**：执行前请确认 `git status` 干净且没有任何 `.env` 或临时文件；推送后即可在公开仓打一个 `v1.x.0` Release 并附上商店包，同步在 X / Threads / Reddit 宣布正式开源。
