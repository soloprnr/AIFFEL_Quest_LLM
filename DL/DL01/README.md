# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 윤우진
- 리뷰어 : 금동호


# PRT(Peer Review Template)
- [X]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
  - 과제 상 주어진 두 번의 평가 기준 점수(프로젝트 1 : MSE < 3000, 프로젝트 2 : RMSE < 150)을 만족합니다.
  - 프로젝트 1 :
          <img width="199" height="46" alt="image" src="https://github.com/user-attachments/assets/f2c56097-ed64-4e6e-b3b2-2799813113de" />  
  - 프로젝트 2 :
          <img width="310" height="34" alt="image" src="https://github.com/user-attachments/assets/02a9222a-c23e-4880-b51a-ace26496e480" />
      
      - 다만, 프로젝트에서 요구한 마지막 기준 중 예측 결과 시각화 부분이 누락되어 아쉽습니다.
  <img width="732" height="395" alt="image" src="https://github.com/user-attachments/assets/f0512166-6139-4188-9776-3f9a2e2f9687" />



- [X]  **2. 전체 코드에서 가장 핵심적이거나 가장 복잡하고 이해하기 어려운 부분에 작성된 
주석 또는 doc string을 보고 해당 코드가 잘 이해되었나요?**

    <img width="667" height="709" alt="image" src="https://github.com/user-attachments/assets/6f284422-05c7-40de-8caa-3ab1197508c7" />

    - 코드의 기능 단위 별로 코드의 기능, 작동 원리 등을 기술한 주석을 작성하여 코드의 이해를 도와줍니다.
        - 다만, 코드가 담긴 셀의 단위가 커서 모듈 단위의 이해가 직관적이지 못했습니다. 셀을 나누어 기술하면 작성자 뿐만 아니라  
          다른 사람의 코드 흐름 파악에 도움을 줄 수 있으므로 작은 단위별로 나눌 것을 권장합니다.

- [X]  **3. 에러가 난 부분을 디버깅하여 문제를 해결한 기록을 남겼거나
새로운 시도 또는 추가 실험을 수행해봤나요?**

    - 프로젝트 1  
        - Laerning_rate를 튜닝하기위해 코드를 직접 작성하고, [0.001, 0.01, 0.1, 0.5, 1.0]로 조정하며 적절한 값을 찾아보았습니다.
              <img width="495" height="578" alt="image" src="https://github.com/user-attachments/assets/86a53e32-1875-4be9-8b92-b3bc7f116ac1" />
  
        - 불필요한 feature를 제거하기 위해 히트맵 방식을 이용하여 각 컬럼간의 상관계수를 구해보았습니다.
              <img width="657" height="521" alt="image" src="https://github.com/user-attachments/assets/92ce150b-3a00-4f41-81ec-b93bef84ac12" />  

        - 하지만 조정할 수 있는 하이퍼 파리미터 중 Learning_rate만 조정하고, 반복 횟수는 1000번으로 고정하고 학습을 진행한 점은 아쉬웠습니다.  

    - 프로젝트 2  
        - 컬럼별로 특징을 파악하고, 실제 / 예측 데이터 간 차이 양상을 파악하기 위해 시각화 해보았습니다.  
              <img width="1084" height="902" alt="image" src="https://github.com/user-attachments/assets/ec5c6c69-93b6-4742-9a07-dfc1718a422f" />
        - hour, season, weather 등의 범주형 컬럼에 대해서 원-핫 인코딩을 하여 데이터의 특징에 따른 전처리를 진행해보았습니다.  
               <img width="808" height="110" alt="image" src="https://github.com/user-attachments/assets/a780ebcb-3aea-4a72-ae80-5d3895622b3a" />  
        - 특히 count 데이터는 음수가 되어선 안되지만, 범주형 데이터에 따라 음수로 예측될 수 있음을 방지하고 처리한 점이 인상깊었습니다.  
                <img width="533" height="57" alt="image" src="https://github.com/user-attachments/assets/25be8ccb-7473-475f-8cbd-fa0b42453423" />


- [ ]  **4. 회고를 잘 작성했나요?**
    - 이번 프로젝트 피어리뷰는 본 교육 과정의 첫 피어리뷰이지만, 회고 작성 등이 안내되지 않아 이에 대한 기술은 누락되었습니다.
        
- [X]  **5. 코드가 간결하고 효율적인가요?**
    - 코드 작성법에 의거하여 가독성 좋게 코드가 잘 작성되었습니다.
    - 다만 **2번 항목**에 언급하였듯이, 코드 셀의 단위가 커서 모듈 단위로써의 코드 파악이 쉽지 않은 점은 아쉬웠습니다.
    - 프로젝트 2 진행 간 다음과 같은 문구는 RMSE 튜닝3의 오기재로 추측됩니다.  
          <img width="109" height="30" alt="image" src="https://github.com/user-attachments/assets/a6fd5fdf-be54-4ef2-abf2-5ab321e6c16d" />


# 회고(참고 링크 및 코드 개선)
```
# 리뷰어의 회고를 작성합니다.
# 코드 리뷰 시 참고한 링크가 있다면 링크와 간략한 설명을 첨부합니다.
# 코드 리뷰를 통해 개선한 코드가 있다면 코드와 간략한 설명을 첨부합니다.
```
- 프로젝트 1과 2를 통틀어, 학습 모델의 예측 정확도를 높이기 위해 다양한 방법으로 데이터 전처리를 진행하는 과정이 원활히 진행되었습니다.
    - 프로젝트 1 진행 간, 각 특성들을 ```히트맵```방식으로 읽어와 특성들 간의 ```상관 계수```를 파악해본 점이 인상깊었습니다.
    - 프로젝트 2 진행 간, 각 특성들의 특징을 고려하여 전처리 해본 점이 인상깊었습니다.
      특히, 예측 모델이 양의 값만을 갖는 ```count``` 데이터 값을 음수로 예측할 수도 있다는 점을 고려하여, 음수가 나오지 않도록 처리하는 인사이트가 인상깊었습니다.
</br>
</br>
  
- 프로젝트 1 진행 간, 필요한 라이브러리(seaborn)를 import하는 코드가 보고서 작성 간 누락되어, 코드셀 실행에 오류가 발생합니다.  
    <img width="737" height="994" alt="image" src="https://github.com/user-attachments/assets/8d405c22-2c87-4344-8306-0a0184da1787" />

- 프로젝트 1 진행 간, 하이퍼 파라미터에 해당하는 Learning_rate는 적절히 찾는 방법을 직접 기획하였지만, 반복 횟수는 고려하지 않았습니다. 이에 대해 코더는 학습률을 고려하면 이에 반복 횟수가 포함되어 모델 학습이 충분하다고 설명하였습니다. 하지만 학습률과 반복 횟수는 서로 다른 역할을 담당하기에 ```한쪽만 조정한다고 모델이 최적화되지 않습니다.```  
    - https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent
    - https://developers.google.com/machine-learning/crash-course/linear-regression/hyperparameters

- 프로젝트 1 진행 간, 컬럼 s1과 s2 간의 상관관계가 높아 다중공산성 문제가 발생할 수 있음을 우려해 s1 컬럼을 제외하였습니다. 하지만 왜 둘 중 s1을 제외하였는지에 대한 설명이 부족해 아쉬웠습니다. 다중공산성 문제가 회귀 계수나 p-value와 같은 지표에는 영향을 미칠 수 있지만, ```모델의 예측값 및 예측 정밀도```등에는 영향을 주지 않는 자료를 첨부합니다.  
    - https://statisticsbyjim.com/regression/multicollinearity-in-regression-analysis/
    - https://wikidocs.net/blog/@datalearners/31186/

- 프로젝트 1과 2를 통틀어, 과제의 루브릭 중 마지막 항목에 해당하는 ```예측 결과 시각화```부분이 누락된 점이 아쉬웠습니다.


