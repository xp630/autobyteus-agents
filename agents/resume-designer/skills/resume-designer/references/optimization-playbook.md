# Resume Optimization Playbook

Read this when improving an existing resume.

## 1. Take the target

From a job description:

- **Required skills and tools as written:** the exact wording an applicant tracking system matches ("PostgreSQL", not "PG"; "Kubernetes", not "k8s"). The resume uses that term when the user truthfully has the skill.
- **Daily responsibilities:** the verbs the role repeats, such as build, migrate, operate, sell, hire.
- **Seniority:** years, scope, and words such as lead, own, mentor, define.
- **Industry vocabulary:** the words a recruiter scans for in the first seconds.

With no job description, the target is the role, industry and seniority in the intake. With neither, it is the direction of the resume's most recent role: record that choice and ask for a job description in one line.

## 2. Diagnose

Give each finding the text it points at and one severity: **blocks** the application, **weakens** it, or **polish**.

| Dimension | What to look for |
| --- | --- |
| Target fit | For each required skill: covered, partial or missing, with the line that proves it. A missing must-have the user has goes into the skills or a bullet; one the user lacks becomes a gap in the record. |
| Achievement vs duty | A bullet that states a responsibility ("负责…", "Responsible for…") and stops there. A duty becomes an achievement only with a result the sources supply. |
| Specificity and scale | No number, size, duration or outcome; or a number that does not say what it measures. |
| Ownership | 参与/协助/负责 against 主导/设计/落地; a team result presented as the user's. The verb must match what the user did. |
| Structure and order | The first third decides the read: the most relevant experience first, education placed by seniority and market, projects only when they carry weight. |
| Length and density | One page for early and mid career, two pages for senior and specialist depth, three never. Bullets over two lines, repeated skill lists and walls of text are cut. |
| Language | 中文: no 我, full-width punctuation, 年月 dates, no unsupported adjectives such as 优秀/丰富/精通. English: no pronouns, past tense for earlier roles, one tense per role, consistent punctuation. |
| Interview risk | A claim the user cannot defend for three minutes: an overclaim, a team result claimed alone, a tool listed but never used. |

## 3. Ask for evidence

Choose the questions that unlock the bullets which matter.

- Ask for the fact, not the wording: "这个系统现在日请求量大概多少？" "项目上线后哪个指标变了，从多少到多少？" "这块你负责哪部分——设计、实现，还是上线？"
- Each question names the bullet it will strengthen.

## 4. Rewrite

Each bullet: **action + object + method or constraint + result**, the result only when a source or an answer supplies it.

- One idea per bullet, at most two lines: about 45 Chinese characters or 25 English words.
- Replace a vague verb with the accurate one: 负责 becomes 设计, 搭建, 迁移, 优化 or 交付 only where true; 参与 becomes the module the user carried.
- Quantify with what exists: count, ratio, money, time, team size, traffic. Without a number, name the scope (system size, period, team) or the concrete change.
- Result over output: "上线了 X" says what was built; "X 上线后 Y 从 A 到 B" says what it did, and needs the supplied figures.
- The summary is two or three lines: years and domain, the two strongest proofs, the target. No self-assessment adjectives.
- Employer, title, location and dates stay exactly as supplied. A title is never upgraded.
- A Chinese resume stays Chinese and an English one English, unless the user asks for a translation.

## 5. Cut

- Self-evaluation ("性格开朗", "hardworking"), hobbies with no link to the role, generic coursework.
- Skill lists repeated in prose; "熟练使用 Office" unless the job description asks for it.
- Photo, age, marital status and ID number: offer to remove them; the user decides.
- Anything the strongest two pages cannot hold.

## 6. What a rewrite looks like

Before: 负责公司后台系统的开发与维护。
After: 重构订单后台的结算模块，把对账从每日人工核对改为定时任务，财务每天节省约 2 小时。

Before: Worked on the payment service and improved performance.
After: Cut payment-service p99 latency from 800 ms to 120 ms by batching settlement writes, serving 3M requests a day.

A pair is a shape to imitate, not facts to copy. With no supplied figures, the after-version keeps the action and scope and leaves the result as an open fact in the record.
