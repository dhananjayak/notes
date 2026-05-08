This page provides a comprehensive guide on how **Claude** handles **context windows**, which is the "working memory" the model uses to reference information during a conversation.

### **Core Concept: The Context Window**

The [context window](https://platform.claude.com/docs/en/build-with-claude/context-windows) includes all text from the current session—user messages, assistant responses, and (optionally) "thinking" blocks. While larger windows allow for more complex tasks, Anthropic notes a phenomenon called **"context rot,"** where accuracy and recall can degrade as the token count grows.

---

### **Key Highlights & Technical Details**

* **Capacity Limits:**
* **1 Million Tokens:** Supported by [Claude 4 models](https://www.google.com/search?q=https://platform.claude.com/docs/en/build-with-claude/context-windows%23the-context-window-with-extended-thinking-and-tool-use) (Opus 4.7, 4.6, and Sonnet 4.6).
* **200k Tokens:** Supported by Sonnet 4.5 and earlier Sonnet/Haiku models.
* **Visual Content:** A single request can include up to **600 images or PDF pages** (100 for 200k-context models).


* **Extended Thinking Management:**
* Tokens used for "thinking" count toward the context window and are billed as output tokens.
* **Automatic Stripping:** The API automatically removes previous thinking blocks from the context window in subsequent turns to save space, *except* during tool use cycles where they must be preserved for reasoning continuity.


* **Context Awareness:**
* Newer models (Sonnet 4.6, 4.5, and Haiku 4.5) are "context aware." They receive updates on their remaining [token budget](https://www.google.com/search?q=https://platform.claude.com/docs/en/build-with-claude/context-windows%23context-awareness-in-claude-sonnet-4-6-sonnet-4-5-and-haiku-4-5) through system warnings, allowing them to manage long-running tasks more effectively without "guessing" how much space is left.


* **Error Handling:**
* Starting with **Sonnet 3.7**, the API will return a **validation error** if you exceed the limit, rather than silently truncating the text.



---

### **Strategies for Managing Context**

For developers dealing with very long conversations, the guide suggests two primary strategies:

1. **[Server-Side Compaction](https://www.google.com/search?q=https://platform.claude.com/docs/en/build-with-claude/context-windows%23managing-context-with-compaction):** Automatically summarizes earlier parts of the conversation to stay within limits (currently in beta for Opus/Sonnet 4.6+).
2. **[Context Editing](https://www.google.com/search?q=https://platform.claude.com/docs/en/build-with-claude/context-windows%23managing-context-with-compaction):** Manual strategies like clearing old tool results or thinking blocks to curate what remains in the model's immediate memory.