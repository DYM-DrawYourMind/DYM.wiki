## 12주차 - OpenAI API 연동 및 심리 분석 로직 개발

### 주요 작업 내용

#### 1. OpenAI API 설정
- OpenAI API 키 발급 및 환경 변수 설정
```env
  OPENAI_API_KEY=sk-여기에_당신의_키를_입력하세요
```
- OpenAI Python 클라이언트 라이브러리 통합

#### 2. 프롬프트 엔지니어링
- HTP 심리 분석 이론 기반 프롬프트 설계
  - 집(House): 가정환경, 안정감
  - 나무(Tree): 성장, 생명력
  - 사람(Person): 자아상, 대인관계
  
- 탐지 결과를 자연어로 변환하는 로직 작성
```python
  # 예시
  if house_detected:
      prompt += "집이 화면 중앙에 크게 그려져 있으며, 창문이 많아 개방적인 성향을 보입니다."
```

#### 3. GPT 응답 생성 및 후처리
- `ai_service.py`에 LLM 호출 함수 추가
- JSON 형식의 분석 결과 파싱
- 최종 사용자 피드백 텍스트 생성

#### 4. 전체 파이프라인 통합
```
사용자 그림 업로드
    ↓
YOLOv5 객체 탐지
    ↓
탐지 결과 → GPT 프롬프트
    ↓
심리 분석 텍스트 생성
    ↓
DB 저장 및 사용자 응답
```

### 기술적 도전과제
- GPT API 응답 시간 최적화 (비동기 처리 고려)
- 토큰 사용량 제한 대응 (max_tokens 설정)
- 부적절한 콘텐츠 필터링

### 학습 내용
- GPT-4/GPT-3.5-turbo의 차이점
- Temperature 파라미터를 통한 창의성 조절
- System message vs User message 역할 분리

### 다음 주 계획
- FastAPI 엔드포인트 완성
- 이미지 업로드 및 분석 API 테스트
- Swagger UI를 통한 API 문서화
