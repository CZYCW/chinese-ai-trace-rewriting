# chinese-ai-trace-rewriting

chinese-ai-trace-rewriting 是一个 agent skill，让 AI agent 找出并改写中文技术文档中的 AI 写作痕迹。AI 写作痕迹指 AI 生成的中文技术文字中不符合中文书面表达习惯的句式、用词、立场与命名，例如没有对比对象的 `不是……而是……`、总起句与总结句、`落地` 这类黑话、免责声明与叠加的模糊限定、文中对作者工作过程的叙述、翻译了的代码标识符。改写保持技术事实、代码、命令、日志与英文专业术语不变。

规则写在参考文档《中文技术文档中 AI 写作痕迹的识别与改写》中，取自 [technical-document-writing](https://github.com/CZYCW/technical-document-writing) skill 的方法论中关于中文书面表达、术语与命名、标题以及是非问题的部分，按痕迹的类别重新组织：

| 类别 | 典型表现 |
|---|---|
| 句式与自然段的痕迹 | 没有对比对象的对比句式，总起句与总结句，空泛动词，机械堆叠的连接词，用分号连成的长自然段 |
| 用词的痕迹 | 单独使用的一个字，不使用的字词，黑话与口语化的隐喻，英文报告用语的直译 |
| 防御性写作 | 免责声明、多余的让步、叠加的模糊限定、强行平衡双方的结尾、不给判定的是非回答、分档次的方案 |
| 作者工作过程与修改历史的叙述 | 文中描述作者的工作过程、评判工作量、保留修改的痕迹 |
| 术语与命名的痕迹 | 翻译代码标识符与英文专业术语，自造的名字，用数量代替名称，评价性或含义模糊的标题 |

## 1. 执行步骤与产出

改写一份已有文档时，agent 依次执行下面六个步骤：

| 步骤 | 产出 | 使用的参考文档章节 |
|---|---|---|
| 1. 通读全文与上下文 | 对技术事实、因果关系、证据与结论的理解 | 第 7 章 |
| 2. 按五类痕迹标出候选 | 候选清单：位置、原文、类别、依据的节 | 第 2—7 章 |
| 3. 按自然段重写 | 改写以后的文档与修改清单 | 第 1.2 节，第 7 章 |
| 4. 运行扫描脚本并判断命中项 | 扫描结果与每条命中的处理 | 第 8.1、8.2 节 |
| 5. 通读核对 | 脚本无法匹配的规则的核对结果 | 第 8.3、8.4 节 |
| 6. 交付改写结果与检查记录 | 改写以后的文档、修改清单、需要原文作者补充的事项、检查记录 | 第 8 章 |

编写正文时，agent 按参考文档第 2—6 章避开这些写法，完成以后执行第 4—6 步。审阅文档时只标出问题与依据的节，不修改文档。对应关系写在 `SKILL.md` 的“执行步骤的选择”一节中。

## 2. 安装

用 skills CLI 安装到用户目录，所有项目都能使用。skills CLI 需要 Node.js 22.20 或更高版本，运行时会询问安装到哪些 agent：

```bash
npx skills add CZYCW/chinese-ai-trace-rewriting -g
```

只在 Claude Code 中使用时，也可以把仓库克隆到 Claude Code 的个人 skill 目录：

```bash
git clone https://github.com/CZYCW/chinese-ai-trace-rewriting.git ~/.claude/skills/chinese-ai-trace-rewriting
```

扫描脚本需要 Python 3 与 markdown-it-py：

```bash
pip install markdown-it-py
```

## 3. 使用

安装以后，直接请 agent 改写或审阅中文技术文档的语言，agent 会按 `SKILL.md` 的步骤执行。请求的例子：

- “把 docs/design.md 去一下 AI 味。”
- “这份故障复盘读起来像翻译的，帮我改成自然的中文，技术内容不要动。”
- “检查这份接入指南里的防御性写作和黑话，只标出问题，先不要改。”

在 Claude Code 中也可以输入 `/chinese-ai-trace-rewriting` 直接调用这个 skill。

扫描脚本可以单独运行，`<skill 目录>` 是 skill 的安装位置：

```bash
python3 -B <skill 目录>/scripts/check_language.py <文档路径>
```

脚本用 markdown-it-py 解析文档，代码块与行内代码不参与扫描，报告禁止的句式、禁止的字词，以及需要核对的说法、受限用字与英文报告用语。每一条命中都需要回到上下文判断，判断方法写在参考文档第 8.2 节。防御性写作、作者工作过程的叙述、术语与命名这几类痕迹无法用字词匹配，需要按参考文档第 8.3 节通读核对。

## 4. 文件结构

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 六个执行步骤：每一步使用的参考文档章节与产出 |
| `references/chinese-technical-writing-ai-trace-rewriting.md` | 参考文档《中文技术文档中 AI 写作痕迹的识别与改写》全文，共 8 章 |
| `scripts/check_language.py` | 扫描不使用的字词、受限的字与对比句式的脚本 |
| `scripts/markdown_prose.py` | `check_language.py` 使用的函数：用 markdown-it-py 取出代码以外的正文 |

## 5. 许可

MIT，见 [LICENSE](LICENSE)。
