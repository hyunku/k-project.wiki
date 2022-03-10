# 인풋 데이터 전처리

### 1. 수집한 데이터에서 ROC, RSI, Golden Dead Cross, Moving Average Envelop, Stochastic 5가지 Technical Analysis들과 날짜와 시가총액을 포함한 데이터프레임 만들기.

### 2. Backtrader 설정하기.
ROC에서는 0보다 크다면 매수, 0보다 작다면 매도로 설정. GA로 얻는 파라미터로는 ROC를 생성하는데 필요한 기간을 설정.

<img width="382" alt="11" src="https://user-images.githubusercontent.com/88364648/157627748-616b66a8-f1ad-4e05-a6ea-22cd6f5d45db.PNG">


RSI에서는 70보다 크다면 매수, 30보다 작다면 매도로 설정. GA로 얻는 파라미터로는 RSI를 생성하는데 필요한 기간을 설정

<img width="371" alt="22" src="https://user-images.githubusercontent.com/88364648/157628074-f3814cb5-164f-4269-b56a-892168cf2e5c.PNG">

Golden Dead Cross에서는 단기이동평균선이 장기이동평균선을 뚫고 내려간다면 매도로, 단기이동평균선이 장기이동평균선을 뚫고 올라간다면 매수로 설정. 

GA로 얻는 파라미터로는 단기이동평균선을 설정하는데 필요한 기간과 장기이동평균선을 설정하는데 필요한 기간으로 설정.

<img width="380" alt="33" src="https://user-images.githubusercontent.com/88364648/157628761-f295daf6-f4cd-45a3-8a04-b5700441ae18.PNG">


Moving Average Envelop에서는 종가의 상한가 범위를 벗어나며 매도, 하한가 범위를 벗어나면 매수로 설정. 

GA로 얻는 파라미터로는 기준으로 하는 이동평균선을 만들 기간과 만든 이동평균선으로부터의 상한가 범위를 설정할 값과 하한가 범위를 설정한 값으로 설정.

<img width="468" alt="44" src="https://user-images.githubusercontent.com/88364648/157629038-d0d4f603-d0dd-466d-b748-8a3a8fb1ed91.PNG">


Stochastic에서는 과거선(slowK)이 현재선(slowD) 보다 작으면서, 20보다 작은 값을 가질 때 매수, 과거선(slowK)이 현재선(slowD) 보다 크면서, 80보다 큰 값을 가질 때 매도로 설정. 

GA로 얻는 파라미터로는 기준으로 하는 선을 설정할 기간, 빠른선을 얻기 위해 기준선에서 조율할 때 필요한 기간, 느린선을 얻기 위해 기준선에서 조율할 때 필요한 기간, 매수 시의 기준값, 매도 시의 기준값을 설정.

<img width="808" alt="55" src="https://user-images.githubusercontent.com/88364648/157629941-189d03bc-c31a-4500-84ab-52f77e4587f4.PNG">


<img width="790" alt="66" src="https://user-images.githubusercontent.com/88364648/157629889-cc33c7a9-89c4-4327-9050-299127cc4764.PNG">




### 3. 유전 알고리즘을 적용해서 일일이 backtest로 수익률을 얻어서 최적의 파라미터 값 얻기.

유전 알고리즘(GA) 파라미터 조절.
Param_names 는 2번 과정(Backtrader 설정) 단계에서 GA파라미터로 얻는 파라미터들을 의미.
즉, 5가지 TA들에 대하여 각각 조금씩 수정 필요.

<img width="356" alt="77" src="https://user-images.githubusercontent.com/88364648/157630792-8e8325b6-942e-43a2-a247-0140ee7970eb.PNG">


앞서 정해주었던 파라미터들을 유전 알고리즘을 적용하여 backtest 결과로 수익률이 가장 높을 때의 파라미터를 채택.

dataname에다가 5가지 TA와 날짜가 있는 데이터플레임 넣어주기.

<img width="681" alt="88" src="https://user-images.githubusercontent.com/88364648/157631844-fe9173d2-3120-4f79-b080-b2ba6b6285fa.PNG">

toolbox_register에 최적화할 파라미터와 파라미터 수치 범위를 넣어서 등록해주기.

그리고 create.individual() 괄호 안에 toolbox_register에 등록했던 변수 toolbox.변수명 으로 넣어주기.

<img width="443" alt="99" src="https://user-images.githubusercontent.com/88364648/157632907-9cb38d8f-7ca6-464a-8f11-38944d1fb496.PNG">
<img width="483" alt="10" src="https://user-images.githubusercontent.com/88364648/157634002-51879f1e-cc07-4f5e-b72e-f165978bfcc5.PNG">


### 4. 유전 알고리즘의 결과로 나온 최적의 파라미터 값을 사용하여 -1,0,1로 이루어진 sell-buy signal로 변환하기.

<img width="529" alt="111" src="https://user-images.githubusercontent.com/88364648/157635044-cee2c750-b12e-408a-a835-0ccb980ceb47.PNG">


### 5. 인풋 데이터 전처리 완료.
<img width="403" alt="222" src="https://user-images.githubusercontent.com/88364648/157635358-5dfa3eeb-1a40-4c69-a62d-5d1167441517.PNG">



