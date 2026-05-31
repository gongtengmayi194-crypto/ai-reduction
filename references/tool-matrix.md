# Tool Matrix for Academic Similarity Reduction

Use this reference when choosing tools for a user’s paper similarity workflow.

## Recommended Architecture

1. **Detection layer**: find overlap, missing citations, and AI-like writing risk.
2. **Diagnosis layer**: classify each flagged passage.
3. **Rewrite layer**: rewrite with terminology, meaning, and authorship constraints.
4. **Citation/detail layer**: preserve citations and add real user-provided details.
5. **Review layer**: rerun similarity/AIGC checks and compare meaning.

## Tools

| Tool | Best role | Automation fit | Notes |
|---|---|---:|---|
| Grammarly Plagiarism Detection API | Originality scoring and document-scale detection | High | Official REST API; useful for organization workflows. |
| Copyleaks API | Plagiarism/AI/content authenticity scanning | High | Good API-first option; supports files, multilingual checks, and AI detection workflows. |
| GPTZero | AI-writing detection reference | Medium | Useful for manual AI-likeness checks; scores are probabilistic, not definitive. |
| Originality.ai | AI/plagiarism detection reference | Medium | Often used for web/content workflows; verify suitability for academic Chinese. |
| Turnitin AI writing indicator | Institution-level AI-writing reference | Low | Usually only available through schools; treat institutional result as final if used. |
| Paperpal | Academic writing, polishing, plagiarism support | Medium | Strong for research writing; check current integration options. |
| Scribbr | Thesis/dissertation plagiarism and citation review | Low-Medium | Good manual review tool; API availability not the default path. |
| QuillBot | Sentence-level paraphrasing and grammar | Low-Medium | Useful manually; public official API for paraphrasing/checking is not the reliable default. |
| Quetext | Basic plagiarism checking | Low | Better as manual fallback. |
| Smodin | Quick web-based checks and rewriting | Low | Manual use; verify output carefully. |
| 云知改写 | Chinese paper rewriting/checking assistance | Low | Chinese UI workflow; use manually unless official API is confirmed. |
| 笔灵 AI | Chinese writing/rewrite assistant | Low | Useful for drafts; manually verify academic accuracy. |
| SpeedAI 科研助手 | Chinese academic workflow support | Low | Useful in Chinese research-writing contexts; verify claims. |
| PaperYY | Chinese plagiarism-check ecosystem | Low | Manual checking/reference; institution-specific results may differ. |

## Skill Implementation Guidance

If building automation:

- Use Grammarly or Copyleaks as the detector when API keys are available.
- Use AI-writing detectors only as risk signals, not truth machines; their scores can vary by language, genre, and topic.
- Keep rewriting local to the agent unless the user explicitly wants a third-party web tool.
- Treat Chinese web tools as manual recommendations unless official, documented APIs exist.
- Store no paper text, API keys, or reports unless the user explicitly asks.
- For AIGC-style reduction, request real details from the user instead of inventing specificity.

## Output Contract for Tool Recommendations

When asked “用哪个工具”, answer with:

```markdown
**推荐组合**：检测工具 + 改写/人性化流程 + 复检工具
**为什么**：...
**适合场景**：中文/英文、本科/硕博、初稿/终稿
**自动化程度**：高/中/低
**注意**：不能保证固定查重率或 AIGC 率；必须保留引用、事实准确性和真实作者经验。
```
