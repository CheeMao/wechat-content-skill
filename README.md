# WeChat Content Skill (wechat-content-skill)

这是一个专为微信公众号内容创作者设计的 AI Skill，专注于 **深度搜索、素材采集、以及高质量文章创作**。通过结合 AI 的搜索能力与内容生成能力，显著提升公众号的创作效率。

## 功能特点

- **深度搜索 (Deep Search)**：支持多轮、多维度的信息搜索，从海量信息中精准提取核心素材。
- **高效采集 (Data Collection)**：自动保存并整理搜集到的资讯，构建属于自己的本地 AI 知识库。
- **高质量创作 (Content Creation)**：内置多套符合微信公众号调性的专业模板，一键生成从文章梗概到完整草稿的高质量内容。
- **零干扰管理**：自动维护采集索引和主题汇总，让您专注于创意而非繁琐的资料管理。

## 快速开始

### 1. 克隆项目
将本项目克隆到您的 AI 编辑器/IDE 的 Skill 管理目录下
```bash
git clone https://github.com/CheeMao/wechat-content-skill.git
```

### 2. 在不同编辑器中加载

本项目兼容主流 AI 编程/协作工具：

#### **Antigravity (IDE)**
- 开启配置中的 `Skills` 路径，将克隆后的目录添加进去。
- 使用 `@wechat-content-skill` 即可唤醒。

#### **Claude Code (CLI)**
- 进入项目目录运行 `claude`。
- Claude 会自动识别目录下的 `SKILL.md` 指令说明，您可以直接要求它执行采集或创作任务。

#### **Cursor / Trae / Windsurf**
- 在 `Rules for AI` (或相关的 Composer 设置) 中，参考 `SKILL.md` 的内容进行配置。
- 您可以将整个文件夹拖入编辑器，利用对话功能基于 `templates` 目录进行创作。

## 使用示例

您可以通过以下指令（或对应的对话描述）开始工作：
- **采集资料**：`@wechat-content-skill 采集关于[关键词]的最新行业动态`
- **查找本地库**：`@wechat-content-skill 查找关于[主题]的历史素材`
- **生成内容**：请参考 `templates/` 目录下的模板进行文章结构化生成。

## 项目结构
- `SKILL.md`: Skill 的核心指令与行为定义文件。
- `content-library/`: 自动分类存放搜集到的原始素材、主题总结。
- `templates/`: 包含多种文章风格的 Markdown 模板。
- `scripts/`: 用于本地素材索引和搜索的辅助脚本。

## 授权说明
MIT License
