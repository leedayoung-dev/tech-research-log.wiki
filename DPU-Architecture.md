# DPU Architecture

## 아키텍처 진화 계보

DPU는 계보상 SmartNIC의 진화형
_NIC (단순 패킷 송수신)_
_→ SmartNIC (일부 오프로드 + 프로그래머블 파이프라인)_
_→ DPU (온보드 멀티코어 + 가속 엔진 + 독립 OS 실행 가능)_


DPU는 자체적으로 **ARM 등의 코어와 OS를 탑재**해, 호스트 CPU와 별개의 독립적인 컴퓨팅 도메인 형성. 물리적으로는 하나의 서버지만, 논리적으로는 "호스트용 CPU"와 "인프라 처리용 DPU"라는 **두 개의 신뢰 도메인(trust domain)**이 분리되어 존재

## 주요 오프로드 기능

| 영역 | 처리 내용 |
|---|---|
| 네트워크 스택 | TCP/IP, RDMA(RoCEv2), VXLAN 등 오버레이 네트워킹 캡슐화/역캡슐화 |
| 가상화 계층 | vSwitch/OVS, SR-IOV 기반 VF(Virtual Function) 처리 → 하이퍼바이저 오버헤드 제거 |
| 보안 | 라인 레이트(line-rate) IPsec/TLS 암복호화, Root of Trust 기반 격리 |
| 스토리지 | NVMe-oF 프로토콜 처리, 압축·중복제거(dedup), 이레이저 코딩 |

## 핵심 개념 — 오프로드를 넘어선 "CPU 바이패스"

DPU 도입의 궁극적 목표는 단순히 "CPU 부담을 DPU로 이전"하는 것이 아니라, **CPU를 데이터 경로(data path)에서 완전히 배제**하는 것

### 기존 방식
_NIC → PCIe → CPU(메모리 버퍼링) → PCIe → GPU_

CPU를 경유할 경우 컨텍스트 스위칭, 인터럽트 처리, 메모리 복사(memcpy) 오버헤드 발생

### DPU 도입 이후 (GPUDirect RDMA / GPUDirect Storage)
_NIC ↔ DPU ↔ GPU (CPU 메모리 경유 없이 DMA 직접 전송)_

GPU가 CPU 메모리를 경유하지 않고 NIC/NVMe SSD와 직접 DMA 통신 수행, 이 경로 상에서 DPU가 네트워크·보안·스토리지 오프로드 담당

## 트러스트 도메인 분리의 의미

호스트 OS가 침해당해도, DPU는 물리적으로 분리된 별도 프로세서라 보안 정책 유지 가능 → 멀티테넌트 클라우드 환경에서 하이퍼바이저/컨트롤 플레인 로직을 DPU로 격리시켜 보안성 강화 (AWS Nitro가 대표적 사례)

## 관련 페이지
- 개념 입문 → [DPU 개요](DPU-개요)
- 실제 제품/벤더 → [DPU Ecosystem](DPU-Ecosystem)
- 보안 활용 사례 → [DPU Security](DPU-Security)