# System Architecture: 감정서가 (Project_Mood)

본 서비스는 서비스의 **비즈니스 안정성**과 **AI 연산의 유연성**을 극대화하기 위해 **'Polyglot MSA(Microservice Architecture)'** 구조를 채택했습니다. 

---

## Architecture Overview
단순한 API 호출을 넘어, 사용자의 감정을 정량화하고 이를 시각적/행동적 솔루션으로 변환하는 **'Emotion Data Pipeline'** 구축을 목표로 합니다.

### 1. Frontend: Flutter (Mobile App)
- **Role**: 멀티플랫폼 대응 및 고성능 UI/UX 제공
- **Key Feature**: 
- **Chronological Input**: 아침/오후/저녁 시간대별 활동 태그 및 답변 유도형 질문 기반의 입력 시스템
- **Visualization**: 생성된 감정 투영형 그림일기 렌더링 및 맞춤형 대시보드 제공

### 2. Main Backend: Spring Boot 3.4 (Java)
- **Role**: 서비스의 뼈대와 비즈니스 로직 제어
- **Key Feature**:
- **User Management**: 보안 및 권한 관리 (JWT)
- **Sentiment Scoring**: AI 서버의 지표를 기반으로 자체 가중치 알고리즘을 적용하여 최종 감정 지수(-1.0 ~ +1.0) 산출
- **Recommendation Engine**: 감정 수치에 최적화된 오늘의 추천 랜덤 매칭 및 제안
- **Data Orchestration**: FastAPI와의 통신 및 PostgreSQL/Pinecone 데이터 무결성 보장

### 3. AI Service: FastAPI (Python)
- **Role**: 무거운 AI 모델 서빙 및 특화 연산 전담
- **Key Feature**:
- **Sentiment Analysis**: KoBERT를 이용한 텍스트 내 47종 미세 감정 지표 추출
- **Narrative Generation**: LLaMA-3를 활용하여 타임라인별 활동 데이터와 메모를 서사적인 일기 문장으로 자동 변환
- **Fine-tuned Diffusion**: LoRA(Low-Rank Adaptation) 기법을 통해 감정별 특화 화풍으로 학습된 SD3 모델 서빙
- **Vector Server**: Pinecone 연동을 통한 사용자 감정 히스토리 유사도 검색

---

## Data Storage
| 종류 | 기술 | 저장 데이터 |
| :--- | :--- | :--- |
| **RDB** | PostgreSQL 16 | 사용자 정보, 일기 텍스트, 퀘스트 로그 |
| **Vector DB** | Pinecone | 768차원 감정 벡터 데이터 (유사도 분석용) |
| **Object Storage** | AWS S3 | 생성된 그림일기 이미지 및 학습 데이터셋 |

---

## Emotion Data Flow (Flowchart)
1. Input: 사용자가 시간대별 활동 태그와 메모를 앱에 입력
2. Analysis: Spring Boot를 거쳐 AI 서버의 KoBERT가 감정을 분류하고, LLaMA가 일기 서사를 생성
3. Scoring: 분석된 지표를 바탕으로 Spring Boot에서 최종 감정 수치(-1.0 ~ +1.0)를 계산
4. Synthesis: Fine-tuned SD3가 생성된 서사와 감정 수치를 반영하여 독자적 화풍의 그림 생성
5. Action: 최종 점수에 따라 20여 종의 오늘의 추천 중 하나를 랜덤 추출하여 사용자에게 넛지(Nudge) 형태로 제안
6. Storage: 분석된 모든 감정 수치는 Pinecone에 저장되어 장기적인 심리 추적에 활용