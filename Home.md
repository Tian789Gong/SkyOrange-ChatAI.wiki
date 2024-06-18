![kyOrange-ChatAI- logo](https://github.com/Tian789Gong/SkyOrange-ChatAI/blob/main/img/logo-long-chatchat-trans-v2.png)
>欢迎来到 SkyOrange-ChatAI 的wiki , 在这里开启 Langchain 与大模型的邂逅!

🌍 [READ THIS IN ENGLISH](README_en.md)
🌍 [日本語で読む](README_ja.md)

# 项目简介
📃 **SkyOrange-ChatAI** 

基于 ChatGLM 等大语言模型与 Langchain 等应用框架实现，开源、可离线部署的检索增强生成(RAG)大模型知识库项目。

🤖️ 一种利用 [langchain](https://github.com/Tian789Gong/SkyOrange-ChatAI.git)
思想实现的基于本地知识库的问答应用，目标期望建立一套对中文场景与开源模型支持友好、可离线运行的知识库问答解决方案。


✅ 依托于本项目支持的开源 LLM 与 Embedding 模型，本项目可实现全部使用**开源**模型**离线私有部署**。与此同时，本项目也支持
OpenAI GPT API 的调用，并将在后续持续扩充对各类模型及模型 API 的接入。

# 算法流程
⛓️ 本项目实现原理如下图所示，过程包括加载文件 -> 读取文本 -> 文本分割 -> 文本向量化 -> 问句向量化 ->
在文本向量中匹配出与问句向量最相似的 `top k`个 -> 匹配出的文本作为上下文和问题一起添加到 `prompt`中 -> 提交给 `LLM`生成回答。

![Langchain+LLM](https://github.com/Tian789Gong/SkyOrange-ChatAI/blob/main/img/langchain%2Bchatglm.png)

从文档处理角度来看，实现流程如下：

![Langchain+LLM2](https://github.com/Tian789Gong/SkyOrange-ChatAI/blob/main/img/langchain%2Bchatglm2.png)

🚩 本项目未涉及微调、训练过程，但可利用微调或训练对本项目效果进行优化。

# 技术路线图
- [x] Langchain 应用
  - [x] 本地数据接入
    - [x] 接入非结构化文档
      - [x] .txt, .rtf, .epub, .srt
      - [x] .eml, .msg
      - [x] .html, .xml, .toml, .mhtml
      - [x] .json, .jsonl
      - [x] .md, .rst
      - [x] .docx, .doc, .pptx, .ppt, .odt
      - [x] .enex
      - [x] .pdf
      - [x] .jpg, .jpeg, .png, .bmp
      - [x] .py, .ipynb
    - [x] 结构化数据接入
      - [x] .csv, .tsv
      - [x] .xlsx, .xls, .xlsd
  - [x] 分词及召回
    - [x] 接入不同类型 TextSplitter
    - [x] 优化依据中文标点符号设计的 ChineseTextSplitter
  - [x] 搜索引擎接入
    - [x] Bing 搜索
    - [x] DuckDuckGo 搜索
    - [x] Metaphor 搜索
  - [x] Agent 实现
    - [x] 基础React形式的Agent实现，包括调用计算器等
    - [x] Langchain 自带的Agent实现和调用
    - [x] 智能调用不同的数据库和联网知识
  - [x] LLM 模型接入
    - [x] 支持调用 FastChat api 调用 llm
    - [x] 支持 ChatGLM API 等 LLM API 的接入
    - [x] 支持 Langchain 框架支持的LLM API 接入
  - [x] Embedding 模型接入
    - [x] 支持调用 HuggingFace 中各开源 Embedding 模型
    - [x] 支持 OpenAI Embedding API 等 Embedding API 的接入
    - [x] 支持 智谱AI, 百度千帆, 千问, MiniMax 等在线 Embedding API 的接入
    - [x] 基于 FastAPI 的 API 方式调用
  - [x] Web UI
    - [x] 基于 Streamlit 的 Web UI