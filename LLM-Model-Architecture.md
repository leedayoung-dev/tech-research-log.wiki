# LLM Model Architecture

## 개요

대부분의 LLM은 **Transformer 아키텍처**를 기반으로 구성됨. 2017년 "Attention is All You Need" 논문에서 제안된 구조가, 현재 GPT/Llama/Mistral 등 주요 모델들의 공통 뼈대로 이어지고 있음

## Transformer 핵심 구성요소

| 구성요소 | 역할 |
|---|---|
| Self-Attention | 입력 토큰들이 서로 얼마나 관련 있는지 계산, 문맥을 반영한 표현 생성 |
| Positional Encoding | 토큰의 순서 정보를 모델에 주입 (Transformer 자체는 순서를 모르는 구조) |
| Feed-Forward Network | Attention 결과를 추가로 변환하는 레이어 |
| Layer Normalization / Residual Connection | 학습 안정성 확보 |

## 아키텍처 유형

| 유형 | 구조 | 대표 모델 | 특징 |
|---|---|---|---|
| Encoder-only | 양방향 문맥 이해에 특화 | BERT 계열 | 분류/임베딩 등 이해 중심 태스크에 강함 |
| Decoder-only | 앞의 토큰만 보고 다음 토큰 예측 | GPT, Llama, Mistral 계열 | 현재 대부분의 생성형 LLM이 이 구조 채택 |
| Encoder-Decoder | 입력을 인코딩 후 디코더가 생성 | T5 계열 | 번역·요약 등 입출력이 명확히 구분되는 태스크에 적합 |

현재 범용 대화형 LLM 대부분은 **Decoder-only** 구조를 채택하는 추세

## Self-Attention의 핵심 원리

- 각 토큰이 문장 내 다른 모든 토큰과의 관련도(attention score)를 계산
- 이 점수를 바탕으로 중요한 토큰의 정보를 더 많이 반영해 표현을 구성
- 여러 개의 Attention을 병렬로 수행하는 **Multi-Head Attention**을 통해 다양한 관점의 관계를 동시에 포착

## 포지션 인코딩의 발전

| 방식 | 특징 |
|---|---|
| 절대 위치 인코딩 (Sinusoidal) | 초기 Transformer에서 사용, 고정된 패턴 |
| RoPE (Rotary Position Embedding) | 상대적 위치 관계를 반영, 현재 다수의 LLM에서 채택 |
| ALiBi | 긴 문맥에서도 위치 정보를 안정적으로 유지하기 위한 방식 |

포지션 인코딩 방식은 모델이 처리할 수 있는 **컨텍스트 윈도우(한 번에 읽을 수 있는 텍스트 길이)**와 밀접한 관련

## 최근 아키텍처 트렌드

- **MoE (Mixture of Experts)** — 전체 파라미터 중 일부 "전문가(expert)" 네트워크만 선택적으로 활성화해, 연산량을 늘리지 않으면서 모델 용량을 확장하는 방식
- **긴 컨텍스트 지원** — RoPE 확장, 슬라이딩 윈도우 어텐션 등을 통해 처리 가능한 입력 길이를 늘리는 연구 지속
- **효율화** — 동일 성능을 더 적은 파라미터로 구현하려는 경량화 연구 흐름

## 아키텍처가 Fine-tuning/Quantization과 맞닿는 지점

- 모델 구조(레이어 수, Attention 방식)에 따라 [Fine-tuning](LLM-Fine-tuning) 시 조정 가능한 파라미터 범위가 달라짐
- [Quantization](LLM-Quantization) 적용 시, 특정 레이어(Attention vs Feed-Forward)가 정밀도 손실에 더 민감할 수 있어 구조 이해가 적용 전략에 영향

## 참고 자료
- "Attention is All You Need" 논문 (Transformer 원 논문)
- RoPE 논문 (RoFormer: Enhanced Transformer with Rotary Position Embedding)