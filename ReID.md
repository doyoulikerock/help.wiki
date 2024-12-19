CCTV에서 동일한 사람을 인식하기 위한 작업은 주로 "Person Re-Identification (Person ReID)" 문제로 분류됩니다. 이는 다양한 카메라 뷰에서 동일한 사람을 식별하는 데 중점을 둔 연구 분야입니다. 이를 지원하는 여러 오픈소스 및 AI 모델이 존재합니다. 아래에 몇 가지 유용한 리소스를 소개합니다.

---

## 1. **Open Source Frameworks**
### 1.1 [[FastReID](https://github.com/JDAI-CV/fast-reid)](https://github.com/JDAI-CV/fast-reid)
- **설명**: JD AI에서 개발한 고성능 Person ReID 프레임워크로, 다양한 백본과 손쉽게 커스터마이징 가능한 구조를 제공합니다.
- **특징**:
  - PyTorch 기반.
  - 여러 ReID 알고리즘을 지원.
  - 효율적이고 확장 가능한 구조.
  - 데이터셋 전처리 및 학습 파이프라인 포함.
- **적합성**: Person ReID 초보자와 전문가 모두에게 적합.

### 1.2 [[DeepPersonReID](https://github.com/KaiyangZhou/deep-person-reid)](https://github.com/KaiyangZhou/deep-person-reid)
- **설명**: PyTorch 기반으로 설계된 사용이 간편한 Person ReID 라이브러리.
- **특징**:
  - 다양한 Person ReID 모델 구현 (PCB, ResNet50 등).
  - 사전 학습된 모델 제공.
  - 학습/평가 코드 포함.
  - 커스터마이징 용이.
  
### 1.3 [[OpenVINO](https://github.com/openvinotoolkit/open_model_zoo)](https://github.com/openvinotoolkit/open_model_zoo)
- **설명**: Intel의 OpenVINO 도구를 사용하여 Person ReID를 위한 최적화된 모델을 제공합니다.
- **특징**:
  - Edge 디바이스에서도 실행 가능.
  - 사전 학습된 ReID 모델 포함.
  - 낮은 지연 시간과 높은 처리 속도.

---

## 2. **AI 모델**
### 2.1 **OSNet**
- **설명**: Omni-Scale Network(OSNet)은 다중 스케일 기능을 학습하는 데 최적화된 ReID 모델입니다.
- **논문**: [[Omni-Scale Feature Learning for Person Re-Identification](https://arxiv.org/abs/1905.00953)](https://arxiv.org/abs/1905.00953)
- **특징**:
  - 적은 파라미터 수로도 높은 정확도.
  - 다양한 해상도의 이미지를 잘 처리.
  - PyTorch 및 TensorFlow 구현 존재.

### 2.2 **ResNet-50**
- **설명**: Person ReID에서 가장 널리 사용되는 백본 모델.
- **특징**:
  - 강력한 특성 추출 능력.
  - 다양한 ReID 프레임워크에서 지원.
  - 사전 학습된 모델이 풍부하게 제공.

### 2.3 **Transformer 기반 모델**
- **예시 모델**: TransReID
- **설명**: Vision Transformer(ViT)를 기반으로 한 Person ReID 모델.
- **논문**: [[TransReID: Transformer-based Object Re-Identification](https://arxiv.org/abs/2102.04378)](https://arxiv.org/abs/2102.04378)
- **특징**:
  - 글로벌 및 로컬 특징 추출 가능.
  - 최신 성능 기록.

---

## 3. **데이터셋**
Person ReID 모델을 테스트하거나 학습하려면 공개된 데이터셋을 사용할 수 있습니다:
- [[Market-1501](https://www.kaggle.com/datasets/liors/fashiondata)](https://www.kaggle.com/datasets/liors/fashiondata)
- [[DukeMTMC-reID](https://github.com/layumi/DukeMTMC-reID_evaluation)](https://github.com/layumi/DukeMTMC-reID_evaluation)
- [[CUHK03](https://github.com/zhunzhong07/cuhk03-np-dataset)](https://github.com/zhunzhong07/cuhk03-np-dataset)
- [[MSMT17](https://www.pkuvmc.com/dataset.html)](https://www.pkuvmc.com/dataset.html)

---

## 4. **추가 기술**
- **Face Recognition API**: CCTV의 해상도가 높다면, 얼굴 인식을 통해 추가적인 정확도를 확보할 수 있습니다. 예를 들어, [[FaceNet](https://github.com/davidsandberg/facenet)](https://github.com/davidsandberg/facenet)이나 [[DeepFace](https://github.com/serengil/deepface)](https://github.com/serengil/deepface) 라이브러리를 활용할 수 있습니다.
- **Pose Estimation**: 사람의 자세 정보를 이용해 추가적인 정보를 제공할 수도 있습니다. [[OpenPose](https://github.com/CMU-Perceptual-Computing-Lab/openpose)](https://github.com/CMU-Perceptual-Computing-Lab/openpose) 등이 유용합니다.

---

이 중에서 구체적인 요구 사항에 맞는 모델이나 프레임워크를 추천받고 싶으면, 프로젝트의 주요 목표(예: 실시간 처리, 높은 정확도, 경량화 등)를 추가로 알려주세요!

--- from ChatGPT