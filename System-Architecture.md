# System Architecture: 감정서가 (Project_Mood)

본 서비스는 인프라 비용 최적화와 AI 연산 효율성을 극대화하기 위해 Docker 기반의 컨테이너 아키텍처와 Hybrid Cloud(AWS + On-Premise) 구조를 채택했습니다.

---

## Architecture Overview
단순한 API 호출을 넘어, 사용자의 5W 데이터를 정밀 분석하고 이를 멀티모달 (Text-to-Image) 리워드로 변환하는 Emotion Data Pipeline 구축을 목표로 합니다.

### 1. Frontend: Android Native (Kotlin)
- **Role**: 사용자 접점 제공 및 실시간 감정 피드백 렌더링
- **Key Feature**:
    - **5W Structured Input**: 누가, 언제, 어디서, 무엇을, 왜 (5W) 기반의 체계적 감정 기록 UI
    - **Visual Archive**: AI 생성 그림일기를 서가 (Bookcase) 형태로 보관 및 조회
    - **Local Caching**: 이미지 로딩 속도 최적화를 위한 썸네일 캐싱 로직

### 2. Main API Server (System Core): FastAPI (Python)
- **Role**: 서비스 비즈니스 로직 제어 및 AI-DB 오케스트레이션
- **Key Feature**:
    - **Unified API Endpoint**: 모바일 앱과의 RESTful 통신 전담 (UTF-8 표준 적용)
    - **AI Model Orchestration**: KoBERT, LLaMA-3, SD3 모델에 최적화된 데이터 가공 및 요청 전달
    - **Asynchronous Task**: 무거운 AI 연산의 비동기 처리를 통한 응답성 확보

### 3. AI Service: AWS Infrastructure
- **Role**: 고성능 GPU (AWS EC2 G6)를 활용한 딥러닝 모델 서빙
- **Key Feature**:
    - **Sentiment Analysis**: KoBERT를 이용한 문장 내 34종 미세 감정 지표 추출
    - **Narrative Generation**: LLaMA-3를 활용하여 5W 데이터를 서사적인 일기 문장으로 변환
    - **Fine-tuned Diffusion**: 감정별 컬러 매핑 데이터가 반영된 SD3(LoRA) 기반 맞춤형 그림 생성

---

## Data Storage (On-Premise)
외부 유료 서비스 대신 학교 서버실 인프라를 활용하여 보안성을 강화하고 유지 비용을 절감했습니다.

| 종류 | 기술 | 저장 데이터 |
| :--- | :--- | :--- |
| **RDB & Vector DB** | PostgreSQL 16 (pgvector) | 사용자 프로필, 일기 텍스트, 768차원 감정 벡터 데이터 |
| **Object Storage** | MinIO (On-Premise) | 생성된 그림일기 원본 이미지 및 썸네일(축소) 파일 |

---

## Emotion Data Flow
1. **Input**: 사용자가 5W 데이터를 앱에 입력하면 Main API Server로 전송
2. **Analysis**: 서버가 AI 모델에 데이터를 전달, KoBERT가 34종 감정을 분류하고 LLaMA가 일기 서사 생성
3. **Synthesis**: 분석된 감정 수치와 컬러 매핑 데이터를 SD3에 전달하여 맞춤형 그림 생성
4. **Optimization**: 생성된 이미지는 시스템 내부 모듈을 거쳐 썸네일 (그림 축소)화됨
5. **Storage**: 최종 일기 텍스트, 그림 저장 경로(Path), 감정 벡터를 PostgreSQL (pgvector)에 통합 저장
6. **Delivery**: 사용자 앱에 분석 리포트 (일별/월별 통계)와 완성된 그림일기 결과값 반환