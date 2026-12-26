# sql-generator

MySQL·PostgreSQL용 `CREATE TABLE` 문을 화면에서 구성하는 도구입니다. 설치 없이 브라우저에서 바로 쓸 수 있습니다.

**[사용해 보기](https://whanci.github.io/sql-generator/)**

![users 테이블을 구성하고 MySQL 문을 생성한 화면](docs/screenshot.png)

## 주요 기능

- 여러 테이블과 컬럼을 추가하고 SQL을 실시간으로 확인
- MySQL과 PostgreSQL 문법 전환
- 기본값, `ON UPDATE`, `PRIMARY KEY`, `NOT NULL`, `UNIQUE` 설정
- 다른 테이블을 참조하는 외래 키와 `ON DELETE` 동작 설정
- 타입별 길이·정밀도 입력값 검사
- 생성된 SQL 복사

## 사용 방법

1. 데이터베이스 이름을 입력합니다.
2. **+ Add Table**로 테이블을, **+ Add Column**으로 컬럼을 추가합니다.
3. MySQL 또는 PostgreSQL 탭을 고르고 **Copy**로 SQL을 복사합니다.

## 로컬에서 실행

빌드 과정이 없습니다. 저장소를 내려받아 `index.html`을 브라우저로 열면 됩니다.
