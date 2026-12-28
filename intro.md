![Principal Ideal Cosmology](images/principal_ideal_cosmology_cover.jpg)

# 単項イデアルによる数理モデル宇宙論
**― 直交射影・コクセター群・ホップ束が描き出す離散宇宙の設計図 ―**

* **English Title:** *Principal Ideal Cosmology: A Discrete Algebraic Architecture via Orthogonal Projections, Coxeter Groups, and Hopf Bundles*
* **著者:** 水野 守明
> **研究手法と検証体制について / Note on Methodology & AI-Assisted Verification:**
> 本理論の核心的着想・公理系・宇宙論的枠組み（単項イデアルによる直交射影  $P_1 + P_2 = 1$ 、離散周期  $C_{10}$  に基づく位相折り畳みと再展開サイクル等）はすべて著者（Moriaki Mizuno）の独創によるものです。その上で、各命題の代数的整合性の点検、Pythonによる離散座標・群論シミュレーションの実装、図式化、および日英バイリンガル文書化のプロセスにおいて、AI（Gemini）による考察サポートおよび数値検証を活用しています。
>
> All core theoretical concepts, axioms, and the overarching cosmological framework presented in this work—including orthogonal projection via principal ideals ($P_1 + P_2 = 1$) and the bidirectional Phase Folding/Unfolding cycle governed by discrete period $C_{10}$—are the original work of the author (Moriaki Mizuno). Throughout the development process, AI (Gemini) was utilized as a collaborative analytical and verification assistant for checking algebraic consistency, implementing Python numerical/group-theoretic simulations, generating diagrams, and standardizing bilingual documentation.

* [![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)
> **Disclaimer / 免責事項（無保証）：**  
> This work is provided **"AS IS"**, without warranty of any kind, express or implied, under CC0 1.0 Universal. The author assumes no liability for any damages or consequences arising from the use of this theoretical framework, documents, or simulation code.  
> 本成果物（理論体系・文書・シミュレーションコード）は CC0 1.0 Universal に基づき **「現状有姿（AS IS）」かつ無保証** で提供されます。著者は、本内容の利用または参照によって生じたいかなる損害や結果についても一切の責任を負いません。
---

## はじめに：アインシュタインとボーアへの応答として

本書『単項イデアルによる数理モデル宇宙論』は、20世紀の物理学を二分し、今なお現代の専門家たちの間で決着を見ていない**アルベルト・アインシュタインとニールス・ボーアの論争**への、純粋代数学からの応答である。

当時、決定論と連続時空の幾何学（リーマン幾何学）を重んじたアインシュタイン陣営と、確率解釈と波動方程式（コペンハーゲン解釈）を掲げたボーア陣営は、ミクロの量子現象とマクロの重力現象を隔てる深い溝の前で対峙した。その後の現代物理学もまた、無数の自由パラメータ、連続微分、従来の計量（ $g_{ij}$ ）、そして「自発的対称性の破れ」や「特異点としてのビッグバン」といった仮定を積み重ねることで観測との整合を保ってきた。

著者がこの長年の論争に一石を投じるきっかけとなったのは、主流の波動方程式でもリーマン幾何学でもなく、**四元数（Quaternions）と八元数（Octonions）という非可換・非結合の純粋代数構造との出会い**であった。著者がこの長年の論争に一石を投じるきっかけとなったのは、主流の波動方程式でもリーマン幾何学でもなく、四元数（Quaternions）と八元数（Octonions）という非可換・非結合の純粋代数構造との出会いであった。とくに、[正600胞体](https://mu-300.github.io/MU-300/600cell_c_n_rotation.html)を3次元空間へ射影して回転させたときの模様の美しさに惹かれ（`600cell_c_n_rotation.html` を参照）、この構造を解き明かす過程で生まれたテーマの数々をリポジトリ（[MU-300トップリポジトリ](https://github.com/MU-300)）に公開している。読者諸氏には、ぜひ自由に参照いただきたい。さらに、現代の対話型AIエージェントとの徹底した論理検証および数値シミュレーション（Python / Google Colab）の協働を得たことで、かつての巨人たちや現代の双方の専門家に対しても、一つの明確な代数的回答を提示する準備が整った。

本書の主張は明快である。宇宙は「確率的なサイコロ」でも「連続的なゴム膜の時空」でもなく、**単一の生成元が張る単項イデアル（Principal Ideal）と直交射影の公理**によって駆動される離散的な幾何代数システムである。

本書では、このたった一つの統一的な代数体系の内部から、量子論の象徴である **「二重スリット干渉現象」** と、一般相対性理論の試金石である **「水星の近日点移動」** という、本来まったく異なる領域に属するとされてきた2つの現象を同時に導出し、数値シミュレーションによって検証する。

---

## 本書を貫く3つの基本原理
0. **ゼロ座の公理（ $0$ の二重性： $P_1 + P_2 + 0 = 1 + 0, \; P_1 P_2 = 0$ ）** 
   計量を排した本書において、「0」は量的な「無」ではなく、全体の完全性 $1$ を非干渉に保つ **加法的余白（背景）** と、 $P_1$ と $P_2$ の交わりを厳格に禁じてべき等性 $P_1^2 = P_1$ を導く **乗法的断絶（境界）** という2つの役割を同時に担う基準点（ゼロ座）である。
1. **完全直交分解の公理（ $P_1 + P_2 = 1$ ）**
   観測される実空間・骨格（ $P_1$ ）と、内部自由度・離散境界空間（ $P_2$ ）は、互いに直交する射影演算子（ $P_1 P_2 = 0,\ P_1^2 = P_1,\ P_2^2 = P_2$ ）によって高次元対称性から厳密に分離される。
2. **連続時間から巡回フレームレート $C_n$ へ**
   宇宙は「過去の爆発から未来へ流れる連続時間」の中で進化するのではなく、巡回群 $C_n$ によって刻まれる離散的な位相ステップ（フレームレート）と、次元降下に伴う自己ループ構造として存在する。
3. **アポトーシス（不要な自由度の自発的消去）**
   自然界の階層構造、空洞（ボイド）、境界放射（CMB）は、対称性が「破れる」ことで生じるのではなく、高次元格子（ $E_8, H_4, F_4, D_4$ ）の射影において $P_2$ 側の受け入れ条件を満たさない自由度が離散的に消去（丸め込み）されることで必然的に立ち現れる。

---

## 書籍全体マップ（全10章の構成）

### 第I部：代数と幾何の公理系
* **第1章：数理モデルの概要 ― なぜ「単項イデアル（Principal Ideal）」なのか**
  単一の生成元から展開される単項イデアルの思想、ゼロ座の定義、連続時間と計量（ $g_{ij}$ ）の手放し、および直交分解とアポトーシスの基本公理を提示する。
* **第2章：フレームレート $C_n$ 、コクセター群、ホップ束**
  巡回群 $C_n$ による位相サンプリング（二重スリット干渉の離散位相平均化を含む）、四元数・八元数とコクセター群（ $D_4, F_4, H_4, E_8$ ）、およびホップ束（ $S^1 \hookrightarrow S^3 \to S^2$ ）による次元降下を定式化する。

### 第II部：現代物理学の再構築
* **第3章：標準模型から数理モデルへ**
  ホップファイバーの幾何学的実体と $D_4$ トライアリティ・正24胞体（ $F_4$ ）による粒子・スピン・元素周期構造、および位相結合による熱・核反応の離散化を扱う。
* **第4章：一般相対論から数理モデルへ**
  計量 $g_{ij}$ と曲率を射影グラム行列 $G_{ij}$ と巡回群 $C_n$ の離散ステップ・ホロノミーへ置換し、指標 $K$ （正・ゼロ・負）の相転移、光の偏向角（ $2\kappa/b$ ）、および水星の近日点移動（ $3\pi\kappa/\{a(1-e^2)\}$ ）を導出する。

### 第III部：宇宙の創発と循環
* **第5章：自己ループと宇宙の循環構造**
  特異点を排した閉じた巡回・自己ループ（ $T^8$ トーラス・回転ブラックホールの幾何学写像）と、 $P_2 = 1$ （ $K = 0$ 臨界ゲート）を介した往還構造を明らかにする。
* **第6章：宇宙マイクロ波背景放射（CMB）の再解釈**
  光の次元降下（ $P_1 \to P_2$ ）による境界での離散化・位相平均化現象として CMB を導出する。
* **第7章：銀河フィラメントとボイド ― $E_8 \to H_4$ 射影による大規模構造**
  カット・アンド・プロジェクト法と $P_2$ 受け入れ窓によるボイド・フィラメント形成を数理定式化し、数値シミュレーションによって相転移を検証する。
* **第8章：ビッグバン由来とされる他現象の読み替え**
  ハッブルの赤方偏移、軽元素組成比、夜空の暗さを、膨張宇宙ではなく高次元射影と離散位相の幾何学として再定義する。

##### 第IV部：太陽系・生命・そして空間認識へ
* **第9章（ `09_solar_plasma.md` ）：太陽系階層とトポロジカル流体・プラズマ**
  * 太陽・木星重心系から外縁境界（天王星の傾斜軸）までの無次元ギア比構造と、 $H_3 / H_4$ トポロジカル流体・プラズマ閉じ込めを記述する。
* **第10章（ `10_observer_conclusion.md` ）：観測者の立ち位置と結び**
  * 4次元四元数空間変調、観測対象としての花植物と蝶に現れる離散成長アルゴリズム、および単項イデアルとしての宇宙像を総括する。

##### 付録・巻末資料
* **付録 A（ `appendix_stellar_lock.md` ）：恒星核融合サイクルの離散位相ロック数と階層分岐モデル**
  * 最小共通基底ロック単位（ $24$ ）、太陽の基準フレーム（ $720$ ）、および全核融合恒星の階層分岐（ $24 \to 120 \to 720 \to 1440 \to 2160$ ）の純粋代数的導出。
* **巻末資料（ `references.md` ）**
  * 数学的基礎文献（John H. Conway & Derek A. Smith *On Quaternions and Octonions* ほか）、著者の先行白書リポジトリ群、および AI エージェントとの共同検証体制の記録。
 
## 読者からのご質問・議論の受け付け

本書の内容に関するご質問、数理モデルの検証に関するご意見、誤植のご報告などは、以下の窓口にて受け付けております。

- **理論に関するご質問・議論**: [GitHub Discussions](https://github.com/MU-300/Principal-Ideal-Cosmology/discussions)
- **誤植・数式表記のご指摘**: [GitHub Issues](https://github.com/MU-300/Principal-Ideal-Cosmology/issues)（各ページ右上の GitHub アイコンからも直接投稿できます）
