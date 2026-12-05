# AI-Powered LinkedIn Post Generator (Module 21 Assignment)

An AI Agent built using **LangChain** that generates professional LinkedIn posts based on a user-provided **topic** and **language**, dynamically routing the task between specialized writer agents.

## 🎥 Demo Video
- **Watch Demo (2–3 mins):** [(https://drive.google.com/file/d/1WFNDeg8LJXujmMJLvkpPY2cYTjQk6a10/view?usp=drive_link)]

---

## ⚙️ Agent Workflow & Architecture

User Input (Topic + Language)
│
▼
┌──────────────────────────┐
│ Conditional Routing Agent │  ──► Classifies topic as "Tech" or "General"
└──────────────────────────┘
│
┌─────┴─────┐
▼           ▼
[Tech]     [General]        ──► Conditional Handover (RunnableBranch)
│           │
▼           ▼
┌─────────┐ ┌─────────────┐
│  Tech   │ │   General   │  ──► Generates 2–4 paragraph LinkedIn post
│ Writer  │ │   Writer    │      in the selected language with a CTA
└─────────┘ └─────────────┘


### Step-by-Step Workflow
1. **User Inputs**: Accepts two parameters:
   - `topic`: The subject of the LinkedIn post (e.g., *"AI in Healthcare"*, *"Remote Work Productivity"*).
   - `language`: The target language for the output (e.g., *English*, *Spanish*, *Bengali*).
2. **Conditional Routing Agent**:
   - Uses a LangChain prompt with structured output (`TopicClassification`) to analyze the topic.
   - Classifies the topic strictly into **`Tech`** (AI, software, IT, hardware, engineering) or **`General`** (workplace habits, productivity, leadership, non-tech topics) and outputs a brief reasoning.
3. **Conditional Handover (`RunnableBranch`)**:
   - Evaluates the router's classification result.
   - If `category == "Tech"`, hands over execution to the **Tech Writer Agent**.
   - Otherwise (`category == "General"`), hands over execution to the **General Writer Agent**.
4. **Specialized Writer Agents & Post Rules**:
   - **Tech Writer Agent**: Tailored for technology-focused insights and industry trends.
   - **General Writer Agent**: Tailored for broad professional, workplace, and lifestyle topics.
   - **Output Constraints**: Both agents enforce 2–4 short paragraphs, a professional and engaging tone, strict adherence to the user's selected language, and a closing thoughtful question or call-to-action (CTA).

---

## 🧪 Demonstrated Examples

1. **Example 1 — Tech Topic in English**
   - **Topic:** `AI in Healthcare`
   - **Language:** `English`
   - **Routed To:** `Tech Writer Agent`
2. **Example 2 — General Topic in Bengali**
   - **Topic:** `Remote Work Productivity`
   - **Language:** `Bengali`
   - **Routed To:** `General Writer Agent`

---

## 🚀 How to Run

1. **Install dependencies:**
   ```bash
   pip install langchain langchain-core langchain-openai pydantic
