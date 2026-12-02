# Treating Sea Surface Temperature as a Separate Modality for Subseasonal-to-Seasonal Forecasting

**김재윤 (Jaeyoon Kim)** · 광주과학기술원(GIST) 환경에너지공학과 석사과정 · 기후분석모델링연구실 (지도교수: 윤진호)

석사 학위연구  ·  2026 Asia Conference on Meteorology 구두 발표

## 연구 배경

![01_modality](figures/01_modality.png)

*그림 1. 모달리티 구분 기준과 SST–대기 변수 비교. SST와 대기 변수는 자기상관(통계)과 예측 가능성(정보)이 서로 다름.*

- 멀티모달 모델: 이미지·텍스트처럼 특성이 다른 데이터를 별도 인코더로 처리한 뒤 결합
- 해수면온도(SST)와 대기 변수도 동일한 관계
  - SST: 시간적 지속성이 커 42일 후에도 자기상관 0.42 유지
  - 2 m 기온: 0.07 수준으로 빠르게 감소
  - 3–6주 계절내-계절(S2S) 예측의 핵심 예측 신호는 SST
- 기존 ML 기반 기후예측 모델의 한계: SST를 74개 입력 채널 중 하나로 대기 변수와 단순 결합(channel concatenation)
- 연구 목표: SST를 별도 모달리티로 분리·인코딩해 조건부 주입 시, 동일 SST 정보로부터 더 높은 예측 성능을 얻는지 검증

## SST 주입 방법

![02_two_pathways](figures/02_two_pathways.png)

*그림 2. SST 주입 방식 비교. Channel concatenation(파란색)은 입력 채널로 단순 결합, SPADE(빨간색)는 별도 모듈로 대기 특징 토큰을 변조.*

- **Channel concatenation**: SST를 입력 텐서에 결합, 대기 변수와 동일한 선형 변환 적용
- **SPADE**: 별도 SST 모듈이 토큰별 scale(δγ)·shift(β)를 계산해 대기 특징을 직접 변조
- 수식상 channel concatenation은 SPADE에서 곱셈 항(δγ)을 제외한 특수한 경우

![03_spade_per_token](figures/03_spade_per_token.png)

*그림 3. SPADE 조건부 주입 과정. ① Swin 인코더로 대기 변수 토큰화, ② SST 모듈로 SST 아노말리 윈도우 인코딩, ③ 토큰별 affine 변환 적용.*

## 실험 및 통제 설계

![04_sst_module](figures/04_sst_module.png)

*그림 4. SST 모듈 구조. SST 아노말리 윈도우와 보조 채널(기후값, 해양·위도 마스크)을 입력받아 토큰별 (δγ, β) 출력.*

- **경량 모듈 설계**: 추가 파라미터 230,880개(1.39B 백본의 0.017%), 성능 향상이 파라미터 증가에서 비롯되지 않도록 통제
- **AMIP 방식 적용**: 두 모델 모두 매 스텝 동일한 관측 SST 입력, SST 자체의 예측 오차 배제
- **동일 조건 학습**: 동일 백본·학습 설정으로 처음부터 학습, 차이는 SST 주입 경로뿐
- **학습 파이프라인 직접 구현**: 학습 코드 비공개인 FuXi-S2S를 논문 기반으로 PyTorch 구현
- **평가 및 검증**: 510개 초기 시점 × 51개 앙상블, paired permutation test와 Benjamini–Hochberg 보정으로 통계적 유의성 검증

## 실험 결과

![05_tcc](figures/05_tcc.png)

*그림 5. Channel concatenation과 SPADE의 TCC 비교. (a–d) 3–6주차 전구 평균 TCC(\*: 95% 신뢰수준 유의), (e, f) 3–4주 및 5–6주차 ΔTCC 공간 분포.*

- **TCC**: SPADE가 channel concatenation 대비 3–6주 평균 **+7.9%** (p < 0.001)
- **일관성**: 모든 리드타임에서 우위
- **열대 지역**: 성능 향상 폭이 전구 평균의 1.6배, 열대 대기 순환·강수가 SST 영향을 크게 받는 물리적 특성과 일치

![06_mjo_cor](figures/06_mjo_cor.png)

*그림 6. MJO RMM 이변량 상관계수 비교. (a) 리드타임별 상관(점선: 0.5 기준선), (b) 초기 월별 분포.*

![07_mjo_propagation](figures/07_mjo_propagation.png)

*그림 7. MJO 동진 전파 특성 비교. 초기 RMM1에 회귀한 열대 OLR 아노말리, 붉은 실선의 기울기가 전파속도.*

- **MJO 상관계수**: 42일 리드타임 기준 0.507 → 0.563 (**+11.0%**)
- **MJO 전파속도** (관측 3.5 m/s)
  - Channel concatenation: 2.6 m/s (오차 −26%), 전파 과도하게 지연
  - SPADE: 3.3 m/s (오차 **−4%**), 관측에 근접
- **시사점**: 동일한 입력 정보라도 모달리티 결합 방식에 따라 물리 현상 재현력이 크게 달라짐
