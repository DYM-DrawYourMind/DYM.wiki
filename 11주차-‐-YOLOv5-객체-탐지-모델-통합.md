## 11주차 - YOLOv5 객체 탐지 모델 통합

### 주요 작업 내용

#### 1. YOLOv5 환경 구축
- YOLOv5 공식 레포지토리 클론
```bash
  git clone https://github.com/ultralytics/yolov5
  pip install -r yolov5/requirements.txt
```
- PyTorch, torchvision 설치 및 GPU 설정 확인

#### 2. HTP 모델 학습 데이터 준비
- **House (집)** 그림 데이터셋 수집
- **Tree (나무)** 그림 데이터셋 수집
- **Person (사람)** 그림 데이터셋 수집
- 라벨링 도구를 사용한 바운딩 박스 어노테이션

#### 3. 모델 학습 및 가중치 저장
- 각 객체별 YOLOv5 모델 학습
- 학습된 가중치 파일 저장
```
  weights/
  ├── House_best.pt
  ├── Tree_best.pt
  └── Person_best.pt
```

#### 4. AI 서비스 로직 구현 (`ai_service.py`)
- YOLOv5 모델 로드 함수 작성
- 이미지 업로드 → 객체 탐지 → 결과 반환 파이프라인
- 탐지 결과 JSON 포맷 설계
```json
  {
    "house": {"detected": true, "confidence": 0.92, "bbox": [...]},
    "tree": {"detected": true, "confidence": 0.88, "bbox": [...]},
    "person": {"detected": false}
  }
```

### 기술적 도전과제
- YOLOv5 모델의 메모리 사용량 최적화
- 다중 모델 동시 로드 시 추론 속도 개선
- 바운딩 박스 좌표 정규화 및 시각화

### 학습 내용
- YOLOv5의 아키텍처 (CSPDarknet53 백본)
- Non-Maximum Suppression (NMS) 원리
- Confidence Threshold 및 IOU Threshold 튜닝

### 다음 주 계획
- OpenAI GPT API 연동
- 탐지 결과 기반 프롬프트 엔지니어링
- 심리 분석 텍스트 생성 로직 구현
