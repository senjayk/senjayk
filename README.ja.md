[English](README.md) | **日本語**

# Hi there 👋

感性工学・HCI を専攻している情報系の大学院生（修士1年）です。
**人の状態をセンシング・推定して、体験をリアルタイムに変えるシステム**をつくっています。

音楽・感情・感覚（聴覚×味覚）に関わる、ソフトウェアとハードウェアの両面からのインタラクション設計に興味があります。

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?logo=openai&logoColor=white)

| 🎤 口頭発表 | 📄 論文 | 🧪 被験者実験 | 🔧 自作デバイス |
| :---: | :---: | :---: | :---: |
| **3** 件 | **1** 本（共著・査読付き） | **4** 件（n = 16 / 10 / 15 / 17） | **2** 台 |

# 🗺 Research map

3つの研究は、「人の状態を捉えて、体験をリアルタイムに変える」という軸でつながっています。

```mermaid
flowchart LR
    subgraph L["言語・感情 → 音楽"]
        A["🎵 インタラクティブBGMチャット<br/>2025.4〜"]
        B["🧭 軽量VA感情推定<br/>2026.4〜7"]
        C["🎯 感情誘導型BGM制御<br/>（次の一手）"]
        A -->|"同調で否定的感情も増強？<br/>という課題が見えた"| B
        B -->|"推定VAを監視して<br/>BGMを切り替える"| C
        A --> C
    end
    subgraph S["センサ → 音 → 味覚体験"]
        D["🥤 炭酸感増強デバイス<br/>2025.8〜2026.11"]
    end
```


# 🔬 Research

> 研究コードは非公開です。ここでは、何をつくり、どう評価したかをまとめています。

## 🎵 インタラクティブBGMチャットボット　`2025.4 – 継続中`
チャットの文章の印象に合わせて、BGMがリアルタイムに変化するチャットボット。音楽療法の「同質の原理」（感情に同調した音楽が心理的効果をもたらす）をもとに、不安感への影響を検討しています。

<a href="https://youtu.be/dgbv-ngz_-w"><img src="images/bgm-chat-ui.png" height="400" alt="BGM Chat Bot UI"></a>

▶ [Demo video](https://youtu.be/dgbv-ngz_-w)
<br><br>

| ① 仕組み | ② 出力の例 | ③ 結果 |
| :---: | :---: | :---: |
| <img src="images/bgm-flow.png" height="200" alt="BGM生成の流れ"> | <img src="images/bgm-similarity.png" height="200" alt="入力「楽しい」と印象語群の類似度"> | <img src="images/bgm-stai.png" height="200" alt="条件別のΔSTAI（n=16）"> |
| 入力文からBGMができるまでの流れ。LLMによる感情の補完、転調処理 | 「楽しい」と入力したときの、8つの印象語群との類似度。「幸福な」群が強調、「悲しい」群は抑制。この値でBGMのパラメータ決定 | チャット前後の不安の変化（ΔSTAI。マイナスほど不安減少）。条件間に有意差なし（n=16） |


- **仕組み**：入力文の埋め込みベクトルと Hevner の印象語群との類似度から BGM パラメータを決め、MIDI をリアルタイム生成
- **独自拡張**：LLM による感情の補完 / 音楽理論に基づく和音遷移傾向 / 入力変化時の転調処理
- **評価**：16名、インタラクティブBGM vs 一定BGM。チャット前後の状態不安（STAI）はどちらも減少傾向で、条件間に有意差なし。「心地よく落ち着けた」「話しやすかった」などの肯定的コメント
- **Tech**: Python (FastAPI), JavaScript, mido, OpenAI API (text-embedding-3-small / gpt-4.1-mini)
<br>

## 🧭 テキスト情動の2次元推定（Valence × Arousal）　`2026.4 – 2026.7`
日本語テキストの感情を、Valence（快–不快）× Arousal（覚醒度）の2次元空間上で**軽量にリアルタイム推定**する手法。BGMチャットで「感情を追跡して、安定した状態へ誘導する」ための要素技術です。

| ① 手法 | ② kと相関の関係 |
| :---: | :---: |
| <img src="images/va-method.png" height="230" alt="提案手法"> | <img src="images/va-k-correlation.png" height="230" alt="kと相関の関係"> |
| 入力文に近い辞書の上位k語のVA値を平均して、感情を推定する流れ | kを増やすと、Valence（青の実線）の相関は0.7前後まで上がるが、Arousal（赤の実線）は0付近のまま。採用したkは、Valenceが40、Arousalが9 |

- **手法**：頻出語2000語の軽量辞書（NRC-VAD の VA 値 + 埋め込み）から、入力文に近い上位 k 語の VA を平均して推定
- **評価**：10名による2次元UIでの人手評価との相関。Valence は r = 0.733（有意）、Arousal は r = 0.107（有意差なし）
- **考察**：Arousal は人手評価自体のばらつきが大きく、評価方法の見直しが次の課題
- **Tech**: Python, text-embedding-3-small, GoEmotions / NRC-VAD / WRIME
<br>

## 🥤 炭酸感増強コップ型デバイス　`2025.8 – 2026.11`
炭酸が弱まった飲料でも、**炭酸音のフィードバックで炭酸感を増強**できるかを調べるコップ型デバイス。

<p>
  <img src="images/carbonation-prototype.jpg" height="260" alt="試作機">
  <img src="images/carbonation-setup.png" height="260" alt="使用イメージ">
</p>
<img src="images/carbonation-pipeline.png" width="720" alt="システム構成">

**1号機**（共著）：距離センサで測った距離に応じて炭酸音の音量を制御。音あり条件で全評価項目が有意に高い<br>
**課題**：コップを傾けると距離センサが下を向いて、測定が不安定になる<br><br>
**2号機**（自作・全行程担当）：傾きセンサ（MPU-6050）を追加して音響制御を作り直し<br>
**実験1**：15名・3条件（フィードバック音 vs 固定大音量 vs 固定中音量）で評価<br>
**結果**：フィードバック音は中音量より「清涼感」が有意に向上、その他炭酸感に有意な差なし。一方で、動作に連動した音は固定音量より「自然さ」が有意に高かった。<br>
**実験2**：炭酸水を口に含んだときの「こもり」をピッチの低下で模擬。17名・3条件（ピッチ操作追加音 vs 音量のみ操作音 vs 固定大音量）<br>
**結果**：炭酸感指標の有意差なし。操作音は固定大音量より「自然さ」が有意に高かった。<br>

**Tech**: Arduino (UNO R4 WiFi), HC-SR04, MPU-6050, C++, OpenAL, WiFi
<br>

# 💻 Code

研究コードは非公開ですが、授業や短期留学でつくったコードは公開しています。画像やタイトルから、各リポジトリに飛べます。

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/singapore-study-abroad-projects">✈ Singapore Short-term Exchange</a></h3>
      <a href="https://github.com/senjayk/singapore-study-abroad-projects"><img src="https://raw.githubusercontent.com/senjayk/singapore-study-abroad-projects/main/images/index.png" alt="Singaporeプロジェクトのトップ画面"></a>
      <a href="https://github.com/senjayk/singapore-study-abroad-projects"><img src="https://raw.githubusercontent.com/senjayk/singapore-study-abroad-projects/main/images/translate.png" alt="翻訳機能の画面"></a>
      <p>短期留学中に作った複数機能のアプリ。<b>アルゴリズムによる作曲</b>と<b>リアルタイム翻訳</b>のエンジンが入っています。</p>
      <p><code>HTML</code> <code>JavaScript</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/hci-java-assignments">🎮 HCI Programming Collection</a></h3>
    　<p align="center">
      <a href="https://github.com/senjayk/hci-java-assignments"><img src="https://raw.githubusercontent.com/senjayk/hci-java-assignments/main/images/amidakuji.png" alt="あみだくじ" width="300"></a>
      </p>
      <p>ビジュアルなインタフェースとインタラクション設計の課題集。<b>あみだくじ</b>、<b>宝探し</b>、インタラクティブなGUIツールなど。</p>
      <p><code>Java</code> <code>JavaFX</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/genetic-algorithm-assignments">🧬 Genetic Algorithm Coursework</a></h3>
      <a href="https://github.com/senjayk/genetic-algorithm-assignments"><img src="https://raw.githubusercontent.com/senjayk/genetic-algorithm-assignments/main/images/ga_root.png" alt="tsp結果"></a>
      <p>進化計算で最適化問題を解く課題。<b>数分割問題</b>、<b>巡回セールスマン問題（TSP）</b>、<b>自動作曲</b>。</p>
      <p><code>Python</code> <code>Jupyter Notebook</code></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/senjayk/3d-x3dom-assignment">🧊 3D Graphics Exploration</a></h3>
      <a href="https://github.com/senjayk/3d-x3dom-assignment"><img src="https://raw.githubusercontent.com/senjayk/3d-x3dom-assignment/main/images/3d.gif" alt="3Dアニメーション"></a>
      <p>インタラクティブな3D空間と動きのロジック。<b>X3DOM</b> によるアニメーション、空間レイアウト。</p>
      <p><code>X3DOM</code> <code>JavaScript</code></p>
    </td>
  </tr>
</table>

# 🧭 Timeline

| 時期 | できごと |
| :-- | :-- |
| 2023.3 | 台湾の大学との交流プログラム（1週間）。「高雄の関係人口を増やすには？」をテーマにプロジェクトに取り組む |
| 2023.6 | 上記の福岡版プロジェクトに、日本側として参加 |
| 2023.8 | 中国の大学のサマースクール（10日間）。情報系の大学視察、企業訪問、文化交流 |
| 2025.2–3 | シンガポールでインターンシップ（1か月）。現地の高専のような大学で、翻訳アプリと作曲（BGM）アプリを開発 |
| 2025.4 | インタラクティブBGMチャットの研究を開始 |
| 2025.8-2026.11 | 炭酸感増強デバイスの研究を開始（1号機:設計補助 → 2号機:再設計・実装） |
| 2026.4–7 | 軽量辞書による2次元感情推定を開発 |
| 2026.6-12 | ハッカソンで奨励賞受賞。推しがPC作業中の休憩を促すアプリ「推しエール」を開発 |
| **Next** | 推定した感情を監視して、BGMを切り替える**感情誘導型の制御**へ |

- 個人でも、中国での登山やコタキナバルへの一人旅など

# 🎤 Presentations & Publications

- 日本感性工学会 春季大会 2026 — 口頭発表（インタラクティブBGMと不安感）
- 日本感性工学会 大会 2026 — 口頭発表（軽量辞書による2次元感情推定）
- 生命ソフトウェア・感性工房・而立の会 合同シンポジウム 2026 — 口頭発表（炭酸音フィードバック）
- CISIM 2026 — 共著・査読付きフルペーパー（炭酸感増強デバイス 1号機）

## 🌏 Languages & Other

- 日本語（母語）/ 韓国語（日常会話）/ 英語（学習中）/ 中国語（学習中） 
- 学部生向け実験科目の Teaching Assistant
