# 설명
- 이 프로젝트는 [JavaScipt/Express로 구현되어 있던 백엔드](https://github.com/Together42/backend)를 TypeScipt/NestJS로 리팩토링하는 프로젝트입니다.
- API와 DB도 재설계했으며, 변경 사항은 각각 [API 변경 사항](https://github.com/Together42/nest-backend/wiki/API-%EB%B3%80%EA%B2%BD-%EC%82%AC%ED%95%AD)과 [DB 변경 사항](https://github.com/Together42/nest-backend/wiki/DB-%EB%B3%80%EA%B2%BD-%EC%82%AC%ED%95%AD) 페이지에서 서술합니다.

<br />

# 규칙
## 회의
- 최소 주 1회 오프라인 정기회의를 합니다.
- 모여서 코드리뷰를 진행하고 PR을 승인합니다.
- 각자 고민했던 사항을 공유합니다.

## 컨벤션
### Commit
- 영어만 사용합니다.
- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) 규칙을 따릅니다.
- VSCode를 사용하시는 분들은 Conventional Commits 익스텐션을 사용하시는 것도 좋습니다.

### Branch
- 영어만 사용합니다.
- [main](https://github.com/Together42/nest-backend/tree/main) 브랜치는 운영서버 배포, [dev](https://github.com/Together42/nest-backend/tree/dev) 브랜치는 개발서버 배포에 활용합니다.
- main이 디폴트 브랜치, dev는 main에서 분기된 브랜치입니다.
- 새로운 브랜치를 만들때는 dev로 부터 분기합니다. 개발 완료후에는 dev로 병합하고, 추후 dev에서 main으로 최종 병합합니다.
- 브랜치 이름은 [issue](https://github.com/Together42/nest-backend/issues) 번호를 활용하여 짓습니다. ex) `{issue 번호}-{issue 내용 요약}`
- 참고로 issue 내용 자체는 한글/영어 제약없이 자유롭게 작성합니다.

### Linter
- [.prettierrc](https://github.com/Together42/nest-backend/blob/main/.prettierrc) 와 [.eslintrc.js](https://github.com/Together42/nest-backend/blob/main/.eslintrc.js) 을 공유하여 사용합니다.

<br />

# Contributors
- [gychoi](https://github.com/sideseal)
- [jwoo](https://github.com/Jiwon-Woo)
- [seowokim](https://github.com/seo-wo)
