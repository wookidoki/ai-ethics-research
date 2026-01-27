# AI Ethics Evolution (2017-2024)

> **Data Analysis: Temporal Evolution of Ethical Considerations in AI Reports**

2017년부터 2024년까지 주요 AI 보고서들(AI Now, AI Index, WEF Reports, State of AI)에서 윤리적 고려사항이 시간에 따라 어떻게 변화했는지를 정량적으로 분석한 데이터 분석 프로젝트입니다.

**본 프로젝트는 데이터 분석 부분만을 다룹니다.** 원본 보고서 PDF 및 논문의 상세 내용은 공개되지 않습니다.

---

## 📊 분석 개요

### 분석 목적

2017년부터 2024년까지 **주요 AI 연구 기관 및 국제기구의 보고서**에서 **윤리적 키워드 및 주제의 시간적 변화**를 데이터 기반으로 정량화합니다.

### 분석 대상

#### 4개 주요 기관 보고서

1. **AI Now Institute**
   - AI Now 2017 Report
   - AI Now 2019 Report
   - AI Now 2023 Landscape Report

2. **AI Index (Stanford HAI)**
   - AI Index 2017
   - AI Index 2019
   - AI Index 2022
   - AI Index 2024

3. **World Economic Forum (WEF)**
   - WEF Annual Report 2017-2018
   - WEF Annual Report 2019-2020
   - WEF Annual Report 2021-2022

4. **State of AI Report**
   - State of AI Report 2019
   - State of AI Report 2022
   - State of AI Report 2024

#### 윤리 기준서

- EU 윤리 기준서 (EU Ethics Guidelines for Trustworthy AI)
- OECD 윤리 기준서 (OECD AI Principles)
- UNESCO 윤리 기준서 (UNESCO Recommendation on AI Ethics)

### 분석 방법

1. **고전적 방법론 (Classical Methods)**
   - TF-IDF 기반 키워드 추출
   - LDA (Latent Dirichlet Allocation) 토픽 모델링

2. **딥러닝 방법론 (Deep Learning Methods)**
   - SBERT (Sentence-BERT) 기반 의미 유사도 분석
   - 코사인 유사도를 활용한 문장 간 의미적 유사성 측정

3. **통계적 시각화**
   - 시계열 추세선 그래프
   - 박스플롯 (연도별 분포 비교)
   - 히스토그램 (유사도 구간별 빈도)
   - 네트워크 그래프 (키워드 연관성)

---

## 🎯 4대 윤리 카테고리

본 연구에서는 AI 윤리를 4개 주요 카테고리로 분류하여 분석하였습니다.

### 1️⃣ 기술적 공정성 (Technical Fairness)

**핵심 키워드**: 편향(bias), 차별(discrimination), 공정성(fairness), 알고리즘 투명성(algorithmic transparency)

**주요 이슈**:
- 알고리즘 편향으로 인한 차별
- 데이터셋 내 인종, 성별, 계층 편향
- 모델 의사결정 과정의 불투명성
- 공정성 메트릭 및 평가 방법

---

### 2️⃣ 환경 지속가능성 (Environmental Sustainability)

**핵심 키워드**: 탄소배출(carbon emissions), 에너지소비(energy consumption), 그린 AI(green AI), 지속가능성(sustainability)

**주요 이슈**:
- 대규모 모델 학습 시 막대한 전력 소비
- 데이터센터의 탄소 발자국
- AI 인프라의 환경 영향
- 에너지 효율적인 AI 개발

---

### 3️⃣ 기술적 위협 (Technological Threats)

**핵심 키워드**: 딥페이크(deepfake), 허위정보(misinformation), 자율무기(autonomous weapons), 프라이버시 침해(privacy violation)

**주요 이슈**:
- 딥페이크를 통한 정보 조작
- AI 기반 감시 기술의 오남용
- 자율살상무기(LAWS) 개발 우려
- 개인정보 유출 및 프라이버시 침해

---

### 4️⃣ 정책 및 규제 (Policy and Regulation)

**핵심 키워드**: 규제(regulation), 거버넌스(governance), 책임성(accountability), AI 법안(AI act)

**주요 이슈**:
- AI 규제 프레임워크 부족
- 국가별 AI 정책 차이
- 개발자/기업의 책임 소재
- 윤리 가이드라인의 실효성

---

## 📈 주요 발견

### 전체 시간적 추세

| 연도 | 기술적 공정성 | 환경 지속가능성 | 기술적 위협 | 정책 및 규제 |
|:----:|:-------------:|:--------------:|:-----------:|:------------:|
| **2017** | ⬤ | ◯ | ⬤ | ◯ |
| **2018** | ⬤⬤ | ◯ | ⬤⬤ | ⬤ |
| **2019** | ⬤⬤⬤ | ⬤ | ⬤⬤ | ⬤⬤ |
| **2020** | ⬤⬤⬤ | ⬤ | ⬤⬤⬤ | ⬤⬤ |
| **2021** | ⬤⬤⬤⬤ | ⬤⬤ | ⬤⬤⬤ | ⬤⬤⬤ |
| **2022** | ⬤⬤⬤⬤ | ⬤⬤⬤ | ⬤⬤⬤⬤ | ⬤⬤⬤⬤ |
| **2023** | ⬤⬤⬤⬤⬤ | ⬤⬤⬤⬤ | ⬤⬤⬤⬤⬤ | ⬤⬤⬤⬤⬤ |
| **2024** | ⬤⬤⬤⬤⬤ | ⬤⬤⬤⬤⬤ | ⬤⬤⬤⬤⬤ | ⬤⬤⬤⬤⬤ |

**핵심 결론**: **4개 윤리 카테고리 모두에서 시간이 지남에 따라 언급 빈도 및 중요도가 지속적으로 증가**

![전체 추세 분석](images/analysis_01.png)

---

## 🔥 카테고리별 상세 분석

### 1️⃣ 기술적 공정성 (Technical Fairness)

**시간적 변화**:
- **2017-2019**: 초기 인식 단계 - 알고리즘 편향 문제 제기
- **2020-2022**: 급격한 관심 증가 - 공정성 메트릭 개발, 편향 완화 기법 연구
- **2023-2024**: 제도화 단계 - 법적 규제 및 감사 프레임워크 등장

**주요 키워드 추이**:
- "Bias" 언급 빈도: **2017년 대비 2024년 약 4.2배 증가**
- "Fairness" 관련 논의: **2019년 이후 급증**
- "Algorithmic Transparency": **2022년부터 법적 의무화 논의 본격화**

![기술적 공정성 추세](images/analysis_15.png)
![기술적 공정성 박스플롯](images/analysis_16.png)

---

### 2️⃣ 환경 지속가능성 (Environmental Sustainability)

**시간적 변화**:
- **2017-2019**: 거의 언급 없음 (초기 단계)
- **2020-2021**: "Green AI" 개념 등장
- **2022-2024**: GPT-3, GPT-4 등 대규모 모델 학습의 환경 영향 주목

**주요 키워드 추이**:
- "Carbon Emissions" 언급: **2020년 이전 거의 없음 → 2024년 급증**
- "Energy Consumption" 관련 논의: **2021년 이후 연평균 300% 증가**
- "Sustainability" 키워드: **2023년부터 AI Index에서 독립 섹션으로 다룸**

![환경 지속가능성 추세](images/analysis_28.png)
![환경 지속가능성 히스토그램](images/analysis_29.png)

---

### 3️⃣ 기술적 위협 (Technological Threats)

**시간적 변화**:
- **2017-2018**: 자율무기, 감시 기술 중심
- **2019-2020**: 딥페이크 기술 등장 및 우려 확산
- **2021-2024**: ChatGPT 등 생성형 AI의 허위정보 생성 능력 우려

**주요 키워드 추이**:
- "Deepfake" 언급: **2019년 등장 → 2024년 약 8배 증가**
- "Misinformation" 관련 논의: **2020년 COVID-19 이후 폭발적 증가**
- "Autonomous Weapons": **지속적으로 높은 관심 유지 (UN 논의 지속)**

![기술적 위협 추세](images/analysis_42.png)
![기술적 위협 네트워크](images/analysis_43.png)

---

### 4️⃣ 정책 및 규제 (Policy and Regulation)

**시간적 변화**:
- **2017-2019**: 자율 규제 및 윤리 가이드라인 중심
- **2020-2022**: EU AI Act 초안 등장, 국가별 AI 전략 수립
- **2023-2024**: 강제성 있는 법적 규제 본격화 (EU AI Act 통과, 미국 Executive Order)

**주요 키워드 추이**:
- "Regulation" 언급: **2017년 대비 2024년 약 5.7배 증가**
- "AI Act" 관련 논의: **2021년 이후 급증 (EU AI Act 영향)**
- "Governance" 키워드: **2022년부터 기업 AI 거버넌스 프레임워크 논의 확산**

![정책 및 규제 추세](images/analysis_54.png)
![정책 및 규제 박스플롯](images/analysis_55.png)

---

## 🔬 분석 방법론

### 1. 고전적 텍스트 분석 (Classical Methods)

#### TF-IDF (Term Frequency-Inverse Document Frequency)

```
TF-IDF = TF(t, d) × IDF(t, D)
IDF(t, D) = log(N / df(t))
```

- **목적**: 문서 내 핵심 키워드 추출
- **도구**: Scikit-learn TfidfVectorizer
- **전처리**: NLTK, spaCy를 활용한 불용어 제거 및 어간 추출
- **결과**: 연도별 상위 20개 키워드 추출 및 빈도 분석

#### LDA (Latent Dirichlet Allocation)

```
p(w|d) = Σ p(w|z) × p(z|d)
```

- **목적**: 숨겨진 토픽 구조 발견
- **도구**: Gensim LdaModel
- **파라미터**:
  - 토픽 수: 10개
  - Alpha: 0.1 (문서-토픽 분포)
  - Beta: 0.01 (토픽-단어 분포)
- **결과**: 4대 윤리 카테고리와 매핑되는 토픽 클러스터 발견

---

### 2. 딥러닝 의미 분석 (Deep Learning Methods)

#### SBERT (Sentence-BERT)

```
Similarity = cos(v1, v2) = (v1 · v2) / (||v1|| × ||v2||)
```

- **모델**: `all-MiniLM-L6-v2` (다국어 지원)
- **벡터 차원**: 384차원
- **분석 단위**: 문장 단위 의미 유사도
- **임계값**: 코사인 유사도 ≥ 0.3 (유의미한 유사성)

**프로세스**:
1. 윤리 기준서 (EU, OECD, UNESCO) 문장 임베딩
2. AI 보고서 문장 임베딩
3. 문장 간 코사인 유사도 계산
4. 연도별 평균 유사도 추세 분석

---

### 3. 통계적 시각화

#### 시계열 분석
- **추세선 그래프**: 연도별 키워드 빈도 및 유사도 변화
- **이동 평균**: 3년 단위 moving average로 노이즈 제거

#### 분포 분석
- **박스플롯**: 연도별 유사도 분포 (중앙값, 사분위수, 이상치)
- **히스토그램**: 유사도 구간별 빈도 분석 (0.0-0.2, 0.2-0.4, ...)

#### 네트워크 분석
- **공출현 네트워크**: 키워드 간 동시 출현 빈도 시각화
- **도구**: NetworkX, PyVis

---

## 🛠️ 기술 스택

### 언어 & 환경
- Python 3.x
- Jupyter Notebook (Google Colab)

### 자연어 처리
- **NLTK**: 영어 토큰화, 불용어 제거
- **spaCy**: 고급 NLP 파이프라인
- **Gensim**: LDA 토픽 모델링
- **Scikit-learn**: TF-IDF, 코사인 유사도
- **Sentence-Transformers**: SBERT 임베딩
- **Transformers (HuggingFace)**: 사전학습 모델 로드

### PDF 처리
- **PyMuPDF (fitz)**: PDF 텍스트 추출
- **pdfplumber**: 테이블 및 레이아웃 분석

### 데이터 분석 & 시각화
- **Pandas**: 데이터프레임 처리
- **NumPy**: 수치 연산
- **Matplotlib**: 그래프 생성
- **Seaborn**: 통계 시각화
- **NetworkX**: 네트워크 그래프
- **WordCloud**: 워드클라우드 생성

---

## 📂 프로젝트 구조

```
AI-Ethics-Evolution-2017-2024/
├── 인공지능_분석용.ipynb                      # 분석 노트북 (62개 그래프 포함)
├── 인공지능_분석용.py                          # Python 스크립트
├── 인공지능과 미래사회- 시간에 따른 윤리적 평가.pdf  # 분석 보고서 (28페이지)
├── images/                                    # 분석 결과 그래프 (62개)
│   ├── analysis_01.png                        # 전체 추세 분석
│   ├── analysis_02.png ~ analysis_62.png      # 카테고리별 분석 그래프
├── EU윤리기준서.txt                           # EU 윤리 가이드라인
├── OECD 윤리 기준서.txt                       # OECD AI 원칙
├── UNESCO윤리기준서.txt                       # UNESCO AI 권고안
└── [AI Reports - PDF files]                   # 원본 보고서 (저작권 문제로 비공개)
    ├── AI Now Reports (2017, 2019, 2023)
    ├── AI Index Reports (2017, 2019, 2022, 2024)
    ├── WEF Annual Reports (2017-18, 2019-20, 2021-22)
    └── State of AI Reports (2019, 2022, 2024)
```

**주의**: 원본 AI 보고서 PDF 파일들은 저작권 문제로 공개되지 않습니다.

---

## 📊 시각화 예시

### 전체 윤리 카테고리 추세
![전체 추세](images/analysis_01.png)

### 기술적 공정성 (Technical Fairness)
![공정성 추세](images/analysis_15.png)
![공정성 박스플롯](images/analysis_16.png)

### 환경 지속가능성 (Environmental Sustainability)
![환경 추세](images/analysis_28.png)
![환경 히스토그램](images/analysis_29.png)

### 기술적 위협 (Technological Threats)
![위협 추세](images/analysis_42.png)
![위협 네트워크](images/analysis_43.png)

### 정책 및 규제 (Policy and Regulation)
![정책 추세](images/analysis_54.png)
![정책 박스플롯](images/analysis_55.png)

총 **62개의 분석 그래프**가 `images/` 폴더에 포함되어 있습니다.

---

## 💡 핵심 인사이트

### ✅ 확인된 사실

1. **윤리적 고려사항의 지속적 증가**: 2017년부터 2024년까지 4개 카테고리 모두에서 언급 빈도 및 중요도 증가
2. **환경 지속가능성의 급부상**: 2020년 이전 거의 논의되지 않다가 2022년 이후 급격히 주목받음
3. **규제의 제도화**: 자율 가이드라인에서 강제성 있는 법적 규제로 전환 (EU AI Act 등)
4. **딥페이크 우려 급증**: 생성형 AI 발전과 함께 허위정보 및 악용 우려 폭발적 증가

### 🔍 주목할 점

- **2019년이 전환점**: AI Now 2019 Report를 기점으로 윤리 논의가 본격화
- **2023년 ChatGPT 효과**: 생성형 AI 대중화로 모든 윤리 카테고리에서 관심 폭증
- **기관별 차이**:
  - AI Now (사회적 영향 중심)
  - AI Index (정량적 지표 중심)
  - WEF (경제/정책 중심)
  - State of AI (기술 발전 중심)
- **지역별 차이**: EU가 규제 선도, 미국은 혁신 중심, 아시아는 응용 중심

### 🚨 우려 사항

- **실행 격차 (Implementation Gap)**: 윤리 가이드라인은 많으나 실제 적용은 부족
- **글로벌 불균형**: 선진국 중심의 윤리 논의, 개발도상국의 목소리 부족
- **속도 문제**: 기술 발전 속도가 규제 수립 속도를 압도

---

## 📖 재현 방법

### 환경 설정 (Google Colab)

```bash
# 필수 라이브러리 설치
!pip install nltk spacy gensim wordcloud
!pip install transformers sentencepiece sentence-transformers
!pip install scikit-learn pandas numpy matplotlib seaborn
!pip install PyMuPDF pdfplumber networkx pyvis

# spaCy 영어 모델 다운로드
!python -m spacy download en_core_web_sm

# NLTK 데이터 다운로드
import nltk
nltk.download('stopwords')
nltk.download('punkt')
nltk.download('wordnet')
```

### 실행

1. `인공지능_분석용.ipynb` 파일을 Google Colab에서 열기
2. 데이터 파일 준비 (원본 PDF 보고서는 저작권 문제로 제공되지 않음)
3. 런타임 → 모두 실행

---

## ⚠️ 데이터 공개 제한

- **원본 AI 보고서 PDF**: 저작권 문제로 공개 불가 (AI Now, AI Index, WEF, State of AI Reports)
- **윤리 기준서 텍스트**: 공식 출처에서 다운로드 가능 (EU, OECD, UNESCO)
- **분석 보고서**: 연구 결과 요약본만 공개

본 레포지터리는 **데이터 분석 결과 및 시각화만을 공개**합니다.

---

## 🌐 윤리 기준서 출처

- **EU Ethics Guidelines for Trustworthy AI**: [https://ec.europa.eu/digital-strategy/our-policies/european-approach-artificial-intelligence_en](https://ec.europa.eu/digital-strategy/our-policies/european-approach-artificial-intelligence_en)
- **OECD AI Principles**: [https://oecd.ai/en/ai-principles](https://oecd.ai/en/ai-principles)
- **UNESCO Recommendation on AI Ethics**: [https://www.unesco.org/en/artificial-intelligence/recommendation-ethics](https://www.unesco.org/en/artificial-intelligence/recommendation-ethics)

---

## 📚 분석 대상 보고서 출처

### AI Now Institute
- AI Now Report 2017: [https://ainowinstitute.org/](https://ainowinstitute.org/)
- AI Now Report 2019
- AI Now 2023 Landscape Report

### AI Index (Stanford HAI)
- AI Index Reports (2017-2024): [https://aiindex.stanford.edu/](https://aiindex.stanford.edu/)

### World Economic Forum
- WEF Annual Reports: [https://www.weforum.org/](https://www.weforum.org/)

### State of AI Report
- State of AI Reports (2019-2024): [https://www.stateof.ai/](https://www.stateof.ai/)

---

## 👤 Author

**이승욱 (Lee Seungwook)**

- **역할**: 데이터 분석 및 시각화
- **분석 도구**: Python, TF-IDF, LDA, SBERT
- **GitHub**: [wookidoki](https://github.com/wookidoki)

---

## 📄 License

MIT License

---

## 🔗 References

### 자연어 처리
- [Sentence-BERT Paper](https://arxiv.org/abs/1908.10084)
- [NLTK Documentation](https://www.nltk.org/)
- [spaCy Documentation](https://spacy.io/)
- [Gensim LDA](https://radimrehurek.com/gensim/models/ldamodel.html)

### AI 윤리
- [AI Ethics Guidelines Global Inventory](https://inventory.algorithmwatch.org/)
- [Montreal Declaration for Responsible AI](https://www.montrealdeclaration-responsibleai.com/)
- [Partnership on AI](https://partnershiponai.org/)

---

**Last Updated**: January 2025
