## 전체
- 컬렉션은 복수형으로 표현
- 리소스에 대한 행위는 method로 표현
- 임시로 운영을 중지한 게시판(board) API는 제외

<br/>

## auth
### 변경 전
<img width="809" alt="스크린샷 2024-01-06 오후 5 02 16" src="https://github.com/Together42/nest-backend/assets/74581396/5ee4a26b-0c38-47cf-b577-7a5af10ff69d">

### 변경 후
<img width="809" alt="스크린샷 2024-01-06 오후 5 40 36" src="https://github.com/Together42/nest-backend/assets/74581396/67b16935-0069-4eea-8c22-8af40cc50955">

### 변경 사항
- 자체 로그인에서 구글 OAuth로 대폭 수정 예정
- 구글 OAuth 도입으로 몇 가지 API 삭제
  - 인증 메일 보내기 ( `/auth/mail` )
  - 메일 검증 ( `/auth/cert` )
  - 내 비밀번호 수정 ( `/auth/password/{id}` )
- 사용하지 않는 API 삭제
  - 전체 유저 목록 조회 ( `/auth/userList` )
  - 특정 유저 조회 ( `/auth/userInfo/{id}` )
- 자기 자신의 정보를 조회하는 `/auth/me` 는 user에 더 어울리는 거 같아 `/users/me`로 변경
- 리프레시 토큰을 새로 발급해주는 `/auth/refresh` API 추가

<br/><br/>

## together → meetups
### 변경 전
<img width="809" alt="스크린샷 2024-01-06 오후 5 03 58" src="https://github.com/Together42/nest-backend/assets/74581396/0ea46688-ecaa-4c9b-bdbd-047e3c08c0af">

### 변경 후
<img width="809" alt="스크린샷 2024-01-06 오후 5 04 32" src="https://github.com/Together42/nest-backend/assets/74581396/61ec8a93-b7db-48ec-9899-598dd73eff61">

### 변경 사항
- `/together` → `/meetups`로 변경
  - together 의 의미가 모호하다고 느껴서 변경
- **POST** `/together/register` → `/meetups/:id/attendance` (특정 이벤트 참석)
  - 특정 이벤트에 대한 참석이므로 id를 포함하여 계층 구조 표현
  - DB나 로테이션에서 참석을 표현할 때 사용하는 용어인 attend의 명사형 사용
- **DELETE** `/together/unregister/{id}` → `/meetups/:id/attendance` (특정 이벤트 취소)
  - 특정 이벤트 참석 api와 통일성 부여
- **POST** `/together/matching` → `/meetups/:id/matching` (특정 이벤트 팀 매칭)
  - 특정 이벤트에 대한 팀 매칭이므로 id를 포함하여 계층 구조 표현
- **GET** `/together/matching/{id}` & **GET** `/together/matching` API 삭제
  - **GET** `/meetups/matching/{id}` API와 유사함
- **GET** `/together/point` → `/users/ranking` 이동
  - 유저의 랭킹을 조회하는 API 이므로 유저쪽으로 이동

<br/><br/>

## user → users
### 변경 전
<img width="809" alt="스크린샷 2024-01-06 오후 5 05 41" src="https://github.com/Together42/nest-backend/assets/74581396/82a97a6a-dc14-4c04-b8b3-d7ffc89dcc5b">

### 변경 후
<img width="809" alt="스크린샷 2024-01-06 오후 5 05 57" src="https://github.com/Together42/nest-backend/assets/74581396/95ed1d79-8157-4013-afe8-b06e6eb8d35a">

### 변경 사항
- 유저 목록 조회( `/user/userList` ) 안써서 삭제
- 유저의 사서 활동 여부를 수정하는 **PATCH** `/users/activity` API 추가

<br/><br/>

## rotation → rotations
### 변경 전
<img width="809" alt="스크린샷 2024-01-06 오후 5 06 36" src="https://github.com/Together42/nest-backend/assets/74581396/9c9f6c06-0b48-4543-9955-62924b0b7804">

### 변경 후
<img width="809" alt="스크린샷 2024-01-06 오후 5 07 30" src="https://github.com/Together42/nest-backend/assets/74581396/722cae18-25e9-4e0b-bf57-57edf275cfe8">

### 변경 사항
- **GET** `/rotations/today` (당일 사서 조회) API 추가
  - 사서 로테이션 조회 API에서도 뽑아낼 수 있는 정보이지만, 사용처가 달라 새로 추가
- `/attend` -> `/attendance` 동사대신 명사형으로 표기
- **PATCH** `/rotation/update` → `/rotations/:id` (사서 로테이션 확정일 수정)
  - 행동(update)은 url이 아닌 method(PATCH)로 표현
- **DELETE** `/rotation/update` → `/rotations/:id` (본인 로테이션 확정일 삭제)
  - 행동은 url이 아닌 method로 표현하며, 정확한 의미표현을 위해 method는 DELETE로 결정
- **GET** `/rotations/today` (본인 로테이션 추가) API 추가
  - 달력에서 바로 자신의 근무를 추가할 때 **PATCH** `/rotation/update` → `/rotations/:id`를 사용함
  - 하지만 생성과 수정 사이에는 차이점이 있는데, 바로 인가 부분이다.
  - 수정은 타인의 근무 일정도 가능하지만 생성은 본인 것만 가능해야하므로, API를 두개로 분리한다.
