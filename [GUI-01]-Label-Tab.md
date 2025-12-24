데이터 라벨링 탭입니다.

- [Data Import](#1-data-import)
- [Data Labeling](#2-data-labeling)
- [New Dataset Export](#3-new-dataset-export)

## 1. Data Import

### [1] Image Import

|<img width="650" alt="image" src="https://github.com/user-attachments/assets/4daff656-aced-4161-bd08-5da2f6c1ce69" />|
|:--|
|`Import Images` 버튼을 눌러 이미지 데이터 불러오기 |
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/5dfaf23f-542c-43e1-b15a-fff01b953d55" />|
|프로젝트에 포함할 이미지들 선택해서 업로드|
|(1) 업로드 된 이미지를 필터링 하는 기능 <br> - **All** (업로드한 모든 이미지 작업줄에 표시) <br> - **Labeled** (작업줄의 이미지들 중 라벨링이 된 이미지만 필터링) <br> - **Unlabeled** (작업줄의 이미지들 중 라벨링이 안 된 이미지만 필터링)|
|(2) 불러온 이미지를 관리하는 작업줄 <br> - 각 이미지 파일명 선택시 중앙 캔버스(GraphicsView)에서 이미지 확인 가능 <br> - `Ctrl` 누른 채 이미지 다중 선택 가능|
|(3) 선택된 이미지를 우클릭하여 작업 리스트에서 삭제 및 우클릭하여 전체 이미지 삭제 가능|


## 2. Data Labeling
### [1] Setting
#### Class 추가하기
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/b0231981-7a60-4254-b965-686e327575e3" />|
|:--|
|라벨링할 클래스 이름 입력 후 `+` 버튼을 눌러 클래스 추가하기|
#### Label Tool 설명
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/928761d3-16ea-4474-9f82-7184a207568e" />|
|:--|

|Icon| 설명|
|:--|:--|
|✋ **Select (V)**|`선택 모드` 입니다. 생성한 바운딩 박스 (BBox)의 위치를 조정할 수 있습니다. 키보드 단축키 `K`|
| ▢ **Rectangle (R)**|`바운딩박스 모드` 입니다. 바운딩 박스 (BBox)를 생성할 수 있습니다. 원하는 위치에 마우스를 드래그하여 BBox를 생성합니다. 키보드 단축키 `R`|
| ⭔ **Polygon (P)**|`폴리곤 모드` 입니다. 폴리곤 (마스크/Mask)를 생성할 수 있습니다. 원하는 영역 지정을 위해 점을 찍어 Mask를 생성합니다. 키보드 단축키 `P`|
|🧠 **Smart Polygon (SAM)**|Instance Segmentation 모델인 [SAM](https://github.com/facebookresearch/segment-anything)을 활용한 자동 마스킹 모드인 `스마트 폴리곤 모드` 입니다. <br> 우클릭하여 자동 마스킹의 프롬프트를 `point` 또는 `bbox`로 설정할 수 있습니다.|
|🧹 **Erase (E)**|`지우개 모드` 입니다. 생성한 BBox 및 Mask들을 지우개 모드에서 선택하면 선택한 BBox 및 Mask를 삭제할 수 있습니다. 키보드 단축키 `E`|
| ↶ **Undo**|`실행 취소`입니다. 키보드 단축키 `Ctrl+Z)|
| ↷ **Redo**|`되돌리기` 입니다. 키보드 단축키 `Ctrl+Shift+Z`|

### [2] Object Detection을 위한 BBox 라벨링 하기
### [3] Instance Segmentation을 위한 Mask 라벨링 하기

## 3. New Dataset Export