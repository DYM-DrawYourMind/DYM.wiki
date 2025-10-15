# HTP 객체 탐지 모델 학습 워크플로우
## 1. Data Acquisition ( 데이터 확보 )
 **데이터 소스 : 초기 모델 학습을 위해 오픈소스 스케치 데이터셋을 활용**
* 활용 데이터셋 : https://www.kaggle.com/datasets/wanghaohan/imagenetsketch   
## 2. Annotation ( 데이터 라벨링 )
수집한 이미지 데이터에 `house, tree, person` 클래스를 지정하여 저장
### 2-1) Roboflow 활용한 라벨링
1. https://roboflow.com/ 접속 후 프로젝트 생성      
2. 활용할 이미지 데이터셋  
3. `house, tree, person` 클래스 생성   
4. 바운딩 박스 작업 - 박스 그린 후 해당 클래스 지정    


<img width="300" height="700" alt="스크린샷 2025-10-13 시간: 15 38 16" src="https://github.com/user-attachments/assets/dc9f7257-aa38-4818-87f9-15b9784c8454" />
<img width="300" height="700" alt="스크린샷 2025-10-13 오후 3 55 11" src="https://github.com/user-attachments/assets/a75a0d68-adf2-4f03-8f4b-3ecd79a692a3" />
<img width="300" height="700" alt="스크린샷 2025-10-13 시간: 16 08 41" src="https://github.com/user-attachments/assets/037ad058-0a26-47ad-b1b8-511691691398" />

## 3. Model Training
### 3-1) 개발 환경 설정 및 라이브러리 설치
1. https://colab.google/ 접속 및 새 노트 생성       
2. `!pip install ultralytics` 라이브러리 설치
### 3-2) 데이터셋 다운로드
* Roboflow 에서 YOLOv8 포멧으로 복사한 코드 스니펫 활용        
```python
# roboflow에서 라벨링한 데이터셋 불러오기
!pip install roboflow

from roboflow import Roboflow
rf = Roboflow(api_key="t7p36tfhhCKxcXpMqGmQ")
project = rf.workspace("yolo-wemb4").project("my-first-project-dhdki")
version = project.version(2)
dataset = version.download("yolov8")
```    
* data.yaml 경로 확인 및 수정    
```python
import yaml

# data.yaml 파일의 실제 경로를 입력하세요.
yaml_path = 'Your-Dataset-Folder-Name/data.yaml' 

with open(yaml_path, 'r') as f:
    data = yaml.safe_load(f)

# 'path'를 현재 데이터셋의 절대 경로로 수정합니다.
data['path'] = '/content/Your-Dataset-Folder-Name'

# (선택) 만약 valid 세트가 없다면, train 세트를 valid로도 사용하도록 지정합니다.
if 'val' not in data or not data['val']:
    data['val'] = data['train']

with open(yaml_path, 'w') as f:
    yaml.dump(data, f)
```
### 3-3) YOLOv8 모델 학습
```python
from ultralytics import YOLO

# 사전 학습된 YOLOv8 모델 불러오기
model = YOLO('yolov8n.pt')

# 모델 학습 시작
results = model.train(
    data='Your-Dataset-Folder-Name/data.yaml',
    epochs=100,  # 학습 횟수 (Epoch)는 데이터 양에 따라 조절
    imgsz=640,
    name='htp_yolo_model_v1' # 결과가 저장될 폴더명
)
```
<img width="400" height="800" alt="스크린샷 2025-10-13 시간: 18 03 06" src="https://github.com/user-attachments/assets/5dd1991b-6256-476f-97c2-8b207500a7f7" />


## 4. 테스트 결과

### 집 아이콘

| houseT | houseT2 | houseT3 |
| :---: | :---: | :---: |
| ![houseT](https://github.com/user-attachments/assets/e9a352ee-9d27-4679-9f36-99ba1d0e4b13) | ![houseT2](https://github.com/user-attachments/assets/abebdbf1-aaf1-4431-bf95-38ed6b81853d) | ![houseT3](https://github.com/user-attachments/assets/57a0d9b8-0d4c-4031-8c15-f51218df0d8b) |

<br>

### 나무 아이콘

| treeT | treeT2 | treeT3 |
| :---: | :---: | :---: |
| ![treeT](https://github.com/user-attachments/assets/475672fc-38f6-45e2-868b-1a58c539b274) | ![treeT2](https://github.com/user-attachments/assets/0667c821-495e-40fb-897c-dd6044a20a75) | ![treeT3](https://github.com/user-attachments/assets/850bc3f4-2d30-4d57-82a3-4f618bde9c13) |

## 결과 및 문제점

프로젝트 진행 결과, 다음과 같은 두 가지 주요 문제점을 발견했습니다.

1.  **부정확한 바운딩 박스 (Inaccurate Bounding Box)**
    - 객체 탐지 시 생성되는 바운딩 박스가 실제 객체의 크기보다 훨씬 크게 설정됩니다.
    - 이로 인해 객체를 정확하게 포함하지 못하는 문제가 발생합니다.

2.  **클래스 오분류 (Class Misclassification)**
    - 유사한 두 개의 다른 이미지를 여전히 별개의 클래스로 잘못 인식하는 오류가 남아있습니다.


