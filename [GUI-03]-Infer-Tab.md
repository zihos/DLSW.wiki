Temp

#### Infer Tab Overview

모델 추론 탭입니다. 학습된 가중치(weight)를 선택한 뒤, 입력 이미지(또는 폴더)를 지정하여 **추론을 실행**하고, 결과를 **확인/필터링**한 후 **파일로 내보내기** `Export Results`까지 수행합니다.

- [Model Inference](#1-inference)
- [Results & Display](#2-results--display)
- [Export Results](#3-export-results)

**Infer Tab Overview**

|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4bff58a6-d36c-4b10-9192-16e7bcff9b20" />|
|:--|
|**왼쪽 패널**<br>1. `Model`: 추론에 사용할 가중치(weight) 파일 선택 및 task 확인(Object Detection / Instance Segmentation).<br>2. `Source`: 입력 데이터 모드 선택(예: Folder) 및 경로(path) 지정, 추론 대상 파일 목록 확인.<br>3. `Run Inference`: 선택한 모델과 입력 데이터로 추론 실행.<br><br>**가운데 패널**<br>4. `Preview`: 추론 결과 시각화(박스/라벨, 필요 시 마스크). 상단 네비게이션으로 파일 이동(예: 1/7).<br><br>**오른쪽 패널**<br>5. `Detections / Instances`: 예측 결과 테이블(ID, class, conf, 좌표 등) 확인.<br>6. `Display`: score(신뢰도 임계값) 등 표시 옵션 조정. 값 조정으로 결과 표시 기준을 빠르게 튜닝.<br>7. `Export Results`: 추론 결과 내보내기(예: `Export_json`, `Export_txt`, 필요 시 `export mask`).|


### 1. Inference

추론에 사용할 모델 가중치를 로드하고, 태스크를 설정합니다. 추론 할 소스 파일의 종류를 선택하고, 소스 파일을 업로드하여 추론 준비를 마칩니다. 마지막으로 `Run Inference`버튼을 클릭하여 소스 파일에 대한 모델 추론을 시작합니다.

1. **Load Model Weights:** Model 패널에서 `Browse` 버튼을 클릭하여 추론에 사용할 모델 가중치 (`weights`) 파일을 선택합니다. <br>일반적으로 Train Tab 에서 학습한 모델을 학습 결과가 저장된 디렉토리 (`.../weights/best.pt`)에서 찾아 업로드합니다. <br>
그 밖의 ONNX 포맷의 모델은 `*.onnx` 파일을, OpenVINO 포맷의 모델은 `openvino` 디렉토리를 찾아 경로로 입력합니다.

2. **Select Task:** 모델 가중치가 학습한 Task에 맞춰 `Object Detection` 혹은 `Instance Segmentation`으로 설정합니다.

3. **Set Source Type:** 추론을 진행할 소스파일의 모드를 설정합니다. `Current Image`, `Single Image`, `Folder` 중 선택합니다. 

    * `Current Image`: 현재 캔버스에 업로드되어있는 이미지에 대해서 추론을 진행합니다.
    * `Single Image`: 추론을 진행할 단일 이미지를 파일 탐색기에서 불러와 업로드하여 추론을 진행합니다.
    * `Folder`: 추론을 진행할 폴더 디렉토리를 파일 탐색기에서 열어 경로 내의 모든 이미지에 대하여 추론을 진행합니다.
4. **Browse Images**: `Browse` 버튼을 눌러 위에서 선택한 모드에 맞게 경로를 파일 탐색기에서 불러옵니다. 아래의 파일 리스트에 경로 내 선택한 모드에 맞는 이미지들을 불러와 리스트업 합니다. 

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/53ad8822-9b41-4437-bb95-136fabaec67c" />


<img width="360" height="437" alt="image" src="https://github.com/user-attachments/assets/bc8c5987-a6ba-41b6-9574-52638422edaa" />
