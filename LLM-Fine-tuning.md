# LLM Fine-tuning

## 개요

Fine-tuning은 사전학습(pre-trained)된 LLM을 **특정 도메인/태스크에 맞게 추가 학습시키는 과정**

사전학습 모델은 범용적인 언어 능력은 갖췄지만, 특정 업무(예: 특정 톤의 응답, 도메인 전문 지식, 고정된 출력 형식)에는 그대로 최적화되어 있지 않음 → 이 간극을 메우는 작업

## Fine-tuning vs 다른 접근법

| 방식 | 핵심 원리 | 장점 | 단점 |
|---|---|---|---|
| Prompt Engineering | 입력 프롬프트만 조정 | 비용·시간 거의 없음 | 복잡한 패턴/대량 지식 반영 어려움 |
| RAG | 외부 지식을 검색해 프롬프트에 주입 | 모델 재학습 불필요, 최신 정보 반영 가능 | 검색 품질에 결과가 좌우됨 |
| Fine-tuning | 모델 파라미터 자체를 추가 학습 | 특정 패턴/스타일/도메인 지식을 모델에 내재화 | 데이터·연산 비용 발생, 재학습 필요 |

세 방식은 상호 배타적이지 않고, 실무에서는 **RAG + Fine-tuning**처럼 조합해서 쓰는 경우도 많음

## Fine-tuning 종류

| 방식 | 설명 | 특징 |
|---|---|---|
| Full Fine-tuning | 모델 전체 파라미터를 업데이트 | 성능은 높으나 메모리·연산 비용 매우 큼 |
| PEFT (Parameter-Efficient Fine-Tuning) | 전체 파라미터 중 일부만 학습 | 비용 절감, 범용적으로 많이 사용 |
| LoRA (Low-Rank Adaptation) | 원본 가중치는 고정하고, 저랭크(low-rank) 행렬만 추가로 학습 | PEFT의 대표 기법, 적은 자원으로 파인튜닝 가능 |
| QLoRA | 모델을 양자화(quantization)한 상태에서 LoRA 적용 | 메모리 사용량을 크게 줄여, 단일 GPU에서도 대형 모델 파인튜닝 가능 |

> QLoRA의 "양자화" 개념은 [LLM Quantization](LLM-Quantization) 페이지에서 별도로 다룸

## Fine-tuning 프로세스 

1. **데이터 준비** — 지시문-응답(instruction-response) 쌍 형태의 데이터셋 구성
2. **베이스 모델 선정** — 목적에 맞는 사전학습 모델 선택 (크기, 라이선스, 도메인 적합성 고려)
3. **학습 설정** — learning rate, epoch 수, batch size 등 하이퍼파라미터 조정
4. **학습 실행** — Full/PEFT 방식 중 선택해 학습 진행
5. **평가/검증** — 별도 평가셋으로 성능 확인, 기존 능력 손상 여부 점검

## 주요 고려사항

- **Catastrophic Forgetting** — 특정 태스크에 과도하게 맞추면 기존에 갖고 있던 범용 능력이 손상될 수 있음
- **Overfitting** — 데이터가 적은데 과도하게 학습하면 특정 패턴에만 치우친 결과 발생
- **데이터 품질이 결과를 좌우** — 모델 구조보다 학습 데이터의 품질/구성이 결과에 미치는 영향이 큰 경우가 많음
- **라이선스 확인** — 베이스 모델의 상업적 사용/재배포 조건을 사전에 확인 필요

## 관련 도구

- Hugging Face Transformers + PEFT 라이브러리
- Axolotl
- LLaMA-Factory


## 참고 자료
- Hugging Face PEFT 공식 문서
- LoRA 논문 (Low-Rank Adaptation of Large Language Models)