# present - 代码项目宣讲素材生成器

一个 Claude Code skill，帮助独立开发者用一条命令把代码项目变成可宣讲的素材包。

## ✨ 功能特性

- 📊 **智能代码分析** — 结构分析 + 语义理解，自动识别项目功能和逻辑
- 📝 **演讲稿生成** — 支持正式/轻松/技术三种风格，中文/英文双语
- 🎨 **PPT 大纲框架** — 每页含标题、要点和设计建议
- 🧠 **交互式思维导图** — 可缩放、可拖拽的 HTML 思维导图

## 🚀 快速开始

### 安装

```bash
# 克隆仓库到 Claude Code skills 目录
git clone https://github.com/your-username/present.git ~/.claude/skills/present
```

### 使用

```bash
# 分析本地项目
/present /path/to/your/project

# 分析 GitHub 仓库
/present https://github.com/user/repo
```

## 📋 执行流程

1. **确认目标路径** — 输入项目路径或 GitHub URL
2. **代码分析** — 结构分析 + 语义理解
3. **展示分析结果** — 确认项目信息是否正确
4. **询问输出偏好** — 选择生成内容、风格、语言
5. **生成内容** — 演讲稿 / PPT 大纲 / 思维导图
6. **迭代打磨** — 根据反馈调整内容

## 🎯 输出物

| 文件 | 说明 |
|------|------|
| `presentation-script.md` | 演讲稿（Markdown 格式） |
| `ppt-outline.md` | PPT 大纲框架（含设计建议） |
| `mindmap.html` | 交互式思维导图（浏览器打开） |

## 🎨 风格选项

| 风格 | 适用场景 |
|------|---------|
| 正式 | 投资人/老板汇报 |
| 轻松 | 团队内部/技术分享 |
| 技术风 | 开发者社区/技术会议 |

## 📁 文件结构

```
present/
├── skill.md              # 主指令文件
├── README.md             # 项目说明
├── LICENSE               # 开源许可证
├── templates/
│   ├── script-formal.md  # 正式风格演讲稿模板
│   ├── script-casual.md  # 轻松风格演讲稿模板
│   ├── script-technical.md # 技术风格演讲稿模板
│   └── mindmap.md        # 思维导图模板
└── scripts/
    ├── generate-pptx.js  # PPT 生成脚本
    ├── package.json      # 依赖配置
    └── .gitignore        # 忽略文件
```

## 🔧 依赖

- Claude Code
- Node.js（用于 PPT 生成）
- pptxgenjs（自动安装）

## 📄 许可证

MIT License

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

## 📧 联系方式

如有问题，请提交 Issue 或联系维护者。
