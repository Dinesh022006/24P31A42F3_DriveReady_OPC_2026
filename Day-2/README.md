### 1. System Prompt & Guardrails (Rule Adherence vs. Hallucination/Noise)

* **What You Observed:** When strict behavioral rules are present in the system prompt, the assistant stays focused and follows the exact fallback instruction (*"I will check with the owner and let you know"*). However, when those rules are removed, the model generates excessive "noise"—bringing up irrelevant facts, making assumptions, or chatting unnecessarily.
* **Technical Explanation:** Large Language Models (LLMs) are trained to be helpful and conversational by default. Without explicit **guardrails** and **negative constraints** (e.g., *"Do not answer questions outside the provided menu"* or *"Keep responses under two sentences"*), the model relies on its general pre-trained knowledge to fill in gaps. Adding clear rules anchors the model's behaviour, eliminates off-topic chatter, and enforces strict escalation protocols when an answer is unknown.

### 2. Few-Shot Prompting (Intent Classification & Custom Categories)

* **What You Observed:** By adding a new `Compliment` category alongside existing intents (like `Order`, `Inquiry`, or `Complaint`), the system successfully learned to recognize when a customer praises the food taste or service quality.
* **Technical Explanation:** **Few-shot prompting** works by providing the model with concrete input-output examples inside the prompt. Rather than retraining the underlying AI model, showing just 2 to 3 examples of how a compliment looks and how the bot should classify or respond to it allows the model to generalize that pattern immediately to new customer messages.

### 3. Structured Outputs (JSON Extraction for Order Handoff)

* **What You Observed:** Once a customer confirms their order, the system extracts the key details—such as `customer_name`, `order_item`, and `quantity`—and outputs them in a clean **JSON format** rather than plain conversational text.
* **Technical Explanation:** Natural language is great for talking to customers, but backend software (like a Point-of-Sale terminal, kitchen display screen, or database) cannot easily read paragraphs of text. Enforcing a strict **JSON schema** bridges the gap between human conversation and software automation, ensuring downstream systems receive predictable, machine-readable data every time an order is finalized.

### 4. Conversation Memory & Context Window (`MAX_TURN` Limits)

* **What You Observed:** When `MAX_TURN = 2`, the system uses a sliding window that only retains the last 2 back-and-forth exchanges. If a customer shares their name in Turn 1, by the time they reach Turn 4, the system has forgotten it.
* **Technical Explanation:** LLMs are stateless—they have no built-in memory between API calls. To simulate memory, the application sends the chat history back to the model with every new message. Setting `MAX_TURN = 2` caps token usage and keeps costs low, but creates **context truncation** (amnesia for older details).
* *How this is solved in production:* Either increase `MAX_TURN` to cover an average order flow (e.g., 6–10 turns), or extract key entities (like the customer's name) into a persistent **state variable** that gets injected into the system prompt on every turn.



### 5. Domain-Specific System Architecture (Your Cafe Assistant)

* **What You Observed:** You combined custom business rules, cafe-specific facts (menu, hours, policies), intent categories, and strict output formatting into a cohesive end-to-end assistant.
* **Technical Explanation:** You have built a complete **Prompt-Engineered Task Agent** composed of four distinct layers:
1. **Knowledge Base (Facts):** The ground-truth data about your cafe (menu items, pricing, ingredients, timings) that prevents the model from inventing details.
2. **Policy Layer (Rules):** The boundaries defining tone, brevity, and when to escalate queries to the cafe owner.
3. **Routing & Classification (Few-Shot):** Identifying customer intent (`Order`, `Question`, `Compliment`) to tailor the response style.
4. **Action/Integration Layer (JSON):** Capturing confirmed order parameters cleanly so the cafe staff or billing system can process them without manual re-entry.



---

Would you like help refining the actual prompt template for your cafe, or designing a clean JSON schema and state-tracking logic so the bot never forgets a customer's name?
