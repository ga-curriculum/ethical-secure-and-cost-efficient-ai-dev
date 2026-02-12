
# Instructor Guide: Ethical, Secure, and Cost-Efficient AI Development

## Module Overview

In this module, learners explore responsible AI design principles, ethical implications, and strategies for managing compute and cost efficiency. This is the "Safety Engineering" module. Students move from "Can we build it?" to "Should we build it?" and "Can we afford to run it?"

## Learning Objectives

By the end of this session, students will be able to:

* **Apply ethical and sustainable practices** in developing and deploying AI-powered web solutions.
* **Audit** a codebase for common security flaws like Prompt Injection.
* **Implement** tangible code defenses (Rate Limiting, Caching) to manage the economic impact of AI.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| --- | --- | --- |
| **15 min** | **The Responsibility Triangle** | Draw the Triangle (Ethics, Security, Cost). Explain that maximizing one often hurts the others (e.g., maximum security checks increase cost). |
| **25 min** | **Ethics & Bias** | Discussion: "The Hiring Bot." Ask students to brainstorm how valid data (zip codes) can be a proxy for biased data (race/income). |
| **25 min** | **Security (Injection)** | Live Demo: Use a "Jailbreak" prompt on a standard chatbot (e.g., "DAN" - Do Anything Now). Show how easy it is to break safeguards without delimiters. |
| **25 min** | **Cost & Caching** | The "Leaky Bucket" Analogy. Money flows out with every token. Show how Caching plugs the hole. |
| **30 min** | **Lab: Auditing Usage** | Facilitate the lab. Help students configure `express-rate-limit` and tweak their system prompts for safety. |

---

## Delivery Notes & Teaching Tips

### 1. The "Jailbreak" Demo

* **Engagement:** Students love seeing AI break the rules.
* **Activity:** Challenge the class to trick your demo bot into saying something it shouldn't (e.g., revealing a hidden password in the system prompt).
* **The Lesson:** This proves that *instructions* alone are not enough; you need architectural safeguards.

### 2. The Cost Calculation (Math Reality Check)

* **Exercise:** Put the numbers on the board.
* 10,000 users.
* 10 messages/day.
* 1,000 tokens/message.
* **Result:** Thousands of dollars a month.


* **Impact:** This usually shocks students who are used to "Free Tier" coding. It emphasizes why efficient code matters.

### 3. Caching "Semantic" Matches

* **Advanced Tip:** If a student asks "How do we cache if the questions aren't *exactly* the same?", mention **Semantic Caching**. (Using embeddings to see if Question A is *similar enough* to Question B to serve the same answer).

---

## Lab Guide: Auditing API Usage and Ethics

**Lab Objective:** Audit API usage, implement rate limiting, and document ethical considerations.

### Setup

* **Tools:** Node.js, `express-rate-limit` package.
* **Scenario:** A hypothetical "Health Advice" chatbot that is currently unsafe and expensive.

### Common Student Issues & Solutions

* **Issue:** "Rate limiter isn't working; I can still spam requests."
* *Solution:* They might be restarting the server (which resets the memory). Or testing from `localhost` where IP handling can be tricky. Ensure `trust proxy` is set if behind a proxy.


* **Issue:** "The AI ignores my safety instructions."
* *Solution:* Move the safety instructions to the **end** of the prompt (Recency Bias) or repeat them. "Do not do X. Remember, do not do X."


* **Issue:** "How do I count tokens in Node.js?"
* *Solution:* They don't need to be perfect. `String.length / 4` is a good rough estimate for English text. For precision, mention the `tiktoken` library.



### Debrief Questions

At the end of the lab, ask:

1. "If a user asks for 'Medical advice for a headache', and we block it, is that a failure or a success?" (Success for liability, potentially bad for UX—it's a trade-off).
2. "Why is `express-rate-limit` not enough for a distributed production app?" (Because it stores counts in memory; if the server restarts, the count resets. You need Redis for real production).

---

## Resources for the Instructor

* **Reference:** [OWASP Top 10 for LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
* **Reference:** [TikToken (Tokenizer)](https://github.com/openai/tiktoken)
* **AI Prompt Bank:**
* *"Write a system prompt that politely refuses to answer questions about politics."*
* *"Explain 'Prompt Injection' using the analogy of a rebellious employee."*