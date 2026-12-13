<img width="1920" height="1080" alt="NLP_Project  (2)" src="https://github.com/user-attachments/assets/972f06bf-bfc2-41a9-a030-7be45292b1a6" />
# PERSONA

### Personalized Linguistic and Emotion Profiling from Conversational Text

**PERSONA** is an NLP-based WhatsApp conversation analysis project designed to extract communication patterns, emotional trends, and conversational dynamics from exported chat data.

The project is provided as a **Google Colab-ready Jupyter Notebook**, so you don't need to set up a local Python environment.

Export your WhatsApp conversation, upload it to the notebook, and run the analysis.

---

## What PERSONA Does

PERSONA converts a raw WhatsApp `.txt` export into structured conversational data and analyzes different aspects of the conversation.

The pipeline includes:

**WhatsApp Chat → Parsing & Cleaning → Conversation Analysis → Emotion Detection → Communication Profiling → Emotion Dynamics → Visualizations**

The analysis can include:

- Message frequency and participant activity
- Conversation and session segmentation
- Message length and word statistics
- Activity across hours and dates
- Response and conversation patterns
- Emoji and linguistic usage
- Emotion classification
- Emotion probabilities
- Mixed-emotion detection
- Participant-level emotion profiles
- Emotional changes across conversations
- Communication-style characteristics

---

# Run PERSONA in Google Colab

You do **not** need to clone the repository or install Python locally.

### 1. Download the Notebook

Download:

```text
PERSONA.ipynb
```

from this repository.

### 2. Open Google Colab

Go to **Google Colab** and select:

```text
File → Upload notebook
```

Upload `PERSONA.ipynb`.

### 3. Export Your WhatsApp Chat

On WhatsApp, open the conversation you want to analyze and export it **without media**.

The resulting file should look similar to:

```text
12/08/2026, 10:42 pm - Alex: where are you?
12/08/2026, 10:43 pm - Sam: almost there 😭
12/08/2026, 10:43 pm - Alex: you said that 20 mins ago
12/08/2026, 10:44 pm - Sam: 😭😭😭
```

PERSONA processes the exported `.txt` file — images, videos, voice notes, and other media are not required.

### 4. Upload the Chat

Run the notebook cells.

When prompted, upload your exported WhatsApp `.txt` file.

### 5. Run the Analysis

Use:

```text
Runtime → Run all
```

PERSONA will process the conversation and generate the analysis and visualizations.

---

# NLP Pipeline

## 1. Conversation Processing

Raw WhatsApp exports are parsed and transformed into structured conversational data.

Information such as the following can be extracted:

```text
Datetime
Sender
Message
Date
Hour
Word Count
```

System messages and unusable entries are cleaned before analysis.

---

## 2. Conversation Segmentation

Individual messages alone do not always represent a meaningful interaction.

PERSONA therefore groups messages into conversational sessions based on temporal gaps between messages.

This makes it possible to study conversations as interactions rather than simply treating the chat as one continuous block of text.

---

## 3. Emotion Detection

PERSONA performs multilingual emotion analysis using:

```text
MilaNLProc/xlm-emo-t
```

The transformer-based model allows the notebook to work with conversational text containing combinations of:

- English
- Hindi
- Hinglish
- Emojis

Messages can be classified across emotional categories such as:

```text
Joy
Sadness
Anger
Fear
```

Instead of relying only on the highest-scoring emotion, emotion probabilities can also be retained for deeper analysis and detection of mixed emotional signals.

---

## 4. Persona & Communication Analysis

Once the conversation has been structured, PERSONA aggregates message-level information to study how participants communicate.

This can reveal patterns involving:

- message frequency
- message length
- vocabulary
- emoji usage
- activity periods
- conversation initiation
- response behaviour
- emotional expression

The goal is to construct a **data-driven communication profile**, rather than make psychological or clinical personality claims.

---

## 5. Emotion Dynamics

Emotions are also analyzed across time and conversational sessions.

This allows PERSONA to examine how emotional expression changes throughout a conversation instead of reducing an entire chat history to a single sentiment score.

---

# Why PERSONA?

Most chat-analysis systems focus on basic statistics or assign a simple positive/negative sentiment score.

Real conversations are more complicated.

People switch languages, use emojis as emotional signals, send multiple messages together, reply at different speeds, and express different emotions throughout an interaction.

PERSONA combines:

```text
Linguistic Behaviour
        +
Conversational Structure
        +
Emotion Detection
        +
Temporal Patterns
        ↓
Communication Profile
```

The objective is to provide a richer quantitative representation of how people communicate through text.

---

# Technology

PERSONA is built using Python and NLP/data-analysis libraries including tools from the following ecosystem:

```text
Python
Pandas
NumPy
Matplotlib
NLTK / spaCy
Hugging Face Transformers
PyTorch
Scikit-learn
```

The notebook is designed primarily for **Google Colab**, allowing the required dependencies to be installed directly within the notebook.

---

# Privacy

WhatsApp conversations can contain highly sensitive personal information.

**Do not upload your personal WhatsApp export to this GitHub repository.**

The `.txt` conversation should only be uploaded temporarily to your own Google Colab runtime when running the analysis.

If you fork or modify this repository, make sure personal conversation datasets are excluded from commits.

For demonstrations, use anonymized or synthetic conversations such as:

```text
Person_A: Hey, are you coming today?
Person_B: yeah I'll be there around 8
```

instead of publishing real private conversations.

---

# Example Workflow

```text
Export WhatsApp Chat
        ↓
Download .txt File
        ↓
Open PERSONA.ipynb in Google Colab
        ↓
Upload Chat
        ↓
Run All Cells
        ↓
Parsing & Preprocessing
        ↓
Conversation Segmentation
        ↓
Emotion Detection
        ↓
Communication Analysis
        ↓
Emotion Dynamics
        ↓
Visualizations & Results
```

---

# Repository Structure

```text
PERSONA/
│
├── PERSONA.ipynb
│   └── Main Google Colab notebook
│
├── sample_chat.txt
│   └── Synthetic/anonymized sample conversation
│
└── README.md
    └── Project documentation
```

---

# Intended Use

PERSONA is intended for:

- NLP experimentation
- conversational-data analysis
- communication-pattern research
- educational projects
- personal analysis of conversations where the user has appropriate permission to process the data

The generated results should **not** be treated as psychological diagnoses or definitive assessments of an individual.

---

# Future Development

PERSONA can be extended with:

- improved multilingual emotion detection
- code-mixing analysis
- richer conversation segmentation
- emotion-transition modelling
- participant comparison
- topic analysis
- communication-style modelling
- interactive visualizations
- automated conversational profiles

The project can ultimately serve as a personalization layer for conversational AI systems by allowing them to better understand communication styles from historical conversational data.

---

## Disclaimer

This project is intended for educational and research purposes.

Users are responsible for ensuring that any conversational data they process is used with appropriate consent and in accordance with applicable privacy requirements.

**Never publish private chat exports or personally identifiable conversational data in a public repository.**
