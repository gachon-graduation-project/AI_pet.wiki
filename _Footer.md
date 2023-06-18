# :dog: Personalized AI PET :cat:


## Our goal 💡
Enhanced Emotion Recognition

More Natural Interaction

Expanded Personalization
## Using model in project 
Model Selction Critieria 
Inference Speed :small_red_triangle: & Accuracy :small_red_triangle:
### Enhanced Emotion Recognition
<Real-time CNN for Emotion Classification>
:page_facing_up: Github : https://github.com/petercunha/Emotion

  
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/f2b3afc9-28d0-48da-a92c-d7a850d9089f)

![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/11f57a6a-9a33-4be5-8690-99a52ca36d13)

## More Natural Interaction 
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/b6ffbf01-fdc8-4dfc-82e8-225c6db5d38f)

The two-way interaction will be structured to receive an input through image recognition through openCV and provide an output value for the input. The formalized Pet patterns the reactions, builds a database, and responds based on it.

## Personalized Reaction 
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/668f268d-edbc-4de1-99ce-a55b1e753573)

For personalization, we use reinforcement learning to calculate the weight that fits the owner and proceed with personalization. Create a database by patterning and change the response and pattern to suit the user. This is called unity ML agent. (unity ML agent is a tool for reinforcement learning.)
 Reinforcement learning is customized to the user. Through transfer learning, the weight of the pre-trained model is gradually changed in the real world to personalize it, which greatly reduces the actual learning time, so you can expect fast responses and fast reward algorithm updates.

#### Reward Recognition for reinforcement Learning
:page_facing_up: GitHub -[ nicknochnack/RealTimeObjectDetection](https://github.com/nicknochnack/RealTimeObjectDetection)

Hand gestures will be recognized independently of facial expression recognition to process the reward algorithm for reinforcement learning.

:white_check_mark: The rewarding algorithm is a queue structure, where the main server receives it from Unity and processes it, and if it times out, it drops some weight.

## Overall Structure 
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/06cddc38-53c4-4e04-8fcc-240ebf91fba0)

The overall structure is that it receives data from the device, goes through two recognition models and one reinforcement model, and then commands the device to take an action.

![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/aec47eac-fc1d-4534-a508-8157e2d2efea)

The server receives emotions from facial expression recognition and rewards from hand gesture recognition from the device, providing a total of seven emotions and two rewards, + and -. The server receives behavioral backers from Unity, which it converts into Raspberry electrical signals and sends to the device.
The reinforcement learning model uses the rewards to update the weights and the emotions to give the behavioral backers. During this process, the reward is also given by the owner, so it goes from facial expression -> behavior -> hand gesture reward -> update.

![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/3f84ac93-4a99-4db8-8ed8-0d236a33aa33)

Rather than starting a model with a cold start, we're going to use a model that we've pre-trained.
So we pre-train and build an initial model. Then we build the underlying model and deploy it.

## Schedule 
![image](https://github.com/gachon-graduation-project/AI_pet/assets/105128163/cf40736a-eeeb-4be7-8b69-2e051dcca397)

## Conference record
<details>
<summary>3.22</summary>
![image](https://github.com/gachon-graduation-project/AI_pet/assets/94896197/1cf1b9c3-cae4-489c-8d3b-4a13ca1486da)

TODO: 제시한 아이디어 중에 기존 비슷한 제품이나 서비스가 있는지 비교가 필요하고, 차별성을 드러내기 쉬운 주제로 4~5개로 추리는 작업 필요. 추려진 아이디어에 대해서 Motivation과 차별성 혹은 독창성 정리 필요.
1. Music Space, 스트라라는 기존 기술 존재 --> 차별성은 무엇인가?
https://www.hankookilbo.com/News/Read/A2023021416220004884
이러한 작업을 채보라고 부르는데, 단순히 채보 시간을 단축시켜준다는 점은 차별성이 될 수 없음. 단순히 연주자에게 편의를 제공하는 수준의 서비스라면 그다지 매력적이지 않음. 그리고 채보한 악보에 대한 저작권 이슈도 존재. 차별화를 위한 추가 아이디어 필요. 예를들어, 채보한 정보를 기반으로 장르를 변경하거나, 전혀 다른 느낌의 음악으로 재창조하는 기능을 생각하든지 --> 하지만, 음악 작곡적인 요소에 대한 전문적인 지식이 많이 필요할 것으로 생각됨.
2. https://www.youtube.com/watch?v=8o-YqsNzZHA --> 비슷한 아이디어 존재
AI를 활용하여 자동 코딩을 실시하여, 개발자에게 도움을 주는게 핵심인데, 학습을 위한 방대한 backend 코드들을 수집하고 분류하는 것도 이슈 --> 세상에 존재하는 거의 모든 종류의 backend 코드 커버할 필요성 있음. 정말로 전체 시스템에 거의 바로 사용 가능한 코드까지 생성하게 할 것인지, 아니면 example 수준으로 추천을 해줄 것인지 같은 선택이 존재함. 그렇다면 왜 굳이 backend에 한정해야하는가라는 의문이 들 수도 있음.
3. 마찬가지로 AI활용 영상 편집 제품들 존재 (https://www.hitpaw.kr/video-tips/ai-video-editing-software.html)
화질개선, 확대 등 단순 편집을 도와주는 기능에서 부터, 중요부분 선정, 요약본 자동 제작 등 복잡한 편집까지 다양한 기능을 생각할 수 있음. 자막은 기존 연구가 많이 존재하는 영상 분석 후 자연어로 설명하는 모델을 사용하면 되나, 공부가 많이 필요함. 차별성을 위해서는 scope를 특화시키는 방향도 괜찮을 것 같은데, 예를 들면, 풍경, 인물, 인터뷰 (wording 요약 및 거기에 맞는 영상 자동 sync 편집) 등으로 특화시킬 수 있을 것.
4. 사람의 건강 정보 데이터셋 얻기 매우 어려움.
올바른 몸 균형에 대한 의학적 지식에 기반한 reference를 찾는게 1차적인 이슈. 사용자의 일상 생활에서 앉거나 걷는 자세를 바로 잡아주면 좋을텐데, 카메라를 켜고 다니더라도 판별을 위한 구도 캡쳐 어려움이 있음. 편리하게 채집 가능한 데이터로는 핸드폰 자이로센서로부터 얻어지는 기울기, 속도, 진동 등의 자료인데 이것들로 몸 균형을 진단 할 수 있을까.
5. 매칭 시키는 것 자체는 그다지 기술적으로 어려울 것 같지는 않음.
요양보호사, 간병인 업무 특성에 맞는 성격적인 요소를 어떻게 진단을 할지. 성격 판별 도구를 새로 개발하는 것이 메인으로 해야할 일 같음. AI를 활용한 성격 진단은 여러 제품들이 나와있음 (https://www.yna.co.kr/view/AKR20180618100000073 등등)
6. 이미 상품화 및 프로리그에 적용할 계획이 있는 기술
(https://www.seoul.co.kr/news/newsView.php?id=20220531500060)
볼판정 뿐만 아니라 전체 심판 기능 자체를 커버하도록 확대될 것으로 생각. 볼이 미트에 닫기전 발사 각도와 중간 궤도를 보고 early 판정 한다면 문제되는 속도도 향상시킬 수 있을 것 같으나, 이미 관련 연구가 있지 않을까 함 --> 추가 조사 필요. 차라리 심판으로의 목적이 아닌, 투수 구질 개발에 도움을 주기 위해, 발사각, 속도, 궤적, 회전수 (영상으로 판별이 가능할까는 의문) 데이터 기반으로 타자가 안타를 칠지, 헛 스윙을 할지 예측을 해주는 시스템도 괜찮을 듯.
7. 차별성 필요, 기존 연구들 다수 존재
(https://scienceon.kisti.re.kr/srch/selectPORSrchArticle.do?cn=NPAP13342313&dbt=NPAP 등등)
8. 당근 거래에 AI를 접목은 할 수 있을 듯.
사용자의 취향, 과거 거래 내역 등을 기반으로 관심있을 만한 제품 추천이라든지. 그런데 중고 거래는 이러한 과거 거래 데이터 전체를 기반하면 안되고, 사람들이 중고거래를 할 만한 또는 실재로 성사율이 높거나 성사가 빠르게 이루어지는 이런 정보까지 포함한다면 당근에 특화된 기능이라고 할 수 있을 듯. 전체적인 당근 서비스를 위한 프레임워크를 만들고 AI를 활용해서 이런 추천 기능 + 알파로 확장시킬 수 있을 듯.
9. 기능 자체는 여러 제품들 검색됨
(https://brunch.co.kr/@trost/121 등등)
일기  말고, 일상적인 SNS 채팅 (카카오톡)의 1년치 빅데이터 분석을 통해 감정 및 심리의 변화를 분석한다든지, 그 밖에 여러 다양한 데이터 (표정, 목소리, 인터넷 사용 패턴 및 접속 주소 등)를 활용해서 심리 상태를 진단하고 상담센터와 연결해주는 기능이라든지 확대할 필요성 있어 보임.
10. 유용할 것으로 생각됨.
식당, 카페 실시간 평균 서빙 대기시간, 빈자리 수를 AI 영상 분석을 통해 실시간 정보로 사용자들에게 제공 --> 여러 긍정적인 효과가 있을 것.
다만, 정확도를 높이기 위한 여러 기술적인 요소들에 대한 공부 필요.
비슷한 서비스 참조 (https://www.newswire.co.kr/newsRead.php?no=883615 등등)
11. https://www.ciokorea.com/news/275659 참조.
이미 있는 서비스이지만, detail은 아직 공개된 것이 별로 없으며, 도전해볼 만함.
특히 general text가 아닌 우리 학부의 homework, report에 특화시켜서 만들어도 재밌을 듯.
예상되듯이 deep한 공부가 필요함.
12. AI 기반 trading 및 주식 시장 예측 (우리과 조풍진 교수님 전공 분야)
상당히 전문적인 지식 필요 (특히 금융 시장 특화되어), 기존 연구들 다수 존재할 것으로 예상 됨.

</details>

<details>
<summary>3.29</summary>

일부 선정

1. 악보 채보
2. 영상 편집
3. 가천대 혼잡도 분석 어플
4. chatGPT 탐정 ai
5. 가천 당
</details>
## Member :runner:
|학번|이름| Email|
|------|---|----|
|202033312|Kim Yeji|whitekuj02@naver.com|
|202135744|Kim Uijin|yejikim001120@gmail.com|
|202135771|Park Jonghyun|hynmail@naver.com|
|202135826|Jang Heejin|heejin00628@gmail.com|
|202139848|Kang Minjae|min4061801@naver.com|