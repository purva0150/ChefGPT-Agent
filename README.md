# 🍳 The AI Kitchen – Gemini Cooking Agent

An autonomous AI-powered cooking agent built using **Google Gemini** that doesn't rely on hardcoded recipes. Instead, it reasons through the cooking process, chooses appropriate kitchen tools, manages a live inventory, and verifies the final dish using semantic reasoning.

---

## ✨ Features

- 🤖 Google Gemini Function Calling
- 🧠 Multi-step Agentic Reasoning
- 🔧 Dynamic Kitchen Tool Execution
- 📦 Live Inventory Management
- 🍔 Supports Multiple Dishes
- ✅ Semantic Dish Verification
- 🎨 Interactive Frontend Showcase
- ⚡ Modern Animated UI

---

## 🛠 Tech Stack

### Backend
- Python
- Google Gemini API
- Function Calling
- Jupyter Notebook

### Frontend
- HTML5
- CSS3
- JavaScript

---

## How It Works

1. Customer places an order.
2. Gemini analyzes available ingredients.
3. The AI decides which kitchen tool to use.
4. Python executes the selected function.
5. Inventory updates automatically.
6. The process repeats until the dish is completed.
7. Gemini performs semantic verification before serving.

---

## Supported Kitchen Tools

- chop()
- grill()
- fry()
- bake()
- boil()
- toast()
- combine()
- serve()

---

## Supported Orders

- 🍔 Burger
- 🥪 Sandwich
- 🍝 Pasta
- 🍕 Pizza

---

## Project Structure

```
gemini-cooking-agent/
│
├── main.ipynb
├── app.py
├── agent.py
├── tools.py
├── inventory.py
├── templates/
├── static/
├── index.html
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/gemini-cooking-agent.git
```

Move into the project

```bash
cd gemini-cooking-agent
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

Windows

```bash
venv\Scripts\activate
```

Linux / Mac

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Create a `.env` file

```env
GEMINI_API_KEY=YOUR_API_KEY
```

Run the application

```bash
python app.py
```

or

```bash
jupyter notebook
```

Run the notebook if using the notebook version.

---

## Future Improvements

- Voice-controlled ordering
- Vision-based ingredient detection
- Multi-agent kitchen
- Recipe recommendation engine
- Nutrition analysis
- Restaurant dashboard

---

## Acknowledgements

Built using **Google Gemini API** and completed as part of the **Introduction to Gemini Workshop** conducted at **Pillai University**.

---

## Author

**Purva Badekar**

Computer Engineering Student • AI/ML Enthusiast • UI/UX Designer
