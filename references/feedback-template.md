# Feedback Template

Use this structure for the final Markdown report. Default to Chinese. If the user asks for English, translate headings and commentary into English while preserving the same structure.

```markdown
# TOEFL Writing Feedback

## 总体评价

**任务类型：** {{task_type}}  
**估计分数：** {{overall_score}} / 5  
**评分信心：** {{confidence}}  
**本次批改对象：** {{brief_prompt_or_topic_identifier}}  
**统计：** {{word_count}} words | {{sentence_count}} sentences | avg. {{avg_sentence_length}} words/sentence

{{overall_comment}}

## 维度评分

| 维度 | 分数 | 简评 |
|---|---:|---|
| 结构 | {{structure_score}} | {{structure_summary}} |
| 内容 | {{content_score}} | {{content_summary}} |
| 语言 | {{language_score}} | {{language_summary}} |

## 分数理由

{{score_reason}}

## 主要修改建议

{{main_advice}}

## 语法与语言错误

以下列出本文中所有需要修改的语法、拼写、词形、标点、搭配或用法问题。

| # | 原文 | 问题 | 修改建议 |
|---:|---|---|---|
| 1 | {{original_error_1}} | {{error_explanation_1}} | {{correction_1}} |
| 2 | {{original_error_2}} | {{error_explanation_2}} | {{correction_2}} |
| 3 | {{original_error_3}} | {{error_explanation_3}} | {{correction_3}} |

{{grammar_pattern_summary}}

## 句子升级

选择最影响分数的 2-4 个句子进行升级。不要在这里重写全文。

**Original:**  
{{original_sentence_1}}

**Revised:**  
{{revised_sentence_1}}

**Why:**  
{{revision_reason_1}}

---

**Original:**  
{{original_sentence_2}}

**Revised:**  
{{revised_sentence_2}}

**Why:**  
{{revision_reason_2}}

## 原文改写策略

{{revision_strategy}}

## 改写后文章

{{revised_response}}

## 可迁移语料积累

### 观点角度

{{topic_viewpoints}}

### 高频表达

{{useful_expressions}}

### 可复用句型

{{reusable_sentence_patterns}}

## 下次训练重点

{{next_practice_focus}}
```

## Length Control

- Keep the full report roughly 900-1500 Chinese characters when the response is short or moderate.
- The grammar table may exceed this range when many errors must be listed; completeness is more important than length for this section.
- Keep the revision strategy short: 3-5 concise sentences.
- Keep topic language accumulation focused: 3-5 viewpoint angles, 4-8 useful expressions, and 3-5 reusable sentence patterns.

## English Version

If the user requests English feedback, use these headings:

- Overall Evaluation
- Dimension Scores
- Score Rationale
- Main Revision Advice
- Grammar and Language Errors
- Sentence Upgrades
- Revision Strategy
- Revised Response
- Transferable Language Bank
- Next Practice Focus
