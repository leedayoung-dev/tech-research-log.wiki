# DPU Security

## Zero Trust와 트래픽 구조

| 트래픽 종류 | 방향 | 기존 방어 방식 |
|---|---|---|
| North-South | 외부 ↔ 내부 | 중앙 방화벽/어플라이언스가 길목에서 검사 |
| East-West | 내부 ↔ 내부(서버 간) | 전통적으로 거의 검사 안 함 |

Zero Trust는 **East-West 트래픽까지 검사**하려는 접근인데, 이 구간은 트래픽 양이 훨씬 많아 중앙 방화벽 한 대로 전부 처리 시 병목 발생 가능

## DPU 기반 보완 방식 — 분산 방화벽
_중앙 방화벽 (North-South 담당, 그대로 유지)_
_서버1(DPU) ↔ 서버2(DPU) ↔ 서버3(DPU)_
_(East-West 트래픽을 서버 단위로 새롭게 검사 — 기존엔 없던 방어선 추가)_


핵심: **DPU가 중앙 방화벽을 대체하는 게 아니라, 기존에 없던 East-West 방어선을 추가하는 다층 방어(defense-in-depth) 구조**

### 분산 방화벽이 제공하는 효과
- East-West 트래픽에 대한 검사 사각지대 해소
- 서버 한 대가 뚫려도 다음 서버로의 확산 방지 (마이크로세그멘테이션)
- 호스트 OS 침해 시에도 DPU는 물리적으로 분리된 별도 프로세서라 보안 정책 유지

## NVIDIA BlueField의 Zero Trust / Restricted Mode

BlueField에는 **Zero Trust / Restricted Mode** 존재 — 호스트가 DPU의 핵심 기능(포트 소유권, 하드웨어 카운터, 펌웨어 플래싱 등)에 접근하지 못하도록 제한 가능. 즉 "DPU에서 방화벽 실행" 수준을 넘어, **DPU 자체를 호스트와 분리된 독립 보안 경계**로 활용하는 구조까지 지원

## 정리 — 올바른 포지셔닝

> DPU는 방화벽·마이크로세그멘테이션·IDS/IPS 같은 보안 기능을, 호스트와 분리된 데이터 경로에서 실행하는 **보안 enforcement point**로 활용 가능. 중앙(perimeter) 방화벽을 대체하는 게 아니라 함께 쓰는 다층 방어 구조

## 관련 페이지
- 실제 벤더 통합 사례 → [Enterprise Cases](DPU-Enterprise-Cases)
- 아키텍처 원리 → [DPU Architecture](DPU-Architecture)