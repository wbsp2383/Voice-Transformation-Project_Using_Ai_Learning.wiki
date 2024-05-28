## 사용 방법

### 1. 학습 환경 설정

- 관리자 권한으로 Anaconda Prompt를 열고 다음 명령을 실행합니다:
  ```bash
  conda create -n ddsp python=3.9
  conda activate ddsp
  python -m pip install --upgrade pip
  pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
  cd 경로/파일/프로젝트/DDSP-SVC-KOR
  pip install -r requirements.txt

### 2. 데이터 준비 및 전처리, 학습
- notebook.ipynb의 순서를 따르면 됩니다.
- jupyter lab 켜는법
- 아나콘다 프롬프트에 ```jupyter-lab"``` 치기
- 안열리면 ```localhost:8888/lab```
- 왼쪽 파일 목록에서 ```notebook.ipynb```를 키고 자신의 조건에 따라서 데이터 전처리 ~ 학습까지 진행

### 3.결과 추론
- notebook.ipynb의 맨 아래에 4. 결과물 뽑기에서 3가지만 세팅
```
'model_path'            :   'exp/combsub-test/model_best.pt', # 추론에 사용하고자 하는 모델, 바로위에서 학습한 모델을 가져와야함
'input'                 :   'data/train/audio/video-0000.wav', # 추론하고자 하는 노래파일의 위치(자기한테 맞는걸로 바꿔야함) 
'output'                :   'output.wav',  # 결과물 파일의 위치