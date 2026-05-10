# Work_Obsidian知识库

本项目是一个基于本人实际工作构建的 Obsidian 知识库。

## 核心理念

将碎片化的信息编译成**结构化、高度相互链接**的知识网络，便于 AI 辅助学习、研究、查找。

## 目录结构

```

🏛️ 知识库文件夹 (Work_Obsidian_Wangwei)
├──🗃️ Data_Base/              
│   └──🗃️ Cross_sectional_data/  ← 横向数据库
│      ├──🗃️ 
│      └──🗃️ 
│   └──🗃️ Horizontal_data/       ← 纵向数据库
│      ├──🗃️ 
│      └──🗃️ 
│
├──🗃️ Assets/                    ← 静态资源库
│
├──🗃️ Raw/              
│   ├──🗃️ files/                 ← 未处理数据文件
│   └──🗃️ archive/               ← 已归档区：`/ingest` 执行成功后移动至此
│      
|──🗃️ provisional_document/      ← 临时书写，无意义，待机删除文件。
│
├── 🧠 wiki/                     ← 知识编译输出层（LLM 拥有完全写权限，人类阅读层）
│   ├── 📑 index.md              ← 全局内容字典：记录所有 wiki 页面及其一句话索引
│   ├── 📜 log.md                ← 行为流水线：记录 ingest/query 历史
│   ├── 🏗️ concepts/             ← 抽象层：方法论、架构模式、第一性原理 
│   ├── 👥 entities/             ← 实体层：人名、公司、项目 
│   ├── 🔍 sources/              ← 摘要层：针对文件的一对一核心观点提炼 
│   └── 💎 syntheses/            ← 综合层：针对复杂提问生成的深度研究报告 
│
├── 🤖 RULES.md            ← 全局心智规范：定义语言协议、读写权限与 Wiki Schema
│
└── ⚙️ .rules/            ← rules目录
    └── 🛠️ skills/        ← Agent Skill中心
        ├── ⚙️ ingest/    ← 自定义：编译收件箱文件Raw与Data_Base到 wiki
        ├── 🔎 query/← 自定义：检索 wiki/index 并读取相关页面，生成带双链引用的回答
        └── 🩺 lint/      ← 自定义：知识体检，修复死链、补充 index、发现认知冲突
```


## 使用方式

在 Obsidian 中打开本 vault，使用Obsidian插件执行操作。

### 常用命令

- `/query <问题>` — 在知识库中搜索相关内容
- `/ingest` — 将新的原始资料编译到知识库
- `/lint` — 检查知识库健康度（死链、孤儿页面）

## 知识来源

- github/jason-effi-lab/karpathy-llm-wiki-vault/
- github/karpathy/
