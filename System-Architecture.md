# System Architecture: 감정서가 (Emotion Library)

본 서비스는 서비스의 **비즈니스 안정성**과 **AI 연산의 유연성**을 극대화하기 위해 **'Polyglot MSA(Microservice Architecture)'** 구조를 채택했습니다. 

---

## Architecture Overview
단순한 API 호출을 넘어, 사용자의 감정을 정량화하고 이를 시각적/행동적 솔루션으로 변환하는 **'Emotion Data Pipeline'** 구축을 목표로 합니다.

### 1. Frontend: Flutter (Mobile App)
- **Role**: 멀티플랫폼 대응 및 고성능 UI/UX 제공
- **Key Feature**: 사용자의 감정 키워드/음성/표정 데이터 수집 및 생성된 그림일기 렌더링

### 2. Main Backend: Spring Boot 3.4 (Java)
- **Role**: 서비스의 뼈대와 비즈니스 로직 제어
- **Key Feature**:
    - **User Management**: 보안 및 권한 관리 (JWT)
    - **Data Orchestration**: FastAPI와의 통신 및 PostgreSQL/Pinecone 데이터 무결성 보장

### 3. AI Service: FastAPI (Python)
- **Role**: 무거운 AI 모델 서빙 및 특화 연산 전담
- **Key Feature**:
    - **LLM Pipeline**: GPT-4o-mini를 이용한 47종 미세 감정 지표 추출 및 서사 생성
    - **Fine-tuned Diffusion**: **LoRA(Low-Rank Adaptation)** 기법을 통해 감정별 특화 화풍으로 학습된 SD3 모델 서빙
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
1. **Input**: 사용자가 감정 소스를 앱에 입력.
2. **Analysis**: Spring Boot를 거쳐 FastAPI에서 47종 감정 지표로 수치화.
3. **Synthesis**:
    - **Text**: 수치 기반의 위로 서사 생성.
    - **Image**: **Fine-tuned SD3**를 통해 감정이 투영된 화풍의 그림 생성.
4. **Storage**: 분석된 모든 감정 수치는 Pinecone에 저장되어 장기적인 심리 추적에 활용.