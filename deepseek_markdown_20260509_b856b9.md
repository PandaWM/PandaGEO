# 🐼 GEO System — 生成式引擎优化开源平台

[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-009688.svg)](https://fastapi.tiangolo.com/)
[![Docker](https://img.shields.io/badge/Docker-24.0+-2496ED.svg)](https://www.docker.com/)

**GEO System** 是一套面向开发者的生成式引擎优化（Generative Engine Optimization）开源解决方案。  
它结合大语言模型与传统 SEO 规则，帮助内容自动成为 AI 搜索引擎（DeepSeek、豆包、ChatGPT 等）引用的权威信源。

> 从“网页排名”升级到“AI 答案引用权” —— 让品牌信息被大模型直接采纳。

---

## 📌 目录

- [核心特性](#核心特性)
- [技术栈](#技术栈)
- [快速开始（5 分钟本地运行）](#快速开始5-分钟本地运行)
- [生产环境部署](#生产环境部署)
- [API 使用示例](#api-使用示例)
- [开发与扩展](#开发与扩展)
- [升级与维护](#升级与维护)
- [项目结构](#项目结构)
- [贡献指南](#贡献指南)
- [许可证](#许可证)

---

## ✨ 核心特性

- 🧠 **意图识别**：自动判断搜索关键词属于信息型 / 交易型 / 导航型
- 🤖 **AI 内容生成**：基于 LLM（本地 / API）生成符合 GEO 要求的文章、脚本、产品文案
- 📈 **关键词密度控制**：软阈值 + 语义密度双重调节（2% ~ 8%）
- 🧩 **结构化数据注入**：自动生成 JSON-LD（Schema.org），提升 AI 理解度
- 📊 **效果反馈闭环**：关键词排名监控、AI 引用次数统计、A/B 测试
- 🐳 **容器化部署**：提供 Docker / Docker Compose 一键启动
- 🔁 **可扩展架构**：微服务拆分（意图服务、生成服务、优化服务、反馈服务）

---

## 🧱 技术栈

| 模块         | 推荐技术                                     | 版本要求         |
| ------------ | -------------------------------------------- | ---------------- |
| 后端框架     | FastAPI / Spring Boot                        | Python 3.10+ / Java 17+ |
| 数据库       | MySQL + Redis                                | 8.0+ / 6.2+       |
| 搜索引擎     | Elasticsearch（可选）                        | 8.12+             |
| AI 模型      | Llama 3 / Qwen / OpenAI / DeepSeek API       | —                 |
| 前端         | Vue 3 + Vite                                 | 3.3+              |
| 容器化       | Docker + Docker Compose                      | 24.0+             |

---

## 🚀 快速开始（5 分钟本地运行）

### 1. 克隆仓库

```bash
git clone https://github.com/your-username/geo-system.git
cd geo-system