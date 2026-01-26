# WeChat Content Skill (wechat-content-skill)

这是一个专为微信公众号内容创作者设计的 AI Skill。它可以帮助你监控 AI 行业动态、搜集资料、并生成高质量的微信文章梗概和草稿。

## 功能特点

- **动态监控**：自动从多个高质量来源（如机器之心、智源社区等）获取最新的 AI 相关资讯。
- **资料汇总**：通过多轮深度搜索，将碎片化的信息整合为结构化的参考资料。
- **内容创作**：根据用户提供的选题或采集到的热点，生成符合微信公众号调性的文章大纲和草稿。
- **本地知识库**：内置内容管理系统，自动保存和索引您搜集的所有资料。

## 快速开始

### 前提条件
本项目基于 [Antigravity](https://github.com/google-deepmind/antigravity) (或兼容的 Agentic IDE) 运行。

### 安装
1. 将本项目克隆到你的 `skills` 目录下：
   ```bash
   git clone https://github.com/CheeMao/wechat-content-skill.git
   ```
2. 在 Antigravity 中加载该 Skill。

### 使用方法
您可以通过以下命令开始工作：
- `@wechat-content-skill 采集 [关键词]`：根据关键词搜集最新资讯。
- `@wechat-content-skill 查找 [关键词]`：在本地库中搜索相关主题。
- 请参考 `SKILL.md` 获取完整的指令和工作流。

## 项目结构
- `SKILL.md`: Skill 的核心定义文件。
- `content-library/`: 存放搜集到的原始资料、主题总结和每日报告。
- `templates/`: 文章生成的各种 Markdown 模板。
- `scripts/`: 用于自动化处理的脚本。
- `examples/`: 使用示例和演示。

## 授权说明
MIT License
