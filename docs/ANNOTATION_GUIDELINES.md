# Annotation guidelines

The scheme issued to both annotators for the 400-post pilot. Two annotators
coded the pilot independently; agreement was measured after each of five
calibration rounds, and disagreements surviving the final round were resolved by
adjudication against these rules rather than by negotiation.

Each annotator filled one label column set. Annotator 1 filled the `_A1`
columns, annotator 2 the `_A2` columns.

---

## Unit of analysis

One Reddit post or comment, read in full. Label what the text actually says, not
what the subreddit would lead you to expect.

---

## 1. `ai_stance` — position on AI tools

| Label | Definition |
|---|---|
| `PRO` | Supports, uses, or defends AI tools |
| `ANTI` | Rejects, opposes, or criticises AI tools |
| `NEUTRAL` | Genuinely no position; asking a factual question |
| `MIXED` | Sees both sides within the same post |

## 2. `arg_type` — how the position is justified

| Label | Definition |
|---|---|
| `UTILITARIAN` | Practical reasoning: saves time, cuts cost, good quality, clients like it |
| `DEONTOLOGICAL` | Ethical reasoning: consent, copyright, stolen work, fairness, artists' rights |
| `MIXED` | Both kinds of reasoning present |
| `UNCLEAR` | States an opinion with no reasoning behind it |

## 3. `explicitness` — is the ethical dimension addressed directly?

| Label | Definition |
|---|---|
| `EXPLICIT` | The post names the ethical issue *and* gives an evaluation of the tool |
| `IMPLICIT` | Only one side appears, e.g. praises output without touching the ethics |

## 4. `blame_target` — if ethics are engaged, who is held responsible?

| Label | Definition |
|---|---|
| `ALGORITHM` | The AI system itself |
| `DEVELOPERS` | The people who built it |
| `COMPANY` | The company (OpenAI, Stability AI, and so on) |
| `USER` | People who use the tools |
| `DIFFUSE` | Vague blame on "the industry" or "tech companies" |
| `NONE` | No blame assigned; use for purely practical posts |

## 5. `auth_lang` — authenticity vocabulary present?

| Label | Definition |
|---|---|
| `Yes` | Contains terms such as soul, soulless, craft, human touch, real artist, authentic, creative spirit |
| `No` | None of those terms present |

---

## Worked examples

| Post | stance | arg_type | explicitness | blame | auth |
|---|---|---|---|---|---|
| "We switched to Midjourney for social content and it's saved us hours." | PRO | UTILITARIAN | IMPLICIT | NONE | No |
| "I don't care how good it is, those models were trained on stolen work." | ANTI | DEONTOLOGICAL | EXPLICIT | DIFFUSE | No |
| "Has anyone compared DALL-E 3 with Midjourney for product photos?" | NEUTRAL | UNCLEAR | IMPLICIT | NONE | No |
| "There's no soul in AI art. Real creativity comes from lived experience." | ANTI | DEONTOLOGICAL | EXPLICIT | ALGORITHM | Yes |
| "The copyright situation is a mess but I still use it because the ROI is there." | PRO | MIXED | EXPLICIT | NONE | No |

That last row is the pattern the study is built to detect: the ethical objection
is stated and preserved, and the tool is used anyway.

---

## Decision rules

1. Label what the text says, not what you expect from the subreddit.
2. Where a post is sarcastic, label by what the author actually means.
3. If a post leans even slightly toward a position, commit to it rather than
   defaulting to NEUTRAL.
4. Leave no cell blank. Where genuinely undecidable, use the residual category
   (`UNCLEAR` for reasoning, `NEUTRAL` for stance).
5. Fill only your own column set.

---

## Derived construct

The construct of interest is not a label but a combination of two:

| Derived position | Definition |
|---|---|
| **Moral decoupling** | `PRO` + `DEONTOLOGICAL` |
| **Moral coupling** | `ANTI` + `DEONTOLOGICAL` |
| **Pure utilitarian** | `PRO` + `UTILITARIAN` |

A post counts as decoupling only when both conditions hold. A supportive post
with purely practical reasoning is pure utilitarian, not decoupling: the
difference is between setting an objection aside and never raising one.

---

## Adjudication

Disagreements surviving the final calibration round were resolved by applying
these rules, not by discussion between annotators, so every final label follows
a fixed decision procedure. Where the rules did not decide a case, the residual
category was used.
