[README.md](https://github.com/user-attachments/files/35515370/README.md)**English** | [日本語](README.ja.md)

# Hi there 👋

I'm a first-year master's student in computer science, focusing on **Kansei engineering and HCI**.
I build **systems that sense and estimate a person's state, and change their experience in real time** — at the intersection of music, emotion, the senses (hearing × taste), and hardware prototyping.

> This page summarizes my research. Most code is not public; details are in my portfolio.

## 🔬 Research

### 🎵 Interactive BGM Chatbot　`2025.4 – ongoing`
A chatbot whose background music changes in real time with the impression of the chat text. Based on the "iso principle" in music therapy (music that matches one's emotion has psychological effects), I examine its effect on anxiety.

- **How it works**: Similarity between the embedding of the input text and Hevner's adjective groups determines the BGM parameters, and MIDI is generated in real time
- **My extensions**: LLM-based emotion completion / chord-transition tendencies from music theory / key modulation when the input changes
- **Evaluation**: 16 participants, interactive BGM vs. constant BGM; change in state anxiety (STAI) before/after chatting. Anxiety decreased in both conditions with no significant difference between them; participants commented that it felt "comfortable and calming"
- **Tech**: Python (FastAPI), JavaScript, mido, OpenAI API (text-embedding-3-small / gpt-4.1-mini)
- ▶ [Demo video](https://youtu.be/dgbv-ngz_-w)

<p>
  <img src="images/bgm-flow.png" height="230" alt="BGM generation flow">
  <img src="images/bgm-similarity.png" height="230" alt="Similarity to Hevner adjective groups for the input 'joyful'">
  <img src="images/bgm-stai.png" height="230" alt="Change in STAI by condition (n=16)">
</p>

### 🧭 Text Emotion Estimation on a Valence–Arousal Plane　`2026.4 – 2026.7`
A **lightweight, real-time method** to estimate the emotion of Japanese text on a Valence (pleasant–unpleasant) × Arousal plane. It is a building block for steering the BGM chatbot toward a calmer state by tracking the user's emotion.

- **Method**: A small dictionary of 2,000 frequent words (NRC-VAD values + embeddings); the VA of an input is the average over its top-k nearest words
- **Evaluation**: Correlation with human ratings from 10 students on a 2D rating UI. Valence r = 0.733 (significant); Arousal r = 0.107 (not significant — human ratings themselves varied a lot, so the evaluation design needs rethinking)
- **Tech**: Python, text-embedding-3-small, GoEmotions / NRC-VAD / WRIME

<p>
  <img src="images/va-method.png" height="230" alt="Proposed method">
  <img src="images/va-k-correlation.png" height="230" alt="Correlation vs. k">
</p>

### 🥤 Cup-type Device to Augment Carbonation　`2025.8 – ongoing`
A cup-type device that **enhances the perceived carbonation of a flat drink with carbonation sounds**, played as feedback.

- **Prototype 1** (co-authored): Sound volume follows the distance measured by a distance sensor. All rating items were significantly higher with sound
- **Prototype 2** (my own): Since tilting the cup made the distance sensor unstable, I added an IMU and redesigned the audio control. In a 17-participant, 3-condition study, carbonation items showed no significant difference, but motion-linked sound felt more **natural** than loud fixed-volume sound
- **My role**: Prototype 2 end to end (design, implementation, experiment, analysis)
- **Tech**: Arduino (UNO R4 WiFi), HC-SR04, MPU-6050, C++, OpenAL, WiFi

<p>
  <img src="images/carbonation-prototype.jpg" height="260" alt="Prototype">
  <img src="images/carbonation-setup.png" height="260" alt="Setup">
</p>
<img src="images/carbonation-pipeline.png" width="720" alt="System pipeline">

## 🎤 Presentations & Publications

- The Japan Society of Kansei Engineering, Spring Conference 2026 — oral presentation (interactive BGM and anxiety)
- The Japan Society of Kansei Engineering, Annual Conference 2026 — oral presentation (lightweight 2D emotion estimation)
- Joint symposium of Seimei Software / Kansei Kobo / Jitsuritsu-no-kai 2026 — oral presentation (carbonation sound feedback)
- CISIM 2026 — co-authored, peer-reviewed full paper (carbonation device, prototype 1)

## 🛠 Skills & Tools

- **Languages:** Python, Java, C++, JavaScript
- **Web / Audio:** FastAPI, mido (MIDI), OpenAL
- **Hardware:** Arduino (UNO R4 WiFi), distance / IMU sensors
- **AI / NLP:** OpenAI API (embeddings, LLM), text emotion estimation
- **Interests:** Music Technology, Affective Computing, Sensory Augmentation, Physical Computing

## 📚 Coursework & Other Projects

- [Singapore Short-term Exchange Project](https://github.com/senjayk/singapore-study-abroad-projects) — algorithmic music composition & real-time translation app
- [HCI Programming Collection](https://github.com/senjayk/hci-java-assignments) — Java / JavaFX (Amidakuji, Treasure Hunt, etc.)
- [Genetic Algorithm Coursework](https://github.com/senjayk/genetic-algorithm-assignments) — number partitioning, TSP, automated composition (Python)
- [3D Graphics Exploration](https://github.com/senjayk/3d-x3dom-assignment) — X3DOM animation and collision detection

## 🌏 Languages

Japanese (native) / Korean (conversational) / English (learning — working on technical communication)

## 🎓 Other

- Teaching Assistant for an undergraduate lab course
