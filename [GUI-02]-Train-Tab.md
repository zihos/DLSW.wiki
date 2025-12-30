모델 학습 탭입니다.

- [Dataset Loading](#1-dataset-loading)
- [Training Parameters](#2-training-parameters)
- [Model Training & Monitoring](#3-model-training--monitoring)
- [Model Export]()

**Train Tab Overview**

|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/18bec278-b28f-4ac6-89c3-2c30e7c074ea" />|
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

- [1] 태스크: `Object Detection` / `Instance Segmentation` 선택.
#### Object Detection (객체 탐지)

<img width="360" height="462" alt="image" src="https://github.com/user-attachments/assets/48fb19a7-31f1-4637-9fdf-2e3e6f874d3a" />

- [2] `model`: 사용할 가중치 파일(예: `yolov8n.pt`). 사전학습/기존 체크포인트를 지정합니다.
- [3] `imgsz`: 학습 입력 해상도. 높을수록 성능↑, VRAM/시간 비용↑.
- [4] `epochs`: 전체 학습 반복 횟수. 데이터/자원에 맞게 조정.
- [5] `batch`: 배치 크기. VRAM에 맞춰 조정(너무 크면 Out of Memory Error 발생).
- [6] `workers`: 데이터 로더 쓰레드 수. 디스크 속도/CPU에 맞춰 설정.
- [7] `device`: GPU 인덱스 또는 `cpu`. 예: `0` 또는 `0,1`.
- [8] `name`: 결과 폴더 접두어(`~/DLSW/runs/detect/<name>*`).
- [9] 기타 설정들
    - `cache`: 이미지 캐싱 사용 여부(로딩 속도↑, 메모리 사용↑).
    - `augment`: 모델 측면에서의 기본 증강 사용 여부. 해제하면 원본 위주 학습.
    - `resume`: 이전 체크포인트에서 이어서 학습.

#### Instance Segmentation (객체 분할)

<img width="360" height="344" alt="image" src="https://github.com/user-attachments/assets/c4b2193f-5ea5-4060-856c-55250482d010" />

- [2] `model size`: 사전 정의된 모델 크기(n/s/m/l/x). 크기↑ → 성능↑, VRAM/시간 비용↑.
- [3] `imgsz`: 학습 입력 해상도. 마스크 품질에 영향, VRAM 고려.
- [4] `epochs`: 학습 반복 횟수.
- [5] `batch`: 배치 크기.
- [6] `device`: GPU 인덱스 또는 `cpu`.
- [7] `name`: 결과 폴더 접두어(`runs/segment/<name>*`).

> 설정 후 `Training Parameters` 패널에서 값을 다시 확인하고, 필요한 경우 데이터/모델 경로가 올바른지 점검합니다.

### 3. Model Training & Monitoring

* 파라미터 확인 후 `Train Start` 클릭.
* Augmentation 설정 다이얼로그에서 하이퍼파라미터 조정 (선택) 후 `OK` 클릭하여 모델 학습 시작.  
* 가운데 패널 `Progress`로 진행률, `Logs`로 에포크/손실/메트릭을 모니터링.
* 오른쪽 `Training Information`에서 현재/최고 mAP, seg loss, 에포크 정보를 확인.
* `Show Chart`로 손실·피트니스(mAP) 트렌드 그래프 확인.
* 필요 시 `Stop`으로 중단.

#### Object Detection

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c8f83a67-25d6-4de7-9a9b-bce36101dd45" />


#### Instance Segmentation

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2efdd2a8-3770-41ca-a239-5b176cfc6811" />





### 4. Model Export

#### Object Detection

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/d218a819-c6c4-4b65-a5ba-1e5c373efbab" />


#### Instance Segmentation

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/ca0cee5c-d6a7-4a64-a266-bd13bc5ea33c" />
