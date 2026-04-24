# LangChain_Prompt

This project is my hands-on learning journey with **LangChain** and **LLMs (Mistral AI)**.
Instead of just reading theory, I built small practical scripts to understand how prompts, templates, and chat systems actually work.

The main highlight of this project is a **Streamlit-based Research Paper Summarizer**, where prompts are dynamically generated and used with different explanation styles.

---

## What This Project Covers

- Prompt Engineering basics
- Prompt Templates (static & dynamic)
- Chat-based message handling
- Maintaining conversation history
- Building a simple chatbot
- Creating a real UI using Streamlit
- Using Mistral AI with LangChain

---

## 📂 Project Structure & Explanation

Let me walk you through each file in a simple way:

---

### 🔹 1. `temperature.py`

This is a small experiment to understand **temperature in LLMs**.

- I set temperature = `0.9`
- Ask the model to generate a **5-line poem about cricket**
- Result: More creative and slightly unpredictable output

Idea: Higher temperature = more creativity, lower = more accuracy

---

### 🔹 2. `prompt_template.py`

A beginner-friendly example of **PromptTemplate**

- Input: Person’s name
- Output: Greeting in **5 different languages**

Helps understand how templates structure prompts dynamically

---

### 🔹 3. `prompt_generator.py`

This is where things get more practical.

- Creates a **detailed prompt template** for summarizing research papers
- Saves that prompt into a file: `template.json`

This file acts like a reusable blueprint for the UI app

---

### 🔹 4. `Prompt_UI.py` ⭐ (Main Project)

This is the core of the project — a **Streamlit web app**

### What happens here step by step:

1. User selects a research paper

2. Chooses explanation style:
   - Beginner
   - Technical
   - Code-Oriented
   - Mathematical

3. Selects summary length:
   - Short
   - Medium
   - Long

4. App loads prompt from `template.json`

5. Sends it to **Mistral AI via LangChain**

6. Displays the generated summary on screen

This connects everything into a real working product

---

### 🔹 5. `messages.py`

This file explains how chat systems work internally:

- `SystemMessage` → sets behavior of AI
- `HumanMessage` → user input
- `AIMessage` → AI response

Helps understand conversation structure in LangChain

---

### 🔹 6. `message_placeholder.py`

Focuses on **dynamic chat history**

- Uses `MessagesPlaceholder`
- Loads previous messages from `chat_history.txt`

Useful for building memory-based chat systems

---

### 🔹 7. `chatbot.py`

A simple **terminal-based chatbot**

- Takes user input
- Generates response using AI
- Stores full conversation history
- Type `"exit"` to stop

This is like a mini ChatGPT in terminal

---

### 🔹 8. `chat_prompt_template.py`

A small example of **ChatPromptTemplate**

- Domain: Cricket
- Topic: Dusra

Shows how prompts can be dynamic and contextual

---

### 🔹 9. `chat_history.txt`

A sample conversation file

- Contains a refund request example
  Used to simulate real chat history

---

### 🔹 10. `template.json`

Generated from `prompt_generator.py`

- Contains full structured prompt for summarization
  This is what powers the UI app

---

### 🔹 11. `requirements.txt`

All required dependencies:

```
python-dotenv
langchain
langchain-core
langchain-mistralai
mistralai
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/SaymbinAziz/LangChain_Prompt.git
cd LangChain_Prompt
```

---

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

---

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4️⃣ Add Environment Variables

Create a `.env` file and add your Mistral API key:

```
MISTRAL_API_KEY=your_api_key_here
```

---

## ▶️ How to Run

### 🔹 Run Streamlit App (Main Project)

```bash
streamlit run Prompt_UI.py
```

---

### 🔹 Run Individual Files

You can also explore each concept separately:

```bash
python temperature.py
python prompt_template.py
python prompt_generator.py
python chatbot.py
```

---

## What I Learned

While building this project, I understood:

- How prompts actually control AI output
- Why prompt structure matters a lot
- How chat history is handled internally
- How to connect backend LLM logic with a UI
- How to make reusable prompt systems

---

## Personal Note

This project is part of my learning journey into **AI Engineering**.
I tried to keep things simple and practical so I can build real-world applications step by step.

Still learning, still improving

---

If you’re also learning LangChain, feel free to explore and build on this 👍
