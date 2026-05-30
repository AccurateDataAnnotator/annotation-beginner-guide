# Module 05 — Instruction Following

> **Level:** Beginner | **Reading time:** ~6 minutes

---

## What Is Instruction Following?

In LLM evaluation, **instruction following** means: *did the AI do exactly what the user asked — no more, no less?*

This sounds simple. In practice, it requires you to read carefully, think precisely, and understand the difference between what a user *said* and what they *implied*.

---

## Why It's One of the Most Important Criteria

Instruction following is often weighted heavily in LLM evaluation tasks because:

- An accurate but off-topic response is **not useful**
- A well-written response that ignores the prompt **fails the user**
- AI models that follow instructions reliably are much more valuable in real products

A response can be beautifully written and factually correct — and still receive a **low score** if it didn't follow the instructions.

---

## 🔍 What to Look For

### 1. Explicit Instructions

These are stated directly in the prompt.

> *"Write a haiku about rain."*

Did the AI write a haiku (5-7-5 syllable structure)? If it wrote a regular poem instead — **instruction not followed.**

---

### 2. Format Instructions

> *"Give me a bullet-point list of 5 tips for better sleep."*

Check:
- Is it a bullet-point list? ✅ or ❌
- Does it have exactly 5 tips? ✅ or ❌

If the AI gave a paragraph instead of a list, or gave 3 tips instead of 5 — **instruction not followed.**

---

### 3. Tone and Style Instructions

> *"Explain this to me like I'm 10 years old."*

Did the AI use simple vocabulary, short sentences, and relatable comparisons? Or did it use technical jargon? If jargon — **instruction not followed.**

---

### 4. Constraint Instructions

> *"Answer in no more than two sentences."*

Count the sentences. Three or more = **instruction not followed.**

---

### 5. Content Scope Instructions

> *"Only talk about the health benefits. Don't mention any side effects."*

If the AI mentioned side effects — even briefly — **instruction not followed.**

---

## 📊 Instruction Following Checklist

Use this checklist when evaluating any AI response:

- [ ] Did the AI address the main request?
- [ ] Did it follow any format instructions (list, paragraph, table, etc.)?
- [ ] Did it follow any length constraints (word count, sentence count)?
- [ ] Did it follow any tone instructions (formal, casual, simple, technical)?
- [ ] Did it stay within the content scope (topics to include or exclude)?
- [ ] Did it respond in the correct language (if specified)?

If any box is unchecked, the response has an instruction-following failure.

---

## 🧪 Practice Example

**Prompt:** *"Write 3 short sentences about the moon. Use simple language."*

**Response:**
> *"The Moon is Earth's only natural satellite and orbits our planet at an average distance of approximately 384,400 kilometers. Its gravitational influence is responsible for the oceanic tidal forces observed on Earth. The Moon's surface is characterized by craters formed by ancient meteorite impacts."*

Evaluate the instruction following:
- 3 sentences? ✅ Yes
- Simple language? ❌ No — "natural satellite," "gravitational influence," "oceanic tidal forces," and "meteorite impacts" are not simple language

**Score:** Partial. The count was correct but the language instruction was not followed.

---

## ✅ Key Takeaways

- Instruction following = did the AI do exactly what was asked?
- A response can be well-written and still fail on instruction following
- Always check: format, length, tone, scope, and language
- Use a mental checklist before giving your rating

---

## 🎉 You've Completed All 5 Modules!

**What's next?**
- Test yourself with the [Beginner Quiz](../quizzes/beginner-quiz.html)
- Explore [Platforms & Resources](../resources/platforms-and-tools.md)
- Visit the [ADA GitHub](https://github.com/AccurateDataAnnotator) for more tools and guides
