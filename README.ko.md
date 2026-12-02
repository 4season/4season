<p align="center">
  🇰🇷 한국어 | 🇺🇸 <a href="./README.md">English</a>
</p>

<h2 align="center">
  <em>"복잡한 문제에서 구조를 찾는 일은 하나의 예술이다."</em>
</h2>

<p align="center">
  졸업 예정 컴퓨터공학 전공 학부생<br>
  BCI · 뇌 동역학 · 신경·정신질환 · 신경조절 · 계산 모델링
</p>

<p align="center">
  <a href="https://junho.art"><img src="https://img.shields.io/badge/Website-junho.art-1f6feb?style=for-the-badge"/></a>
  <a href="mailto:junho@junho.art"><img src="https://img.shields.io/badge/Email-junho%40junho.art-6f42c1?style=for-the-badge"/></a>
</p>

---

## 안녕하세요, 허준호입니다 👋

저는 2027년 2월 졸업 예정인 컴퓨터공학 전공 학부생입니다. 외부 환경과 내부 상태의 변화, 그리고 신경·정신질환이 뇌의 동역학에 어떠한 영향을 미치는지 궁금합니다. 나아가 약리학적 개입과 폐루프 신경 자극이 질환에 따른 신경계의 변화를 어떻게 조절할 수 있는지 계산론적 관점에서 탐구하고 싶습니다.

궁극적으로는 생물학적으로 타당한 계산 모델을 활용하여 미시적인 신경 기전부터 뇌질환의 병태생리에 이르기까지 서로 다른 수준의 현상을 연결하고, 이를 실험 데이터와 함께 검증해 나가는 연구자가 되고자 합니다.

이 질문은 주의와 각성 상태에 따라 정보 처리 방식이 달라지는 개인적 경험에서 출발했습니다. 다만 개인적 경험을 과학적 근거로 일반화하지 않고, 검증할 연구 질문의 출발점으로 삼고자 합니다.

## 연구 관심 분야

- 신경 디코딩과 뇌–컴퓨터 인터페이스(BCI)
- 외부 환경·내부 상태의 변화와 뇌의 동역학
- 신경·정신질환의 신경 동역학과 계산정신의학
- 약리학적 개입의 신경 반응 모델링(약력학)(장기 관심)
- 폐루프 신경 자극(장기 관심)
- 생물학적으로 타당한 다중 스케일 계산 모델(장기 관심)

## 현재 연구 경험

현재 백석대학교 Brain–AI Interface Lab에서 연구 훈련에 참여하고 있습니다.

- 교차검증한 집단 벡터로 M1 spike에서 팔 뻗기 방향 디코딩 ([Population-vector-decoding](https://github.com/Brain-AI-Interface-lab/Population-vector-decoding))
- Blackrock Central/BOSS로 spike 파형 확인 및 실습 데이터의 PCA 기반 spike sorting
- 계산신경과학 및 신경 데이터 분석 관련 논문 검토
- 저널 토론 참여
- 신경 데이터 전처리의 기초 워크플로 학습
- 초기 연구 질문 구체화와 분석 환경 마련에 참여

## 관심 있는 질문

아직 기초를 배우는 단계이지만, 다음과 같은 질문에 관심을 갖고 있습니다.

- 각성·주의 같은 내부 상태의 변화는 신경 회로와 뇌 네트워크의 동역학을 어떻게 바꾸는가
- 신경·정신질환에서 나타나는 동역학의 변화는 어떤 미시적 신경 기전에서 비롯되는가
- 약물은 수용체·세포 수준의 작용을 거쳐 회로 수준의 동역학을 어떻게 바꾸는가
- 폐루프 신경 자극은 신경 상태를 실시간으로 추정해 질환에 따른 변화를 어떻게 조절할 수 있는가
- 서로 다른 수준(세포·회로·네트워크·행동)의 현상을 하나의 모델로 연결하고 실험 데이터로 검증할 수 있는가

## 메인 프로젝트

### [Population-vector-decoding](https://github.com/Brain-AI-Interface-lab/Population-vector-decoding)

<a href="https://github.com/Brain-AI-Interface-lab/Population-vector-decoding"><img src="https://raw.githubusercontent.com/Brain-AI-Interface-lab/Population-vector-decoding/main/outputs/population_vector/pv_direction_mean_tet.gif" width="380" align="right" alt="8개 방향의 집단 벡터"/></a>

공개된 원숭이 M1 reaching 데이터(Flint et al., 2012)에 Georgopoulos et al.(1982, 1986)의 방향 튜닝과 집단 벡터 디코딩을 적용한 Julia 프로젝트입니다.

- 방향별 평균 발화율로 코사인 튜닝 피팅, 82개 중 34개 unit 튜닝(R² ≥ 0.7)
- 교차검증 집단 벡터: 방향별 평균 기준 목표 방향과의 오차 중앙값 12°, 단일 trial 8방향 정답률 59%(우연 수준 12.5%)
- 시간에 따른 분석: 집단 벡터가 손 속도보다 약 100 ms 먼저 커짐

<br clear="right"/>

## 주요 프로젝트

### [TrendXiv](https://github.com/4season/TrendXiv)

약 82,000편의 arXiv 컴퓨터과학 논문을 대상으로 단기 관심도 수준을 분류한 머신러닝 파이프라인입니다. 시간 분할 검증, 데이터 누출 통제, 주제 분야 특성에 대한 모델 의존성 분석에 중점을 두었습니다.

### [ConvDDI](https://github.com/4season/ConvDDI)

CNN으로 알약 이미지를 분류한 뒤, 예측 결과를 성분 및 병용금기 데이터베이스와 연결하여 규칙 기반으로 약물 간 병용금기를 확인하는 파이프라인입니다.

### [sobdm-project](https://github.com/4season/sobdm-project)

운행, 교통, 날씨와 주기적 시간 특성을 통합한 MLP 기반 버스 도착 예측 프로젝트입니다. 서로 독립적으로 수집된 데이터의 시간 정렬과 표현 방식에 중점을 두었습니다.

### [Magnolia](https://github.com/4season/Magnolia) (진행 중)

알림 데이터를 처리하고 카카오톡으로 전달하는 API 서버와 Android 애플리케이션입니다.

### Voice mind (진행 중)

음성학적 특징을 활용한 우울 위험도 추정 머신러닝 모델입니다.

### [zotero-reading-shelf](https://github.com/4season/zotero-reading-shelf)

논문 컬렉션을 읽기 순서, 읽기 상태, 긴급도·중요도(아이젠하워) 배치로 관리하는 Zotero 10 플러그인입니다. 오픈소스로 공개했습니다.

### [junho.art](https://github.com/4season/junho.art)

HTML, CSS, JavaScript로 개발한 반응형 연구 포트폴리오 웹사이트입니다. GraphQL API를 이용해 GitHub 프로젝트 정보를 자동으로 동기화합니다.

## 기술 기반 (배우는 중)

능숙하게 다룬다는 뜻이 아니라, 실습과 프로젝트에서 사용해 보며 **배우고 있는** 도구들입니다.

### 신경 데이터 분석 · BCI (실습하며 배우는 중)

<p>
  <img src="https://img.shields.io/badge/Julia-9558B2?style=flat-square&logo=julia&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
  <img src="https://img.shields.io/badge/MATLAB-0076A8?style=flat-square"/>
</p>

- Julia로 공개 원숭이 M1 데이터에 방향 튜닝·집단 벡터 디코딩을 구현해 보며 배우는 중
- Blackrock Central·BOSS로 연습용 기록의 스파이크 파형을 살펴보고, PCA 기반 스파이크 정렬을 익히는 중
- MATLAB으로 신경 데이터 분석을 배우는 중

### 머신러닝 (프로젝트에서 사용해 보며 배우는 중)

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/TensorFlow%2FKeras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
</p>

- PyTorch(ConvDDI), TensorFlow/Keras(sobdm-project), scikit-learn·Pandas(TrendXiv)

### 프로그래밍 언어

<p>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white"/>
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
</p>

- 주로 사용하며 배우는 중: Python, Julia
- 프로젝트에서 사용해 봄: Go·Rust(Magnolia, TrendXiv), JavaScript(junho.art, Zotero 플러그인)
- 기초 학습: C/C++

### 개발 도구

<p>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google%20Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=black"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
  <img src="https://img.shields.io/badge/Oracle%20Cloud-F80000?style=flat-square&logo=oracle&logoColor=white"/>
</p>

## 현재 학습 목표

- 신경 동역학 모델(스파이킹 뉴런 모델, 신경 집단 모델)
- 동역학계 이론과 확률 모델링
- 강화학습과 의사결정의 계산 모델
- 약력학 모델링의 기초
- 폐루프 제어와 실시간 신경 신호 처리

## 연락처

- 웹사이트: [junho.art](https://junho.art)
- 이메일: [junho@junho.art](mailto:junho@junho.art)
- ORCID: [0009-0004-8594-9000](https://orcid.org/0009-0004-8594-9000)

