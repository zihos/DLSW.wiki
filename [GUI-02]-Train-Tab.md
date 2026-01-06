모델 학습 탭입니다.

- [Dataset Loading](#1-dataset-loading)
- [Training Parameters](#2-training-parameters)
- [Model Training & Monitoring](#3-model-training--monitoring)
- [Model Export](#4-training-results--model-export)

**Train Tab Overview**

|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/18bec278-b28f-4ac6-89c3-2c30e7c074ea" />|
|:--|
|**왼쪽 패널**<br>1. `Load Dataset`: `data.yaml` 경로 입력/선택. <br>2. `Dataset Preview`: 클래스 목록/개수, 이미지 수, 클래스별 라벨 수 미리보기.<br><br>**가운데 패널**<br>3. `Progress`: 모델  학습 진행률 표시바, `Logs`: 학습 로그 출력(에포크/손실/메트릭).<br><br>**오른쪽 패널**<br>4. `Training Parameters`: 태스크 선택(Object Detection/Instance Segmentation), Parameter 설정 (`model`, `imgsz`, `epochs`, `batch`, `workers`, `device`, `name`), 기타 옵션 설정 (cache / augment / resume). <br>5. `Model Training`: Train Start / Stop 버튼. <br>6. `Training Information`: 현재/최고 에포크, 손실, mAP(피트니스), seg loss 표시. `Show Chart`: 진행 중/완료 후 손실·mAP 차트 팝업. <br>7. `Export Model`: 학습된 모델 내보내기|

---

### 1. Dataset Loading

학습을 시작하기 전에, 라벨링이 완료된 프로젝트에서 생성된 `{dataset_name}.yaml` 파일이 존재해야합니다. 이 파일에는 이미지 경로, 클래스 목록 등 학습에 필요한 정보들이 포함되어있습니다.


1. 좌측 상단의 `Load Dataset` 영역에서 `data.yaml`파일의 경로를 입력하거나, `Browse` 버튼을 통해 파일을 선택할 수 있습니다.
2. 파일 탐색기가 열리면, 학습에 사용할 데이터셋 폴더로 이동한 뒤, `data.yaml` 파일을 선택합니다. 일반적으로 `~/DLSW/datasets/{dataset_name}/`에 존재합니다.
3. 우측 상단의 `Open` 버튼을 클릭하여 선택을 확정하고, yaml 파일을 읽어 데이터셋을 로드합니다. 데이터셋 로딩이 완료되면 우측의 이미지 처럼  `Dataset Preview` 패털에 데이터셋 요약 정보가 표시됩니다.

    * 클래스 목록 (Classes)
    * Train/Val/Test 이미지 개수 및 비율
    * 클래스 별 라벨 개수 (Labels / Class)


|<img height="300" alt="image" src="https://github.com/user-attachments/assets/ef86cf02-7d8a-4d5a-969c-17c5ef919848" />|<img height="300" alt="image" src="https://github.com/user-attachments/assets/42b16f55-ea50-495d-b11e-a38b024b0f7b" />|
|:--|--:|

> **Dataset Preiview**가 비어있거나 로딩에 실패하는 경우, 아래 항목을 먼저 확인하세요. 
> - `data.yaml` 에 지정된 `train/val/test` 경로가 실제 폴더 구조와 일치하는 지
> - `images/` 및 `labels/` 폴더가 존재하는지
> - 클래스 수 (`nc`) 와 클래스 이름 목록 (`names`)이 올바른지

---

### 2. Training Parameters

학습(Training)을 시작하기 전에 **Training Parameters**를 설정해야 합니다. 

이 값들은 모델이 어떤 작업(Object Detection / Instance Segmentation)을 어떤 조건으로 학습할지 결정하며, 결과적으로 **학습 시간, GPU 메모리 사용량, 성능**에 직접적인 영향을 줍니다.

즉, **Training Parameters**는 “이번 학습 실험의 설정값”으로, 동일한 데이터라도 설정에 따라 결과가 달라질 수 있으므로 학습 실행 전 반드시 확인하는 단계입니다.

이 설정값들은 학습시 `args.yaml` 파일로 결과 폴더에 저장됩니다.

#### Object Detection (객체 탐지)

||<img width="260" alt="image" src="https://github.com/user-attachments/assets/48fb19a7-31f1-4637-9fdf-2e3e6f874d3a" />|
|:--:|:--|
|[1]| 태스크: `Object Detection`|
|[2]|`model`: 사용할 가중치 파일(예: `yolov8n.pt`). 사전학습/기존 체크포인트를 지정합니다.|
|[3]|`imgsz`: 학습 입력 해상도. 높을수록 성능↑, VRAM/시간 비용↑.|
|[4]|`epochs`: 전체 학습 반복 횟수. 데이터/자원에 맞게 조정.|
|[5]|`batch`: 배치 크기. VRAM에 맞춰 조정(너무 크면 Out of Memory Error 발생).|
|[6]|`workers`: 데이터 로더 쓰레드 수. 디스크 속도/CPU에 맞춰 설정.|
|[7]|`device`: GPU 인덱스 또는 `cpu`. 예: `0` 또는 `0,1`.|
|[8]|`name`: 결과 폴더 접두어(`~/DLSW/runs/detect/<name>*`).|
|[9]| 기타 설정들 <br> `cache`: 이미지 캐싱 사용 여부(로딩 속도↑, 메모리 사용↑). <br>`augment`: 모델 측면에서의 기본 증강 사용 여부. 해제시 증강 없이 학습. <br>`resume`: 이전 체크포인트에서 이어서 학습.|

#### Instance Segmentation (객체 분할)

||<img width="260" alt="image" src="https://github.com/user-attachments/assets/c4b2193f-5ea5-4060-856c-55250482d010" />|
|:--:|:--|
|[1]| 태스크: `Instance Segmentation`|
|[2]|`model size`: 사전 정의된 모델 크기 `n/s/m/l/x`. 크기↑ → 성능↑, VRAM/시간 비용↑.|
|[3]|`imgsz`: 학습 입력 해상도. 마스크 품질에 영향, VRAM 고려.|
|[4]|`epochs`: 전체 학습 반복 횟수. 데이터/자원에 맞게 조정.|
|[5]|`batch`: 배치 크기. VRAM에 맞춰 조정(너무 크면 Out of Memory Error 발생).|
|[6]|`device`: GPU 인덱스 또는 `cpu`. 예: `0` 또는 `0,1`.|
|[7]|`name`: 결과 폴더 접두어(`~/DLSW/runs/detect/<name>*`).|

> 설정 후 `Training Parameters` 패널에서 값을 다시 확인하고, 필요한 경우 데이터/모델 경로가 올바른지 점검합니다.

---

### 3. Model Training & Monitoring

#### Model Training
* 파라미터 확인 후 `Train Start` 클릭.
* Augmentation 설정 다이얼로그에서 하이퍼파라미터 조정 (선택) 후 `OK` 클릭하여 모델 학습 시작.  
* 가운데 패널 `Progress`로 진행률, `Logs`로 에포크/손실/메트릭을 모니터링.
* 오른쪽 `Training Information`에서 현재/최고 mAP, seg loss, 에포크 정보를 확인.
* `Show Chart`로 손실·피트니스(mAP) 트렌드 그래프 확인.
* 필요 시 `Stop`으로 중단.

#### Model Monitoring

1. **Progress bar** 모델 학습의 전체 진행 상황을 시각적으로 확인할 수 있는 영역으로, 학습이 시작되면 설정된 전체 에폭 대비 현재 학습 진행률이 실시간으로 표시됩니다.
2. **Training Log Window** 모델이 학습을 수행하는 동안의 상세 로그가 출력되는 영역으로, 각 에폭마다 GPU 메모리 사용량, loss 값, precision, recall, mAP 등 주요 학습 지표가 순차적으로 기록되어 학습 상태를 실시간으로 모니터링 할 수 있습니다. <br> 이 로그는 결과 폴더에 `results.csv` 로 저장됩니다.
3. **Training Information Panel** 현재 모델 학습 상태를 요약하여 보여주는 영역입니다.
   * 현재 에폭(Current epoch)
   * 현재 loss 및 segmentation/detection loss
   * 현재 mAP(fitness) 값
   * 최적 성능을 기록한 에폭(Best epoch)과 해당 시점의 mAP

   `Show Chart` 버튼을 클릭하면, 학습 과정 전반에 걸친 **Training Loss**와 **mAP 변화 추이**를 그래프로 확인할 수 있습니다.
   일반적으로 학습이 정상적으로 진행되는 경우, **에폭이 증가함에 따라 loss는 감소하고 mAP는 점진적으로 증가**하는 경향을 보입니다.


|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c8f83a67-25d6-4de7-9a9b-bce36101dd45" />|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2efdd2a8-3770-41ca-a239-5b176cfc6811" />|
|:--:|:--:|
|**Object Detection**|**Instance Segmentation**|

---

### 4. Training Results & Model Export

학습이 완료되면, 학습 과정에서 생성된 모델 가중치 및 각종 결과 리포트가 `runs/` 하위 폴더에 자동으로 저장됩니다.
로깅 창에는 학습 결과(모델 파일)의 저장 경로가 함께 출력되며, 일반적으로 다음 두 모델 파일이 생성됩니다.

* `best.pt`: 학습 과정 중 **최고 성능(mAP)** 을 기록한 모델
* `last.pt`: **마지막 에폭** 기준으로 저장된 모델

또한 학습 성능 추이 그래프, 혼동 행렬(confusion matrix), 배치 시각화 이미지 등 학습 결과 분석에 필요한 산출물이 함께 저장됩니다.

#### 결과 저장 폴더 구조 및 주요 산출물
```text
DLSW/
├── dl_software/
├── projects/
└── runs/
    └── {task}/
        └── {run_name}/
            ├── weights/
            │   ├── best.pt
            │   └── last.pt
            ├── args.yaml
            ├── results.csv
            ├── results.png
            ├── confusion_matrix.png
            ├── confusion_matrix_normalized.png
            ├── labels.jpg
            ├── BoxF1_curve.png
            ├── BoxP_curve.png
            ├── BoxPR_curve.png
            ├── BoxR_curve.png
            ├── train_batch0.jpg
            ├── train_batch1.jpg
            ├── train_batch2.jpg
            ├── ...
            ├── val_batch0_labels.jpg
            └── val_batch0_pred.jpg
```

* `{task}`: 학습 작업 유형 (예: `detect`, `segment` 등)
* `{run_name}`: 사용자가 지정한 실행(run) 이름 또는 자동 생성된 run 폴더명 (예: `detect_run`, `train_run14` 등)

**주요 산출물**

* **`weights/`**

  * `best.pt`: 학습 과정 중 최고 성능을 기록한 모델(일반적으로 배포/추론에 권장)
  * `last.pt`: 학습이 종료된 마지막 에폭 기준 모델(추가 학습 재개 등에 활용)
* **`args.yaml`**: 학습에 사용된 하이퍼파라미터 및 설정 정보
* **`results.csv`**: 에폭별 학습/검증 지표 기록(예: loss, precision, recall, mAP 등)
* **`results.png`**: 학습 과정에서의 Loss 및 mAP 변화 추이 그래프
* **`confusion_matrix.png` / `confusion_matrix_normalized.png`**: 클래스별 혼동 행렬(정규화 포함)
* **`Box*_curve.png`**: Precision/Recall/F1 등 성능 곡선(Detection에서 주로 사용)
* **`train_batch*.jpg`**: 학습 배치 시각화 이미지(라벨/증강 적용 상태 확인)
* **`val_batch*_labels.jpg` / `val_batch*_pred.jpg`**: 검증 데이터의 Ground Truth와 예측 결과 비교 이미지

> 참고: 생성되는 결과 파일의 종류는 작업 유형(`{task}`) 및 모델 설정에 따라 일부 달라질 수 있습니다.

#### 모델 Export

`Export Model` 버튼을 클릭하면 학습된 모델을 ONNX (`*.onnx`), OpenVINO 등 다양한 포맷으로 변환하여 내보낼 수 있습니다.
이를 통해 배포 환경 또는 외부 애플리케이션에서 모델을 활용할 수 있습니다.

1. 학습 완료된 모델 가중치 파일의 저장 경로를 로깅 창에 출력
2. 모델을 다양한 포맷으로 변환하여 지정된 경로로 내보내기

|<img width="650" alt="image" src="https://github.com/user-attachments/assets/d218a819-c6c4-4b65-a5ba-1e5c373efbab" />|<img width="650" alt="image" src="https://github.com/user-attachments/assets/ca0cee5c-d6a7-4a64-a266-bd13bc5ea33c" />|
|:--:|:--:|
|**Objective Detection**|**Instance Segmentation**|

---

Next Step: [모델 추론하기]([GUI-03]-Infer-Tab)