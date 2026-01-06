[Object Detection](#object-detection-demo)

[Instance Segmentation]()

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

<img width="1401" height="980" alt="image" src="https://github.com/user-attachments/assets/65fd9033-88e5-45f4-99a4-79d52971e856" />

### 4. Train Model

<img width="1392" height="933" alt="image" src="https://github.com/user-attachments/assets/d6fe58f9-4c08-4311-b388-49db53291bfe" />
<img width="1395" height="954" alt="image" src="https://github.com/user-attachments/assets/e3b2d2e5-c36d-4f99-a158-6820353e981d" />


### 5. Run Inference

<img width="1394" height="927" alt="image" src="https://github.com/user-attachments/assets/237b24a6-f32b-47f0-a363-082fa7300daa" />

### 6. Export Model

<img width="1226" height="879" alt="image" src="https://github.com/user-attachments/assets/78a0e7d8-9337-4412-98a0-f5910a68ce11" />


---

## Instance Segmentation Demo
### 1. Upload Images

1. 새로운 프로젝트를 생성합니다.
2. `~/DLSW/quickstart_images.zip` 압축을 풀어 테스트용 이미지를 준비합니다.
3. `import images`를 통해 `quickstart_images`의 모든 이미지를 업로드합니다.
4. 아래의 캡쳐 이미지처럼 이미지들이 작업줄에 로드되면 `Upload Images` 완료입니다.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/621b6871-bee2-438b-a5ca-d68e7161abb3" />

### 2. Label Data


### 3. Export New Dataset


### 4. Train Model


### 5. Run Inference


### 6. Export Model