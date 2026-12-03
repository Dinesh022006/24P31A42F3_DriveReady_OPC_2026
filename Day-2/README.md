### 1. Prompt Engineering
- When predefined business rules are available, the AI agent should respond directly according to those rules.
- For example, if a customer asks something that requires the cafe owner's approval, the agent should simply respond: "I will check with the owner and get back to you."
- When a relevant rule is unavailable, the agent should avoid generating unnecessary explanations, irrelevant information, or excessive responses.
- Responses should remain focused, concise, and relevant to the customer's actual question.

### 2. Few-Shot Prompting
- Implemented few-shot examples to improve the agent's response classification and consistency.
- Added a new category called `compliment`.
- This category identifies positive customer feedback, such as praising the food taste, quality, or customer service.

### 3. JSON Structured Output
- After a customer confirms an order, the system generates the complete order information in JSON format.
- The JSON output includes:
  - Customer name
  - Ordered item
  - Order quantity
  - Order confirmation details
- The structured JSON format makes order information easier for the cafe to process and manage.

### 4. Conversation Memory
- Implemented conversation memory with a configurable `MAX_TURN` parameter.
- Currently, when `MAX_TURN = 2`, the system retains only a limited conversation history.
- Information shared earlier may be lost after the conversation exceeds the configured memory limit.
- For example, if a customer provides their name after the first two question-and-answer exchanges, the system may not remember it in subsequent interactions.
- Explain this limitation clearly as part of the current implementation.

### 5. Business-Specific Customization
- Developed the AI agent specifically for a cafe business.
- Customized its behavior using cafe-specific business rules, facts, instructions, and response formats.
- The agent is designed to understand customer queries, provide relevant information, handle compliments, and assist with order-related interactions.
