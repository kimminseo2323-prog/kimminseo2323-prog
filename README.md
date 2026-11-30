# 김민서 · Data Analyst

공공 빅데이터 분석(지자체·정부 과제 15건) → 석사 연구(공간 접근성·형평성, HCI International 2026 발표) → 개인 서비스 운영(KBO 승패 예측) → AI 에이전트 개발(LOTTE AX CHALLENGE 본선, 제주 AI Agent 챌린지)까지, **데이터 정제 · 지표 설계 · 통계검증 · 머신러닝 · 공간분석 · LLM 에이전트**를 한 흐름으로 다루는 데이터 분석가입니다.

- 성균관대학교 정보통신대학원 빅데이터학과 석사 (2026.08) · 대진대학교 컴퓨터공학 학사
- 라임솔루션 데이터분석팀 (2022.07–2025.02) · 한전산업개발 (2025.09– )
- SQLD · ADsP

## AI 에이전트
| | |
|---|---|
| **[K-Food Scout](https://github.com/kimminseo2323-prog/lotte-kfood-scout)** · LOTTE AX CHALLENGE 2026 본선 진출 | 어떤 K-푸드를 어느 나라에 어떻게 팔지 계산하고 답하는 AI 에이전트 대시보드. 210개 국가·지역 → 후보 86개국 점수화(TOP3 중국·필리핀·멕시코), 제품 1포장 영업이익률, 실제 관세(2026). OpenAI Responses API 도구 호출 + 숫자 검증기(지어낸 숫자 통과율 94% → 9%), Streamlit 8개 화면 |
| **[제주 데이터 관제실](https://github.com/kimminseo2323-prog/jeju-data-control-room)** · [데모](https://kimminseo2323-prog.github.io/jeju-data-control-room/) · 제주 AI Agent 챌린지 리더보드 17위 | 관광·교통 이상 신호를 43개 읍면동에서 탐지하고 원인 후보를 설명하는 로컬 LLM Agent(2인 팀, 팀장). 도구 7종, BM25 문서 검색, 근거 id 검증기(오류 주입 평가 숫자 변경 87.3% 검출·정상 100% 통과) |

## 운영 중인 프로젝트 · BI
| | |
|---|---|
| **[KBO Predict](https://github.com/kimminseo2323-prog/2610_KBO_predict)** · [사이트](https://kimminseo2323-prog.github.io/2610_KBO_predict/) | 12시즌 경기 데이터로 홈팀 승리 확률을 매일 예측하고 성적표까지 공개하는 서비스. 2026 홀드아웃 적중률 61.0%(비교 규칙 대비 +4.3%p, McNemar p=.043), GitHub Actions 자동 수집·재학습·parity 검사, 정적 웹 6페이지 |
| **[seller-performance-powerbi](https://github.com/kimminseo2323-prog/seller-performance-powerbi)** | 이커머스 판매자 성과·불만 모니터링 Power BI 대시보드(공개 데이터). DuckDB SQL 스타 스키마, DAX 측정값 21개, 배송 지연 시 저평점 62.4% vs 정시 9.8% |

## 연구
| | |
|---|---|
| **[seoul-park-accessibility](https://github.com/kimminseo2323-prog/seoul-park-accessibility)** | 서울시 공원 접근성의 공간 불평등 — 2SFCA, 지니계수 0.483(자치구) vs 0.768(행정동), Plotly Dash 대시보드. 석사 학위논문 · HCI International 2026 구두 발표 |

## 공공 빅데이터 프로젝트 (라임솔루션)
| 레포 | 내용 |
|---|---|
| **[gwangyang-parking-site-selection](https://github.com/kimminseo2323-prog/gwangyang-parking-site-selection)** | 100m 격자 47,422개 · 영향인자 60개 · 로지스틱 베이스라인 · P-median 입지배분 → 후보 679 → 64개 |
| **[daejeon-tashu-rebalancing](https://github.com/kimminseo2323-prog/daejeon-tashu-rebalancing)** | 공영자전거 22개월 대여·반납 이력 정제, 통계검증, K-Means 대여소 유형화 |
| **[yangju-regional-imbalance](https://github.com/kimminseo2323-prog/yangju-regional-imbalance)** | 7개 분야 56개 지표 표준화, 지니계수·Lorenz로 지역 불균형 평가체계 구축 |
| **[siheung-cultural-soc](https://github.com/kimminseo2323-prog/siheung-cultural-soc)** | 카드 소비 기반 문화생활 수요·공급·접근성 지표, 4분면 분석 모형 |
| **[public-data-analysis-portfolio](https://github.com/kimminseo2323-prog/public-data-analysis-portfolio)** | 생활인구(공주·시흥), 구비서류 NLP, 취약지역 점수, 농기계 임대, 상품권 고객, 생활업종, 정주여건, 주차 수요공급, 강남역 상권, 늘봄 수요예측 등 11건 묶음(10개 폴더, 생활인구는 공주·시흥 2건) |

## 공모전 · 과제
| | |
|---|---|
| **[seoul-waste-recycling-viz](https://github.com/kimminseo2323-prog/seoul-waste-recycling-viz)** | 2026 서울시 빅데이터 활용 경진대회(시각화) — 자치구 재활용률 30%p 격차를 행정동 단위로 추적한 6탭 대시보드 |
| **[cv-coursework](https://github.com/kimminseo2323-prog/cv-coursework)** | 컴퓨터비전 과제 — 필터·Homography, EuroSAT 분류(CNN 82.46%), Mask R-CNN 파인튜닝 |

## 기술
`Python` `Pandas` `GeoPandas` `scikit-learn` `LightGBM` `PuLP` `SQL(MariaDB·DuckDB)` `R` `QGIS` `Power BI(DAX)` `Plotly Dash` `Streamlit` `OpenAI API` `Ollama` `RAG(BM25)` `GitHub Actions` `KoNLPy` `PyTorch`

> 공공 프로젝트 레포에는 원천 데이터와 발주처 보고서가 포함되지 않으며, 코드·방법론·샘플 데이터만 공개합니다. 대회 레포에는 주최 측 제공 데이터가 포함되지 않습니다.
