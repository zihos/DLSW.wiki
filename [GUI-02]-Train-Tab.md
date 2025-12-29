모델 학습 탭입니다.

- [Dataset Loading](#1-dataset-loading)
- [Training Parameters](#2-training-parameters)
- [Model Training & Monitoring](#3-model-training--monitoring)
- [Model Export]()

**Train Tab Overview**

|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b5ed8475-2e42-486d-b91e-2f651d0a07eb" />|
|:--|
|**왼쪽 패널**<br>1. `Load Dataset`: `data.yaml` 경로 입력/선택. <br>2. `Dataset Preview`: 클래스 목록/개수, 이미지 수, 클래스별 라벨 수 미리보기.<br>**가운데 패널**<br>3. `Progress`: 모델  학습 진행률 표시바, `Logs`: 학습 로그 출력(에포크/손실/메트릭).<br>**오른쪽 패널**<br>4. `Training Parameters`: 태스크 선택(Object Detection/Instance Segmentation), 모델·imgsz·epochs·batch·workers·device·name, cache/augment/resume 옵션 설정.<br>5. `Model Training`: Train Start / Stop 버튼. <br>6. `Training Information`: 현재/최고 에포크, 손실, mAP(피트니스), seg loss 표시. `Show Chart`: 진행 중/완료 후 손실·mAP 차트 팝업. <br>7. `Export Model`: 학습된 모델 내보내기|

### 1. Dataset Loading


<img width="1056" height="487" alt="image" src="https://github.com/user-attachments/assets/ef86cf02-7d8a-4d5a-969c-17c5ef919848" />

1. 라벨링이 완료된 프로젝트 준비(annotations.json, meta.json 포함).
2. `data.yaml` 생성 후 경로 확인.
3. 왼쪽 `Load Dataset`에서 `data.yaml` 경로 입력/선택 → Dataset Preview에서 클래스/이미지 통계를 확인합니다.
4. 필요 모델 가중치(예: YOLOv8)와 GPU 환경을 준비합니다.

<img width="346" height="322" alt="image" src="https://github.com/user-attachments/assets/42b16f55-ea50-495d-b11e-a38b024b0f7b" />

### 2. Training Parameters

<img width="360" height="344" alt="image" src="https://github.com/user-attachments/assets/c4b2193f-5ea5-4060-856c-55250482d010" />

- 태스크: Object Detection / Instance Segmentation 선택.
- Detection 설정: `model`(예: yolov8n.pt), `imgsz`, `epochs`, `batch`, `workers`, `device`, `name`, `cache`, `augment`, `resume`.
- Segmentation 설정: 모델 사이즈(n/s/m/l/x), `imgsz`, `epochs`, `batch`, `device`, `name`.
- 오른쪽 `Training Parameters` 패널에서 값 입력 후 확인합니다.

### 3. Model Training & Monitoring

### 4. Model Export



