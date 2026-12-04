<div align="center">

```text
┌────┐
│ ~~ │
│ ~/ │
└────┘
```

# 妙手 · Miaoshou

**宛如亲笔，告别手抄 — 100% 本地离线拟真手写工具**

[![在线网页版](https://img.shields.io/badge/Web-立即打开在线工作台-18181b?style=for-the-badge&logo=cloudflare&logoColor=white)](https://miaoshou.1836340431.workers.dev/)
[![Android APK](https://img.shields.io/badge/Android-下载_v1.0.1_APK-2e7d32?style=for-the-badge&logo=android&logoColor=white)](https://github.com/wyne888/miaoshou/releases/latest/download/Miaoshou-v1.0.1.apk)
[![100% 离线](https://img.shields.io/badge/100%25_本地离线-隐私零上传-6b5b7b?style=for-the-badge)](#隐私与离线说明)

<br/>

随手拍一张横线本、作文格纸、空白信纸、申论答题卡或导入 PDF 扫描件，<br/>
内置本地 AI 模型自动识别纸张边缘与曲面透视，结合物理纸墨融合算法，<br/>
将任意电子稿自然“写”在真实纸面上——自带轻重起伏、纸纹浸墨与自然光影。

</div>

---

## 立即获取

| 平台 | 入口 / 安装包 | 特点与适用场景 |
| :--- | :--- | :--- |
| **在线网页版** | **[打开妙手网页工作台 →](https://miaoshou.1836340431.workers.dev/)** | 电脑 / 平板浏览器打开即用，免安装；本地 WASM 推理，照片与正文不上传任何服务器 |
| **Android 离线 App** | **[下载 Miaoshou-v1.0.1.apk →](https://github.com/wyne888/miaoshou/releases/latest/download/Miaoshou-v1.0.1.apk)** | Android 8.0+；内置完整离线 AI 模型、7 款精选手写字体与 8 张示例纸张，**装完断网可用** |
| **历史版本** | **[查看全部 Releases →](https://github.com/wyne888/miaoshou/releases)** | 获取各版本更新日志与历史安装包 |

---

## 视觉预览

> 点击任意海报可查看 2× Retina 原图

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/01-cover.png" alt="妙手 · 封面总览" width="100%" /><br/>
      <sub><b>01 · 品牌总览</b> — 宛如亲笔，3 秒解放双手</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/02-ink-studio.png" alt="妙手 · 界面展示与物理字墨" width="100%" /><br/>
      <sub><b>02 · 物理字墨</b> — 5 款真实笔具与自然笔触质感</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/03-paper-types.png" alt="妙手 · 多纸型适配" width="100%" /><br/>
      <sub><b>03 · 多纸型自适应</b> — 横线、作文格、申论卡、竖排信纸</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/04-tuning-lighting.png" alt="妙手 · 精调刻度尺与纸面光影" width="100%" /><br/>
      <sub><b>04 · 阻尼调教尺与光影</b> — 纸墨融合、柔光/侧光、细节微调</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/posters/05-workflow.png" alt="妙手 · 三步极速成稿" width="100%" /><br/>
      <sub><b>05 · 三步成稿</b> — 选纸 ➔ 填字 ➔ 一键出图</sub>
    </td>
    <td align="center" width="50%">
      <img src="./assets/posters/06-overview.png" alt="妙手 · 全界面全景概览" width="100%" /><br/>
      <sub><b>06 · 全界面概览</b> — 极简无干扰的纯本地离线工作流</sub>
    </td>
  </tr>
</table>

---

## 快速开始

只需要三步，即可把电子文本自然地“写”在真实纸张上：

```text
  [01] 选一张纸            ──▶        [02] 填入正文           ──▶        [03] 微调出图
  实拍 / 相册 / PDF / 内置            粘贴或导入 Word/PDF               选笔具调光影 · 导出 PNG/PDF
```

### 方式一：在线网页版（推荐电脑端长文排版）

1. **打开工作台**：在 Chrome / Edge / Safari 中访问 **[妙手在线工作台](https://miaoshou.1836340431.workers.dev/)**。
2. **准备纸张**：在右侧「纸字」面板选择内置纸张，或直接**把实拍纸张照片 / PDF 扫描件拖入画布**，本地 AI 会自动展平纸面并识别行线与格子。
3. **导入正文**：切换到「正文」面板直接粘贴文本，或点击「导入文档」一键读取 `TXT` / `Markdown` / `Word (.docx)` / `PDF`（长文会自动多页分页）。
4. **选择笔具与精调**：
   - 底部悬浮栏一键切换 **5 款真实笔具**（黑色中性笔、蓝黑钢笔、蓝色圆珠笔、2B 铅笔、红笔批注）与书写风格。
   - 打开「调教」面板，用阻尼刻度尺微调 **纸墨融合 / 排版自然 / 笔迹松紧**，或点击「精调」微调字号、倾角、起伏与偶发划改。
5. **无损导出**：点击右上角「导出」，选择当前页或全部页面，保存原图分辨率高清 PNG 或打印 / 存为多页 PDF。

> [!TIP]
> **排版进阶小技巧**
> - **居中标题**：在任意一行开头加上 `^^`（例如 `^^读书笔记`），该行将自动居中排版。
> - **右对齐落款**：在行首加上 `>>`（例如 `>>2026年12月2日`），自动右对齐成书信落款格式。
> - **快捷操作**：`Ctrl + Z` 撤销上一步、`←` / `→` 快速翻页、按住底部「原纸」按钮可实时对比原图，点「重绘」即可随机换一批自然笔迹。

---

### 方式二：Android 离线 App（推荐手机随拍随写）

1. **下载安装包**：点击下载最新 **[Miaoshou-v1.0.1.apk](https://github.com/wyne888/miaoshou/releases/latest/download/Miaoshou-v1.0.1.apk)**。
2. **允许安装**：下载完成后点击 APK 安装；如系统提示“未知来源应用”，在系统弹窗中允许当前浏览器或文件管理器安装即可。
3. **三步成稿**：
   - 打开「妙手」，点击 **「拍照开写」** 直达系统相机拍一张纸，或选择 **「相册选图 / 导入 PDF / 内置纸样」**。
   - 在底部工具栏切到 **「正文」** 粘贴或导入文档，切到 **「字墨 / 调教」** 选择手写字体、笔具与光影质感。
   - 点击右上角 **「导出」**，一键保存到手机相册（`Pictures/妙手`）、直接微信/QQ 分享，或调用系统打印存为 PDF。

> [!NOTE]
> **隐私与离线说明**
> 妙手所有 AI 纸面展平推理、字体渲染与文档解析均在你的**本地设备**内完成。无论使用网页版还是 Android App，都不会向任何服务器上传你的照片、纸张或正文内容；Android App 安装后完全断网亦可正常使用。

---

## 核心特性一览

| 模块 | 能力说明 |
| :--- | :--- |
| **本地 AI 曲面展平** | 内置 `DocAligner` + `UVDoc` 离线推理模型，自动识别倾斜、卷曲实拍纸张的四角与网格，还原真实透视与光照 |
| **多纸型智能识别** | 自动识别横线纸、方格作文纸、申论答题卡、竖排书法纸与纯白扫描件，字迹精准落格贴线 |
| **物理笔具与字墨融合** | 5 款真笔质感 + 7 款精选手写字体（支持自定义导入 `.ttf/.otf/.woff2`），自带笔压轻重、字距微扰、偶发涂改与纸纹渗墨 |
| **全格式文档导入** | 正文支持 `TXT` / `Markdown` / `Word (.docx)` / `PDF` 离线解析；纸张支持实拍图与多页 PDF 扫描件高清渲染 |
| **多页自动分页导出** | 千字长文自动跨页排版，支持原图分辨率高清 PNG 批量导出、系统分享与多页 PDF 打印 |

---

## 贡献者 / Contributors

本项目由以下创作者共同打造：

<table>
  <tr>
    <td align="center" width="140">
      <a href="https://github.com/wyne888">
        <img src="https://avatars.githubusercontent.com/u/214580691?v=4" width="64" height="64" alt="wyne888" /><br/>
        <sub><b>TAMATO_X (@wyne888)</b></sub>
      </a><br/>
      <sub>产品创意 · 设计与主导</sub>
    </td>
    <td align="center" width="140">
      <a href="https://github.com/gemini-code-assist">
        <img src="https://avatars.githubusercontent.com/u/200291788?v=4" width="64" height="64" alt="Gemini" /><br/>
        <sub><b>Gemini</b></sub>
      </a><br/>
      <sub>AI 协同架构 · 编码与视觉</sub>
    </td>
  </tr>
</table>

---

## 反馈与建议

使用过程中如遇到机型适配问题、渲染异常或有新功能想法，欢迎随时提交 **[GitHub Issue](https://github.com/wyne888/miaoshou/issues)** 反馈。
