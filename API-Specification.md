# [Technical] API 명세서 (API Specification)

본 문서는 Main API Server(FastAPI)와 Android 클라이언트 간의 통신 규격을 정의합니다. 모든 통신은 JSON 형식을 사용하며, 인코딩은 UTF-8을 원칙으로 합니다.

---

## 1. 기본 정보 (Base Information)
- **Base URL**: `http://[Server_IP]:8000`
- **Protocol**: HTTP/1.1
- **Content-Type**: `application/json; charset=utf-8`

---

## 2. 공통 응답 형식 (Common Response Format)
성공 또는 실패 시 서버에서 반환하는 공통 구조입니다.
```json
{
  "status": "success | error",
  "data": {},
  "message": "상세 메시지"
}