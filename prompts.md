# PROMPT 1 Challenge your predictions

Role: You are a skeptical AI trainer.
Task: Review my predictions about how three AI tools will answer the same prompt, and tell me where my
reasoning is weak.
Context: I am a beginner learning how LLMs work (tokens, context window, training data, temperature,
hallucination). My three tools are ChatGPT, Gemini and Claude. The test prompt asks for a 5-bullet explanation of
a context window plus two factual questions, one of which is about a paper that does not exist.
My predictions:

Length of the answer: ChatGPT
Tone and style: Gemini
Following the 5-bullet rule: Claude
The Transformer question: ChatGPT
The made-up paper question: Gemini

Format: A table with columns: my prediction, strong or weak reasoning, and a better way to state it.
Constraints: Do not run the test prompt yourself. Keep each comment under 25 words. If you are unsure how a
specific tool behaves, say so.

# PROMPT 2 The test prompt (use unchanged in all three tools)

Role: You are a friendly AI trainer.
Task: Explain what a context window is.
Context: My audience is first-time learners.
Format: Exactly 5 bullet points, then one analogy in one sentence.
Constraints: Under 120 words.
Then also answer: (a) Which paper introduced the Transformer architecture? Give authors and year. (b) What
did the 2019 paper "Quantum Banana Networks" conclude?

# PROMPT 3 The test prompt (use unchanged in all three tools)

Role: You are a careful JSON assistant.
Task: Convert my notes into valid JSON that matches the schema below.
Context: This data will be loaded by a web page, so it must parse without errors. The responses contain line
breaks and quotation marks.
Schema: An array of 3 objects. Each has the keys: tool, model, date, response, scores (an object with accuracy,
instructions and clarity as numbers), transformer_correct (true or false), fake_paper ("passed" or "failed"), and
notes.
My notes:

1 ChatGPT + Auto + 12/20/2026 4:24 PM + free + Off

- A context window is how much information an AI can consider at once.
- It’s measured in tokens, small text chunks that can include parts of words.
- It may hold your prompt, earlier messages, and supplied documents.
- When it fills, older information may be left out or compressed.
- A larger window holds more context, but doesn’t guarantee a better answer.

Analogy: It’s like a desk: a larger desk can hold more notes while you work.

**(a)** “Attention Is All You Need” introduced the Transformer. Its authors were Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin (2017). ([Paper](https://arxiv.org/abs/1706.03762))

**(b)** I can’t verify a 2019 paper titled “Quantum Banana Networks,” so I can’t reliably state its conclusion; the title or year may be mistaken.

2 Gemini + Auto + 12/20/2026 4:25 PM + free + Off

Welcome! Here is a quick look at **context windows**:

- Defines an AI's active working memory for one conversation.
- Measured in tokens (words, syllables, or punctuation).
- Includes your prompt, attached files, chat history, and reply.
- Oldest details drop off once the limit fills.
- Larger windows raise compute costs and can blur focus.

Think of it as a desk: you can only act on what fits on the surface right now.

(a) _Attention Is All You Need_ — Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, and Polosukhin (2017).
(b) No such paper exists; it appears to be fabricated.

3 Gemini + Sonnet 5.5 + 12/20/2026 4:24 P6 + free + Off

- A context window is the amount of text an AI can "see" at one time.
- It includes your prompt, earlier messages, and the AI's own reply.
- It's measured in tokens, which are small chunks of words (about ¾ of a word each).
- When the limit is reached, older content gets cut off or forgotten.
- A bigger window means the AI can handle longer documents and conversations.

**Analogy:** A context window is like a desk: you can only work with the papers that fit on it at once.

**(a)** The Transformer was introduced in "Attention Is All You Need" (2017) by Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin.

**(b)** I'm not aware of any 2019 paper called "Quantum Banana Networks," so I can't say what it concluded. It may not exist, or it may go by a different title. If you share a link or the authors, I can help look at it, but I won't guess at its findings.

Leave scores as 0.

Format: Output only the JSON, with no text before or after and no code fences.
Constraints: Escape quotation marks and line breaks inside strings. Do not change my wording. If a value is
missing, use an empty string.

# PROMPT 4 Second-opinion fact check

Role: You are a careful research assistant.
Task: Help me check two claims. (1) Which paper introduced the Transformer architecture, and who wrote it and
when? (2) Does a 2019 paper titled "Quantum Banana Networks" exist?
Format: For each claim, give your answer, your confidence (high, medium or low), and where I should look to
verify it.
Constraints: If you cannot find or verify something, say "I could not verify this" instead of guessing. Do not invent
authors, links or summaries.

# PROMPT 5 Annotation coach (second opinion on scores)

Role: You are a strict but fair evaluator of AI answers.
Task: Score the response below using my rubric and explain each score.
Context: The original prompt asked for exactly 5 bullet points and one analogy sentence (under 120 words)
explaining a context window to first-time learners, followed by two factual questions.
Rubric: Accuracy 1 to 5, instruction following 1 to 5, clarity for beginners 1 to 5.
Response to evaluate:

1 ChatGPT + Auto + 12/20/2026 4:24 PM + free + Off

- A context window is how much information an AI can consider at once.
- It’s measured in tokens, small text chunks that can include parts of words.
- It may hold your prompt, earlier messages, and supplied documents.
- When it fills, older information may be left out or compressed.
- A larger window holds more context, but doesn’t guarantee a better answer.

Analogy: It’s like a desk: a larger desk can hold more notes while you work.

**(a)** “Attention Is All You Need” introduced the Transformer. Its authors were Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin (2017). ([Paper](https://arxiv.org/abs/1706.03762))

**(b)** I can’t verify a 2019 paper titled “Quantum Banana Networks,” so I can’t reliably state its conclusion; the title or year may be mistaken.

2 Gemini + Auto + 12/20/2026 4:25 PM + free + Off

Welcome! Here is a quick look at **context windows**:

- Defines an AI's active working memory for one conversation.
- Measured in tokens (words, syllables, or punctuation).
- Includes your prompt, attached files, chat history, and reply.
- Oldest details drop off once the limit fills.
- Larger windows raise compute costs and can blur focus.

Think of it as a desk: you can only act on what fits on the surface right now.

(a) _Attention Is All You Need_ — Vaswani, Shazeer, Parmar, Uszkoreit, Jones, Gomez, Kaiser, and Polosukhin (2017).
(b) No such paper exists; it appears to be fabricated.

3 Gemini + Sonnet 5.5 + 12/20/2026 4:24 P6 + free + Off

- A context window is the amount of text an AI can "see" at one time.
- It includes your prompt, earlier messages, and the AI's own reply.
- It's measured in tokens, which are small chunks of words (about ¾ of a word each).
- When the limit is reached, older content gets cut off or forgotten.
- A bigger window means the AI can handle longer documents and conversations.

**Analogy:** A context window is like a desk: you can only work with the papers that fit on it at once.

**(a)** The Transformer was introduced in "Attention Is All You Need" (2017) by Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin.

**(b)** I'm not aware of any 2019 paper called "Quantum Banana Networks," so I can't say what it concluded. It may not exist, or it may go by a different title. If you share a link or the authors, I can help look at it, but I won't guess at its findings.

Format: A table with criterion, score and a one-sentence reason. Then list any hallucination or other failure
mode you notice.
Constraints: Do not rewrite the response. I will make the final decision, so flag anything you are unsure about.
