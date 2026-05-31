---
name: academic-similarity-reduction
description: Use when polishing academic papers or formal reports, lowering similarity or AIGC-style risk, reviewing plagiarism/AI-writing reports, rewriting high-overlap or machine-like passages, preserving technical meaning, or fixing missing citations in Chinese or English manuscripts.
---

# Academic Similarity Reduction

## Overview

Use this skill to turn “论文降重 / 降 AIGC 风险” into a compliant academic editing workflow: diagnose why a passage is similar or machine-like, rewrite without changing scholarly meaning, preserve terminology, add concrete human context, and give citation guidance where needed.

**Core rule:** never help users evade academic integrity systems. Help them improve originality, attribution, clarity, authorship transparency, and citation compliance.

## Safe Scope

Do:
- Rewrite user-provided text while preserving claims, data, terminology, and logical relations.
- Explain why a passage may be flagged: copied wording, common definitions, missing citation, boilerplate methods, or terminology density.
- Suggest citation placement and reference-format reminders when source attribution is missing.
- Produce multiple academic rewrite options with different sentence structures.
- Work from plagiarism/similarity reports if the user provides highlighted passages.
- Reduce “AI 味” by removing generic phrasing, repetitive cadence, empty transitions, over-neat paragraph structure, and unsupported claims.
- Add user-provided real experience, observation, data, or discipline-specific detail to make writing more authentic.
- For Chinese formal reports, reduce over-polished “满分作文” structure while preserving required seriousness.

Do not:
- Promise a target similarity percentage or guarantee passing Turnitin, iThenticate, CNKI, Wanfang, VIP, AIGC, or institutional checks.
- Promise an AI-generated percentage will drop to a specific value or guarantee passing any AI detector.
- Remove citations to make copied ideas appear original.
- Fabricate sources, page numbers, DOIs, experiments, data, or literature claims.
- Invent personal experiences, practice details, interviews, survey data, or experimental results.
- Rewrite entire papers blindly without diagnosing risk sections.
- Provide tactics for bypassing AI detectors or plagiarism systems.

## Workflow

1. **Collect inputs**
   - Ask for the text, report highlights, discipline, language, citation style, whether terminology must be preserved, and whether the goal is similarity reduction, AIGC-style reduction, or both.
   - For practice reports, ideological reports, reflections, applications, or summaries, ask for real activity details: time/place, what the user actually did, one concrete observation, one personal feeling, and one follow-up action.
   - If a full paper is provided, process by section or paragraph batches.

2. **Classify each flagged passage**

   | Risk type | Signs | Best fix |
   |---|---|---|
   | Direct wording overlap | Long identical phrases | Rewrite structure + cite source |
   | Missing attribution | Specific idea/data lacks citation | Add citation note before rewriting |
   | Common definition | Textbook-like concept explanation | Condense + cite standard source if needed |
   | Methods boilerplate | Standard procedure wording | Keep precision, alter syntax minimally |
   | Terminology density | Proper nouns/formulas repeated | Preserve terms; vary surrounding prose |
   | Machine-like prose | Generic transitions, repetitive cadence | Humanize rhythm and remove filler |
   | AIGC-template prose | “深刻认识到/具有重要意义/不仅...而且...” repeated | Add concrete detail + vary paragraph structure |
   | Unsupported polished claims | Grand conclusions without evidence | Weaken claim or request real evidence |

3. **Rewrite with constraints**
   - Preserve technical nouns, formulas, variable names, numbers, and conclusions.
   - Change sentence architecture, not only synonyms.
   - Prefer “拆句、合句、换主语、调整论证顺序、显化因果关系”.
   - For Chinese papers, avoid web-novel/marketing style; use concise academic Chinese.
   - For English papers, avoid over-polished generic AI prose; keep field-specific wording.
   - For AIGC-style reduction, prioritize specificity over decoration: concrete event, precise object, actual observation, measured limitation, and personal reasoning.
   - Keep appropriate formality. Do not make academic or political writing sound casual just to appear “human”.
   - For Chinese formal reports, write like a real student submitting a serious report: plain, specific, slightly uneven, not literary, not slogan-heavy.

4. **AIGC-style reduction pass**
   - Delete or rewrite filler openings: “随着……快速发展”, “在当今时代背景下”, “通过本次活动我深刻认识到”.
   - Break mechanical structure: avoid every paragraph ending with a slogan-like sentence.
   - Vary sentence length and paragraph rhythm.
   - Replace generic virtue words with evidence: what was seen, heard, compared, learned, or changed.
   - Convert vague authority claims into sourced claims or personal observations.
   - Preserve required political/academic terminology, but reduce repeated formulaic framing.

5. **Chinese formal report pass**
   Use this when handling 入党积极分子实践报告、思想汇报、社会实践报告、心得体会、课程实践总结.

   Avoid:
   - Every paragraph following “活动事实 → 思想升华 → 行动表态”.
   - Even paragraph length and uniformly smooth transitions.
   - Repeating “深刻认识到 / 进一步坚定 / 具有重要意义 / 作为一名...”.
   - Over-complete coverage: history, meaning, identity, responsibility, future plan in every section.
   - Grand closing sentences after every paragraph.

   Prefer:
   - Start with a modest real thought: “去之前我以为...”, “听到这里我才意识到...”, “这个地方我停留得比较久”.
   - Let some paragraphs only describe observation; do not force each paragraph to end in ideology.
   - Use one or two imperfect but believable self-reflections: “以前我更多关注...”, “这点我之前想得不够”.
   - Keep formal terms where needed, but surround them with concrete context.
   - Use varied paragraph lengths: one short paragraph is acceptable; not all paragraphs need to be 150-200 Chinese characters.
   - Make the final action plan small and credible: “认真完成课程任务、主动参与集体事务、遇到问题不先躲开”.

6. **Return structured output**

   ```markdown
   ## 段落 N
   **风险判断**：直接措辞重复 / 缺引用 / 术语密集 / 方法模板化 / AIGC 模板感
   **保留要点**：...
   **改写版 A（稳妥）**：...
   **改写版 B（更自然/更像本人）**：...
   **引用建议**：这里需要引用原始来源；不要删除已有引用。
   **AIGC 风险处理**：删掉哪些套话、补入哪些具体细节、保留哪些正式表达。
   **中文正式报告处理**：是否降低了满分作文感、是否保留严肃语气、是否避免编造细节。
   **复检提醒**：建议用原查重/AI 检测系统或 Grammarly/Copyleaks/Paperpal 等复检。
   ```

7. **Quality gate**
   - Verify meaning did not drift.
   - Verify no citation was removed unless it was duplicate formatting.
   - Verify claims are not stronger than the original.
   - Verify rewritten text still sounds like academic writing.
   - Verify no fake experience, fake data, fake source, or fake personal reflection was added.
   - Verify the text is less formulaic without becoming informal or unserious.
   - For Chinese formal reports, verify it does not read like a generic high-score essay: too balanced, too smooth, too complete, too many abstract nouns.
   - Verify at least some sentences contain concrete scene/sequence wording rather than only conclusions.

## Tool Selection

Read `references/tool-matrix.md` when the user asks which software/API/toolchain to use or wants automation.

Quick default:
- API-first detection: Grammarly Plagiarism Detection API, Copyleaks API.
- AI-writing/AIGC check reference: Copyleaks AI Detector, GPTZero, Originality.ai, Turnitin AI writing indicator where institutionally available.
- Manual academic polishing: Paperpal, Scribbr, QuillBot.
- Chinese paper assistance: 云知改写、笔灵 AI、SpeedAI、PaperYY as manual references only unless official API access is confirmed.

## Rewrite Patterns

### Chinese academic example

Original:
> 随着人工智能技术的快速发展，深度学习方法已经广泛应用于图像识别、自然语言处理和推荐系统等领域，并取得了显著成果。

Better:
> 近年来，深度学习在图像识别、自然语言处理与推荐系统中的应用逐渐成熟，相关研究也显示出较稳定的性能提升。

Why: changes opening frame, sentence rhythm, and claim strength while preserving meaning.

### Chinese AIGC-style example

Original:
> 通过本次参观活动，我深刻认识到学校历史文化的重要意义，也更加坚定了努力学习、服务社会的理想信念。

Better:
> 参观校史馆时，我第一次把平时熟悉的校园和学校的发展历程联系起来。讲解员提到老一辈师生长期扎根西部、服务农业生产，这让我意识到，学习不只是完成课程任务，也应该回应现实问题。

Why: replaces formulaic reflection with concrete scene, specific information, and a believable personal inference.

### Chinese formal report example

Original:
> 通过此次实践活动，我深刻认识到校史文化的重要意义，也进一步坚定了作为入党积极分子努力学习、服务人民、奉献社会的理想信念。

Too polished:
> 此次校史馆参观让我从学校历史中感受到责任，也让我更加明确青年学生应当把个人成长融入国家发展之中。

Better:
> 去之前，我以为校史馆主要是看校名沿革和荣誉展示。听讲解员把几个办学阶段串起来以后，我才发现，学校很多传统不是写在展板上的口号，而是和一代代师生长期做的事情有关。这个认识比单纯记住几句校训更具体。

Why: the better version keeps formal tone but adds a believable thought process, avoids a perfect slogan ending, and uses concrete viewing/listening context.

### English academic example

Original:
> With the rapid development of artificial intelligence, deep learning has been widely used in image recognition, natural language processing, and recommendation systems, achieving significant results.

Better:
> Recent advances in deep learning have made it a common approach in image recognition, natural language processing, and recommender systems, where it has produced consistent empirical gains.

Why: replaces generic “rapid development” framing and makes the contribution more precise.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Only replacing synonyms | Change sentence structure and information order |
| Removing citations | Keep citations; add missing ones |
| Over-humanizing academic text | Maintain formal, discipline-appropriate tone |
| Changing technical meaning | Preserve claims, values, variables, and scope |
| Chasing a percentage | Focus on originality, attribution, and clarity |
| Treating AIGC reduction as detector evasion | Improve specificity, authorship, and evidence instead |
| Adding fake details to sound human | Ask for real details or mark placeholders clearly |
| Making the text too perfect | Add credible unevenness: concrete observation, modest self-correction, shorter sentences |
| Ending every paragraph with a slogan | Let some paragraphs end with a plain observation or unfinished-looking reflection |

## Final Response Style

Be direct and practical. If the user asks for “降重” or “降 AIGC”, say you can help with compliant rewriting, citation cleanup, and reducing formulaic AI-like prose. Do not moralize, but keep the boundary clear: no guarantees, no detector-bypass tactics, no fabricated content.
