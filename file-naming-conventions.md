# 文件命名规范

本规范用于统一项目内 Markdown 文档和普通文本文件的命名方式，方便查找、引用和长期维护。

## 基本规则

1. 文件名使用小写英文。
2. 单词之间使用连字符 `-`，不使用空格、下划线或驼峰命名。
3. 文件名应直接表达内容主题，避免使用过于笼统的名称。
4. 不在文件名中使用 emoji、中文标点或特殊符号。
5. Markdown 文档统一使用 `.md` 后缀。

## 推荐格式

```text
主题-类型.md
```

常见类型包括：

| 类型 | 使用场景 | 示例 |
| --- | --- | --- |
| `overview` | 概览类文档，介绍是什么、解决什么问题、核心能力 | `codegraph-overview.md` |
| `guide` | 教程或使用指南，强调操作方法 | `prompt-engineering-guide.md` |
| `getting-started` | 快速开始文档，强调安装、配置和最小可用流程 | `codegraph-getting-started.md` |
| `reference` | 参考手册，适合参数、API、配置项说明 | `model-config-reference.md` |
| `examples` | 示例集合 | `rag-examples.md` |
| `faq` | 常见问题 | `ai-tools-faq.md` |

## 命名示例

推荐：

```text
codegraph-overview.md
prompt-engineering-guide.md
rag-introduction.md
agent-workflow.md
ai-tools-list.md
file-naming-conventions.md
```

不推荐：

```text
CodeGraph_Introduction.md
PromptGuide.md
AI Tools.md
文档说明.md
intro.md
note.md
```

## README 命名

项目入口文档保留通用命名：

```text
README.md
```

如果需要草稿或备用版本，也应使用语义化名称，避免 `README2.md` 这类难以判断用途的文件名。可以改为：

```text
readme-draft.md
project-overview-draft.md
```
