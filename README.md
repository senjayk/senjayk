**English** | [日本語](README.ja.md)

# Hi there 👋

I'm a first-year master's student in computer science, focusing on **Kansei engineering and HCI**.
I build **systems that sense and estimate a person's state, and change their experience in real time**.

I'm interested in interaction design around music, emotion, and the senses (hearing × taste), across both software and hardware.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?logo=openai&logoColor=white)

| 🎤 Oral talks | 📄 Papers | 🧪 User studies | 🔧 Devices built |
| :---: | :---: | :---: | :---: |
| **3** | **1** (co-authored, peer-reviewed) | **4** (n = 16 / 10 / 15 / 17) | **2** |

# 🗺 Research map

My three projects share one theme: **capture a person's state, and change their experience in real time.**

```mermaid
flowchart LR
    subgraph L["Language & emotion → music"]
        A["🎵 Interactive BGM Chatbot<br/>2025.4–"]
        B["🧭 Lightweight VA emotion estimation<br/>2026.4–7"]
        C["🎯 Emotion-guided BGM control<br/>(next step)"]
        A -->|"Matching emotion may also<br/>amplify negative feelings"| B
        B -->|"Monitor the estimated VA<br/>and switch the BGM"| C
        A --> C
    end
    subgraph S["Sensors → sound → taste experience"]
        D["🥤 Carbonation-enhancing cup<br/>2025.8–2026.11"]
    end
```

# 🔬 Research

> Research code is not public. Here I summarize what I built and how I evaluated it.

## 🎵 Interactive BGM Chatbot　`2025.4 – ongoing`
A chatbot whose background music changes in real time with the impression of the chat text. Based on the "iso principle" in music therapy (music that matches one's emotion has psychological effects), I examine its effect on anxiety.

<a href="https://youtu.be/dgbv-ngz_-w"><img src="images/bgm-chat-ui.png" height="400" alt="BGM Chat Bot UI"></a>

▶ [Demo video](https://youtu.be/dgbv-ngz_-w)
<br><br>

| ① How it works | ② Example output | ③ Result |
| :---: | :---: | :---: |
| <img src="images/bgm-flow.png" height="200" alt="BGM generation flow"> | <img src="images/bgm-similarity.png" height="200" alt="Similarity to impression groups for the input 'joyful'"> | <img src="images/bgm-stai.png" height="200" alt="Change in STAI by condition (n=16)"> |
| From input text to generated music, including LLM-based emotion completion and key modulation | Similarity between the input "joyful" and the eight impression groups. The "happy" group is emphasized and the "sad" group is suppressed; these values set the BGM parameters | Change in anxiety before vs. after chatting (ΔSTAI; more negative = less anxiety). No significant difference between conditions (n = 16) |


- **How it works**: Similarity between the embedding of the input text and Hevner's adjective groups determines the BGM parameters, and MIDI is generated in real time
- **My extensions**: LLM-based emotion completion / chord-transition tendencies from music theory / key modulation when the input changes
- **Evaluation**: 16 participants, interactive vs. constant BGM. State anxiety (STAI) decreased in both conditions with no significant difference between them; participants said it felt "comfortable and calming" and "easy to talk"
- **Tech**: Python (FastAPI), JavaScript, mido, OpenAI API (text-embedding-3-small / gpt-4.1-mini)
- 
<br>

## 🧭 Text Emotion Estimation on a Valence–Arousal Plane　`2026.4 – 2026.7`
A **lightweight, real-time method** to estimate the emotion of Japanese text on a Valence (pleasant–unpleasant) × Arousal plane. It is a building block for steering the chatbot toward a calmer state by tracking the user's emotion.

| ① Method | ② Correlation vs. k |
| :---: | :---: |
| <img src="images/va-method.png" height="230" alt="Proposed method"> | <img src="images/va-k-correlation.png" height="230" alt="Correlation vs. k"> |
| Emotion is estimated by averaging the VA values of the top-k dictionary words closest to the input | As k grows, the correlation for Valence (solid blue) rises to about 0.7, while Arousal (solid red) stays near 0. The chosen k was 40 for Valence and 9 for Arousal |

- **Method**: A small dictionary of 2,000 frequent words (NRC-VAD values + embeddings); the VA of an input is the average over its top-k nearest words
- **Evaluation**: Correlation with human ratings from 10 participants on a 2D rating UI. Valence r = 0.733 (significant); Arousal r = 0.107 (not significant)
- **Takeaway**: Human ratings of Arousal varied a lot, so the evaluation design is the next thing to rethink
- **Tech**: Python, text-embedding-3-small, GoEmotions / NRC-VAD / WRIME
<br>

## 🥤 Cup-type Device to Augment Carbonation　`2025.8 – 2026.11`
A cup-type device that **enhances the perceived carbonation of a flat drink with carbonation sounds** played as feedback.

<p>
  <img src="images/carbonation-prototype.jpg" height="260" alt="Prototype">
  <img src="images/carbonation-setup.png" height="260" alt="Setup">
</p>
<img src="images/carbonation-pipeline.png" width="720" alt="System pipeline">

**Prototype 1** (co-authored): Sound volume follows the distance measured by a distance sensor. All rating items were significantly higher with sound<br>
**Problem**: Tilting the cup points the distance sensor downward, making measurements unstable<br><br>
**Prototype 2** (my own, end to end): Added an IMU (MPU-6050) and redesigned the audio control; evaluated in two experiments<br>
**Experiment 1**: 15 participants, 3 conditions (feedback sound / fixed loud / fixed medium volume)<br>
**Result**: Feedback sound significantly improved "refreshing" over the medium volume; no significant differences in the other carbonation items. Motion-linked sound, however, felt significantly more **natural** than fixed-volume sound<br>
**Experiment 2**: Simulated the muffled sound of carbonated water in the mouth by lowering the pitch. 17 participants, 3 conditions (volume + pitch control / volume-only control / fixed loud)<br>
**Result**: No significant differences in the carbonation items. Controlled sound felt significantly more **natural** than fixed loud sound<br>

**Tech**: Arduino (UNO R4 WiFi), HC-SR04, MPU-6050, C++, OpenAL, WiFi
<br>

# 💻 Code

Research code is not public, but I do share code from coursework and my study-abroad program. Click an image or a title to open the repository.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/singapore-study-abroad-projects">✈ Singapore Short-term Exchange</a></h3>
      <a href="https://github.com/senjayk/singapore-study-abroad-projects"><img src="https://raw.githubusercontent.com/senjayk/singapore-study-abroad-projects/main/images/index.png" alt="Home screen"></a>
      <a href="https://github.com/senjayk/singapore-study-abroad-projects"><img src="https://raw.githubusercontent.com/senjayk/singapore-study-abroad-projects/main/images/translate.png" alt="Translation screen"></a>
      <p>A multi-function app built during the exchange program, with <b>algorithmic music composition</b> and a <b>real-time translation</b> engine.</p>
      <p><code>HTML</code> <code>JavaScript</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/hci-java-assignments">🎮 HCI Programming Collection</a></h3>
      <p align="center">
      <a href="https://github.com/senjayk/hci-java-assignments"><img src="https://raw.githubusercontent.com/senjayk/hci-java-assignments/main/images/amidakuji.png" alt="Amidakuji" width="300"></a>
      </p>
      <p>Visual interface and interaction design projects: <b>Amidakuji (Ghost Leg)</b>, <b>Treasure Hunt</b>, and interactive GUI tools.</p>
      <p><code>Java</code> <code>JavaFX</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/genetic-algorithm-assignments">🧬 Genetic Algorithm Coursework</a></h3>
      <a href="https://github.com/senjayk/genetic-algorithm-assignments"><img src="https://raw.githubusercontent.com/senjayk/genetic-algorithm-assignments/main/images/ga_root.png" alt="ga_root"></a>
      <p>Evolutionary computing for optimization problems: <b>number partitioning</b>, the <b>traveling salesman problem (TSP)</b>, and <b>automated composition</b>.</p>
      <p><code>Python</code> <code>Jupyter Notebook</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/3d-x3dom-assignment">🧊 3D Graphics Exploration</a></h3>
      <a href="https://github.com/senjayk/3d-x3dom-assignment"><img src="https://raw.githubusercontent.com/senjayk/3d-x3dom-assignment/main/images/3d.gif" alt="3D animation"></a>
      <p>Interactive 3D environments and movement logic: <b>X3DOM</b> animation, <b>collision detection</b>, and spatial layout.</p>
      <p><code>X3DOM</code> <code>JavaScript</code></p>
    </td>
  </tr>
</table>

# 🧭 Timeline

| When | What |
| :-- | :-- |
| 2023.3 | One-week exchange program with a university in Taiwan. Project: "How can we increase the number of people engaged with Kaohsiung?" |
| 2023.6 | Joined the Fukuoka edition of the same project as a member of the Japanese side |
| 2023.8 | 10-day summer school at a university in China: IT campus tours, company visits, cultural exchange |
| 2025.2–3 | One-month internship in Singapore. At a local college-like university, built a translation app and a music-composition (BGM) app |
| 2025.4 | Started the interactive BGM chatbot research |
| 2025.8 | Started the carbonation device research (prototype 1 → 2) |
| 2026.4–7 | Developed lightweight 2D emotion estimation |
| 2026.6–12 | Hackathon project: "Oshi-Yell", a break-reminder app where your favorite character cheers you on during PC work |
| **Next** | **Emotion-guided control**: monitor the estimated emotion and switch the BGM |
- On my own, I also enjoy traveling solo abroad, e.g. hiking in China and a solo trip to Kota Kinabalu

# 🎤 Presentations & Publications

- The Japan Society of Kansei Engineering (JSKE), Spring Conference 2026 — oral (interactive BGM and anxiety)
- JSKE Annual Conference 2026 — oral (lightweight 2D emotion estimation)
- Joint symposium of Seimei Software / Kansei Kobo / Jitsuritsu-no-kai 2026 — oral (carbonation sound feedback)
- CISIM 2026 — co-authored, peer-reviewed full paper (carbonation device, prototype 1)

## 🌏 Languages & Other

- Japanese (native) / Korean (conversational) / English (learning) / Chinese（learning）
- Teaching Assistant for an undergraduate lab course
