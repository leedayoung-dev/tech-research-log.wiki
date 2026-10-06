# DPU Ecosystem

## 범용/상용 DPU (구매 가능)

| 벤더 | 제품명 | 특징 |
|---|---|---|
| NVIDIA (Mellanox 인수) | BlueField-2 / BlueField-3 | 가장 널리 알려진 DPU, ARM 코어 + ConnectX NIC 결합, DOCA SDK 제공 |
| AMD (Pensando 인수) | AMD Pensando DPU | 원래 Pensando 스타트업 제품 |
| Marvell | OCTEON 10 DPU | LiquidIO 스마트NIC 계보에서 발전, 통신사 장비에 다수 활용 |
| Intel | IPU (Infrastructure Processing Unit) | DPU와 동일 개념, 명칭만 다름 |
| Corigine (구 Netronome) | Agilio SmartNIC/DPU | 스마트NIC 초기 시장 개척 기업 |
| Kalray | MPPA 기반 DPU | 프랑스 스타트업, 스토리지 가속 특화 |

## 클라우드 사업자 자체 커스텀 DPU (외부 미판매)

| 사업자 | 제품/기술명 | 특징 |
|---|---|---|
| AWS | Nitro System | EC2의 네트워킹·스토리지·보안 오프로드 전담, DPU 개념의 원조 격 |
| Google Cloud | Mount Evans IPU | Intel과 공동 개발 |
| Microsoft Azure | Fungible 기반 기술 | Fungible 인수를 통해 확보 |
| Alibaba Cloud | CIPU | X-Dragon 아키텍처 기반 자체 설계 |

## 생태계 특징

- 명칭은 벤더마다 다르지만(DPU/IPU/CIPU) 모두 동일 개념(네트워크·스토리지·보안 오프로드 전용 프로세서)
- 2022~2023년 인수합병 활발 (AMD-Pensando, Microsoft-Fungible 등) → 시장 초기 단계이나 전략적 중요도 높음
- SDK 생태계 성숙도가 채택률을 좌우하는 경향 (예: NVIDIA DOCA의 완성도가 BlueField 확산에 기여)

## 관련 페이지
- 아키텍처 원리 → [DPU Architecture](DPU-Architecture)
- Kubernetes 연계 → [DPU + Kubernetes](DPU-Kubernetes)

## 참고 자료
- 각 벤더 공식 제품 페이지 (NVIDIA, AMD, Marvell, Intel 등)