[English](README.md) | **日本語**

# Hi there 👋

感性工学・HCI を専攻している情報系の大学院生（修士1年）です。
**人の状態をセンシング・推定して、体験をリアルタイムに変えるシステム**をつくっています。
音楽・感情・マルチモーダルな感覚（聴覚×味覚）に関わる、ソフトウェアとハードウェアの両面からのインタラクション設計に興味があります。

> This page is a summary of my research. Code is mostly not public; details are in my portfolio.
> （研究の要約ページです。コードは基本的に非公開で、詳細はポートフォリオにまとめています。）

## 🔬 Research

### 🎵 Interactive BGM Chatbot　`2025.4 – ongoing`
チャットの文章の印象に合わせて、BGMがリアルタイムに変化するチャットボット。「同質の原理」（感情に同調した音楽が心理的効果をもたらす）をもとに、不安感への影響を検討しています。

- **仕組み**：入力文の埋め込みベクトルと Hevner の印象語群との類似度から BGM パラメータを決め、MIDI をリアルタイム生成
- **独自拡張**：LLM による感情の補完 / 和音遷移傾向の反映 / 入力変化時の転調処理
- **評価**：16名で、インタラクティブBGMと一定BGMの2条件でチャット前後の状態不安（STAI）の変化を比較。どちらも不安は減少傾向、条件間に有意差なし。「心地よく落ち着けた」などの肯定的コメントあり
- **Tech**: Python (FastAPI), JavaScript, mido, OpenAI API (text-embedding-3-small / gpt-4.1-mini)
- ▶ [Demo video](https://youtu.be/dgbv-ngz_-w)

<p>
  <img src="images/bgm-flow.png" height="230" alt="BGM generation flow">
  <img src="images/bgm-similarity.png" height="230" alt="Similarity to Hevner adjective groups (input: 楽しい)">
  <img src="images/bgm-stai.png" height="230" alt="ΔSTAI by condition (n=16)">
</p>

### 🧭 Text Emotion Estimation on a Valence–Arousal Plane　`2026.4 – 2026.7`
日本語テキストの感情を、Valence（快–不快）× Arousal（覚醒度）の2次元空間上で**軽量にリアルタイム推定**する手法。BGMチャットの「感情を追跡して安定した状態へ誘導する」制御に向けた要素技術です。

- **手法**：頻出語2000語の軽量辞書（NRC-VAD の VA 値 + 埋め込みベクトル）から、入力文に近い上位 k 語の VA を平均して推定
- **評価**：大学生・院生10名による2次元UIでの人手評価との相関。Valence は r = 0.733（有意）、Arousal は r = 0.107（有意差なし。人手評価自体のばらつきが大きく、評価方法の見直しが課題）
- **Tech**: Python, text-embedding-3-small, GoEmotions / NRC-VAD / WRIME

<p>
  <img src="images/va-method.png" height="230" alt="Proposed method">
  <img src="images/va-k-correlation.png" height="230" alt="Correlation vs k">
</p>

### 🥤 Cup-type Device to Augment Carbonation　`2025.8 – ongoing`
炭酸が弱まった飲料でも、**炭酸音のフィードバックで炭酸感を増強**できるかを調べるコップ型デバイス。

- **1号機**（共著）：距離センサで測った距離に応じて炭酸音の音量を制御。音あり条件で全評価項目が有意に高い結果
- **2号機**（自作）：1号機の課題（傾けると距離センサが不安定）を受け、傾きセンサを追加して音響制御を作り直し。17名・3条件で評価した結果、炭酸感の項目に有意差はなかったが、動作に連動した音は大音量固定より「自然さ」が高かった
- **担当**：2号機は全行程（設計・実装・実験・分析）
- **Tech**: Arduino (UNO R4 WiFi), HC-SR04, MPU-6050, C++, OpenAL, WiFi

<p>
  <img src="images/carbonation-prototype.jpg" height="260" alt="Prototype">
  <img src="images/carbonation-setup.png" height="260" alt="Setup">
</p>
<img src="images/carbonation-pipeline.png" width="720" alt="System pipeline">

## 🎤 Presentations & Publications

- 日本感性工学会 春季大会 2026 — 口頭発表（インタラクティブBGMと不安感）
- 日本感性工学会 大会 2026 — 口頭発表（軽量辞書による2次元感情推定）
- 生命ソフトウェア・感性工房・而立の会 合同シンポジウム 2026 — 口頭発表（炭酸音フィードバック）
- CISIM 2026 — 共著・査読付きフルペーパー（炭酸感増強デバイス 1号機）

## 🛠 Skills & Tools

- **Languages:** Python, Java, C++, JavaScript
- **Web / Audio:** FastAPI, mido (MIDI), OpenAL
- **Hardware:** Arduino (UNO R4 WiFi), distance / IMU sensors
- **AI / NLP:** OpenAI API (embeddings, LLM), sentence-level emotion estimation
- **Interests:** Music Technology, Affective Computing, Sensory Augmentation, Physical Computing

## 📚 Coursework & Other Projects

授業課題や短期留学で作ったものは、こちらにまとめています。

- [Singapore Short-term Exchange Project](https://github.com/senjayk/singapore-study-abroad-projects) — アルゴリズム作曲 & リアルタイム翻訳アプリ
- [HCI Programming Collection](https://github.com/senjayk/hci-java-assignments) — Java / JavaFX（あみだくじ、宝探し ほか）
- [Genetic Algorithm Coursework](https://github.com/senjayk/genetic-algorithm-assignments) — 数分割問題・TSP・自動作曲（Python）
- [3D Graphics Exploration](https://github.com/senjayk/3d-x3dom-assignment) — X3DOM によるアニメーション・衝突判定

## 🌏 Languages

Japanese (native) / Korean (conversational) / English (learning — focusing on technical communication)

## 🎓 Other

- 学部生向け実験科目の Teaching Assistant
