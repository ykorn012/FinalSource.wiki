1. Local VM Rule (Dynamic Sampling Rule)
Process-1 q1 5개의 runs 중 |act – prd| > 3 (MAD > 3) 인 경우가 3건 이상이면,  
계측주기를 10->5로 변경하여 정확도와 Update 주기를 단축하여 빠르게 학습한다. 
실험결과 : 41.4%->30.84%로 10% 편차를 줄였다.

2. UpStream VM Rule
Process-2에서 Process-1의 VM을 반영시, 
Process-1 계측시 마다 실제 값과 예측값의 MAPE > 20% 이면, VM값을 반영하지 않고
(즉 batch run을 반영) 
기존 metrology 실제값(z – 1)과, 현재 실제값(z)의 차이를 run별 (M=10) 로 균일 반영
실험결과 : 15 Runs 이후, 기존 MAPE가 15.53% ->8.39%로 줄였다가 핵심

3. DownStream VM Rule
Process-2 MAPE가 15 ~ 20 Run 사이에 평균 MAPE > 10% 시 
Process-1 q1 15 ~ 20 Run 사이에 평균 MAPE > 30% 
Dynamic Sampling 10 ->5로 Process-1을 반영
실험결과 : 기존 Process-1 q1이 Dynamic Sampling으로 45.06% -> 37.25% 약 8%로 정도 감소, Process-2 q2 14.24% -> 9.97%로 감소 

