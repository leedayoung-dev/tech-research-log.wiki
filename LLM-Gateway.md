# LLM Gateway

## 개요

LLM Gateway는 **여러 LLM 제공자(OpenAI, Anthropic, 로컬 모델 등)에 대한 호출을 하나의 통합된 인터페이스로 관리하는 중간 계층(미들웨어)**

애플리케이션이 각 LLM 제공자의 API를 직접 호출하는 대신, Gateway를 거쳐서 호출 → 라우팅, 인증, 비용 관리, 로깅 등을 한 곳에서 일괄 처리 가능

## 왜 필요한가

- 여러 LLM 제공자/모델을 함께 사용하는 환경에서, 애플리케이션마다 제공자별 API 스펙을 각각 대응해야 하는 비효율 발생
- API 키를 여러 애플리케이션에 분산 관리하면 보안 관리가 어려워짐
- 비용/사용량을 제공자별로 따로 추적해야 하는 번거로움
- 특정 제공자 장애 시 대체 경로(fallback)가 없으면 서비스 전체가 중단될 위험

## 핵심 기능

| 기능 | 설명 |
|---|---|
| 라우팅(Routing) | 요청을 적절한 LLM 제공자/모델로 분배 |
| 인증/API 키 관리 | 애플리케이션이 아닌 Gateway 레벨에서 API 키를 중앙 관리 |
| Rate Limiting | 사용자/애플리케이션별 호출 빈도 제한 |
| 캐싱(Caching) | 동일/유사 요청에 대한 응답을 재사용해 비용·지연 절감 |
| Fallback | 특정 제공자 장애 시 다른 제공자/모델로 자동 전환 |
| 비용/사용량 추적 | 토큰 사용량, 비용을 제공자·사용자 단위로 집계 |
| 로깅/관측성(Observability) | 요청-응답 로그, 지연시간, 에러율 모니터링 |

## 기본 아키텍처 흐름

- 클라이언트(애플리케이션) → LLM Gateway → 여러 LLM 제공자(OpenAI, Anthropic, 로컬 vLLM 서버 등)
- Gateway 단계에서 인증, 라우팅 정책, 로깅이 일괄 적용된 뒤 실제 제공자로 요청 전달
- 응답도 동일하게 Gateway를 거쳐 클라이언트로 반환, 이 과정에서 로그/메트릭 기록

## 대표적인 구현체 (참고용)

| 종류 | 예시 |
|---|---|
| 오픈소스 LLM 전용 Gateway | LiteLLM, Portkey |
| 범용 API Gateway의 AI 확장 | Kong AI Gateway, Cloudflare AI Gateway |

## 보안 관점에서의 역할

LLM Gateway는 보안 측면에서도 중요한 **1차 통제 지점(enforcement point)** 역할을 수행

- API 키를 애플리케이션 코드에 흩어두지 않고 Gateway에서 중앙 관리
- 민감 정보(PII) 마스킹을 Gateway 단계에서 선제적으로 적용 가능
- 프롬프트 인젝션 등 비정상 요청 패턴을 로깅/탐지하는 지점으로 활용 가능

> 보안 자동화와의 연계는 [Security Automation](AI-Security-Automation) 페이지에서 추가로 다룰 예정

## 참고 자료
- LiteLLM 공식 문서
- Portkey 공식 문서