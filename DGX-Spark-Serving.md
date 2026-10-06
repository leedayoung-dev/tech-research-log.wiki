# DGX Spark 서빙 구조

[DGX Spark 하드웨어 구성](DGX-Spark-Hardware)에서 다룬 ConnectX 네트워킹이, 실제 모델 서빙(vLLM 등) 상황에서 어떻게 동작하는지 정리

## 단일 노드 서빙 구조

구성 요소 흐름은 다음과 같음

- 클라이언트 → (일반 네트워크 접속) → 서버
- 서버 내부: 웹 UI ↔ 추론 API 서버 — **로컬(localhost) 통신**
- 추론 API 서버 → GPU 연산

핵심 특징

- 웹 UI와 추론 API 서버 간 통신은 서버 내부에서 일어나므로, 네트워킹 인터페이스(ConnectX)를 거치지 않음
- 즉 단일 노드 구성에서는 ConnectX가 **SSH·API 접속 같은 일반 네트워크 용도로만** 사용됨
- 128GB 통합 메모리 범위 내 모델(30B급 내외)은 이 구조로 충분히 서빙 가능

## 멀티노드로 확장이 필요한 시점

128GB보다 큰 모델(70B, 405B급 등)은 단일 노드 메모리로 처리 불가 → 모델을 여러 노드로 쪼개는 **병렬화(Parallelism)** 필요

| 병렬화 방식 | 설명 |
|---|---|
| Tensor Parallelism | 모델 한 층(layer)의 연산 자체를 여러 GPU가 나눠서 계산 |
| Pipeline Parallelism | 모델 앞부분은 노드1, 뒷부분은 노드2가 담당 |

## 노드 간 통신 — NCCL과 RDMA

병렬화된 모델은 매 연산 단계마다 노드 간 결과를 주고받아야 함 (예: allreduce 연산)

- 이 통신을 **NCCL**(NVIDIA Collective Communications Library)이 담당
- NCCL이 노드 간 통신 시 **ConnectX의 RDMA 기능**을 활용하면, CPU 메모리를 거치지 않고 GPU 메모리끼리 직접 데이터 전송 가능 (GPUDirect RDMA)
- 결과적으로 컨텍스트 스위칭, 인터럽트 처리, 메모리 복사(memcpy) 오버헤드 제거

노드 간 연결 구조

- 노드1의 GPU 메모리 ↔ ConnectX ↔ ConnectX ↔ 노드2의 GPU 메모리
- CPU를 거치지 않는 직접 통신이 핵심

## vLLM 분산 서빙 설정 (개념)

- `--tensor-parallel-size` 옵션으로 Tensor Parallelism 노드 수 지정
- Ray 클러스터 구성을 통해 여러 노드를 하나의 서빙 클러스터로 묶음
- 실제 설정값은 모델 크기, 노드 수, 가용 메모리에 따라 달라짐 — 적용 시 vLLM 공식 문서 기준으로 재확인 필요

## 단일 노드 vs 멀티노드 비교

| 구분 | 단일 노드 | 멀티노드 |
|---|---|---|
| ConnectX 역할 | 일반 네트워크 접속 | GPU 간 RDMA 고속 통신 |
| 메모리 자원 | 128GB | 노드 수만큼 합산 |
| 병목 지점 | GPU 연산, 메모리 용량 | 노드 간 통신 속도 |
| 적용 모델 규모 | ~30B급 내외 | 70B, 405B급 이상 |

## 관련 페이지
- [DGX Spark 하드웨어 구성](DGX-Spark-Hardware)
- [DPU Architecture](DPU-Architecture) — GPUDirect RDMA·CPU 바이패스 원리 참고