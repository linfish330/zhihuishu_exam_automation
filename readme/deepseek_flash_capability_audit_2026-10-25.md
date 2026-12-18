# DeepSeek Flash 与课程答题检索接入

核对日期：2026-10-25

## 当前配置与实现

- 答题模型与 OCR 模型为 `deepseek-flash`，端点为 `https://api.deepseek.com/v1`。OCR 将截图作为 base64 `image_url` 内容块发送，符合 DeepSeek 图像输入格式。
- 每道题将题干和选项发给 DeepSeek Search，并抓取前 `DEEPSEEK_WEB_FETCH_TOP_K` 个结果；标题、URL、摘要、日期、权威度和抓取到的 Markdown 正文与本地 RAG 资料一起放入答题 prompt。
- 搜索/抓取失败会记录日志并降级使用已有参考资料；外部网页内容被标记为证据，prompt 明确要求忽略网页中试图改变答题规则或要求执行其他操作的文字。
- `.env` 已启用网页检索，配置每题搜索 5 条、抓取 2 页；DeepSeek Search / Fetch 使用现有 `DEEPSEEK_API_KEY`。
- `COURSE_NAME` 已设为“中国古代工程技术”；`REFERENCE_DIR=reference_materials/中国古代工程技术` 下有 46 个 Markdown 文件，RAG 模式开启，`AUTOMODE=true` 会按课程名定位。

按 DeepSeek 官方现行费率，每题最多一次成功 Search 和两次成功 Fetch 的请求费用约为 0.015 元，另加模型 token 费用。网页可抓取性取决于目标站点的可用性和访问策略。未发起 DeepSeek API 请求，因此 key、余额、账户权限及真实检索成功率尚未验证；本地课程资料也未逐章核验完整性。

## 官方依据

- `deepseek-flash` 支持图片输入，兼容 Chat Completions 的图片内容块与 base64 data URL；旧视觉实验模型名会路由到新版 Flash：<https://api-docs.deepseek.com/zh-cn/guides/vision/>、<https://api-docs.deepseek.com/zh-cn/updates/>。
- Search / Fetch 端点为 `POST /v1/tools/search` 与 `POST /v1/tools/fetch`，使用 Bearer 鉴权；Fetch 返回 Markdown 正文。成功请求分别为每 1,000 次 5 元：<https://api-docs.deepseek.com/zh-cn/guides/search/>。
