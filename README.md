<div align="center">

# 🎬 漫时光 Momentime · AI 人生放映厅

**用 AI 导演你的记忆 —— 一键把照片、日记生成漫画日记与「爽文短剧」**

[![Award](https://img.shields.io/badge/2026_抖音AI创变者计划-东莞站·视觉搜索赛道·三等奖-FF0050?style=for-the-badge&logo=tiktok&logoColor=white)](#-获奖)
[![Stack](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)](#-技术栈)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)](#-技术栈)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](#-技术栈)
[![LLM](https://img.shields.io/badge/多智能体-火山方舟-845EF7?style=flat)](#-技术架构)

<img src="docs/images/cover.png" width="640" alt="漫时光 Momentime 封面" />

</div>

---

## ✨ 一句话介绍

**漫时光 Momentime** 是一款面向 Z 世代的「AI 人生放映厅」：用户上传日常照片、日记或语音，系统自动识别人物、场景、情绪等元数据，沉淀为专属「人生档案库」；再由多智能体工作流一键生成**漫画/插画风格的日记**，并独创**「爽文剧场」**模式 —— 把平凡经历改写成逆袭、甜宠等爽文短剧，自动配音配乐，适配抖音一键发布。

---

## 🏆 获奖

> 🥉 **2026 抖音 AI 创变者计划 · 东莞站 · 视觉搜索赛道 · 三等奖**（2026.5.31）

---

## 🖼️ 产品海报

<div align="center">
<img src="docs/images/poster.jpg" width="420" alt="漫时光 Momentime 产品海报" />
</div>

---

## 🎯 我们解决什么问题

| 用户痛点 | 漫时光的解法 |
| --- | --- |
| 爱拍照记录生活，却懒得整理、写日记 | 上传即解析，**全自动**生成图文日记，零手动标注 |
| 想做创意内容，但不会剪辑、不会编剧 | LLM 自动写脚本、分镜，模型自动出图出片 |
| 想给恋爱 / 亲子 / 旅行 / 宠物做有仪式感的作品 | 时间线故事 + 多风格漫画，一键成片 |
| 喜欢短剧、逆袭故事，幻想自己当主角 | **爽文剧场**：把真实经历改写成戏剧化短剧 |

---

## 🌟 核心功能

### 1️⃣ 智能录入与解析
相册批量导入 / 实时拍摄 / 语音日记 / 文字粘贴，多模态输入。**VLM 视觉大模型**自动从每张照片提取人物（身份、表情、气质）、场景、物品、时间、活动等维度，输出结构化 JSON 存入个人知识图谱，人物关系自动关联。

### 2️⃣ 漫画日记 / 周记生成
12 种预设视觉风格（水彩手绘、日式漫画、美式复古、赛博朋克、绘本风…），支持「一日总结图 / 故事连环画 / 短视频」三种产出模式。

<div align="center">
<img src="docs/images/comic.png" width="680" alt="AI 生成的漫画日记成品" />
<br/><sub>▲ AI 根据真实记忆生成的漫画日记成品</sub>
</div>

### 3️⃣ 爽文剧场（核心爆点）
选定一段真实经历，套用「逆袭打脸 / 甜宠剧场 / 悬疑反转 / 都市奇幻」模板，LLM 将事实改编为戏剧化短剧脚本（含分镜、台词、心理活动），再通过**视频生成模型（wan2.7）**生成镜头，智能匹配 BGM 与配音。

### 4️⃣ 一键分享与社交裂变
输出 9:16 竖屏短视频或小红书排版图，无缝跳转抖音发布，内置「原始照片 vs 漫画/短剧」对比模式制造反差冲击。

<div align="center">
<img src="docs/images/screen-1.png" width="240" alt="界面截图1" />
<img src="docs/images/screen-2.png" width="240" alt="界面截图2" />
<img src="docs/images/screen-3.png" width="240" alt="界面截图3" />
</div>

---

## 🎥 Demo 演示

- 🎬 **漫剧生成展示**：[`docs/images/demo-comic-drama.mp4`](docs/images/demo-comic-drama.mp4)
- 📺 **完整路演视频**：_（上传 B 站 / YouTube 后在此替换链接）_

---

## 🏗️ 技术架构

基于**阿里云百炼（DashScope）通义系列模型**搭建多智能体工作流，LLM 作为调度中枢，按任务编排 VLM、文生图、视频生成、语音合成等模型协同出片。

```mermaid
flowchart TD
    A["📥 用户输入<br/>照片 / 日记 / 语音"] --> B["🔍 智能录入与解析<br/>Paraformer 语音转写 · Qwen-VL 图像理解"]
    B --> C[("🗂️ 个人记忆档案库<br/>结构化 JSON · 人物知识图谱")]
    C --> D{"🤖 多智能体工作流<br/>Qwen LLM 调度中枢"}
    D -->|图片类| E["🎨 漫画日记<br/>通义万相文生图 · 多种风格"]
    D -->|视频类| F["🎬 爽文短剧<br/>分镜脚本 → 视频生成 wan2.7<br/>→ Sambert TTS 配音 → 配乐合成"]
    E --> G["📲 一键发布抖音 / 小红书"]
    F --> G
```

---

## 🛠️ 技术栈

| 层 | 技术 |
| --- | --- |
| 后端框架 | FastAPI（异步） |
| 数据库 | PostgreSQL + asyncpg，SQLAlchemy 2.0（async ORM）、Redis |
| 前端 | Vue 3 + Vite |
| 模型平台 | 阿里云百炼（DashScope）· LLM 调度工作流 |
| 大语言模型 | 通义千问 Qwen（qwen-plus / turbo / max，按任务细分） |
| 视觉理解 | 通义千问 VL（qwen-vl-plus，元数据提取） |
| 图像生成 | 通义万相 Wanx（文生图） |
| 视频生成 | wan2.7（15s 短视频，720p/1080p、横竖屏） |
| 语音 | Sambert TTS 多音色合成 · Paraformer ASR 语音识别 |

---

## 📂 项目结构

```
heckson/
├── app/
│   ├── api/          # API 路由
│   ├── models/       # 数据库模型
│   ├── schemas/      # Pydantic 数据模式
│   ├── services/     # 业务逻辑（AI 服务集成）
│   ├── workflows/    # 智能体工作流编排
│   └── main.py
├── frontend/         # 前端代码
├── scripts/          # 数据库初始化等脚本
├── tests/            # 测试
└── docs/             # 文档（PRD、架构图）
```

---

## 🚀 本地运行

```bash
pip install -r requirements.txt      # 安装依赖
cp .env.example .env                  # 配置环境变量（自行填入各 AI API Key）
python scripts/init_db.py             # 初始化数据库
uvicorn app.main:app --reload         # 启动，访问 http://localhost:8000/docs
```

---

## 📌 关于开源范围

本仓库为**项目展示用途**。出于比赛知识产权保护，**核心提示词工程（Prompt）、内部设计文档与部分私密测试数据未公开**；其余产品文档、系统架构、接口与代码结构均已开放，便于了解项目全貌。如需进一步交流，欢迎联系作者。

---

## 👩‍💻 作者

**马靖怡 (Jingyi Ma)** · 中山大学通信工程硕士在读
GitHub [@Jingmo35](https://github.com/Jingmo35) ｜ 关注 Agent 开发与算法，热爱黑客松 🚀
