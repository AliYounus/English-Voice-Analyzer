# English Voice & Syntax Analyzer

## Project Overview

This project is a **rule-based Natural Language Processing (NLP) tool** that analyzes English sentences using syntactic dependency parsing.  
It identifies key grammatical elements and determines whether a sentence is in **Active** or **Passive** voice.

The tool is designed as a **simple and clear prototype** that connects **theoretical linguistics** with **computational analysis**, making it suitable for academic projects or portfolio demonstrations.

---

## Features

For any English sentence, the program extracts:

- **Tense** (Past, Present, Future – simplified)  
- **Subject**  
- **Main Verb**  
- **Auxiliary Verb**  
- **Modal Verb**  
- **Direct Object**  
- **Indirect Object**  
- **Verb Type** (Transitive / Intransitive)  
- **Voice** (Active / Passive)  
- **Transformation Possibility** (Can Active → Passive or Passive → Active)

---

## Linguistic Motivation

This project demonstrates:

- **Active–Passive alternation**  
- **Verb transitivity** (whether a verb takes a direct object or not)  
- **Morphosyntactic structure**  
- **Lexical constraints** (e.g., “be born” cannot transform to active)

It serves as a **small computational model** linking **grammar theory** and **NLP**.

---

## Technologies Used

- **Python 3**  
- **spaCy** (for dependency parsing)  
- **en_core_web_sm** English model

---

## How to Run

1. **Install dependencies:**

```bash
pip install spacy
python -m spacy download en_core_web_sm

2. Run the program:
python analyzer.py

3. Enter any English sentence for analysis.
Type exit to stop the program.


Example Output

Input:

He was born in Paris.

Output:

Sentence: He was born in Paris
Tense: Past
Subject: He
Main Verb: born
Auxiliary Verb: was
Modal Verb: None
Direct Object: None
Indirect Object: None
Verb Type: Intransitive
Voice: Passive
Can Transform to Passive: False
Can Transform to Active: False
