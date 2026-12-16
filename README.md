# Hi, I'm Heramb Somthankar 👋

**Software developer for AI and test automation | Python • PyTest • Playwright • GitLab CI • Machine Learning**

I build test automation and ML for industrial systems. Right now I work at Achtwerk GmbH in Bremen on a product that monitors network traffic in connected industrial (IT/OT) systems. I came into software from mechanical and production engineering (M.Sc. Networked Production Engineering, RWTH Aachen), so I like problems where code meets real machines.

📍 Bremen, Germany

---

## 🛠️ Tech Stack

**Languages and testing**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/PyTest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Behave](https://img.shields.io/badge/Behave%20%2F%20Gherkin-23D96C?style=flat&logo=cucumber&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=flat&logo=mathworks&logoColor=white)

**CI/CD, containers and infrastructure**

![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![k3s](https://img.shields.io/badge/k3s-FFC61C?style=flat&logo=k3s&logoColor=black)
![Linux](https://img.shields.io/badge/Debian%20Linux-A81D33?style=flat&logo=debian&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

**Data and machine learning**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

**Databases, networks and industrial protocols**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Zeek](https://img.shields.io/badge/Zeek-4B5563?style=flat)
![OPC UA](https://img.shields.io/badge/OPC%20UA-0F4C81?style=flat)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)

---

## 🚀 Featured Projects

### 📚 Smart Document Assistant (local RAG app)
Upload a PDF, Word, text or Markdown file, ask a question in plain language, and get an answer with the page it came from. If the answer isn't in the document, it says so instead of guessing. Everything runs on your own machine with Ollama, so documents never leave the laptop. Confidential files can be locked behind a password. An evaluation script checks answer quality on a test handbook: in the last run, 15 of 15 answers cited the right page and 10 of 10 out-of-scope questions were refused. Built with Claude Code, code reviewed by me.
`Python` `LangChain` `Ollama` `FAISS` `Streamlit` `pytest` `GitHub Actions`
👉 [View the repository](https://github.com/Heramb241/smart_document_assistant)

### 🔁 CI/CD test pipeline with containers and quality gates
A GitLab CI pipeline around a FastAPI REST service with PostgreSQL. Seven stages: linting (ruff), unit and integration tests with PyTest, static analysis (mypy, bandit), container build, deployment to a local single-node k3s cluster, then end-to-end tests against the running container. 61 tests, 86 % coverage, and the pipeline fails below 85 %.
`Python` `FastAPI` `PyTest` `GitLab CI` `Docker` `k3s` `PostgreSQL`
👉 [View the repository](https://github.com/Heramb241/heating-device-api)

### 📉 SPYI dip-buying bot (paper trading)
A rule-based bot that watches an S&P 500 ETF and decides small buys from a fixed monthly budget. SQLite ledger with versioned migrations and append-only tables, exact decimal money handling, and Telegram alerts. 237 pytest tests with a fake broker and fake clock. Built with Claude Code, code reviewed by me.
`Python` `SQLite` `Pydantic` `REST APIs` `Telegram Bot API` `pytest`
👉 [View the repository](https://github.com/Heramb241/spyi_investment_strategy)

### 🔍 Metal surface defect detection (TechLabs Aachen)
Image classification of metal surface defects with SVM, CNN and transfer learning. Best model above 92 %.
`Python` `CNN` `Transfer Learning` `SVM`

### ⚙️ ML model benchmarking across platforms (Fraunhofer IPT)
Ran the same ML model as ONNX on a Beckhoff PLC, on CODESYS with a Raspberry Pi, and in the cloud, then compared inference time and accuracy.
`ONNX` `Beckhoff PLC` `CODESYS` `Raspberry Pi`

### 📄 Publication: Surface Defect Detection of Magnetic Tiles using CNNs
I did the ML part: training and evaluating the CNN in MATLAB.
[Read on ResearchGate](https://www.researchgate.net/publication/360243090)

---

## 🎯 A Bit More

🌱 **Currently learning:** RAG and agentic AI (IBM course on Coursera)

💬 **Ask me about:** test automation with PyTest and Playwright, GitLab CI pipelines, ML on industrial data

⚡ **Fun fact:** I once overfitted a model on purpose. For extracting rules from plant data, that was exactly the goal.

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/herambsomthankar)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:herambsomthankar@gmail.com)

📧 Email: herambsomthankar@gmail.com
🔗 LinkedIn: [linkedin.com/in/herambsomthankar](https://www.linkedin.com/in/herambsomthankar)
