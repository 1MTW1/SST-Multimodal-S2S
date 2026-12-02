# Treating Sea Surface Temperature as a Separate Modality for Subseasonal-to-Seasonal Forecasting

**김재윤 (Jaeyoon Kim)** · 광주과학기술원(GIST) 환경에너지공학과 석사과정 · 기후분석모델링연구실 (지도교수: 윤진호)

석사 학위연구 · 2026 Asia Conference on Meteorology 구두 발표(Oral)

> 같은 해수면온도(SST)를 넣더라도, SST를 별도 모달리티로 인코딩해 SPADE로 주입하면 channel concatenation보다 3–6주 예측 상관(TCC)이 **7.9%** 높아집니다.

| 핵심 결과 | channel concat | SPADE (제안) |
|---|---|---|
| 3–6주 평균 TCC | 기준 | **+7.9%** (p < 0.001) |
| 42일 MJO 상관 | 0.507 | **0.563** (+11.0%) |
| MJO 전파속도 (관측 3.5 m/s) | 2.6 m/s (−26%) | **3.3 m/s (−4%)** |

---

## 1. 문제: SST는 대기와 다른 모달리티다

![modality](figures/01_modality.png)

이미지와 텍스트는 구조, 통계, 정보가 달라 서로 다른 모달리티로 다룹니다. 멀티모달 모델은 각각을 전용 인코더로 처리한 뒤 결합합니다. 해수면온도(SST)와 대기 변수도 같은 관계입니다. SST는 기억이 길어 42일 뒤에도 자기상관이 0.42지만, 2 m 기온은 0.07에 그칩니다. 그래서 3–6주 예측에 남는 신호는 주로 SST에 있습니다.

그런데 최신 ML 기후예측 모델은 SST를 74개 입력 채널 중 하나로 대기 변수와 똑같이 이어 붙입니다. 이 연구는 다음 질문에 답합니다.

**SST를 별도 모달리티로 인코딩해 주입하면, 같은 SST에서 더 많은 예측력을 끌어낼 수 있는가?**

## 2. 방법: 같은 SST, 다른 경로

![two pathways](figures/02_two_pathways.png)

- **Channel concatenation**: SST를 입력 텐서에 채널 하나로 붙입니다. 대기 변수와 같은 선형 변환을 거칩니다.
- **SPADE conditioning**: 별도의 SST 모듈이 토큰마다 scale(δγ)과 shift(β)를 계산해 대기 특징을 변조합니다. 식으로 보면 channel concat은 SPADE에서 곱셈 항이 빠진 특수한 경우입니다.

![SPADE per token](figures/03_spade_per_token.png)

① Swin Transformer 인코더가 대기 상태(121 × 240, 74개 변수)를 토큰으로 바꿉니다. ② SST 모듈이 7일 SST 아노말리 창을 인코딩합니다. ③ 토큰마다 affine 변환을 적용한 뒤 디코더가 다음 날을 예측합니다.

## 3. 설계: 정보로만 이기도록 통제

![SST module](figures/04_sst_module.png)

- **용량 통제**: SST 모듈은 230,880개 파라미터로, 1.39B 백본의 0.017%입니다. 성능 차이를 모델 크기 탓으로 돌릴 수 없습니다.
- **SST 예측 오차 제거 (AMIP 설정)**: 두 모델 모두에 같은 관측 SST를 매 스텝 넣습니다. 두 모델은 같은 백본과 학습 설정으로 처음부터 학습했고, SST가 들어가는 경로만 다릅니다.
- **백본**: FuXi-S2S(1.39B)는 추론용 ONNX 가중치만 공개되어 있습니다. 논문을 바탕으로 학습 파이프라인을 PyTorch로 직접 구현했고, 공식 ONNX 그래프와 9,068개 노드를 대조해 구조를 검증했습니다.
- **평가**: 510개 초기 시점 × 51개 앙상블로 평가했습니다. paired permutation test와 Benjamini–Hochberg 다중검정 보정으로 유의성을 판정했습니다.

## 4. 결과

### 4.1 예측 상관(TCC)

![TCC](figures/05_tcc.png)

SPADE가 channel concat보다 3–6주 평균 TCC가 7.9% 높았고(p < 0.001), 모든 리드에서 앞섰습니다. 열대 이득은 전구 평균의 1.6배였습니다. 열대에서는 SST가 대기 순환과 강수를 크게 좌우한다는 물리적 사실과 맞습니다.

### 4.2 MJO 예측

![MJO COR](figures/06_mjo_cor.png)

대표적인 3–6주 예측 신호인 MJO(Madden–Julian Oscillation)에서 42일 RMM 상관이 0.507에서 0.563으로 11.0% 올랐습니다.

### 4.3 MJO 전파속도

![MJO propagation](figures/07_mjo_propagation.png)

관측된 MJO 전파속도는 3.5 m/s입니다. channel concat은 2.6 m/s로 26% 느렸지만, SPADE는 3.3 m/s로 오차가 4%였습니다. 같은 정보라도 결합 경로에 따라 모델이 물리 현상을 재현하는 정도가 달라집니다.

## 5. 결론

성질이 다른 모달리티는 같은 채널 스택에 섞지 말고 별도 경로로 결합해야 합니다. 이 연구는 통제 실험을 통해, 같은 정보에서도 **결합 경로만으로** 예측력과 물리적 일관성이 함께 좋아진다는 것을 보였습니다.

## 기술 스택

Python · PyTorch · Accelerate (multi-GPU, bf16) · ONNX · Swin Transformer V2 · SPADE · xarray

## 발표

Jaeyoon Kim, Jinho Yoon, "Treating Sea Surface Temperature as a Separate Modality for Subseasonal-to-Seasonal Forecasting," *2026 Asia Conference on Meteorology*, Oral.
