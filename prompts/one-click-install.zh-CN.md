# 给其它 Agent AI 的一键安装提示词

这份文档提供几种可以直接复制给其它 agent 的提示词，用来把本仓库安装成它当前环境中的可复用 skill / prompt 包。

仓库地址：

- GitHub: https://github.com/xieyuanqing/claude-code-skills-starter

---

## 1. 通用一键安装提示词

适合大多数支持以下能力的 agent：

- 能访问 GitHub 仓库
- 能读写本地文件
- 能创建目录
- 最好还能执行少量 shell 命令

直接复制下面整段发给目标 agent：

```text
请把这个 GitHub 仓库安装成你当前环境里可复用的本地 skills / prompts 包：
https://github.com/xieyuanqing/claude-code-skills-starter

目标：
1. 读取或拉取这个仓库
2. 在你当前环境中选择一个合适的位置创建本地 skills 或 prompts 目录
3. 保留每个 skill 的独立目录结构和 `SKILL.md` 文件
4. 如果你的环境没有原生 skill 机制，就把这些 skill 转换成可复用的 prompt snippets、commands 或 workspace instructions
5. 生成一份简短说明，告诉我这些 skill 被安装到了哪里、以后应该怎么调用

安装完成后，请返回：
- 安装路径
- 可用 skill 列表
- 每个 skill 的推荐触发场景
- 一条最短使用示例

约束：
- 不要改写 skill 的核心意图，除非你的平台必须做格式适配
- 不要引入任何私密信息或额外的个人配置
- 优先保留原始目录结构，便于后续更新
- 如果权限不足、不能联网或不能写入，请先说明阻塞点，并给出最小人工操作步骤
```

---

## 2. 更强一点的安装 + 适配提示词

适合你希望目标 agent 不只是“放进去”，还要顺手帮你做平台适配。

```text
请把这个仓库安装到你当前运行环境中，并把里面的内容适配成你最容易复用的 skills / prompts 形式：
https://github.com/xieyuanqing/claude-code-skills-starter

请完成这些事：
1. 读取仓库内容，确认包含 6 个 skill
2. 判断你当前平台更适合用“skills / slash commands / prompt snippets / project memory / rules files”中的哪一种形式承载它们
3. 选择最合适的本地安装位置
4. 执行安装或转换
5. 输出一份 `README` 或安装说明，说明每个 skill 的触发方式
6. 给我一个最短示例，演示如何调用 `repo-map` 和 `bug-tracing`

要求：
- 保留原始 skill 名称
- 保留每个 skill 的单独边界，不要混成一大段总提示词
- 如果目标平台支持分类，请按 analysis / review / workflow / validation 之类的方式整理
- 如果某些能力无法自动安装，请明确告诉我缺的是什么能力，并继续完成你能完成的部分
```

---

## 3. 极简提示词

如果你不想发太长，只发这一段通常也够用：

```text
请读取并安装这个仓库里的 skills，尽量适配成你当前环境可复用的本地 prompts / skills：
https://github.com/xieyuanqing/claude-code-skills-starter
安装后告诉我安装位置、可用 skill 列表，以及最短调用方式。
```

---

## 4. 无法联网时的离线导入提示词

如果目标 agent 不能直接访问 GitHub，可以把仓库文件打包发给它，然后用下面这段：

```text
我会把一个本地目录或压缩包发给你，里面是一组 skills。请你把它们整理成你当前环境可复用的本地 skills / prompts，并输出安装说明。

要求：
- 保留每个 skill 的独立目录与名称
- 如果不能直接安装，就转换成结构化 prompt snippets
- 安装完成后告诉我：安装位置、skill 列表、调用方式、哪些地方是你做了平台适配
```

---

## 5. 给英文环境 Agent 的版本

有些 agent 在英文指令下更稳定，可以直接发这一段：

```text
Please install this repository as a reusable local skills/prompts pack in your current environment:
https://github.com/xieyuanqing/claude-code-skills-starter

Goals:
1. Read or clone the repository
2. Choose an appropriate local location for reusable skills/prompts
3. Preserve the per-skill folder structure and each `SKILL.md`
4. If your platform has no native skill system, convert them into reusable prompt snippets, commands, or project instructions
5. Generate a short installation note telling me where they were installed and how to trigger them

After installation, return:
- install path
- available skill list
- recommended trigger scenario for each skill
- one minimal usage example

Constraints:
- preserve the original intent of each skill
- do not add personal or private information
- if network or write permissions are unavailable, explain the blocker first and then provide the smallest manual fallback
```

---

## 6. 使用建议

- 如果对方也是开发者，直接发仓库链接 + “通用一键安装提示词”通常最省事
- 如果目标 agent 对英文指令更稳，可以直接发英文版
- 如果目标平台没有真正的 skill 机制，也没关系，通常仍然可以转换成一组可复用 prompts
- 如果你准备长期维护，建议让目标 agent 保留原始目录结构，这样以后同步更新会更轻松
