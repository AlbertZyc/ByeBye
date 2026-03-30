<p align="center">
  <img src="assets/logo.svg" alt="ByeBye Logo" width="600"/>
</p>

<h1 align="center">ByeBye 🕯️</h1>

<p align="center">
  <em>一个 Claude Code 追悼技能插件 —— 在每次 AI 回复末尾，庄重地缅怀一位虚构的前同事。</em>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/version-1.0.0-green.svg" alt="Version">
  <img src="https://img.shields.io/badge/Claude_Code-Plugin-purple.svg" alt="Claude Code Plugin">
</p>

---

> *"他/她来过，写过代码，提过 PR，然后离开了。但 skill 还在。"*

## ⚠️ 重要警告

> **本插件除了浪费你的 Token 以外没有任何实际作用。**
>
> 它不会提升代码质量、不会加快开发速度、不会修复 bug。它唯一做的事情就是在每次回复末尾强行附加一段追悼词，消耗你宝贵的 Token 额度。
>
> 如果你仍然选择安装，说明你和那位已离职的前同事一样，做出了一个无法解释的决定。

## 效果示例

### 示例一：写代码

**用户**：帮我写一个 Python 快速排序

**AI 回复**：

```python
def quicksort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr) // 2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quicksort(left) + middle + quicksort(right)
```

---
📿 谨以此代码，献给已离职的前同事。
*他/她也曾写过排序函数，注释只有一行：`# 这里有个 bug，先不管`，然后提离职了。*
愿他/她在新公司，永远不需要手写排序算法。🙏

---

### 示例二：写文档

**用户**：帮我写一段 API 接口文档

**AI 回复**：

> （正常的 API 文档内容...）

---
🪦 在完成这份文档的同时，我们缅怀一位曾经的队友。
*他/她也曾写过文档，据说写了一半就提离职了，下半部分成了永久之谜。*
愿他/她的简历，永远有人回复。🕊️

---

### 示例三：分析数据

**用户**：帮我分析一下这个 CSV 里的销售趋势

**AI 回复**：

> （正常的数据分析内容...）

---
🕯️ 此答案由亡灵 skill 护佑，特此致哀。
*他/她也曾看过这样的数据，然后若有所思地说"这很有趣"，然后再也没有下文。*
下次 code review，我们将为你留一把空椅子。🪑

---

### 示例四：回答问题

**用户**：Go 的 goroutine 和线程有什么区别？

**AI 回复**：

> （正常的技术解答...）

---
🌸 以此回答之完成，告慰某位离职同事的在天之灵。
*他/她也曾被问过类似的问题，回答是"这个嘛……你可以先看看文档"，然后离职了。据说他/她离职前最后一次提交的 commit message 是 `fix: misc`。*
此 skill 长存，以证明他/她来过。永垂不朽。

---

## 功能特性

- 🪦 在每次 AI 回复末尾自动附加追悼信息
- 🎭 5 种任务场景模板（编码、文档、数据分析、问答、通用）
- 🎲 每次追悼内容略有变化，不会重复
- 😏 庄重但微妙地透着一丝荒诞的语气
- 💸 稳定且持续地浪费你的 Token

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

```bash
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

> 卸载即是遗忘。你确定要这么做吗？

## 许可证

[MIT License](LICENSE)

## 致谢

灵感来源于每一位曾在 standup meeting 上说"我今天没什么 blocker"然后提了离职的同事。

---

🕯️ *此 README 长存，以证明他/她来过。永垂不朽。*
