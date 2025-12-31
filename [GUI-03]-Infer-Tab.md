Temp

#### Infer Tab Overview

모델 추론 탭입니다. 학습된 가중치(weight)를 선택한 뒤, 입력 이미지(또는 폴더)를 지정하여 **추론을 실행**하고, 결과를 **확인/필터링**한 후 **파일로 내보내기** `Export Results`까지 수행합니다.

- [Model Inference](#1-model-inference)
- [Results & Display](#2-results--display)
- [Export Results](#3-export-results)

**Infer Tab Overview**

|<img width="1000" alt="image" src="https://github.com/user-attachments/assets/4bff58a6-d36c-4b10-9192-16e7bcff9b20" />|
|:--|
|**왼쪽 패널**<br>1. `Model`: 추론에 사용할 가중치(weight) 파일 선택 및 task 확인(Object Detection / Instance Segmentation).<br>2. `Source`: 입력 데이터 모드 선택(예: Folder) 및 경로(path) 지정, 추론 대상 파일 목록 확인.<br>3. `Run Inference`: 선택한 모델과 입력 데이터로 추론 실행.<br><br>**가운데 패널**<br>4. `Preview`: 추론 결과 시각화(박스/라벨, 필요 시 마스크). 상단 네비게이션으로 파일 이동(예: 1/7).<br><br>**오른쪽 패널**<br>5. `Detections / Instances`: 예측 결과 테이블(ID, class, conf, 좌표 등) 확인.<br>6. `Display`: score(신뢰도 임계값) 등 표시 옵션 조정. 값 조정으로 결과 표시 기준을 빠르게 튜닝.<br>7. `Export Results`: 추론 결과 내보내기(예: `Export_json`, `Export_txt`, 필요 시 `export mask`).|



<img width="1007" height="613" alt="image" src="https://github.com/user-attachments/assets/a1afe218-e93d-44a7-b670-2f5b5b0e120a" />

<img width="360" height="437" alt="image" src="https://github.com/user-attachments/assets/bc8c5987-a6ba-41b6-9574-52638422edaa" />
