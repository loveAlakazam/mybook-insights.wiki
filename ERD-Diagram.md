## ERD Diagram

- [ERD Diagram 작업링크](https://dbdiagram.io/d/my-insights-6877aebef413ba35082ff89a)

<img width="600" alt="my-insights" src="https://github.com/user-attachments/assets/b777777b-dc83-49b6-8fbf-d28e18fdc025" />

## 모델 설계

### 1. 기록(diary)

- 제목(최대: 100자): `title`
- 소감(최대: 200자): `thoughts`
- 기록날짜(YYYY-mm-dd): `written_at`
- 완독여부 (완독: true / 진행중: false): `is_finished`
- 읽은 페이지수: `read_page`

### 2. 회원(user)

- 닉네임(최대20자) : `nickname`
- 이메일(최대100자/ 고유): `email` 
- 비밀번호(최소 8자/최대 20자): `password`
- 역할 `role`
  - 일반회원: `GENERAL`
  - 관리자: `ADMIN`

### 3. 도서(book)

- 도서명: `name`
- 저자: `author`
- 이미지: `thumbnail`
- 전체페이지수: `total_pages`
- 상세설명: `detail_contents`

