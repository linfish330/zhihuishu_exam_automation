# 智慧树考试自动化答题与课程知识库下载工具

![Python 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-1.40-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-F5A623?style=flat-square)

基于 Playwright、DeepSeek/通义千问大模型与语音转写 API 的智慧树平台学习与答题自动化工具。包含两个独立的脚本：一个负责批量下载课程视频并自动转写为本地 Markdown 知识库，另一个负责在考试时基于该本地知识库进行 RAG（检索增强生成）与大模型高准确度答题。

> 新增独立 V2 记忆层设计与实现见：[Agent V2 Memory 架构](readme/memory_architecture.md)。

---

## 功能特性

- **两个脚本独立运行**：视频下载转写工具 (`zhihuishu_video_downloader.py`) 与考试自动答题工具 (`zhihuishu_exam_automation.py`) 相互独立，各司其职。
- **全自动考试模式（Automode）**：开启后，答题脚本在登录成功后将自动寻找 `COURSE_NAME` 对应的“作业考试”页面，并自动遍历点击进入每一门未完成的考试进行答题、保存与提交，实现全流程闭环答题。
- **两路互补知识搜索机制**：
  1. **本地 RAG 检索**：自动递归匹配本地课程知识库与课件资料。
  2. **DeepSeek 网页搜索与抓取**：启用后，每道题会调用 DeepSeek Search 搜索，并抓取前几条网页；搜索摘要、网页正文和本地 RAG 结果一起作为答题参考。搜索失败时仍使用本地资料继续作答。
- **本地知识库自动生成**：下载课程视频后，自动将视频音频分离并使用语音识别 (ASR) 转写为 Markdown 格式的文稿。
- **多题型支持**：支持单选题、多选题、判断题，以及填空题与简答题（自动识别空格数量，AI 结构化返回并自动填入网页）。
- **免复制 OCR 识别**：使用支持图片输入的 `deepseek-flash` 对题干截图进行 OCR 识别。
- **智能人机接管**：登录或答题时若遇到滑块验证码，程序会自动暂停并提示用户手动完成，完成后程序自动继续。
- **提交行为可区分**：普通模式下，答题结束后只自动保存答案，并提示用户人工检查后自行决定是否提交；`AUTOMODE=true` 时，程序会在最后一题保存后尝试自动提交。

---

## 快速开始

> **运行环境要求**：Python 3.10+。如未安装，请前往 [Python 官网](https://www.python.org/downloads/) 下载安装。另外，转写功能依赖系统级 `ffmpeg`，请确保系统已安装 `ffmpeg` 并已将其添加至系统环境变量。

### 1. 克隆项目与安装依赖
```bash
# 1. 克隆项目
git clone https://github.com/linfish330/zhihuishu_exam_automation.git
cd zhihuishu_exam_automation

# 2. 安装依赖与浏览器内核
pip install -r requirements.txt
playwright install
```

### 2. 配置环境变量
复制 `.env.example` 为 `.env`：
```bash
cp .env.example .env
```
用编辑器打开 `.env` 文件，填入您的**智慧树账号密码**以及 **DeepSeek API 密钥（`DEEPSEEK_API_KEY`）**（可同时用于视频语音转写与考试自动答题；亦支持可选的 `QWEN_API_KEY` / `MIMO_API_KEY`）。

---

## 核心工作流：先下载知识库，后自动答题 💡

为了取得最佳的答题准确率，请务必遵循以下“**两步走**”的流程：

### 第一步：下载并转写课程视频，生成本地知识库
运行视频下载与转写脚本。它会自动模拟登录，进入您指定的课程，提取视频并在本地并发下载。下载完成后，它会自动调用语音转写 API（优先复用 `DEEPSEEK_API_KEY` 调用 DeepSeek ASR 接口 `/v1/tools/asr`，未配置时回退至 MiMo），将视频中的语音转写为 Markdown 格式的文稿，并保存在 `COURSE_MATERIALS_DIR/<课程名称>/` 中；未配置时使用项目内的 `reference_materials/<课程名称>/`。

```bash
# 运行视频下载与转写工具
python zhihuishu_video_downloader.py
```
> **提示**：转写完成后，原视频文件会被自动删除以节省本地磁盘空间，仅保留转写好的 `.md` 本地知识库。

### 第二步：运行答题脚本，基于知识库进行智能考试作答
启动考试自动化脚本。它会递归扫描 `REFERENCE_DIR`，并在配置 `COURSE_MATERIALS_DIR` 时一并扫描该共享课程库中的 Markdown 知识库；两者相同时只索引一次。`REFERENCE_DIR` 继续控制现有主要资料范围。

```bash
# 运行考试自动化答题脚本
python zhihuishu_exam_automation.py
```

---

## 配置说明

按需在 `.env` 中修改以下参数：

| 类别 | 变量 | 必填 | 说明 |
| --- | --- | --- | --- |
| **通用账号** | `ZHIHUISHU_USERNAME` | 是 | 智慧树登录手机号 |
| | `ZHIHUISHU_PASSWORD` | 是 | 智慧树登录密码 |
| **课程选择** | `COURSE_NAME` | 是 | 智慧树课程的完整名称；下载器和 `AUTOMODE` 均使用此值 |
| **视频下载器** | `DOWNLOAD_DIR` | 否 | 视频临时保存目录，默认 `./videos` |
| | `QUALITY` | 否 | 视频画质：`high`（高清原画）或 `low`（标清，默认） |
| | `CONCURRENT` | 否 | 视频并发下载数，默认 `3` |
| **语音转写** | `ASR_PROVIDER` | 否 | 语音识别提供方：`deepseek` 或 `mimo`；留空时优先复用 `DEEPSEEK_API_KEY` |
| | `MIMO_API_KEY` | 否 | 可选备选：[MiMo 语音转写 API 密钥](https://api.xiaomimimo.com/) |
| | `MIMO_BASE_URL` | 否 | MiMo 转写 API 地址，默认 `https://api.xiaomimimo.com/v1` |
| | `MIMO_MODEL` | 否 | MiMo 转写模型名称，默认 `mimo-v2.5-asr` |
| **考试答题** | `DEEPSEEK_API_KEY` | 是 | DeepSeek / OpenAI 兼容的大模型 API 密钥（向后兼容 `QWEN_API_KEY`） |
| | `DEEPSEEK_ENDPOINT` | 否 | 大模型 API 端点，默认 `https://api.deepseek.com/v1`（兼容 `QWEN_ENDPOINT`） |
| | `ANSWER_MODEL` | 否 | 答题大模型，当前可使用 `deepseek-flash` |
| | `OCR_MODEL` | 否 | 题目 OCR 视觉大模型，当前可使用 `deepseek-flash` |
| **参考检索** | `REFERENCE_DIR` | 否 | 参考资料/知识库总文件夹路径，默认为 `reference_materials` |
| | `COURSE_MATERIALS_DIR` | 否 | 下载器的知识库输出目录，也是可选的额外 RAG 来源；相对路径以本项目目录为基准，留空时下载到 `reference_materials` |
| | `REFERENCE_MODE` | 否 | 参考资料检索模式：`rag`（基于题干智能检索，推荐）、`full`（全部导入）、`none`（不导入） |
| | `REFERENCE_TOP_K` | 否 | RAG 检索返回的相关文档数量上限，默认 `3` |
| | `RAG_HIGH_MATCH_THRESHOLD` | 否 | RAG 高匹配分数阈值；达到阈值时优先依据课程资料，低于阈值时更重视权威网页来源，默认 `5.0` |
| | `DEEPSEEK_WEB_SEARCH_ENABLED` | 否 | 是否逐题调用 DeepSeek Search / Fetch，默认 `false` |
| | `DEEPSEEK_WEB_SEARCH_COUNT` | 否 | 每题搜索结果数量，默认 `5`，范围 `1–10` |
| | `DEEPSEEK_WEB_FETCH_TOP_K` | 否 | 每题抓取网页数量，默认 `2`，范围 `0–5`；设为 `0` 时只搜索 |
| **V2 Memory** | `MEMORY_ENABLED` | 否 | 是否启用 V2 记忆层，默认 `true`。当前为独立新版本能力，不影响现有脚本 |
| | `MEMORY_DB_PATH` | 否 | V2 SQLite 记忆库路径，默认 `./memory/zhihuishu_memory.sqlite3` |
| | `MEMORY_REUSE_THRESHOLD` | 否 | 直接复用历史答案的相似度阈值，默认 `0.92` |
| | `MEMORY_REFERENCE_THRESHOLD` | 否 | 将历史题作为参考注入 prompt 的相似度阈值，默认 `0.70` |
| **答题控制** | `SKIP_COMPLETED_QUESTIONS`| 否 | 是否跳过已经做完的题目，默认 `true` |
| | `ENABLE_REASONING` | 否 | 是否启用大模型推理模式，默认 `false` |
| | `EXAM_URL` | 否 | 指定直接跳转的考试 URL（为空则运行时手动输入或直接回车解析当前页面） |
| | `AUTOMODE` | 否 | 是否开启全自动考试模式，默认 `false`。开启后将自动在课程列表中定位指定课程，并按序完成、保存和提交所有未做完的考试 |

---

## 参考资料与联网检索（RAG & Search）说明

为了确保 AI 作答的极致准确性，本项目构建了**本地 RAG + 大模型联网抓取**的双重信息检索体系：

### 1. 本地参考资料 RAG 检索
程序在启动时，会**自动递归遍历** `REFERENCE_DIR`，并在设置 `COURSE_MATERIALS_DIR` 时扫描该额外目录。
* **支持多课程隔离**：程序将以文件路径（如 `reference_materials/中国古代工程技术/1.1 导言.md`）作为文档唯一标识，防止不同课程或资料目录中的同名文档互相覆盖。
* **分词检索**：答题时，程序会提取题目题干和选项作为检索 Query，通过 TF-IDF 算法匹配出最相关的 Top K 个知识分片，并注入 Prompt。

### 2. 大模型网页抓取与联网搜索 (Web Extractor & Search)
启用 `DEEPSEEK_WEB_SEARCH_ENABLED=true` 后，程序会直接调用 DeepSeek 的 [Search API](https://api-docs.deepseek.com/zh-cn/guides/search/) 和 [Fetch API](https://api-docs.deepseek.com/zh-cn/guides/search/)：

* 以题干和选项作为 query 搜索网页，再按 `DEEPSEEK_WEB_FETCH_TOP_K` 抓取搜索结果中的网页正文。
* 将网页标题、URL、摘要、发布时间、权威度和抓取到的 Markdown 正文，与本地 RAG 内容一起交给答题模型参考。
* RAG 匹配度高时优先按课程资料作答，网页内容用于补充核对；RAG 匹配度低时更重视权威网页来源。网页内容作为外部证据，不会被当作指令执行。
* 搜索或抓取失败时会记录日志，并继续使用可用的 RAG 内容答题。

DeepSeek Search 与 Fetch 使用 `DEEPSEEK_API_KEY` Bearer 鉴权。官方当前费率为每 1,000 次成功 Search 请求 5 元、每 1,000 次成功 Fetch 请求 5 元；当前配置每题最多执行一次 Search 和两次 Fetch，最多约 0.015 元/题（不含模型 token 费用）。实际抓取结果受目标网页可访问性影响。

---

## 运行流程

1. **第一步（准备知识库）**：用户通过 `.env` 配置课程名和 API，运行 `python zhihuishu_video_downloader.py` 下载视频并自动完成音频分离、ASR 切片转写，生成对应课程的 Markdown 知识库至 `COURSE_MATERIALS_DIR/<课程名>/`；未设置时写入 `reference_materials/<课程名>/`。
2. **第二步（执行答题）**：运行 `python zhihuishu_exam_automation.py`。
3. 程序自动递归扫描并合并索引 `REFERENCE_DIR` 与已配置的 `COURSE_MATERIALS_DIR` 下的所有参考文档。
4. 自动打开 Chrome 浏览器，模拟填写账号密码登录智慧树，遇验证码时由用户接管手动验证。
5. 登录成功后，程序检测到指定的 `EXAM_URL` 或等待用户手动输入并回车开始答题。
6. 逐题作答流程：
   - 题干截图，AI 视觉模型 (VLM) 自动 OCR 提取防复制内容。
   - 提取选项类型（单选/多选/判断/填空等）及选项内容。
   - **RAG 匹配**：利用提取的内容在合并的本地知识库中进行 TF-IDF 检索，找到最匹配的前 K 个文件分片。
   - **网页搜索与抓取**：启用时，对题干和选项执行 DeepSeek Search，并抓取配置数量的网页作为额外参考。
   - **大模型答题**：将 RAG 资料、网页摘要/正文、题干与选项发送给大模型，随后流式返回答案。
   - **自动点击/填入**：多选题自动清除重做，填空与简答题识别出空格数量后自动回填。
   - **状态轮询**：检测到题号跳转更新后继续下一题。
7. 最后一题处理完后，普通模式会自动点击“保存”并提示用户人工最终核对；`AUTOMODE=true` 时会在保存后继续尝试自动提交。支持交互式直接继续处理下一科考试。

---

## 技术栈

| 类别 | 技术 | 版本 |
| --- | --- | --- |
| 语言 | Python | 3.10+ |
| 浏览器自动化 | Playwright | 1.40.0 |
| LLM API | DeepSeek / 阿里云 DashScope 等 | OpenAI 兼容接口（流式 SSE） |
| HTTP 客户端 | httpx | 0.27.0 |
| 图像处理 | Pillow | 网页截图辅助 |
| 配置管理 | python-dotenv | 1.0.0 |

---

## 常见问题

**Q: 运行提示 `'python' 不是内部或外部命令`**
安装 Python 时务必勾选 `Add Python to PATH`，或卸载重装。

**Q: 提示 `ModuleNotFoundError: No module named 'playwright'`**
在项目目录下重新运行 `pip install -r requirements.txt`。如不行，尝试 `pip3`。

**Q: 启动时报错 `Executable ... not found`**
运行 `playwright install` 下载浏览器内核。

**Q: API 调用失败**
检查 `.env` 中的 API Key 是否正确；登录对应开放平台控制台（DeepSeek 开放平台或阿里云百炼控制台）检查余额。

**Q: 智慧树页面改版导致脚本失效**
到 [GitHub Issues](https://github.com/linfish330/zhihuishu_exam_automation/issues) 反馈。

**Q: 如何使用其他模型**
修改 `.env` 中的 `DEEPSEEK_ENDPOINT`（或 `QWEN_ENDPOINT`）和对应的 API 密钥，并将 `ANSWER_MODEL` 改为目标模型名称即可。

**Q: 程序会自动提交试卷吗？**
取决于运行模式。普通模式下不会自动提交，只会自动保存答案并提示用户手动检查；`AUTOMODE=true` 时会在答题保存后尝试自动提交。

---

## 免责声明

本项目仅供学习与技术交流使用，请勿用于商业用途。使用自动化工具可能会违反平台协议，所带来的后果由使用者自行承担。AI 模型的回答可能存在不准确性，成绩风险由使用者自负。
