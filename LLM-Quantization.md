# LLM Quantization

## 개요

Quantization(양자화)은 모델 파라미터를 표현하는 **수치의 정밀도(precision)를 낮춰, 모델의 메모리 사용량과 연산량을 줄이는 기법**

LLM은 파라미터 수가 많아(수십억~수천억 개) 그대로 구동하면 막대한 GPU 메모리가 필요 → 양자화로 모델 크기를 줄여 더 적은 자원으로 구동 가능하게 만드는 것이 핵심 목적

## 정밀도(Precision) 단계

| 정밀도 | 비트 수 | 특징 |
|---|---|---|
| FP32 | 32bit | 가장 높은 정밀도, 메모리 사용량 가장 큼 |
| FP16 / BF16 | 16bit | 학습/추론에서 널리 쓰이는 기본 정밀도 |
| INT8 | 8bit | 메모리 절반 이상 절감, 추론 속도 향상 |
| INT4 | 4bit | 메모리 대폭 절감, 정밀도 손실 위험 가장 큼 |

비트 수가 낮아질수록 메모리·연산 비용은 줄지만, 표현 가능한 값의 범위가 줄어 **정밀도 손실(성능 저하) 가능성**이 커짐

## 양자화 방식

| 방식 | 설명 | 특징 |
|---|---|---|
| PTQ (Post-Training Quantization) | 이미 학습이 끝난 모델을 양자화 | 적용이 빠르고 간단, 별도 재학습 불필요 |
| QAT (Quantization-Aware Training) | 학습 과정 자체에 양자화를 반영 | 정밀도 손실이 적으나, 학습 과정이 추가로 필요 |

실무에서는 빠르게 적용 가능한 **PTQ**가 더 널리 쓰이는 편

## 대표적인 양자화 기법/도구

| 기법 | 특징 |
|---|---|
| GPTQ | 레이어 단위로 오차를 최소화하며 양자화, 널리 사용되는 PTQ 기법 |
| AWQ (Activation-aware Weight Quantization) | 활성화 값 분포를 고려해 중요 가중치를 보존하며 양자화 |
| GGUF (llama.cpp 생태계) | CPU 환경에서도 구동 가능하도록 경량화, 로컬 실행에 많이 활용 |
| bitsandbytes | Hugging Face 생태계에서 QLoRA와 함께 자주 사용되는 양자화 라이브러리 |

> QLoRA는 이 양자화 기법들을 **파인튜닝과 결합**한 방식 — 자세한 내용은 [LLM Fine-tuning](LLM-Fine-tuning) 페이지 참고

## 트레이드오프

- **장점**: 메모리 사용량 절감 → 더 적은 GPU로 구동 가능, 추론 속도 향상
- **단점**: 비트 수가 낮을수록 출력 품질 저하 가능성 존재, 특정 하드웨어/프레임워크에서만 가속 지원되는 경우 있음

## 고려사항

- 양자화 비트 수를 낮출수록 품질 저하와 자원 절감 사이의 트레이드오프를 직접 비교/검증 필요
- 모델/태스크에 따라 양자화에 민감한 정도가 다름 — 적용 전 벤치마크 권장
- 하드웨어(GPU 세대, CPU)에 따라 지원되는 양자화 포맷이 다를 수 있음

## 참고 자료
- GPTQ 논문 (Accurate Post-Training Quantization for Generative Pre-trained Transformers)
- AWQ 논문 (Activation-aware Weight Quantization)
- llama.cpp / GGUF 공식 문서