**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 좌표로 본 라그랑주 승수 — 울타리 안의 최적점

공개 주소: https://adminmrobo.github.io/lagrange_multiplier_lab/

「좌표축 위의 그릇 — 3D 지도로 본 모델 최적화」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))의 독립 챕터입니다. 울타리(제약)가 있는 최적화를 **좌표평면과 미분으로 함께** 봅니다. 공장의 최적 노동·자본 투입점과 회귀의 릿지·라쏘가 같은 그림(등고선이 울타리에 닿는 점)으로 풀립니다.

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 진행

하루의 첫 발표 — 인턴 시아·모아가 조수 하루에게 질문하고, 방청석의 미공개 식구 셋이 긴장한 하루를 걱정하고, 초파리 연구원·주판봇이 돕고, 박사가 단계마다 정리합니다. 위쪽의 "하루의 긴장도"가 읽을수록 풀립니다.

| 단계 | 내용 | 복습·시연 대시보드 (조건 바꾸기 + 미션 자동 판정) |
|---|---|---|
| 1 | 등고선과 기울기 화살표 | 다른 그릇에서 화살표를 돌려 가장 가파른 쪽·높이가 안 변하는 쪽 찾기 |
| 2 | 원 울타리 위의 x + y — 같은 답, 세 가지 길(각도 미분 · 직선 밀기 · 화살표 나란히), λ = 0.707 | 목표 a·x + b·y를 바꿔 가장 높은 점과 λ 입력 |
| 3 | 공장 16톤을 가장 싸게 — 등량선과 비용 직선 | 임금·사용료·목표를 바꿔 비용 직선 닿게 하기, 사람 수 읽기 |
| 4 | 미분으로 같은 답, λ = 한계비용 7.07 | 만 원당 생산 맞추기, λ 예측 |
| 5 | 회귀(매장 네 곳)의 울타리 없는 경사하강 | 학습률을 골라 8걸음 안에 바닥으로, 발산 관찰 |
| 6 | 왜 보통 회귀가 아니라 릿지인가 (보통 회귀 = λ 0인 릿지, KKT, AI 판단 코너) | 바닥을 옮겨 λ = 1인 반지름, λ = 0이 되는 반지름 |
| 7 | 릿지의 두 길 — 되돌림 경사하강과 벌점 경사하강 | 반지름이 바뀔 때 두 길을 만나게 하는 벌점 세기 |
| 8 | 라쏘는 왜 이 방법으로 안 되나 (모서리, w₂ = 0) | w₂ = 0인 구간과 울타리가 풀리는 순간 |
| 대결 | 내려간 뒤 잘라 붙이면 될까? → 초파리 승 | 그릇 길쭉함에 따른 잘라 붙이기의 오차 |

정리 표 옆에 복습 미션 기록(17개)이 모입니다. 기록은 저장하지 않습니다.

## 파일

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

숫자는 모두 설명용 예시입니다. 캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Lagrange Multipliers on Coordinates — Optimal Points Inside a Fence

Public address: https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html

This is a standalone chapter of "Optimization on the coordinate-axis bowl — seeing model optimization on a 3D map" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). It treats optimization with a fence (constraint) **through coordinate planes and derivatives together**. The factory's optimal labor–capital mix and the ridge and lasso of regression are solved by the same picture (the point where the contour touches the fence).

## Language

This series is available in the Korean original and six translations.

- To choose: pick from the 🌐 language selector at the top menu, or the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, it moves to that language version. If you arrive via a translated address, it opens as is.
- Add `?lang=en` (for example) to the end of the address to open directly in that language.
- Language files take the form `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Progress

Haru's first presentation — the interns Sia and Moa ask the assistant Haru questions, three secret family members in the audience worry about the tense Haru, the Fruit Fly Researcher and AbaBot help, and the Doctor summarizes each stage. The "Haru's tension" at the top eases as you read.

| Stage | Content | Review & demo dashboard (change conditions + automatic mission check) |
|---|---|---|
| 1 | Contours and gradient arrows | Rotate the arrow at different bowls to find the steepest direction and the direction where height doesn't change |
| 2 | x + y on a circular fence — same answer, three routes (angle derivative · pulling the line · parallel arrows), λ = 0.707 | Change the target a·x + b·y and enter the highest point and λ |
| 3 | Cheapest 16 tons at the factory — isoquant and isocost line | Change wage, rental and target so the isocost line touches; read the number of workers |
| 4 | Same answer by derivatives, λ = marginal cost 7.07 | Match output per 10,000 KRW, predict λ |
| 5 | Gradient descent without a fence on regression (four stores) | Pick a learning rate to reach the bottom in 8 steps, observe divergence |
| 6 | Why ridge rather than ordinary regression (ordinary regression = ridge with λ 0, KKT, AI judgment corner) | Move the bottom — the radius at which λ = 1, the radius at which λ = 0 |
| 7 | Two routes of ridge — backtracking gradient descent and penalty gradient descent | The penalty strength that makes the two routes meet as the radius changes |
| 8 | Why lasso doesn't work this way (corners, w₂ = 0) | The interval where w₂ = 0 and the moment the fence releases |
| Showdown | Can you just cut and paste after descending? → Fruit Fly wins | Cut-and-paste error as the bowl elongates |

Next to the summary table, your review mission log (17 entries) is collected. The log is not saved.

## Files

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

All numbers are illustrative examples. The character names, settings and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 用坐标看拉格朗日乘数——围栏内的最优点

公开地址: https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html

这是「坐标轴上的碗 — 用 3D 地图看模型优化」（[optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)）的独立章节。它**借助坐标平面与导数**来观察带围栏（约束）的最优化。工厂的最优劳动与资本投入点，以及回归的岭与 Lasso，都可以用同一幅图（等高线碰到围栏的点）来求解。

## 语言

本系列提供韩语原版与 6 个外语版本。

- 选择方法: 在页面顶部菜单的 🌐 语言选择框，或右下角的 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换: 首次访问韩语页面时，若浏览器语言为受支持的语言，会切换到该语言版本。通过译文地址进入则直接打开。
- 在地址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 进度

Haru 的首次发表 — 实习生西娅与茉雅向助手 Haru 提问，旁听席上未公开的三位家人担心紧张的 Haru，果蝇研究员与算盘宝从旁协助，博士在每个阶段进行总结。随着阅读推进，上方的“Haru 的紧张度”会逐渐降低。

| 步骤 | 内容 | 复习·演示仪表盘（更改条件 + 任务自动判定） |
|---|---|---|
| 1 | 等高线与梯度箭头 | 在不同的碗上转动箭头，找出最陡的方向与高度不变的方向 |
| 2 | 圆形围栏上的 x + y — 同一答案，三条路径（角度导数 · 直线推移 · 箭头平行），λ = 0.707 | 改变目标 a·x + b·y，输入最高点与 λ |
| 3 | 工厂以最低成本生产 16 吨 — 等产量线与成本直线 | 改变工资·租金·目标，使成本直线相接，读出人数 |
| 4 | 用导数得到同样答案，λ = 边际成本 7.07 | 对齐每万元产出，预测 λ |
| 5 | 无围栏的回归（四家门店）梯度下降 | 选择学习率，8 步内走到谷底，观察发散 |
| 6 | 为什么用岭而不是普通回归（普通回归 = λ 为 0 的岭，KKT，AI 判断角） | 移动谷底，找出使 λ = 1 的半径与使 λ = 0 的半径 |
| 7 | 岭的两条路径 — 回拉梯度下降与惩罚梯度下降 | 当半径变化时，选择使两条路径相遇的惩罚强度 |
| 8 | 为什么 Lasso 不能用这种方法（角、w₂ = 0） | w₂ = 0 的区间与围栏松开的瞬间 |
| 对决 | 下降后再切开粘合就行吗？→ 果蝇胜 | 碗的细长度对切开再粘误差的影响 |

在汇总表旁边，将汇集复习任务记录（17 项）。记录不会保存。

## 文件

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

所有数字均为说明用示例。角色名称、设定与插图未经版权所有者 安相善（Ahn Sangsun）许可不得使用。

文章 · 安商善（M-Robo 公司 CEO） · [作者介绍](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# 座標で見るラグランジュ乗数 — 柵の中の最適点

公開アドレス: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html

「座標軸の上の器 — 3D マップで見るモデル最適化」([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/))の独立した章です。囲い（制約）のある最適化を**座標平面と微分で一緒に**見ます。工場の最適な労働・資本の投入点と、回帰のリッジ・ラッソが同じ絵（等高線が囲いに接する点）で解けます。

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切替: 韓国語のページに初めて来ると、ブラウザの言語が対応言語のとき、その言語版に移ります。翻訳版のアドレスで来た場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語ですぐ開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 進行

ハルの最初の発表 — インターンのシア・モアが助手ハルに質問し、傍聴席の未公開の家族3人が緊張したハルを心配し、ショウジョウバエ研究員とアバボットが助け、博士が各段階でまとめます。上の「ハルの緊張度」が読み進むほどほぐれていきます。

| 段階 | 内容 | 復習・デモのダッシュボード（条件変更 + ミッションの自動判定） |
|---|---|---|
| 1 | 等高線と勾配の矢印 | 別の器で矢印を回し、最も急な向きと高さが変わらない向きを探す |
| 2 | 円の囲いの上の x + y — 同じ答え、3つの道（角度の微分 · 直線を押す · 矢印を平行に）、λ = 0.707 | 目標 a·x + b·y を変えて、最も高い点と λ を入力 |
| 3 | 工場で16トンを最も安く — 等量線と費用直線 | 賃金・使用料・目標を変えて費用直線を接させ、人数を読む |
| 4 | 微分で同じ答え、λ = 限界費用 7.07 | 万円あたり生産を合わせ、λ を予測 |
| 5 | 回帰（店舗4つ）の囲いのない勾配降下 | 学習率を選んで8歩で底へ、発散を観察 |
| 6 | なぜ普通の回帰ではなくリッジか（普通の回帰 = λ 0 のリッジ、KKT、AIの判定コーナー） | 底を動かして λ = 1 の半径、λ = 0 になる半径 |
| 7 | リッジの2つの道 — 戻し勾配降下と罰則勾配降下 | 半径が変わるとき2つの道を出会わせる罰則の強さ |
| 8 | ラッソはなぜこの方法で解けないのか（角、w₂ = 0） | w₂ = 0 の区間と囲いが外れる瞬間 |
| 対決 | 降りてから切り貼りすればいい？ → ショウジョウバエの勝ち | 器の細長さによる切り貼りの誤差 |

整理表の横に復習ミッションの記録（17件）が集まります。記録は保存されません。

## ファイル

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

数字はすべて説明用の例です。キャラクターの名前・設定・絵は著作権者のアン・サンソンの許可なく使用できません。

文・アン・サンソン（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Lagranj koeffitsiyentlari koordinatalarda — chegaradagi optimal nuqta

Ochiq manzil: https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html

Bu «Koordinata oʻqlaridagi idish — 3D xaritada model optimallashtirish» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)) seriyasining mustaqil bobi. Toʻsiqli (cheklovli) optimallashtirishni **koordinata tekisligi va hosila bilan birga** koʻrsatadi. Zavodning optimal mehnat·kapital kombinatsiyasi va regressiyaning ridge·lasso usuli bir xil rasmda (sath chiziq toʻsiqqa tegadigan nuqta) yechiladi.

## Til

Bu seriyani koreys asl nusxasi va 6 ta tarjimada koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovi yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys sahifasiga birinchi kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi sahifaga oʻtiladi. Tarjima manzili bilan kirsangiz, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda toʻgʻridan-toʻgʻri ochiladi.
- Tarjima fayli `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Jarayon

Harunig birinchi taqdimoti — stajyorlar Sia va Moa yordamchi Harudan savol soʻraydi, tomoshabinlar safidagi oilaning oʻn bitta yashirin aʼzosi asabiy Harudan tashvishlanadi, meva pashshasi tadqiqotchisi va AbaBot yordam beradi, doktor har bosqichda xulosa qiladi. Yuqoridagi «Harunig asabiylik darajasi» oʻqigan sari pasayadi.

| Bosqichlar | Mazmun | Takrorlash va namoyish paneli (shartlarni oʻzgartirish + topshiriqlar avtomatik baholanadi) |
|---|---|---|
| 1 | Sath chiziqlar va gradiyent strelkalari | Boshqa idishlarda strelkani aylantirib eng tik va balandligi oʻzgarmaydigan yoʻnalishni toping |
| 2 | Doira to'sig'idagi x + y — bir xil javob, uch yo'l (burchak differensiali · to'g'ri chiziqni surish · strelkalarni parallel qilish), λ = 0.707 | a·x + b·y maqsadini oʻzgartirib, eng baland nuqta va λ ni kiriting |
| 3 | 16 tonnani eng arzon ishlab chiqarish — izokvanta va xarajat toʻgʻri chizigʻi | Ish haqi·ijara·maqsadni oʻzgartirib xarajat toʻgʻri chizigʻini tegdiring, odamlar sonini oʻqing |
| 4 | Hosila bilan bir xil javob, λ = chegaraviy xarajat 7,07 | Birlik mahsulotni tenglashtiring, λ ni bashorat qiling |
| 5 | Regressiyada (toʻrt doʻkon) toʻsiqsiz gradiyent tushish | Oʻrganish tezligini tanlab, 8 qadamda tubga yetkazing, diverjensiyani kuzating |
| 6 | Nega oddiy regressiya emas, ridge (oddiy regressiya = λ 0 ridge, KKT, sun'iy intellekt hukm burchagi) | Tubni siljitib, λ = 1 boʻladigan radius va λ = 0 boʻladigan radiusni toping |
| 7 | Ridgening ikki yoʻli — qaytarish gradiyent tushishi va jarima gradiyent tushishi | Radius oʻzgarganda ikki yoʻl uchrashadigan jarima kuchini toping |
| 8 | Lasso nega bu usul bilan yechilmaydi (qirgʻoq, w₂ = 0) | w₂ = 0 oraligʻi va toʻsiq ochiladigan payt |
| Bellashuv | Pastga tushib kesib yopishtirsak boʻladimi? → Meva pashshasi gʻolib | Idish choʻzilganligiga qarab kesib yopishtirish xatosi |

Xulosa jadvali yonida takrorlash topshiriqlari yozuvi (17 ta) toʻplanadi. Yozuv saqlanmaydi.

## Fayllar

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Barcha raqamlar tushuntirish uchun misollar. Qahramon ismlari, sozlamalar va rasmlar muallif Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Matn · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Множители Лагранжа на координатах — оптимальная точка внутри ограничения

Публичный адрес: https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html

Это самостоятельная глава «Чаша на координатной оси — оптимизация модели на 3D-карте» ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Оптимизация с ограничением (ограничением) рассматривается **одновременно через координатную плоскость и производные**. Оптимальная точка распределения труда и капитала на заводе и гребневая и лассо-регрессия решаются одной картинкой (точка касания линии уровня с ограничением).

## Язык

Эта серия доступна на корейском языке (оригинал) и ещё на 6 языках.

- Как выбрать: через выпадающее меню языков в верхней части страницы или через баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, открывается версия на этом языке. Если вы открыли адрес переводной версии, она открывается как есть.
- Можно добавить в конец адреса, например `?lang=en`, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Ход

Первый доклад Хару — стажёры Сия и Моа задают вопросы ассистенту Хару, трое сотрудников из зала беспокоятся за Хару, Исследователь-дрозофила и АбаБот помогают, а Доктор подводит итоги каждого шага. По мере чтения «напряжение Хару» вверху будет спадать.

| Шаги | Содержание | Панель повторения и демонстрации (изменить условия + автоматическая проверка заданий) |
|---|---|---|
| 1 | Линии уровня и стрелки градиента | Поверните стрелку на разных чашах и найдите направления самого крутого подъёма и без изменения высоты |
| 2 | x + y на окружности — тот же ответ тремя путями (дифференцирование по углу · сдвиг прямой · выравнивание стрелок), λ = 0.707 | Меняя цель a·x + b·y, введите самую высокую точку и λ |
| 3 | Заводу 16 тонн с наименьшими издержками — изокванта и прямая стоимости | Меняя зарплату, аренду и цель, заставьте прямую стоимости касаться, считайте число работников |
| 4 | Тот же ответ через производные, λ = предельные издержки 7,07 | Выровнять производительность на рубль, предсказать λ |
| 5 | Градиентный спуск без ограничения для регрессии (четыре магазина) | Выберите скорость обучения, чтобы за 8 шагов прийти ко дну, наблюдайте расходимость |
| 6 | Почему ридж, а не обычная регрессия (обычная регрессия = ридж с λ 0, KKT, угол ИИ-судьи) | Смещаем дно — радиус с λ = 1 и радиус, при котором λ = 0 |
| 7 | Два пути ридж-регрессии — возвратный градиентный спуск и градиентный спуск со штрафом | Подберите силу штрафа, при которой два пути сходятся при изменении радиуса |
| 8 | Почему лассо так не решается (угол, w₂ = 0) | Интервал w₂ = 0 и момент, когда ограничение отпускает |
| Поединок | Спуститься и потом склеить? → Победила дрозофила | Ошибка склеивания при вытянутости чаши |

Рядом с итоговой таблицей накапливается журнал выполненных заданий повторения (17). Журнал не сохраняется.

## Файлы

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Все числа — учебные примеры. Имена персонажей, сюжет и иллюстрации принадлежат автору Ан Сансун и не могут использоваться без его разрешения.

Автор: Ан Сансун (генеральный директор M-Robo) · [о себе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Nhân tử Lagrange nhìn bằng tọa độ — điểm tối ưu trong hàng rào

Địa chỉ công khai: https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html

Đây là chương độc lập của "Chậu trên trục tọa độ — tối ưu hóa mô hình qua bản đồ 3D" ([optimization_3d_map](https://adminmrobo.github.io/optimization_3d_map/)). Ở đây bạn xem tối ưu hóa có hàng rào (ràng buộc) **bằng mặt phẳng tọa độ và đạo hàm**. Điểm tối ưu lao động và vốn của nhà máy và ridge, lasso trong hồi quy được giải bằng cùng một hình (điểm đường đồng mức chạm hàng rào).

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản dịch ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn sẽ được trình duyệt ghi nhớ.
- Tự động chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/lagrange_multiplier_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Tiến trình

Buổi thuyết trình đầu tiên của Haru — thực tập sinh Sia và Moa đặt câu hỏi cho trợ lý Haru, ba người nhà bí mật ngồi khán đài lo lắng cho Haru, Nhà nghiên cứu Ruồi giấm và AbaBot hỗ trợ, và Tiến sĩ tổng kết từng bước. "Mức căng thẳng của Haru" phía trên sẽ giảm dần khi bạn đọc tiếp.

| Bước | Nội dung | Bảng ôn tập · demo (đổi điều kiện + tự chấm nhiệm vụ) |
|---|---|---|
| 1 | Đường đồng mức và mũi tên gradient | Xoay mũi tên trên các chậu khác nhau để tìm hướng dốc nhất và hướng độ cao không đổi |
| 2 | x + y trên hàng rào tròn — cùng đáp án, ba lối đi (đạo hàm góc · kéo đường thẳng · mũi tên song song), λ = 0.707 | Đổi mục tiêu a·x + b·y và nhập điểm cao nhất và λ |
| 3 | Sản xuất 16 tấn rẻ nhất ở nhà máy — đường đẳng lượng và đường chi phí | Đổi lương, giá thuê máy và mục tiêu để đường chi phí chạm, đọc số người |
| 4 | Cùng đáp án bằng đạo hàm, λ = chi phí biên 7.07 | Cân bằng năng suất vạn won, dự đoán λ |
| 5 | Hạ gradient không hàng rào của hồi quy (bốn cửa hàng) | Chọn tốc độ học để xuống đáy trong 8 bước, quan sát phân kỳ |
| 6 | Vì sao ridge chứ không phải hồi quy thường (hồi quy thường = ridge với λ 0, KKT, góc phán đoán AI) | Dời đáy để tìm bán kính làm λ = 1 và bán kính làm λ = 0 |
| 7 | Hai đường của ridge — hạ gradient hồi quy lùi và hạ gradient phạt | Độ mạnh phạt làm hai đường gặp nhau khi bán kính thay đổi |
| 8 | Vì sao Lasso không làm bằng cách này (cạnh, w₂ = 0) | Khoảng w₂ = 0 và thời điểm hàng rào được nới |
| Đối đầu | Hạ gradient rồi cắt-dán có đúng không? → Ruồi giấm thắng | Sai số cắt-dán theo độ dài chậu |

Bên cạnh bảng tổng kết sẽ tích lũy bản ghi nhiệm vụ ôn tập (17 cái). Bản ghi không được lưu.

## Tệp

```
index.html                 빌드 결과 (단일 파일, 외부 라이브러리 없음)
build/
  page.src.html            본문·대사·실험·복습 대시보드
  lagmath.js               계산 모듈 (본문 예시 + 복습용 일반식)
  common.css · common.js   연구실 공통 디자인·도구 (optimization_3d_map에서 가져온 판)
  sprites96.js · sprites_extra.js  캐릭터 표정 (fruitfly-lab-expressions, 96px)
  kgx.js · backbone.json   지식 색인·꾸러미
  kg.json · refs.json · meta.json
  build.js                 node build/build.js → index.html
code/check_lagrange.js     숫자 검산 (node code/check_lagrange.js)
COVER_PROMPTS.md           픽셀풍 표지·장면 그림 지시문 (img/ 에 넣을 이름 포함)
img/                       표지(cover·cover_960)와 장면 그림 7장 (16비트 픽셀아트, 젠스파크)
```

Các con số đều là ví dụ minh họa. Tên nhân vật, thiết lập và hình ảnh không được dùng khi chưa có sự đồng ý của tác giả bản quyền Ahn Sangsun.

Văn bản · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
