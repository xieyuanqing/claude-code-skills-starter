# Claude Code Skills Starter

一个面向 **Claude Code** 以及其它 coding agent 的通用 skill 起步仓库。

这个仓库收录了 6 个适合日常开发场景的实用 skill，重点解决下面几类问题：

- 快速看懂陌生仓库
- 结构化分析代码和调用关系
- 在改代码前先查清楚问题原因
- Review PR、patch 或 commit 的风险
- 给复杂任务保留可恢复的进度记录
- 在交付前做最小但有效的校验

这些 skill 都使用纯 Markdown 编写，尽量避免依赖某个特定运行时，因此比较适合迁移到不同的 agent 环境里使用。

## 收录的 Skill

- **repo-map** —— 快速建立仓库地图，找入口、边界和阅读顺序
- **code-analysis** —— 分析代码结构、职责、调用链和风险
- **bug-tracing** —— 针对 bug、异常和错误输出做证据驱动的定位
- **diff-review** —— Review diff / patch / PR 的行为变化、回归风险和漏测点
- **task-tracker** —— 为多步骤任务建立轻量进度记录，便于中断恢复
- **validation-gate** —— 在宣告完成前做必要校验，避免“看起来做完了”

## 目录结构

```text
skills/
  bug-tracing/
    SKILL.md
  code-analysis/
    SKILL.md
  diff-review/
    SKILL.md
  repo-map/
    SKILL.md
  task-tracker/
    SKILL.md
  validation-gate/
    SKILL.md
prompts/
  one-click-install.zh-CN.md
```

## 使用方式

### 方式一：直接复用

1. 打开 `skills/` 目录
2. 选择与你当前任务最匹配的 skill
3. 把对应 `SKILL.md` 内容复制到你的 agent 提示词库、项目规范或团队工作流里
4. 根据自己的工具、代码规范和输出习惯做少量调整

### 方式二：作为团队模板

如果你想给朋友、同事或另一个 agent 环境复用，建议保留每个 skill 的独立目录结构，这样后续维护会更清楚。

## 推荐使用顺序

如果你面对的是一个陌生仓库，通常可以按这个顺序来：

1. `repo-map`
2. `code-analysis`
3. `bug-tracing` 或 `diff-review`
4. `task-tracker`
5. `validation-gate`

## 给其它 Agent AI 的一键安装提示词

仓库里已经附带一份可直接复制使用的提示词：

- `prompts/one-click-install.zh-CN.md`

它的目标不是绑定某一个平台，而是让另一个 agent 尽量自动完成：

- 拉取或读取本仓库
- 在本地建立可复用的 skills / prompts 目录
- 保留每个 skill 的独立结构
- 如果目标环境没有原生 skill 机制，就自动转换成可复用的 prompt snippets

## 设计原则

- **可迁移**：尽量不依赖单一运行时
- **实用**：围绕真实开发任务，而不是抽象空话
- **重证据**：鼓励基于代码和现象做判断
- **可组合**：多个 skill 可以串联使用

## 适用范围说明

这些 skill 更像是“高质量工作流模板”，不是某个平台的私有扩展格式。

也正因为这样：

- 在支持本地文件和命令的 agent 里，通常能直接发挥作用
- 在只支持聊天的 agent 里，也可以当成结构化提示词使用
- 如果目标平台有自己的 skill / memory / workflow 机制，可以再做一层轻量适配

## 许可证

MIT
