# Discourse Classifier Planning

## Community

**Chosen Community:** r/anime

**Why r/anime:** r/anime is a large, active community (700k+ members) where discourse is text-heavy and varies significantly in quality. Members discuss episodes, recommend shows, debate character development, share hot takes about rankings, and react emotionally to moments — all in the same thread. The community clearly values substantive discussion while tolerating casual reactions and opinions, making it ideal for distinguishing discourse quality. Compared to smaller anime communities, r/anime has enough volume and diversity to collect 200+ labeled examples across all three categories.

---

## Labels

### 1. ANALYSIS
**Definition:** Structured reasoning about the work (plot, characters, themes, quality) with specific evidence from the show or other works.

**Examples:**
- "The first Return from Zero moment came from Rem accepting and embracing Subaru for all his flaws because she loved him... The second Return from Zero moment came from Emilia accepting and embracing an amnesiac Subaru for all his flaws because she loves Subaru and making him realize he can love himself..."
- "It treats the girls' emotions of unrequited love and their effect on their friendship with complete honesty, and the complex feelings of these teenagers are thoroughly explored to the point of it being a top tier comedy and a top tier drama at the same time."

### 2. REACTION
**Definition:** Immediate emotional response to a specific moment or event, focused on feeling rather than reasoning.

**Examples:**
- "When Stay Alive started playing I was in tears. Our boy Subaru got his determination back!"
- "I love pouty Richeh's face btw"

### 3. HOT TAKE
**Definition:** Confident opinion or assertion without substantive reasoning, stated as fact rather than argument.

**Examples:**
- "Took her 4 seasons and a comatose Rem, this might be the most reliable strat to win Best Girl in a series."
- "Their zealots will downvote you."

---

## Hard Edge Cases

**Ambiguous Post:** "One of the best re zero episodes and well deserved 5k before the break. The dialog and music were fantastic."

**Why it's ambiguous:** The comment asserts the episode is "one of the best" (opinionated framing) but provides praise for specific elements ("dialog and music were fantastic"), which could look analytical.

**Decision Rule:** If you assert something is good and provide *specific reasoning* about WHAT made it good (naming specific scenes, character moments, narrative techniques, or how it compares to other works), classify as **ANALYSIS**. If you assert it's good with only *general praise* (generic terms like "fantastic," "amazing," "well done"), classify as **HOT TAKE**. In this case, "dialog and music fantastic" offers no specifics, so → **HOT TAKE**.

---

## Data Collection Plan

**Source:** r/anime episode discussion threads and general discussion posts

**Target Distribution:**
- 70 ANALYSIS posts (substantive, detailed reasoning)
- 60 REACTION posts (immediate emotional responses)
- 70 HOT TAKE posts (opinionated assertions without depth)
- **Total: 200 posts**

**Collection Method:**
1. Identify active episode discussion threads (typically pinned weekly)
2. Sort by "best" and "controversial" to capture diverse discourse
3. Include both highly upvoted and lowly-ranked comments (to avoid upvote bias)
4. Collect from 4–6 different episode threads and general discussion posts to ensure diversity across shows and discourse types

**If labels are underrepresented:** If after 200 posts one label has <50 examples, continue sampling from new threads until reaching 50+ per label. Likely imbalance: REACTION may be overrepresented (many short emotional comments); ANALYSIS may be underrepresented (fewer long, reasoned posts).

---

## Evaluation Metrics

**Primary Metric: F1 Score (weighted by label)**
- Why: F1 balances precision and recall. A classifier that only predicts HOT TAKE would get high accuracy but useless recall for ANALYSIS, which is the highest-value category. Weighted F1 reflects that correctly identifying ANALYSIS posts matters most.

**Secondary Metrics:**
- **Per-class Recall for ANALYSIS:** What fraction of actual analysis posts does the model catch? High recall here is critical — missing analysis posts means the tool surfaces low-quality discourse.
- **Precision for HOT TAKE:** What fraction of posts the model flags as HOT TAKE are actually hot takes? High precision avoids false positives that would frustrate community members.
- **Confusion Matrix:** Which labels does the model confuse most? (E.g., ANALYSIS vs. HOT TAKE with light evidence?) This guides failure analysis.

**Why these metrics:** Accuracy alone is misleading — if the goal is to surface high-quality discourse, you need high recall for ANALYSIS and high precision for HOT TAKE to avoid irritating users with false positives.

---

## Definition of Success

**Minimum Viable Performance:**
- **F1 ≥ 0.70** (weighted across all labels) to demonstrate the classifier learns meaningful distinctions
- **ANALYSIS recall ≥ 0.65** to ensure the tool catches at least 2 of 3 substantive posts
- **HOT TAKE precision ≥ 0.70** to keep false positives below 30%

**Good Enough for Deployment:**
- **F1 ≥ 0.75** (weighted)
- **ANALYSIS recall ≥ 0.75** (catches 3 of 4 substantive posts)
- **HOT TAKE precision ≥ 0.80** (at most 20% false positives)

**Specific Use Case:** If deployed to r/anime, the classifier would help curate high-quality discussion threads by highlighting ANALYSIS posts and de-emphasizing HOT TAKE posts in sort order. A classifier hitting 0.75 F1 would meaningfully improve signal-to-noise ratio without being so strict it filters out the community's natural mix of discourse.

---

## AI Tool Plan

### Label Stress-Testing
**What:** Give the AI the label definitions and the edge case rule, ask it to generate 5–10 posts that sit at the boundary between two labels.

**When:** Before annotating the full 200 examples, test whether generated boundary cases can be classified using our decision rule. If the AI produces posts we can't classify cleanly, the definitions need tightening now.

**Tool:** Claude (Sonnet or Haiku) with instructions to generate maximally ambiguous examples.

**Success Criteria:** We classify all generated examples consistently using our edge case rule, or we identify specific definitions that need refinement.

### Annotation Assistance
**What:** After annotating ~50 examples ourselves, we'll have a labeled sample. We can then prompt Claude to pre-label the remaining ~150 examples, then review Claude's labels and correct misclassifications before final training.

**When:** Mid-annotation, after we've established clear examples and identified any patterns Claude might miss.

**Tool:** Claude with few-shot prompting (provide 3–5 clear examples per label, then ask it to classify new posts).

**Tracking:** We'll mark all Claude-pre-labeled examples with a `[PRELABELED]` tag in our dataset for disclosure in the AI usage section of the final report.

**Success Criteria:** Claude's pre-labels match our manual labels at ≥80% agreement, reducing our annotation burden while maintaining quality.

### Failure Analysis
**What:** After training and evaluating the model, we'll extract the list of mispredicted posts (false positives, false negatives, confused pairs) and ask Claude to identify patterns: e.g., "which types of ANALYSIS posts does the model confuse with HOT TAKE?" or "are certain topics (character ranking, production quality) systematically misclassified?"

**When:** After final model evaluation.

**Tool:** Claude with the confusion matrix and example mispredictions as input.

**Verification:** We'll manually spot-check Claude's pattern hypotheses against 10–20 mispredicted posts to confirm patterns before including them in the final report.

**Success Criteria:** Claude identifies 2–3 distinct failure modes that we can verify manually and explain in the evaluation section.
