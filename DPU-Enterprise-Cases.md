# Enterprise Cases

DPU 기반 보안·네트워킹이 실제 상용 제품에 통합된 사례 정리

## VMware NSX + NVIDIA BlueField

VMware **vSphere Distributed Services Engine**을 통해 NSX의 네트워킹·보안 서비스를 BlueField-2 DPU로 오프로드하는 구조 공식 지원

**기존 구조**
<img width="480" height="130" alt="image" src="https://github.com/user-attachments/assets/32c2336b-5247-4b01-a8aa-48d5bbf5ecbb" />

**DPU 적용 후 구조**
<img width="510" height="270" alt="image" src="https://github.com/user-attachments/assets/c515e9a5-a442-45d9-b3c1-1b7d399f6d02" />


핵심은 **Distributed Firewall** — VMware·NVIDIA 공동 테스트에서, 수천 개 방화벽 규칙이 걸린 환경에서도 BlueField 오프로드로 높은 네트워크 처리 성능 유지 검증

## Akamai Guardicore Segmentation + NVIDIA BlueField

Akamai가 **Guardicore Segmentation과 BlueField DPU 통합** 발표. 목적은 에이전트 설치가 어려운 **OT/ICS(산업 제어) 환경까지 hardware-isolated, agentless Zero Trust segmentation** 확장

추가로 BlueField-4 + DOCA 기반 **AI Factory용 workload-aware segmentation**도 발표된 바 있으나, 발표 당시 "향후 제공 예정"으로 명시되어 있어 **실제 상용 적용 여부는 별도 확인 필요**

## 두 사례의 공통점

| 구분 | VMware NSX | Akamai Guardicore |
|---|---|---|
| 접근 방식 | 기존 NSX 보안 기능을 DPU로 오프로드 | 세그멘테이션 정책을 DPU 데이터 경로에서 강제 적용 |
| 주요 타겟 | 일반 데이터센터 서버 | 에이전트 설치 어려운 OT/ICS까지 확장 |
| 공통 목표 | East-West 트래픽에 대한 하드웨어 기반 격리/검사 | 동일 |

## 시사점

두 사례 모두 **중앙 방화벽(perimeter)을 대체하는 게 아니라, 기존에 없던 East-West 보안 계층을 하드웨어 수준에서 추가**하는 방향. 실제 벤더 레퍼런스가 쌓이고 있다는 점에서, DPU 기반 분산 보안이 개념 단계를 지나 상용화 단계로 진입하고 있음을 보여주는 사례

## 관련 페이지
- 개념적 배경 → [DPU Security](DPU-Security)