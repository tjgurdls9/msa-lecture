# msa-lecture

SKALA MSA 실습. Spring Cloud 기반 마이크로서비스 5개를 Eureka 서비스 디스커버리와 API Gateway 뒤에 두고, Kafka로 서비스 간 이벤트를 주고받는 수강신청 도메인 예제입니다.

프론트엔드는 Vue 3, 전체 스택은 `docker compose` 한 번으로 기동됩니다.

## 구성

| 서비스 | 포트 | 역할 |
|---|---|---|
| api-gateway | 8080 | 단일 진입점 — 모든 요청은 게이트웨이를 거침 |
| auth-server | 9000 | OAuth2 인증, JWT 발급 |
| eureka-server | 8761 | 서비스 등록·디스커버리 |
| user-service | 8081 | 회원 |
| course-service | 8082 | 강의 |
| enrollment-service | 8083 | 수강신청 — Kafka Producer |
| payment-service | 8084 | 결제 |
| recommend-service | 8085 | 추천 (Python) — Kafka Consumer |
| vue-frontend | 3000 | 프론트엔드 |

인프라는 MariaDB(`3379:3306`)와 Kafka(`9092`)를 씁니다.

기동 순서는 `depends_on`으로 묶여 있습니다. MariaDB·Kafka → Eureka → Auth Server → API Gateway + 4개 서비스 → Recommend Service 순입니다.

수강신청이 완료되면 enrollment-service가 `enrollment.completed` 이벤트를 Kafka로 발행하고, recommend-service가 이를 구독해 추천에 반영합니다.

## 저장소에서 제외한 것

도커 이미지 아카이브(`infra-images.tar`, `msa-lecture-images.tar.gz`, 분할 파일 `.part.*` — 합 약 2.7G)는 `docker compose build`로 재생성 가능해 추적하지 않습니다. `docker load`를 쓰려면 강의에서 배포된 tar 파일을 따로 받아 루트에 두세요.

빌드 산출물(`build/`, `bin/`, `.gradle/`, `node_modules/`)과 강의 제공 실습 가이드 PDF도 제외했습니다.

## 설정값 안내

`docker-compose.yml`과 `.env`에 들어 있는 DB 비밀번호(`SqlDba-1`)와 OAuth 클라이언트 시크릿(`web-secret`)은 **로컬 실습 전용 기본값**입니다. 전부 localhost 대상이며 실제 서비스 자격증명이 아닙니다.

---

# 실행 가이드 (강의 배포 원본)

# The following practice code is intended for educational purposes only. For contact :  audit@korea.ac.kr, Sungryel Lim Ph.D

# This practice code is not a completed commercial version but has been developed for educational purposes; supplementation is required depending on the deployment objective for use as a commercial service.

# 전체 백엔드 기동 순서 (depends_on 기반)
MariaDB / Kafka (인프라)
  → Eureka (서비스 등록)
    → Auth Server (인증)
      → API Gateway + 4개 서비스
        → Recommend Service

# 공통 이미지 파일 로드 (API Gateway, Auth Server)
docker load -i infra-images.tar

# msa-lecture/auth-server:1.0 등 태그 확인
docker images

## 프로젝트 루트에서 (초기 트러블슈팅/리빌드 고려, 캐시 없이 빌드, 컨테이너는 묶어서 백그라운드로 실행)
docker compose build --no-cache
docker compose up -d

## 또는 한줄로
docker compose build --no-cache && docker compose up -d

# 로그 확인
## 전체 로그 한번에 보기
docker compose logs -f

## 또는 개별 컨테이너 로그 보기
docker compose logs -f [서비스명]

docker compose logs -f mariadb
docker compose logs -f kafka
docker compose logs -f eureka-server
docker compose logs -f auth-server
docker compose logs -f api-gateway
docker compose logs -f user-service
docker compose logs -f course-service
docker compose logs -f enrollment-service
docker compose logs -f payment-service
docker compose logs -f recommend-service

# 전체 종료 (또는 컨테이너 빌드 중, 실패 시에 기존 컨테이너 정리)
docker compose down

# 서버 기동 상태 확인
http://localhost:8761/

# 프론트엔드 실행
## 로컬 실행 방법
cd vue-frontend
npm install
npm run dev

## 브라우저에서 접속
http://localhost:3000 

## 로컬 환경 파일

환경 파일은 실습 기본값을 담은 `.env.example`로 관리합니다. 최초 실행 전에 복사합니다.

```sh
cp recommend-service/.env.example recommend-service/.env
cp vue-frontend/.env.example vue-frontend/.env
```

개인 `.env`는 로컬에 보존하고 Git에서 제외합니다.
