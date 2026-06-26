Wine Sensing API: 스마트 와인 품질 관리 플랫폼

## 1. Architecture & Tech Stack
  **FastAPI:** `async/await` 구조로 대량의 센서 데이터 유입 시 병목 해소 및 Pydantic으로 엄격한 입력값 검증
  
  **MongoDB Atlas (NoSQL):** RDBMS Lock 현상을 피하고 초당 입력이 빈번한 시계열 센서 로그를 빠르게 적재하는 환경 구축
  
  **AWS EC2 & S3:** Security Group으로 인바운드 접근을 통제하고, 무거운 라벨 이미지는 S3에 독립 저장하여 메인 서버 트래픽 최소화

## 2. Core Business Logic
  **시계열 품질 판별 알고리즘:** 센서 로그를 역추적하여 연속된 온도 상승 노출을 감지하고, 와인 유통 상태를 A/B/C 등급으로 자동 산출
  
  **초개인화 큐레이션 파이프라인:** 유저 상세 조회 기록을 DB Aggregation으로 그룹화하여 최적의 취향 카테고리를 매칭하는 추천 로직 구현
  
  **다중 복합 검색 및 실시간 랭킹:** 이름, 지역, 카테고리를 아우르는 다중 필드 검색 지원 및 조회수 기반 실시간 인기 랭킹 시스템 연동

## 3. Security & Stability
  **인프라 접근 통제 (Zero-Trust):** DB IP Whitelist 적용 및 핵심 Credential 정보(DB URI, S3 URL 등)를 `.env` 파일로 완벽 격리
  
  **ReDoS 공격 선제 방어:** 다중 검색 라우터에 `re.escape()`를 적용하여 악성 특수문자 패턴 무력화 및 무한 쿼리로 인한 DB 부하 차단
  
  **OOM 트래픽 통제:** API 페이징(Pagination) Limit 상한선을 50으로 강제 제한하여, 대규모 데이터 덤프 악성 트래픽 사전 방어
