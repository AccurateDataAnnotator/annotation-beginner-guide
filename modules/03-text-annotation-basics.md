# Module 03 — Text Annotation Basics

> **Level:** Beginner | **Reading time:** ~7 minutes

---

## What Is Text Annotation?

Text annotation means reading a piece of text and adding structured labels or judgments to it — according to a set of guidelines provided by the client or platform.

The key word is **guidelines**. Annotation is not about your personal opinion. It's about applying a defined standard consistently.

---

## 🏷️ Common Text Annotation Tasks

### 1. Sentiment Analysis

You read text and decide whether the overall feeling is **positive**, **negative**, or **neutral**.

**Example:**

> *"The delivery was fast and the product looks exactly like the photo."*
> → **Positive**

> *"The package arrived damaged and customer support never responded."*
> → **Negative**

> *"The product arrived on Tuesday."*
> → **Neutral**

---

### 2. Named Entity Recognition (NER)

You identify and label specific types of words in a sentence.

Common entity types:
- **PERSON** — names of people
- **ORG** — names of organizations or companies
- **LOC** — names of places or locations
- **DATE** — dates and time references

**Example:**

> *"[Elon Musk]**PERSON** announced that [Tesla]**ORG** will open a new factory in [Berlin]**LOC** in [2026]**DATE**."*

---

### 3. Text Classification

You assign one or more categories to a piece of text.

**Example categories:** spam / not spam, offensive / not offensive, on-topic / off-topic, formal / informal

**Example:**

> *"WIN A FREE iPhone! Click now!!!"*
> → **Spam**

---

### 4. Intent Labeling

You identify what the user is trying to accomplish with their message.

**Example:**

> *"What's the weather like in Cairo tomorrow?"*
> → Intent: **weather_query**

> *"Can you book me a table for two at 7pm?"*
> → Intent: **restaurant_reservation**

---

## 📋 The Golden Rules of Text Annotation

These apply whether you're a beginner or a professional:

1. **Read the full text** before labeling anything
2. **Follow the guidelines exactly** — not your personal preference
3. **Be consistent** — label similar examples the same way every time
4. **When in doubt, re-read the guidelines** — don't guess
5. **Flag edge cases** — most platforms have a way to report unclear or unusual examples

---

## ⚠️ Common Beginner Mistakes

| Mistake | Why It's a Problem |
|--------|-------------------|
| Labeling based on personal opinion | Breaks consistency, fails QA checks |
| Skimming the text | Misses important context |
| Ignoring annotation guidelines | Direct cause of low accuracy scores |
| Rushing through tasks | Errors accumulate and affect your score |
| Treating every platform the same | Each platform has its own rules |

---

## 🧪 Practice Example

Try labeling this sentence for sentiment:

> *"The course content was good, but the website kept crashing."*

Think before you scroll...

**Answer:** This is a **mixed** sentiment — positive about the content, negative about the website. Many platforms use a "mixed" or "neutral" label for this. Some ask you to label the **dominant** sentiment (negative, in this case, since the technical problem is a complaint). **Always check your guidelines first.**

---

## ✅ Key Takeaways

- Text annotation involves applying consistent labels to written content
- Common tasks: sentiment, NER, classification, intent labeling
- The guidelines are law — follow them, don't interpret freely
- Consistency is the most valued skill in annotation

---

## ➡️ Next: [Module 04 — Rating & Ranking AI Responses](./04-rating-and-ranking.md)
