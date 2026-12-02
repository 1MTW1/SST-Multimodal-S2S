# Treating Sea Surface Temperature as a Separate Modality for Subseasonal-to-Seasonal Forecasting

**김재윤 (Jaeyoon Kim)** · 광주과학기술원(GIST) 환경에너지공학과 석사과정 · 기후분석모델링연구실 (지도교수: 윤진호)

석사 학위연구  ·  2026 Asia Conference on Meteorology 구두 발표

![01_modality](figures/01_modality.png)

*그림 1. 모달리티 구분 기준과 SST–대기 변수 비교. SST와 대기 변수는 자기상관(통계)과 예측 가능성(정보) 측면에서 서로 다른 특성을 가집니다.*

멀티모달 모델에서는 이미지와 텍스트처럼 특성이 다른 데이터를 별도의 인코더로 처리한 뒤 결합합니다. 해수면온도(SST)와 대기 변수의 관계도 이와 유사합니다. SST는 시간적 지속성이 커 42일 후에도 자기상관이 0.42를 유지하는 반면, 2 m 기온은 0.07 수준으로 빠르게 감소합니다. 이 때문에 3–6주 규모의 계절내-계절(S2S) 예측에서는 SST가 핵심적인 예측 신호를 제공합니다.

그러나 기존의 기계학습 기반 기후예측 모델들은 SST를 74개 입력 채널 중 하나로 대기 변수와 단순 결합(channel concatenation)하여 입력합니다. 본 연구에서는 SST를 별도의 모달리티로 분리해 인코딩하고 조건부로 주입할 경우, 동일한 SST 정보로부터 더 높은 예측 성능을 얻을 수 있는지 검증했습니다.

## SST 주입 방법

![02_two_pathways](figures/02_two_pathways.png)

*그림 2. SST 주입 방식 비교. Channel concatenation(파란색)은 입력 채널로 단순 결합하며, SPADE(빨간색)는 별도 모듈을 통해 대기 특징 토큰을 변조합니다.*

Channel concatenation은 SST를 입력 텐서에 함께 붙여 대기 변수와 동일한 선형 변환을 거치게 합니다. 반면 SPADE 방식은 별도의 SST 모듈이 각 토큰의 scale(δγ)과 shift(β)를 계산해 대기 특징을 직접 변조합니다. 수식 관점에서 보면 channel concatenation은 SPADE에서 곱셈 항(δγ)이 제외된 특수한 경우에 해당합니다.

![03_spade_per_token](figures/03_spade_per_token.png)

*그림 3. SPADE 조건부 주입 과정. ① Swin 인코더가 대기 변수를 토큰화하고, ② SST 모듈이 SST 아노말리 윈도우를 인코딩한 뒤, ③ 각 토큰에 affine 변환을 적용합니다.*

## 실험 및 통제 설계

![04_sst_module](figures/04_sst_module.png)

*그림 4. SST 모듈 구조. SST 아노말리 윈도우와 보조 채널(기후값, 해양·위도 마스크)을 입력받아 토큰별 (δγ, β)를 출력합니다.*

성능 향상이 단순한 파라미터 증가에서 비롯되지 않도록 SST 모듈은 경량 구조로 설계했습니다. 추가 파라미터는 230,880개로, 1.39B 백본 전체의 0.017%에 불과합니다.

SST 자체의 예측 오차가 결과에 섞이지 않도록 두 모델 모두 매 스텝 동일한 관측 SST를 입력하는 AMIP 방식을 적용했습니다. 동일한 백본과 학습 설정으로 처음부터 학습했으며, 차이는 SST 주입 경로뿐입니다. 백본인 FuXi-S2S는 학습 코드가 비공개이므로 논문을 바탕으로 PyTorch 학습 파이프라인을 직접 구현했습니다. 평가는 510개 초기 시점과 51개 앙상블을 기준으로 수행했고, paired permutation test와 Benjamini–Hochberg 보정으로 통계적 유의성을 검증했습니다.

## 실험 결과

![05_tcc](figures/05_tcc.png)

*그림 5. Channel concatenation과 SPADE의 TCC 비교. (a–d) 3–6주차 전구 평균 TCC(*: 95% 신뢰수준 유의), (e, f) 3–4주 및 5–6주차 ΔTCC 공간 분포.*

동일한 관측 SST를 입력한 조건에서 SPADE는 channel concatenation 대비 3–6주 평균 TCC가 7.9% 높았으며(p < 0.001), 모든 리드타임에서 일관되게 우위를 보였습니다. 특히 열대 지역의 성능 향상 폭은 전구 평균의 1.6배로 나타났으며, 이는 열대 대기 순환과 강수가 SST의 영향을 크게 받는다는 물리적 특성과도 일치합니다.

![06_mjo_cor](figures/06_mjo_cor.png)

*그림 6. MJO RMM 이변량 상관계수 비교. (a) 리드타임별 상관(점선: 0.5 기준선), (b) 초기 월별 분포.*

![07_mjo_propagation](figures/07_mjo_propagation.png)

*그림 7. MJO 동진 전파 특성 비교. 초기 RMM1에 회귀한 열대 OLR 아노말리이며, 붉은 실선의 기울기가 전파속도를 나타냅니다.*

3–6주 시간 규모의 대표적 변동성인 MJO 예측에서도 뚜렷한 차이가 나타났습니다. 42일 리드타임 기준 MJO 상관계수는 0.507에서 0.563으로 11.0% 향상되었습니다. 관측 전파속도(3.5 m/s)와 비교했을 때 channel concatenation은 2.6 m/s(오차 −26%)로 전파가 과도하게 느려졌으나, SPADE는 3.3 m/s(오차 −4%)로 관측에 근접한 속도를 유지했습니다. 동일한 입력 정보라도 모달리티 결합 방식에 따라 물리 현상의 재현력이 크게 달라짐을 보여줍니다.
