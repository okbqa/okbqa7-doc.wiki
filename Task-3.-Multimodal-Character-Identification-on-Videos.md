## Members
* Kijong Han
* Seong-Ho Choi
* Giyeon Shin

## Working Repository
[OKBQA-7-TASK3](https://github.com/machinereading/okbqa-7-task3)

## 1st day progress
* 서로 구현한 모듈 내용과 상황을 설명함. 

* 비디오 Feature를 어떻게 결합할지에 대한 아이디어 논의를 진행함 

* Current Video Feature Extracting Module : ResNet152 - 문제

* Crop face images using MTCNN, and extract feature using ResNet model pretrained VGGFace2 Dataset 
 
* Using Description Sentence Vector


## 1st day TODO plan
* 아이디어 구체화 및 가능한 부분 구현 
* 임의의 대본에 적용될 수 있다는 것을 보여줄 수 있도록 새로운 비디오 데이터 확보 및 구축 논의

## 2nd day progress
**방향성**
Lee et al(2018) Coreference Resolution 모델에 Multimodal Feature를 결합한다.

**Additional Textutal Feature extracted from Video**

Description sentence를 어떻게 표현할까?

1안) 직접 Frame(이미지)를 설명하는 sentence를 생성해서 추가 (Pre-trained 된 모델을 활용)
* [Image Captioning challenge page](https://competitions.codalab.org/competitions/3221#results)
* [Image Captioning Model](https://github.com/KranthiGV/Pretrained-Show-and-Tell-model)

위 Sentence를 자막 문장과 같은 방식으로 벡터로 표현(Glove+ELMo --> LSTM)으로 

2안) Video feature vector와 문장 vector로 부터 latent 하게 생성 (training 시 3세부에서 태깅한 scene에 대한 설명을 활용)
* [Kim et al. "Deepstory: Video story qa by deep embedded memory networks." IJCAI. 2017](https://arxiv.org/ftp/arxiv/papers/1707/1707.00836.pdf)


```
"start_time": "00:01:45;01", 
		"end_time": "00:01:54;23", 
		"place": "none", 
		"spot": "none", 
		"related_person": "none", 
		"relate_between_obj": "Ross, Chandler, Phoebe, Monica, and Rachel are sitting on the chair.",
		"emotional_behavior": "Ross, Rachel, Monica, Phoebe and Chandler are tired after the play.",
```

**Visual Feature**

구현 시작 : Crop face images using MTCNN, and extract feature using ResNet model pretrained VGGFace2 Dataset 

**임의의 대본에 적용될 수 있다는 것을 보여줄 수 있도록 새로운 비디오 데이터 확보 및 구축 논의**

분량은 어느정도가 필요할지? - Test Size : 40여개 scene  (2~3화)

* Big bang Theory (Chen & Choi, 2016) -- 캐릭터 인식 데이터가 구축되어 있다 하는데 github에 없음. 확인 필요
* 뽀로로 Data fron SNU BI Lab - 추가적으로 대본보고 캐릭터 태깅 필요