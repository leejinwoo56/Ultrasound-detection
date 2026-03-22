# TN5000 Medical Vision: PyTorch Dataset Implementation

## 프로젝트 소개 (Project Overview)
본 프로젝트는 **갑상선 결절(Thyroid Nodule) 초음파 이미지 데이터셋인 TN5000**을 PyTorch 딥러닝 모델 학습에 바로 사용할 수 있도록 데이터 파이프라인을 구축한 프로젝트입니다. 
의료 도메인의 이미지 데이터를 읽어오고, 전처리하여 PyTorch `Tensor` 형태로 변환하는 Custom Dataset 클래스를 구현했습니다.

## 주요 기능 (Key Features)
- **Google Drive 연동:** Colab 환경에서 대용량 의료 데이터셋을 효율적으로 로드하기 위한 드라이브 마운트 파이프라인 구축
- **Train / Validation 데이터 분할:** 전체 5,000장의 이미지를 Train(4,000장)과 Val(1,000장) 데이터로 안전하게 분리 (`train.txt` 활용)
- **PyTorch Custom Dataset 구현:** 초음파 이미지 파일과 정답(Label/Mask)을 매칭하여 딥러닝 모델이 학습 가능한 `torch.Tensor` 규격으로 자동 변환
- **데이터 검증 프로세스:** 특정 파일(예: '001023')의 인덱스 추적 및 데이터 정합성 확인 기능 포함

## 사용 기술 및 환경 (Tech Stack & Environment)
- **Language:** Python 3
- **Framework:** PyTorch, Torchvision
- **Environment:** Google Colab
- **Domain:** Medical Computer Vision, Ultrasound Imaging

##  파일 설명 (File Description)
- `TN5000.ipynb`: 데이터 로드, 전처리, 그리고 PyTorch Dataset 클래스 설계가 포함된 메인 주피터 노트북 파일입니다.

