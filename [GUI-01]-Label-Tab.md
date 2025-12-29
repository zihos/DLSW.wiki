데이터 라벨링 탭입니다.

- [Data Import](#1-data-import)
- [Data Labeling](#2-data-labeling)
    - [BBox Labeling](#2-object-detection%EC%9D%84-%EC%9C%84%ED%95%9C-bbox-%EB%9D%BC%EB%B2%A8%EB%A7%81-%ED%95%98%EA%B8%B0)
    - [Mask Labeling](#3-instance-segmentation을-위한-mask-라벨링-하기)
- [New Dataset Export](#3-new-dataset-export)

## 1. Data Import

### [1] Image Import

|<img width="650" alt="image" src="https://github.com/user-attachments/assets/4daff656-aced-4161-bd08-5da2f6c1ce69" />|
|:--|
|`Import Images` 버튼을 눌러 이미지 데이터 불러오기. - 새 프로젝트면 `projects/<이름>/images/`에 이미지가 복사됩니다.|
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/75967942-25a4-4ad7-8f52-db1844c37423" />|
|프로젝트에 포함할 이미지들 선택해서 업로드|
|(1) 업로드 된 이미지를 필터링 하는 기능 <br> - **All** (업로드한 모든 이미지 작업줄에 표시) <br> - **Labeled** (작업줄의 이미지들 중 라벨링이 된 이미지만 필터링) <br> - **Unlabeled** (작업줄의 이미지들 중 라벨링이 안 된 이미지만 필터링)|
|(2) 불러온 이미지를 관리하는 작업줄 <br> - 각 이미지 파일명 선택시 중앙 캔버스(GraphicsView)에서 이미지 확인 가능 <br> - `Ctrl` 누른 채 이미지 다중 선택 가능|
|(3) 선택된 이미지를 우클릭하여 작업 리스트에서 삭제 및 우클릭하여 전체 이미지 삭제 가능|
|(4) 현재 캔버스에 로드된 이미지의 파일 명 및 (현재 이미지 순서 / 전체 이미지 개수)|
|(5) 현재 프로젝트 이름|
|(6) 현재 선택된 Label Tool 모드|


## 2. Data Labeling
### [1] Setting
#### Class (Label) 준비하기
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/fca6d72f-f4f1-4947-bdcf-5abcc371e1d2" />|
|:--|
|(1) 라벨링할 클래스 이름 입력 후 `+` 버튼을 눌러 클래스 추가하기. 색상은 자동 배정. 프로젝트 내 전체 이미지 중 각 클래스 주석의 개수 현황을 괄호 안의 숫자로 표현|
|(2) 현재 캔버스에 로드된 이미지에 라벨링 된 주석 (annotation)의 현황. 클래스별로 각각 몇 개의 주석이 있는지 괄호 안의 숫자로 표현|

#### Label ToolBox 설명
|<img width="800" alt="image" src="https://github.com/user-attachments/assets/928761d3-16ea-4474-9f82-7184a207568e" />|
|:--|

|Icon|Mode|설명|
|:--:|:--|:--|
| ✋|**Select (V)**|`선택 모드` 입니다. 생성한 바운딩 박스 (BBox)와 폴리곤 (Mask)의 위치 및 크기를 조정할 수 있습니다. 키보드 단축키 `K`|
| ▢ |**Rectangle (R)**|`바운딩박스 모드` 입니다. 바운딩 박스 (BBox)를 생성할 수 있습니다. 원하는 위치에 마우스를 드래그하여 BBox를 생성합니다. 키보드 단축키 `R`|
| ⭔ |**Polygon (P)**|`폴리곤 모드` 입니다. 폴리곤 (마스크/Mask)를 생성할 수 있습니다. 원하는 영역 지정을 위해 점을 찍어 Mask를 생성합니다. 키보드 단축키 `P`|
| 🧠|**Smart Polygon (SAM)**|Instance Segmentation 모델인 [SAM](https://github.com/facebookresearch/segment-anything)을 활용한 자동 마스킹 모드인 `스마트 폴리곤 모드` 입니다. <br> 우클릭하여 자동 마스킹의 프롬프트를 `point` 또는 `bbox`로 설정할 수 있습니다.|
| 🧹|**Erase (E)**|`지우개 모드` 입니다. 생성한 BBox 및 Mask들을 지우개 모드에서 선택하면 선택한 BBox 및 Mask를 삭제할 수 있습니다. 키보드 단축키 `E`|
| ↶ |**Undo**|`실행 취소`입니다. 키보드 단축키 `Ctrl+Z`|
| ↷ |**Redo**|`되돌리기` 입니다. 키보드 단축키 `Ctrl+Shift+Z`|
| ◀ |**Prev**|`이전 이미지` 입니다. 이전 이미지를 캔버스에 띄웁니다. 키보드 단축키 `A` 또는 `왼쪽 방향키`|
| ▶ |**Next**|`다음 이미지` 입니다. 다음 이미지를 캔버스에 띄웁니다. 키보드 단축키 `D` 또는 `오른쪽 방향키`|
| 💾|**Save**| `저장` 입니다. 현재까지의 데이터 라벨링을 `annotation.json`에 저장합니다. 키보드 단축키 `Ctrl+S`|

#### 그 외 자주쓰는 단축키
- 줌 인/줌 아웃: 마우스 휠
- 패닝: 중클릭 드래그
- 삭제: `Delete`


#### 저장하기
- 프로젝트에 업로드한 이미지들은 `project 디렉토리/images/` 디렉토리에 복사되며, 원본 이미지는 원본 경로에 남아있습니다.
- 바운딩 박스 라벨 정보는 `project 디렉토리/annotation.json`에 저장되며, 최종 접근 시간, 클래스 정보 등의 메타데이터는 `project 디렉토리/meta.json`에서 업데이트됩니다.
- 라벨링 변경 사항은 자동 저장 (`project 디렉토리/annotation.json`)되며, 프로젝트별로 관리됩니다.
- 클래스별 색상은 `project 디렉토리/meta.json`에서 [HEX 컬러코드](https://htmlcolorcodes.com/)로 설정 가능합니다.
    ```
      "classes": [
        {
          "name": "caster_block",
          "color": "#FF0000"
        },
        {
          "name": "nylon_caster",
          "color": "#00FF48"
        }
      ],
    ```

#### 전체 삭제
현재까지의 모든 작업을 삭제하고 프로젝트를 처음 상태로 되돌려 처음부터 다시 시작할 수 있습니다.
<img width="800" alt="image" src="https://github.com/user-attachments/assets/fe17f510-9573-4854-96e6-51d8a942b058" />


### [2] Object Detection을 위한 BBox 라벨링 하기

바운딩 박스 라벨링을 진행할 프로젝트를 생성하고, 위의 과정을 참고하여 이미지를 로드합니다.

#### 바운딩 박스 (BBox) 그리기

1. 툴박스에서 Rect (BBox) 도구 선택
2. 라벨링 하고자 하는 클래스를 오른쪽 클래스 리스트에서 선택
3. 캔버스에 로드된 이미지위에 가이드라인을 참고하여 라벨링하고자 하는 영역을 드래그하여 박스 생성
4. 생성 즉시 선택 상태가 되며, 우측 클래스 리스트에서 다른 클래스 클릭시 해당 클래스로 라벨 변경 가능

| <img width="650" alt="image" src="https://github.com/user-attachments/assets/2484903b-2e27-4df9-9ce0-23664ccff328" /> | <img width="650" alt="image" src="https://github.com/user-attachments/assets/252f6cca-1ead-479f-8e20-6871416c2f47" /> |
|:--:|:--:|
| <img width="650" alt="image" src="https://github.com/user-attachments/assets/765ec7af-10ca-40f0-85ee-e1bd0cfd94e4" /> | <img width="650" alt="image" src="https://github.com/user-attachments/assets/24e6d8ec-aa3c-433c-98cb-ee7803e5420c" /> |


#### 편집 및 삭제

1. 이동/크기 조정: 툴박스에서 Select 도구 선택한뒤 편집하고자 하는 바운딩 박스 선택 후 모서리 핸들을 드래그하여 조절
2. 삭제: 선택 후 `Delete`키
3. 복제: 선택 후 `Ctrl+C`, `Ctrl+V`키
4. 다중 선택: `Ctrl+클릭`하여 여러 박스 선택. 다중 선택 후 복제 가능

| <img width="650" alt="image" src="https://github.com/user-attachments/assets/9c1c8032-2c93-4f55-a7f5-770943cfb2f4" /> | <img width="650" alt="image" src="https://github.com/user-attachments/assets/63f8c2af-3478-4b81-a379-dc827ee934a3" /> |
|:--:|:--:|
|다중 선택 예시|다중 복제 예시|


### [3] Instance Segmentation을 위한 Mask 라벨링 하기

#### 객체 분할 (Instance Segmentation)을 위한 Mask 라벨링 준비하기
| <img width="650" alt="image" src="https://github.com/user-attachments/assets/a044be28-2d2c-4f74-b972-45428299eaeb" /> | 
|:--:|
|Instance Segmentation을 위한 새로운 프로젝트를 생성합니다. | 
|<img width="650" alt="image" src="https://github.com/user-attachments/assets/d1db7e09-2dfd-41b7-8cda-1cffe3e7534a" />| 
|새로운 프로젝트를 열고, 라벨링할 이미지들을 로드하고, 클래스를 추가합니다. |

#### 폴리곤 (Mask) 그리기
1. 툴 박스에서 Polygon (Mask) 도구 선택하고 라벨링 하고자 하는 클래스를 오른쪽 클래스 리스트에서 선택
2. 캔버스에서 마스킹 할 객체의 테두리를 점찍어 마스크 생성
3. 마지막 점 찍은 후 `Enter`를 누르면 도형이 자동으로 닫힘
4. 생성 즉시 선택 상태가 되며, 우측 클래스 리스트에서 다른 클래스 클릭시 해당 클래스로 라벨 변경 가능

| <img width="650" alt="image" src="https://github.com/user-attachments/assets/96af9db9-66bf-4daf-9ffd-77bb8ec2d4dd" /> | <img width="650" alt="image" src="https://github.com/user-attachments/assets/e426f078-b9c6-427f-8069-894d1f2d0ad1" />|
|:--:|:--:|
| <img width="650" alt="image" src="https://github.com/user-attachments/assets/2c174e51-1340-45ea-a6a8-1bacf00a7b40" /> | <img width="650" alt="image" src="https://github.com/user-attachments/assets/be197258-fd3c-49f1-93fa-824617c8c106" /> |


#### 스마트 폴리곤 모드로 자동 마스킹 생성하기

1. 툴 박스에서 Smart Polygon (SAM) 도구를 선택 (각 이미지마다 약 2초 정도의 추론 시간이 소요됩니다)
2. 기본 설정인 Point Prompt로 Masking할 곳 마우스 올려서 마스킹 영역 체크하기. 
3. 마스크의 점을 듬성듬성하게 생성하도록 슬라이드 바를 조절하여 마스크를 간단하게 생성하는 경우
4. 마스크의 점을 촘촘하게 생성하도록 슬라이드 바를 조절하여 마스크를 정교하게 생성하는 경우
5. 마스킹 영역이 Point Prompt로 분리가 잘 안되는 경우는 툴박스에서 Smart Polygon 우클릭 후에 Box Prompt 선택하여 BBox영역으로 영역 선택하여 마스킹 생성하기
6. 마스킹 생성 완료

|<img width="650" alt="image" src="https://github.com/user-attachments/assets/00793274-bab4-4984-93cc-f744646fe6e2" />|<img width="650" alt="image" src="https://github.com/user-attachments/assets/0954b322-6abc-428b-aa6d-ad481cdb61c2" />|
|:--:|:--:|
|<img width="650" alt="image" src="https://github.com/user-attachments/assets/387bd244-60c2-4050-9749-65d513f0cdd0" />|<img width="650" alt="image" src="https://github.com/user-attachments/assets/972adf7a-09cc-4eae-972d-a6f68ae7d03b" />
|<img width="650" alt="image" src="https://github.com/user-attachments/assets/7c23d673-f930-4093-8f3d-c977e3c37567" />|<img width="650" alt="image" src="https://github.com/user-attachments/assets/8e0ba9f9-a011-479d-ad53-52536f7d7efa" />|

#### 편집 및 삭제

1. 이동/크기 조정: 툴박스에서 Select 도구 (단축키 `V`) 선택한뒤 편집하고자 하는 마스크 선택 후 각 포인트들의 핸들을 드래그하여 조절
2. 회전: 툴박스에서 Select 도구 선택 후 회전하고자 하는 마스크 선택. 회전 핸들을 드래그하여 각도 조절
3. 삭제: 선택 후 `Delete`키
4. 복제: 선택 후 `Ctrl+C`, `Ctrl+V`키
5. 다중 선택: `Ctrl+클릭`하여 여러 박스 선택. 다중 선택 후 복제 가능

|<img width="650" alt="image" src="https://github.com/user-attachments/assets/78823b57-ce64-4f23-ad69-f59e082c2c64" />|<img width="650" alt="image" src="https://github.com/user-attachments/assets/996d5dfc-78fa-4230-84f3-dffcf35a4abc" />|
|:--:|:--:|
|포인트 핸들 조절하여 마스크 조정 예시| 회전 핸들 드래그하여 마스크 조정 예시|
|<img width="650" alt="image" src="https://github.com/user-attachments/assets/a2dbe014-8e76-4992-a519-d66a8e37c518" />| <img width="650" alt="image" src="https://github.com/user-attachments/assets/dee7051f-b16a-43e4-98cc-a3da2df89c0e" />|
|마스크 복제 예시| 회전 핸들 및 포인트 핸들 조정하여 복제된 마스크 조정 예시|



## 3. New Dataset Export

데이터를 모두 라벨링 완료 후 모델 학습을 위한 데이터셋을 생성합니다.
