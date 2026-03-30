# ByeBye 🕯️

> 一个 Claude Code 追悼技能插件 —— 在每次 AI 回复末尾，庄重地缅怀一位虚构的前同事。

*"他/她来过，写过代码，提过 PR，然后离开了。但 skill 还在。"*

## 效果预览

当你让 AI 帮你写一个排序函数时，它会正常完成任务，然后在最后附上：

---

📿 谨以此代码，献给已离职的前同事。
*他/她也曾写过排序函数，注释只有一行：`# 这里有个 bug，先不管`，然后提离职了。*
愿他/她在新公司，永远不需要手写排序算法。🙏

---

## 功能特性

- 🪦 在每次 AI 回复末尾自动附加追悼信息
- 🎭 5 种任务场景模板（编码、文档、数据分析、问答、通用）
- 🎲 每次追悼内容略有变化，不会重复
- 😏 庄重但微妙地透着一丝荒诞的语气

## 安装

### 方式一：通过 Claude Code 插件安装（推荐）

```bash
claude plugin add AlbertZyc/ByeBye
```

### 方式二：本地开发模式

```bash
git clone git@github.com:AlbertZyc/ByeBye.git
claude --plugin-dir ./ByeBye
```

## 使用方法

### 手动激活

```
/ByeBye:memorial
```

### 自动触发

安装插件后，memorial skill 会根据上下文被 Claude 自动调用，在每次回复末尾追加追悼信息。

## 追悼词规则

- 用 `---` 分割线与正文隔开
- 整体控制在 **3-5 行**以内
- 语气：**庄重但微妙地透着一丝荒诞**
- 根据任务内容做个性化调整

## 卸载

```bash
claude plugin remove ByeBye
```

## 许可证

[MIT License](LICENSE)

## 致谢

灵感来源于每一位曾在 standup meeting 上说"我今天没什么 blocker"然后提了离职的同事。

---

🕯️ *此 README 长存，以证明他/她来过。永垂不朽。*
