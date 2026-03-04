# Friends Agents Chat

一个可直接上传到 GitHub 的小项目：建立不同朋友的档案与性格特色，并与他们的“智能体”聊天（每个朋友独立聊天记录，SQLite 持久化）。

## 功能
- ✅ 新建/编辑/删除朋友档案（背景、性格关键词、说话风格、喜欢/雷点、额外规则、口头禅）
- ✅ 每个朋友独立聊天记录（SQLite）
- ✅ 支持接入 OpenAI 外部 API（Responses API）；未配置 Key 会自动回退到本地规则型回复

## 运行（本地）
> Python 3.10+ 推荐

```bash
git clone <your-repo>
cd friends-agents-chat
python -m venv .venv
# mac/linux:
source .venv/bin/activate
# windows:
# .venv\Scripts\activate

pip install -r requirements.txt

# （可选）配置 OpenAI Key：
export OPENAI_API_KEY="你的key"
# Windows PowerShell:
# setx OPENAI_API_KEY "你的key"

streamlit run app.py
```

打开浏览器后按界面操作即可。

## 如何替换模型/接入别的 LLM
核心在 `agent.py`：
- `generate_reply_openai()`：OpenAI Responses API
- `generate_reply_local()`：本地 fallback
- `generate_reply()`：统一入口（失败自动回退）

你也可以把这里替换成你自己的本地大模型、或者其它云服务。

## 数据存储
默认创建 `friends_agents.sqlite`（在项目根目录），包括朋友档案和消息表。

## License
MIT
