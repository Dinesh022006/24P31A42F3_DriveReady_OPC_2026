### 1. Your Business
- Changed the business category from a cafe to a **Waiter AI Agent for a 5-Star Restaurant**.
- The restaurant specializes in Indian cuisines.
- The AI agent is designed to perform waiter-related responsibilities, interact with customers, understand their requests, and assist with restaurant services.
- Its behavior is customized according to the restaurant's business rules, facts, instructions, and response formats.

### 2. Your Tests
- Performed additional test questions to evaluate the AI agent's response quality.
- Recorded the pass rate based on the test results.
- The initial pass rate was **10%**.
- Explain that these additional tests help identify weaknesses and evaluate the consistency of the agent's responses.

### 3. Improve
- Made improvements to the system based on the testing results.
- Improved the `must_include` section to increase the presence of required information in generated responses.
- After implementing these changes, the pass rate increased.
- Explain how enforcing required response elements improves output consistency and helps the agent satisfy evaluation criteria.

### 4. Switch (Temperature Experiment)
- Experimented with changing the model's temperature parameter.
- Observed that higher temperature settings made the model generate more creative and varied responses.
- However, creative responses sometimes failed to include the required `must_include` content.
- Lowering the temperature affected the pass rate, which decreased in the tested configuration.
- Explain the relationship between temperature, response creativity, consistency, and evaluation pass rate without assuming that lower temperature always reduces performance.
- Mention that temperature needs to be tuned according to the task's requirements.

### 5. Agent or Not
- Identified three different jobs/tasks and classified each based on its implementation approach:
  - **LLM Call:** Tasks that require language understanding or natural-language generation using an LLM.
  - **Plain Code:** Tasks that can be handled using conventional programming logic without requiring an LLM.
  - **Agent:** Tasks that require the AI system to make decisions, select actions or tools, and execute a workflow toward a goal.
- Present these three classifications in a clear Markdown table.
- Explain briefly why each approach is suitable for its respective task.
- Do not invent the names of the three jobs; use placeholders if the actual task names are unavailable.
