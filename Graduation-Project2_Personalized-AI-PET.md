# Graduation Project 2 _  Personalized AI PET :cat: :dog:

## Freenove robot image

[freenove](https://github.com/Freenove/Freenove_Robot_Dog_Kit_for_Raspberry_Pi)

<img src="https://github.com/gachon-graduation-project/AI_pet/assets/105128163/284576da-7d18-4cee-b8ea-f973a20ce6fe" width="400" height="350"/>

## Our goal 💡
Enhanced Emotion Recognition 

More Natural Interaction

Expanded Personalization
## Data flow in device
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/94eeb448-d951-44e4-b5e5-b70c97a00d54)

## Data flow in Server
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/cea57613-d8f4-4458-8930-7e9840c417cd)

## Implementation 
> ![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/04f7383f-1777-4a70-8682-793789eea368)

> ![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/3892b360-ef84-4d62-8a27-855a050a2a9d)

> ![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/70b87a34-9992-4f49-a19b-2d03cbdb1216)

> ![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/f4d6a864-597b-477b-9880-f346f6549bc4)

> ![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/428e6be3-da1f-49bb-b10a-9586ff4c3dd0)


## Using model in project 
### * hand reward customized Yolov5
Github link : https://github.com/gachon-graduation-project/Yolov5-custom-model

Reward model for AI pet's behavior

Give a hand gesture as a response to the AI pet's behavior. Built our own customized yolov5 model to detect rewarding hand gestures
Performed labeling using labelImg on our own 240 datasets

label : ["stop","nothing","positive","negative"]

#### training code
```ruby
!python train.py --img 240 --batch 16 --epochs 50 --data /content/YOLO/data.yaml --cfg ./models/yolov5s.yaml --weights yolov5s.pt --name yolo_hand
```

Batch size : 16 , Epochs : 50, Weights : yolov5s.pt 

### * Face detection model 
Github link  : https://github.com/Conero007/Emotion-Detection-Pytorch.git



## Member :runner:
|학번|이름| Email|
|------|---|----|
|202033312|Kim Yeji|yejikim001120@gmail.com| 
|202135744|Kim Uijin|whitekuj02@gachon.ac.kr|
|202135771|Park Jonghyun|hynmail@naver.com|
|202135826|Jang Heejin|heejin00628@gmail.com|
|202139848|Kang Minjae|min4061801@naver.com|