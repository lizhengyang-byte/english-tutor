# English Tutor - Claude Code Skill

英语教学助手 — 处理 Markdown 英文文章，自动生成单词表、加粗单词详解和长难句分析。

## 功能

输入一篇含有 **加粗单词** 和 __下划线句子__ 的 Markdown 英文文章，该 skill 会自动输出三部分内容：

1. **单词详解（段落内）** — 每个加粗单词在其所在段落下方以引用块给出：音标、词性、释义、用法提示、自造例句
2. **长难句分析（段落内）** — 每个下划线句子在其所在段落下方以引用块给出：结构分析、成分划分、翻译、难点提示
3. **单词表汇总（文末）** — 按 A-Z 排序的 Markdown 表格：音标、词性释义、文中原句

## 安装

```bash
# 克隆到 Claude Code 全局 skills 目录
git clone https://github.com/lizhengyang-byte/english-tutor.git ~/.claude/skills/english-tutor
```

安装后在任意 Claude Code 会话中使用 `/english-tutor` 即可激活。

## 使用示例

1. 在 Claude Code 中键入 `/english-tutor`
2. 发送一篇 Markdown 格式的英文文章，将重点单词用 `**bold**` 标记，待分析句子用 `__underline__` 标记
3. 等待自动分析结果

## 输入示例

```markdown
**Artificial intelligence** has transformed modern life. The technology is __reshaping industries at an unprecedented pace__.

Many **algorithms** now power everyday applications, from search engines to recommendation systems.
```

## 开源协议

MIT
