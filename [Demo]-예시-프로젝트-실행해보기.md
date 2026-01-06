## Demo List

[Object Detection Demo](#object-detection-demo)

[Instance Segmentation Demo](#instance-segmentation-demo)

## Object Detection Demo
### 1. Upload Images

1. 새로운 프로젝트를 생성합니다.
2. `~/DLSW/quickstart_images.zip` 압축을 풀어 테스트용 이미지를 준비합니다.
3. `import images`를 통해 `quickstart_images`의 모든 이미지를 업로드합니다.
4. 아래의 캡쳐 이미지처럼 이미지들이 작업줄에 로드되면 `Upload Images` 완료입니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/621b6871-bee2-438b-a5ca-d68e7161abb3" />

### 2. Label Data

1. 오른쪽 `Classes` 패널에서 라벨링 할 클래스들을 추가합니다.
2. 중앙 캔버스의 오른쪽 툴 박스에서 `Rectangle` 모드를 선택하여 바운딩 박스 라벨링을 준비합니다.
3. 오른쪽 `Classes` 패널에서 라벨링 할 클래스를 선택한 후, 이미지의 객체 위에 마우스 드래그를 통해 바운딩 박스를 그립니다.
4. 클래스를 변경하는 경우에는 오른쪽 `Classes` 패널에서 변경하고자 하는 클래스를 선택 한 후, 3번을 반복합니다.

    * 클래스를 잘못 라벨링 한 경우에는 오른쪽 툴 박스에서 `Select` 모드를 선택한 후, 라벨링을 변경하고자 하는 바운딩 박스를 선택한 후 오른쪽 `Classes` 패널에서 변경하고자 하는 클래스를 선택하여 라벨링을 변경합니다.
    * 바운딩 박스를 잘 못 그린 경우 `Select` 모드에서 수정하고자 하는 바운딩 박스를 선택한 후, 각 포인트를 마우스 드래그를 통해 사이즈를 수정하거나, 위치를 드래그하여 옮길 수 있습니다.
    * 바운딩 박스를 삭제하고자 하는 경우는 `Select` 모드에서 바운딩 박스를 선택하고 `Delete`를 눌러 삭제합니다.

5. 아래의 캡쳐 이미지처럼 모든 이미지들이 라벨링 될 때까지 라벨링을 진행합니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/8393aadb-8f70-460d-820c-4bac58b2f051" />

### 3. Export New Dataset

1. 이미지가 모두 라벨링이 완료된 경우 왼쪽 `Workflow` 패널의 `New Dataset Export`를 통해 데이터셋을 생성합니다.

    > 왼쪽 작업 이미지 리스트에 라벨링이 완료되지 않은 이미지가 있어도, 데이터셋 내보내기(New Dataset Export) 시 해당 이미지가 데이터셋 폴더로 그대로 복사되며, 동시에 빈 라벨 파일(라벨 정보 없는 빈 파일) 이 생성되어 데이터셋에 포함됩니다. <br>
    > 따라서 라벨링되지 않은 이미지를 데이터셋에 포함하지 않으려면, 내보내기 전에 작업줄에서 해당 이미지들을 선택한 뒤 삭제해야 합니다.

2. 새로 생성할 데이터셋의 이름과 태스크를 설정해줍니다. 바운딩 박스를 라벨링은 `Detect (bbox)`을 선택합니다.
3. `Train`, `Validation`, `Test` 셋의 비율을 슬라이드 바를 조정하여 설정합니다.
4. 데이터 증강 적용 여부를 선택합니다.
    * 데이터셋 증강을 선택한 경우, 증강할 양을 설정하고 (권장:2배 혹은 3배) 학습하고자 하는 데이터의 특성에 따라 `Augmentation Details`에서 적용할 증강을 세부 조정합니다.
5. 데이터셋 증강 설정까지 마친 경우, `OK`를 눌러 새로운 데이터셋을 지정한 경로에 내보냅니다.
6. 아래의 캡쳐 이미지처럼 데이터셋의 저장 경로가 출력되면 데이터셋 생성 완료입니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/65fd9033-88e5-45f4-99a4-79d52971e856" />
    

### 4. Train Model

1. 생성한 데이터셋의 경로에서 `*.yaml` 파일을 찾아 왼쪽 **Load Dataset** 패널의 `data.yaml` 항목에 경로를 업로드합니다. 
2. 데이터셋 로드가 성공적으로 진행되었는지 **Dataset Preview** 패널에서 `Classes`, `Images`, `Labels/Class` 항목을 체크합니다.
3. 데이터셋이 성공적으로 로드된 것을 확인하면 오른쪽 **Training Parameters**에서 `Task`를 **Object Detection으**로 설정합니다.
4. `model` 항목에 학습에 사용할 모델을 입력합니다. 모델 종류와 모델 사이즈를 입력하면 오프라인에 다운 받은 모델 checkpoint (`*.pt` 파일)이 없더라도 학습 시 자동 다운로드가 진행됩니다. (e.g., `yolov8m.pt`, `yolov10m.pt`, `yolo11m.pt`)
   > [ultralytics.com](https://docs.ultralytics.com/ko/models/yolo11/#usage-examples) 에서 모델 종류와 모델 사이즈를 체크한 후 사용하고자 하는 모델의 종류를 입력합니다. <br>
   > vram 24GB 이하인 경우는 m size 모델 이상의 모델을 사용하는 경우 out of memory (OOM) error가 발생할 가능성이 높습니다.

5. 학습을 진행할 `epoch` (몇 번 학습을 반복 할 것인지)을 설정하고, `batch size` (한 번에 몇개의 이미지를 처리할 것인지)를 설정합니다.
6. `device`에 gpu 번호를 입력합니다. gpu가 한 개인 경우는 `0`, 여러개인 경우 `nvidia-smi`를 통해 사용할 gpu의 번호를 확인하고 `콤마(,)`로 구분하여 gpu 번호를 입력합니다.
7. 학습시 model 측면에서의 augment를 적용하는 경우는 `augment`에 체크표시를 하고, 아닌 경우는 체크박스를 해제합니다.
8. 학습 파라미터 설정이 완료된 경우 **Model Training** 에서 `Train Start`를 눌러 모델 학습을 시작합니다.
    > augment 체크박스가 되어있는 경우 augment details에서 값을 설정하고 `OK`를 눌러 학습을 시작합니다.
9. 아래의 캡쳐 이미지처럼 **Progress**에 학습 진행률이 표시되면서 Training log가 뜨면 학습이 정상적으로 시작된 것을 의미하며,  **Training Information** 패널의 `Show Chart`를 통해 학습 그래프를 시각화할 수 있습니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/d6fe58f9-4c08-4311-b388-49db53291bfe" />

### 5. Export Model (Optional)

> 자동 저장된 경로의 `pt`파일을 사용하여 추론할 경우에는 건너뛰어도 됩니다.

1. 모델 학습이 완료되면 모델은 자동으로 `~/DLSW/runs/detect/<train_name>/weights/`에 `best.pt`와 `last.pt`로 저장됩니다. 
2. 이 모델을 `Export Model`을 통해 다른 경로에 다른 이름으로 내보낼 수 있습니다. 
    * `Source`: `best.pt` 혹은 `last.pt` 선택
    * `Format`: `Copy as .pt`
    * `Output`: 저장할 경로와 저장할 pt파일 이름 입력
3. 이 모델을 `Export Model`을 통해 아래의 리스트된 다른 형식으로 내보낼 수 있습니다.
    * onnx
    * openvino
4. 아래의 캡쳐이미지처럼 원하는 형식과 Output 경로를 설정하고 `OK`하면 해당 형식으로 모델이 저장됩니다. 

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/e3b2d2e5-c36d-4f99-a158-6820353e981d" />

### 6. Run Inference

1. 앞서 저장된 모델을 **Model** 패널의 `weights`에 업로드합니다.
2. `task`는 Object Detection을 선택합니다.
3. **Source** 패널에서는 학습한 모델을 사용하여 테스트할 이미지를 업로드합니다. `mode`에서 Folder 를 선택해 `path`에서 학습에 사용하지 않은 Test 셋에 있는 이미지들을 모두 불러옵니다.
4. `Run Inference`로 **Source**에 리스트업 되어있는 모든 이미지들에 대한 모델 추론을 진행합니다.
5. 아래의 캡처 이미지처럼 오른쪽 **Detections/Instances** 패널에 추론 결과들이 리스트업되고, 중앙 캔버스 영역에 추론 결과가 이미지에 오버레이 되어 나타나면 추론 완료입니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/237b24a6-f32b-47f0-a363-082fa7300daa" />

### 7. Export Results

1. 앞서 모델이 추론한 결과를 내보낼 수 있습니다.
2. **Export Results**에서 결과를 내보낼 형식을 선택합니다.
3. `Export as json`을 선택한 경우 결과를 내보낼 폴더를 설정하면 `~/DLSW/inference_results/detect/<name>/<file_name>.json`으로 저장됩니다. (txt 파일로 내보내는 경우도 동일)
4. 아래의 캡쳐 이미지처럼 각 이미지에 대한 객체 탐지 (Object Detection) 결과가 지정된 경로에 저장됩니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/78a0e7d8-9337-4412-98a0-f5910a68ce11" />



**🎉 객체 탐지 (Object Detection)를 완료하였습니다. 🎉**

---

## Instance Segmentation Demo

### 1. Upload Images

1. 새로운 프로젝트를 생성합니다.
2. `~/DLSW/quickstart_images.zip` 압축을 풀어 테스트용 이미지를 준비합니다.
3. `import images`를 통해 `quickstart_images`의 모든 이미지를 업로드합니다.
4. 아래의 캡쳐 이미지처럼 이미지들이 작업줄에 로드되면 `Upload Images` 완료입니다.

    <img width="1000" alt="image" src="https://github.com/user-attachments/assets/621b6871-bee2-438b-a5ca-d68e7161abb3" />

### 2. Label Data

1. 오른쪽 `Classes` 패널에서 라벨링 할 클래스들을 추가합니다.
2. 중앙 캔버스의 오른쪽 툴 박스에서 `Polygon` 모드를 선택하여 폴리곤 마스크 라벨링을 준비합니다.
3. 오른쪽 `Classes` 패널에서 라벨링 할 클래스를 선택한 후, 이미지의 객체 위에 마우스 클릭을 통해 폴리곤 마스크를 그립니다. 마스크 생성을 종료하려면 `Enter`를 누르면 도형이 닫히며 마스크 생성이 완료됩니다. 
    * 오른쪽 툴 박스에서 `Smart Polygon`을 선택해서 SAM 모델을 활용해 자동으로 폴리곤 마스크 라벨링을 진행할 수 있습니다.
4. 클래스를 변경하는 경우에는 오른쪽 `Classes` 패널에서 변경하고자 하는 클래스를 선택 한 후, 3번을 반복합니다.

    * 클래스를 잘못 라벨링 한 경우에는 오른쪽 툴 박스에서 `Select` 모드를 선택한 후, 라벨링을 변경하고자 하는 폴리곤 마스크를 선택한 후 오른쪽 `Classes` 패널에서 변경하고자 하는 클래스를 선택하여 라벨링을 변경합니다.
    * 폴리곤 마스크를 잘 못 그린 경우 `Select` 모드에서 수정하고자 하는 폴리곤 마스크를 선택한 후, 각 포인트들을 마우스 드래그를 통해 포인트의 위치를 수정하거나, 위치를 드래그하여 옮길 수 있습니다.
    * 폴리곤 마스크를 선택하여 회전 핸들을 사용해서 마스크를 회전할 수 있습니다.
    * 마우스 우클릭을 통해 `point insert`, `delet point`, `duplicate`, `flip`을 적용할 수 있습니다.
    * 폴리곤 마스크를 삭제하고자 하는 경우는 `Select` 모드에서 폴리곤 마스크를 선택하고 `Delete`를 눌러 삭제합니다.

5. 아래의 캡쳐 이미지처럼 모든 이미지들이 라벨링 될 때까지 라벨링을 진행합니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/ea4456ae-785e-4d8f-b1a3-fcad19de2162" />

### 3. Export New Dataset

1. 이미지가 모두 라벨링이 완료된 경우 왼쪽 `Workflow` 패널의 `New Dataset Export`를 통해 데이터셋을 생성합니다.

    > 왼쪽 작업 이미지 리스트에 라벨링이 완료되지 않은 이미지가 있어도, 데이터셋 내보내기(New Dataset Export) 시 해당 이미지가 데이터셋 폴더로 그대로 복사되며, 동시에 빈 라벨 파일(라벨 정보 없는 빈 파일) 이 생성되어 데이터셋에 포함됩니다. <br>
    > 따라서 라벨링되지 않은 이미지를 데이터셋에 포함하지 않으려면, 내보내기 전에 작업줄에서 해당 이미지들을 선택한 뒤 삭제해야 합니다.

2. 새로 생성할 데이터셋의 이름과 태스크를 설정해줍니다. 폴리곤 마스크 라벨링은 `Segment (polygon)`을 선택합니다.
3. `Train`, `Validation`, `Test` 셋의 비율을 슬라이드 바를 조정하여 설정합니다.
4. 데이터 증강 적용 여부를 선택합니다.
    * 데이터셋 증강을 선택한 경우, 증강할 양을 설정하고 (권장:2배 혹은 3배) 학습하고자 하는 데이터의 특성에 따라 `Augmentation Details`에서 적용할 증강을 세부 조정합니다.
5. 데이터셋 증강 설정까지 마친 경우, `OK`를 눌러 새로운 데이터셋을 지정한 경로에 내보냅니다.
6. 아래의 캡쳐 이미지처럼 데이터셋의 저장 경로가 출력되면 데이터셋 생성 완료입니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/1e716d40-aa83-49aa-804b-614a320bd7f7" />

### 4. Train Model

1. 생성한 데이터셋의 경로에서 `*.yaml` 파일을 찾아 왼쪽 **Load Dataset** 패널의 `data.yaml` 항목에 경로를 업로드합니다. 
2. 데이터셋 로드가 성공적으로 진행되었는지 **Dataset Preview** 패널에서 `Classes`, `Images`, `Labels/Class` 항목을 체크합니다.
3. 데이터셋이 성공적으로 로드된 것을 확인하면 오른쪽 **Training Parameters**에서 `Task`를 **Instance Segmentation**으로 설정합니다.
4. `model_size` 항목에 학습에 사용할 모델의 사이즈를 입력합니다. `n/s/m/l/xl` 모델 사이즈를 입력하면 오프라인에 다운 받은 모델 checkpoint (`*.pt` 파일)이 없더라도 학습 시 자동 다운로드가 진행됩니다. 

   > vram 24GB 이하인 경우는 m size 보다 큰 모델을 사용하는 경우 out of memory (OOM) error가 발생할 가능성이 높습니다.

5. 학습을 진행할 `epoch` (몇 번 학습을 반복 할 것인지)을 설정하고, `batch size` (한 번에 몇개의 이미지를 처리할 것인지)를 설정합니다.

    > `batch size`가 너무 큰 경우 OOM error가 발생할 가능성이 높습니다. OOM error가 발생하는 경우 모델 사이즈와 배치 사이즈를 적절히 조정하면 해결 가능합니다.

6. `device`에 gpu 번호를 입력합니다. gpu가 한 개인 경우는 `0`, 여러개인 경우 `nvidia-smi`를 통해 사용할 gpu의 번호를 확인하고 `콤마(,)`로 구분하여 gpu 번호를 입력합니다.
7. 학습 파라미터 설정이 완료된 경우 **Model Training** 에서 `Train Start`를 눌러 모델 학습을 시작합니다.
8. 아래의 캡쳐 이미지처럼 **Progress**에 학습 진행률이 표시되면서 Training log가 뜨면 학습이 정상적으로 시작된 것을 의미하며,  **Training Information** 패널의 `Show Chart`를 통해 학습 그래프를 시각화할 수 있습니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/b3a136a8-e0a4-4a57-8545-c9e286bce955" />

### 5. Run Inference

1. 앞서 저장된 모델을 **Model** 패널의 `weights`에 업로드합니다.
2. `task`는 Instance Segmentation을 선택합니다.
3. **Source** 패널에서는 학습한 모델을 사용하여 테스트할 이미지를 업로드합니다. `mode`에서 Folder 를 선택해 `path`에서 학습에 사용하지 않은 Test 셋에 있는 이미지들을 모두 불러옵니다.
4. `Run Inference`로 **Source**에 리스트업 되어있는 모든 이미지들에 대한 모델 추론을 진행합니다.
5. 아래의 캡처 이미지처럼 오른쪽 **Detections/Instances** 패널에 추론 결과들이 리스트업되고, 중앙 캔버스 영역에 추론 결과가 이미지에 오버레이 되어 나타나면 추론 완료입니다.

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/60376bd1-9edc-4ce5-9522-c6ff4ee867be" />

### 6. Export Model

1. 앞서 모델이 추론한 결과를 내보낼 수 있습니다.
2. **Export Results**에서 결과를 내보낼 형식을 선택합니다.
3. `Export masks`을 선택한 경우 `Class-wise` 혹은 `Instance-wise`를 선택합니다.
4. 결과를 내보낼 폴더를 설정하면 `~/DLSW/inference_results/segment/<name>/<file_name>/*.png`으로 마스크 이미지가 저장됩니다. (json, txt 파일로 내보내는 경우는 Object Detection 태스크와 동일)
5. 아래의 캡쳐 이미지처럼 각 이미지에 대한 객체 분할 (Instance Segmentation) 결과가 지정된 경로에 클래스 별로 저장됩니다. (`Class-wise` 선택한 경우)

    <img width="800" alt="image" src="https://github.com/user-attachments/assets/f4503650-6fc2-4b38-99e0-695af3e16dec" />



**🎉 객체 분할 (Instance Segmentation)을 완료하였습니다. 🎉**
