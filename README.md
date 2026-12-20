<div align="center">

# 妙手（Miaoshou）

<p>
  把电子文字直接“写”到真实纸张上的离线手写工具，支持网页版和 Android 手机端。
</p>

<p>
  <a href="https://miaoshou.1836340431.workers.dev/"><img src="https://img.shields.io/badge/%E7%BD%91%E9%A1%B5%E7%89%88-%E7%9B%B4%E6%8E%A5%E6%89%93%E5%BC%80-18181b?style=for-the-badge" alt="打开网页版" /></a>
  <a href="https://github.com/wyne888/miaoshou/releases/download/v1.1.0/Miaoshou-v1.1.0.apk"><img src="https://img.shields.io/badge/Android-%E4%B8%8B%E8%BD%BD_v1.1.0_APK-2e7d32?style=for-the-badge&logo=android&logoColor=white" alt="下载 Android APK" /></a>
</p>

</div>

---

## 能做什么

- **实拍纸张直接写**：拍一张横线本、作文格纸、申论答题卡、信纸，或者导入扫描 PDF，软件会自动拉平纸面并识别行线和格子，让字落在正确位置。
- **多种笔迹与纸面效果**：内置 5 种常用笔（黑色中性笔、蓝黑钢笔、蓝色圆珠笔、2B 铅笔、红笔）和 7 款手写字体，也可以导入自己的字体文件（`.ttf` / `.otf` / `.woff2`），还能调节纸墨融合度、光影和偶发涂改。
- **直接导入长文并自动分页**：粘贴文字或导入 `TXT`、`Markdown`、`Word（.docx）`、`PDF`，字数多会自动分多页排版，导出高清 PNG 图片或 PDF。
- **全部在本地完成，不上传文件**：无论是网页版还是 Android App，你的照片和正文都只留在自己设备里；Android 版安装后断网也能正常使用。

---

## 效果预览

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/01-cover.png" alt="妙手成品效果总览" width="100%" /><br/>
      <sub>成品手写效果</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/02-ink-studio.png" alt="5 种笔迹质感" width="100%" /><br/>
      <sub>5 种常用笔与笔迹质感</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/03-paper-types.png" alt="多种纸型适配" width="100%" /><br/>
      <sub>横线本、作文格、申论卡与竖排信纸</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/04-tuning-lighting.png" alt="纸墨与光影调节" width="100%" /><br/>
      <sub>纸墨融合与纸面光影微调</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/05-workflow.png" alt="三步完成手写稿" width="100%" /><br/>
      <sub>选纸、填字、导出三步完成</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/06-overview.png" alt="工作台界面" width="100%" /><br/>
      <sub>工作台主界面</sub>
    </td>
  </tr>
</table>

---

## 开始使用

| 平台 | 下载 / 入口 | 适合场景 |
| :--- | :--- | :--- |
| **网页版** | **[打开网页工作台 →](https://miaoshou.1836340431.workers.dev/)** | 电脑或平板浏览器直接用，免安装，适合整理长文 |
| **Android App** | **[下载 Miaoshou-v1.1.0.apk →](https://github.com/wyne888/miaoshou/releases/download/v1.1.0/Miaoshou-v1.1.0.apk)** | Android 8.0 及以上，内置离线字体与示例纸，适合手机随拍随写 |
| **历史版本** | **[查看全部 Releases →](https://github.com/wyne888/miaoshou/releases)** | 查看更新记录与旧版安装包 |

### 基本步骤

1. **选纸**：选一张内置纸样，或直接拍照、从相册选图、拖入扫描 PDF。
2. **填正文**：粘贴文字，或点「导入文档」读取 `TXT` / `Markdown` / `Word` / `PDF`。
3. **调样式并导出**：选笔具、字体和光影，点右上角「导出」，保存为 PNG 图片或 PDF（Android 端会保存到相册 `Pictures/妙手`，也可直接分享）。

> Android 安装时如果系统提示“未知来源应用”，在弹窗里允许当前浏览器或文件管理器安装即可。

### 排版小技巧

- **标题居中**：行首加 `^^`（如 `^^读书笔记`），该行自动居中。
- **落款右对齐**：行首加 `>>`（如 `>>2026年12月2日`），该行自动靠右。
- **常用操作**：网页版支持 `Ctrl + Z` 撤销、`←` / `→` 翻页；按住「原纸」可对比原图，点「重绘」可换一批自然笔迹。

---

## 贡献者

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/wyne888">
        <img src="https://avatars.githubusercontent.com/u/214580691?v=4" width="64" height="64" alt="wyne888" /><br/>
        <sub><b>TAMATO_X (@wyne888)</b></sub>
      </a><br/>
      <sub>产品创意与设计</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/gemini-code-assist">
        <img src="https://avatars.githubusercontent.com/u/200291788?v=4" width="64" height="64" alt="Gemini" /><br/>
        <sub><b>Gemini</b></sub>
      </a><br/>
      <sub>开发与视觉协作</sub>
    </td>
  </tr>
</table>

---

## 反馈问题

遇到机型兼容、排版异常或有新功能建议，欢迎在 **[Issues](https://github.com/wyne888/miaoshou/issues)** 里留言。
