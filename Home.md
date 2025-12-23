Welcome to the DLSW wiki!

## DLSW 란?

> DLSW는 딥 러닝 소프트웨어로, 다양한 문제(예: 물체 탐지, 객체 분할 등)를 수행할 수 있습니다.
> 더불어 GUI 기반 환경을 통해 사용자는 딥러닝에 대한 전문 지식이나 코딩 경험이 없어도 DLSW를 활용하여 데이터 라벨링, 모델 학습, 그리고 검증 과정을 하나의 통합된 인터페이스 내에서 수행할 수 있습니다.
> 이미지 데이터만 수집하여 DLSW에 업로드하여 모델 훈련이 가능하며, 훈련된 모델은 로봇 비전 객체 피킹, 장애물 탐지, 물체 영역 인식 등의 시나리오에 활용할 수 있습니다.

- [빠른 시작](#빠른-시작)
- [설치](#설치)
- [프로젝트 구조](#프로젝트-구조)
- [UI 가이드](#ui-가이드)
    - [Label 탭 (Data Labeling)](https://github.com/zihos/DLSW/wiki/%5BGUI-01%5D-Label-Tab)
    - [Train 탭 (Model Training)](https://github.com/zihos/DLSW/wiki/%5BGUI-02%5D-Train-Tab)
    - [Infer 탭 (Inference)](https://github.com/zihos/DLSW/wiki/%5BGUI-03%5D-Infer-Tab)

### 빠른 시작
1. 저장소 클론: `git clone https://github.com/zihos/DLSW.git && cd DLSW`
2. Conda 환경: `conda create -n dlsw python=3.10 -y && conda activate dlsw`
3. PyTorch(CUDA 12.8) 설치: `pip install torch==2.8.0 torchvision==0.23.0 torchaudio==2.8.0 --index-url https://download.pytorch.org/whl/cu128`
4. 나머지 의존성: 
    - `pip install PySide6 pillow ultralytics albumentations`
    - ONNX/OpenVINO, SAM 등 README 참고하여 설치
5. 실행: `python main.py`
6. 첫 화면에서 프로젝트 생성 또는 열기 → Label/Train/Infer 탭으로 이동

### 설치
- 지원 환경: Python 3.10+, CUDA 12.8+, PyTorch 2.8+, NVIDIA GPU 권장
- 필수 패키지: PySide6, pillow, ultralytics, albumentations
- 선택 패키지: opencv-python, onnxruntime, onnx, openvino, segment-anything (Smart Polygon용)
- 모델 가중치: SAM 체크포인트 등은 `dl_software/models/`에 배치
- 상세 단계와 버전은 README를 참고

### 프로젝트 구조
- `main.py`: 앱 진입점 (`dl_software.app.run_app()` 호출)
- `dl_software/`
  - `app.py`: QApplication 부트스트랩
  - `label_tool.py`: 프로젝트/라벨 관리 컨트롤러
  - `ui/`: 메인 윈도우, 탭(Label/Train/Infer), 스타일, 증강 다이얼로그
  - `models/`: SAM PTH/ONNX 등 가중치 위치
  - `assets/`: 증강 예제 이미지
- 데이터/출력 경로
  - `datasets/`: 입력 데이터셋
  - `projects/<name>/`: 사용자 프로젝트 저장
  - `runs/`: 학습/추론 결과(체크포인트, 로그, 예측)

### UI 가이드
- [시작 페이지](https://github.com/zihos/DLSW/wiki/%5BGUI-00%5D-Start-Page): 최근 프로젝트 목록, 새 프로젝트/열기 버튼
- [Label 탭](https://github.com/zihos/DLSW/wiki/%5BGUI-01%5D-Label-Tab): 박스·폴리곤·Smart Polygon 라벨링, 증강 미리보기, 상태바 메시지
- [Train 탭](https://github.com/zihos/DLSW/wiki/%5BGUI-02%5D-Train-Tab): 하이퍼파라미터 설정, 학습 실행/중단, 로그/체크포인트 확인
- [Infer 탭](https://github.com/zihos/DLSW/wiki/%5BGUI-03%5D-Infer-Tab): 단일 이미지/폴더/비디오/웹캠 모드, 오버레이 저장, JSON 내보내기
- 상단 메뉴: Project(프로젝트 열기), Settings(환경설정), Help → Wiki(위키 링크)

