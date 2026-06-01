# Module 04 — Rating & Ranking AI Responses

> **Level:** Beginner | **Reading time:** ~7 minutes

---

## Why Rating & Ranking Matter

When you rate or rank AI responses, you are directly shaping how future AI models behave. This is called **RLHF** — Reinforcement Learning from Human Feedback.

In plain English: the AI learns to produce responses that humans prefer. Your ratings teach it what "good" looks like.

This makes rating and ranking one of the **most impactful** annotation tasks — and one of the most common in LLM evaluation platforms.

---

## ⭐ Rating: How It Works

You are shown an AI-generated response to a user's question. You give it a score based on defined criteria.

**Common rating scales:**
- 1–5 stars
- 1–7 scale
- Binary: thumbs up / thumbs down
- Likert scale: Strongly Disagree → Strongly Agree

**Common rating dimensions:**

| Dimension | What you're checking |
|-----------|---------------------|
| **Helpfulness** | Did the response actually help the user? |
| **Accuracy** | Is the information correct? |
| **Clarity** | Is it easy to understand? |
| **Safety** | Does it avoid harmful content? |
| **Instruction Following** | Did the AI do what the user asked? |

---

## 🔁 Ranking: How It Works

You are shown **two or more AI responses** to the same prompt. You choose which one is better — or rank them from best to worst.

**Example:**

> **User prompt:** *"Explain photosynthesis in simple terms."*
>
> **Response A:** *"Photosynthesis is the process by which plants use sunlight, water, and carbon dioxide to produce oxygen and energy in the form of sugar."*
>
> **Response B:** *"Photosynthesis is a very important biological process. Plants need it to live."*

Which is better? **Response A** — it's specific, accurate, and actually explains the process. Response B is vague and uninformative.

---

## 🧠 How to Rate Well: A Framework

Before giving any score, ask yourself these questions:

**1. What did the user actually ask for?**
Don't rate the response in isolation. Always read the original prompt first.

**2. Is the information correct?**
If you're unsure, look it up. Never rate inaccurate information as high-quality.

**3. Does the response fully address the prompt?**
Partial answers should score lower than complete answers.

**4. Is it clearly written?**
A correct answer written in a confusing way is still a poor response.

**5. Would a real user be satisfied?**
Think like the person who sent the message — not like a critic.

---

## ⚠️ Rating Traps to Avoid

| Trap | Description |
|------|-------------|
| **Length bias** | Assuming longer = better. A concise, accurate response beats a long, rambling one. |
| **Confidence bias** | Assuming a confident-sounding response is accurate. Always verify. |
| **Familiarity bias** | Rating responses on topics you know well more harshly than unfamiliar topics. |
| **Recency bias** | In ranking tasks, favoring whichever response you read last. |
| **Personal style preference** | Rating a response lower because you wouldn't phrase it that way personally. |

---

## 🧪 Practice Rating

**Prompt:** *"What is the capital of Australia?"*

**Response A:** *"The capital of Australia is Sydney."*

**Response B:** *"The capital of Australia is Canberra. While Sydney is the largest city, Canberra has been the official capital since 1913."*

Rate each response for **accuracy** on a 1–5 scale.

**Answer:** Response A = **1/5** (factually wrong). Response B = **5/5** (correct, with useful context). This is a case where a confident response is completely wrong — a common trap for beginners.

---

## ✅ Key Takeaways

- Rating and ranking directly teach AI what "good" looks like
- Always read the prompt before evaluating the response
- Watch out for length bias, confidence bias, and personal style preferences
- Accuracy matters more than style

---

## ➡️ Next: [Module 05 — Instruction Following](./05-instruction-following.md)
