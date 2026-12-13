# Hi, I'm Gawoun Cha (차가원)

데이터 분석과 Applied AI로 실제 문제를 해결하는 서비스를 기획하고 구현합니다.  
문제 정의부터 데이터 파이프라인, AI 연동, 배포까지 직접 만들고 수치로 검증합니다.

- 상명대학교 소프트웨어학과 3학년 · CGVI Lab 학부연구생(컴퓨터비전)
- **Contact**: woun0205@gmail.com

---

## Featured Projects

### Product & Data

| 프로젝트 | 주요 내용 | 핵심 기술 |
| :--- | :--- | :--- |
| [**FinFlow**](https://github.com/gawounnx/finflow) · [서비스](https://finflow-app-s4526ureta-du.a.run.app) | 금융 입문자용 근거 기반 뉴스·용어 검색 서비스. 한국은행 금융용어 770개와 최근 7일 뉴스를 매일 3회 수집·색인하고, 평가 세트로 개선 전후를 검증 (개인) | Python, BigQuery, ChromaDB, Gemini API, Streamlit, Cloud Run |
| [**Health-Desert-Korea**](https://github.com/gawounnx/Health-Desert-Korea) | 공공데이터 4종을 229개 시군구로 통합해 건강취약지수와 지역 유형(K-Means 4유형)을 도출하고, 이동식 진료소 입지를 계산 (2인 팀 · 데이터 분석) | Python, pandas, scikit-learn, K-Means, GeoPandas, Matplotlib |
| [**ScamShield**](https://github.com/gawounnx/Scamshield-NULLSHIFT) · [서비스](https://scamshield-nullshift.vercel.app) | 사기 의심 메시지의 위험도·근거·대응 방법을 알려 주고 보호자에게 공유하는 모바일 웹. 5시간 해커톤으로 기획부터 배포까지 완성 (2인 팀 · 프론트엔드·배포) | Next.js, Gemini API, Vercel |
| [**WAYABLE**](https://github.com/gawounnx/Incheon-GDG-Hackton) | 현장 조사로 계단·경사를 확인해 이동약자용 경로 3개를 접근성 기준으로 비교하는 웹 프로토타입 (인천 GDG 해커톤, 3인 팀 · 기획·화면 구현·발표) | HTML5, CSS3, Vanilla JavaScript |

---

### Deep Learning Research

| 프로젝트 | 주요 내용 | 핵심 기술 |
| :--- | :--- | :--- |
| [**DeepLearning-Project**](https://github.com/gawounnx/DeepLearning-Project) | ModernBERT-base의 23개 층 표현을 6가지 결합 방식으로 MNLI·SST-2·IMDB에서 비교한 실험. 본 실험 120회와 공개 수치 재현 6회 수행 (2인 팀 · GPU 서버 환경 구축·층 벡터 추출·캐시·순차 실행 대기열·실행 기록 관리) | Python 3.11, PyTorch 2.15, Hugging Face Transformers 5.23 |
| [**VideoProcessing-Project**](https://github.com/gawounnx/VideoProcessing-Project) | ESPCN ×4 초해상화 개선·통제 구성을 4개 데이터셋과 3개 시드로 공정 비교하고 Ablation 분석 (2인 팀 · ESPCN·손실·진단 구현, Colab T4 에폭 시간 추정, 3-way 비교 데모, 실험·PR 교차 검증) | Python, PyTorch |

---

## Tech Stack

- **Language**: Python, SQL, Java, C/C++, TypeScript
- **Data / AI**: pandas, BigQuery, PyTorch, Hugging Face Transformers, LangChain·RAG, ChromaDB, Gemini API
- **App / Infra**: FastAPI, Streamlit, Next.js, GCP Cloud Run, Docker, GitHub Actions
