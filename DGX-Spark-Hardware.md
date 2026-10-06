# DGX Spark 하드웨어 구성

## 개요

DGX Spark는 데이터센터급 AI 컴퓨팅을 소형 데스크톱 폼팩터로 압축한 NVIDIA의 개인용 AI 컴퓨터

| 항목 | 내용 |
|---|---|
| 핵심 칩 | GB10 Grace Blackwell Superchip (NVIDIA-MediaTek 공동 설계) |
| 메모리 | 128GB 통합 메모리 (CPU/GPU 공유) |
| 네트워킹 | ConnectX 계열 고속 인터커넥트 |

## GB10 Grace Blackwell Superchip

**Grace CPU(ARM 기반) + Blackwell GPU**가 하나의 패키지로 결합된 칩

- 기존에는 데이터센터급 서버에서만 가능했던 CPU+GPU 긴밀 결합 구조를 소형 폼팩터에 구현
- ARM 기반 Grace CPU로 전력 효율 확보, Blackwell GPU로 AI 연산 성능 담당

## 128GB 통합 메모리

- CPU와 GPU가 **동일한 메모리 풀을 공유**하는 구조 (별도의 CPU RAM / GPU VRAM 구분 없음)
- 모델을 GPU 메모리로 복사하는 과정의 오버헤드 감소
- 128GB 범위 내에서는 대형 LLM(30B급 내외)도 단일 노드에서 서빙 가능

## ConnectX 네트워킹 인터페이스

고속 인터커넥트로, 두 가지 역할을 수행

### 1. 일반 네트워크 접속 (단일 노드 구성 시)
- SSH 접속, API 호출 등 일반적인 IP 통신 처리
- 단일 노드로만 운영할 경우, ConnectX 고유의 고속 인터커넥트 기능은 거의 활용되지 않음

### 2. 노드 간 고속 연결 (멀티노드 구성 시)
- DGX Spark 두 대를 직결하여, 하나의 128GB보다 큰 모델(70B, 405B급 등)을 분산 처리 가능
- RDMA 기반으로 CPU 메모리를 거치지 않고 GPU 메모리 간 직접 통신 지원

> 멀티노드 구성에서 ConnectX가 실제로 어떻게 동작하는지, vLLM 서빙과 어떻게 연계되는지는 [DGX Spark 서빙 구조](DGX-Spark-Serving) 페이지에서 다룸

## 정리

- GB10 슈퍼칩 + 통합 메모리 조합으로 데스크톱 폼팩터에서도 준-서버급 AI 연산 가능
- ConnectX는 단일 노드에서는 일반 네트워크 역할, 멀티노드로 확장 시 진짜 역할(RDMA 고속 통신) 발휘
- 규모 확장이 필요해지는 시점(더 큰 모델, 노드 증설)에 ConnectX의 설계 목적이 의미를 가짐

## 관련 페이지
- [DGX Spark 서빙 구조](DGX-Spark-Serving)
- [DPU 개요](DPU-개요) (ConnectX와 DPU의 관계 참고)