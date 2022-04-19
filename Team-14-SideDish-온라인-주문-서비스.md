## 🧑🏻‍💻👩🏼‍💻 `Team-14` 멤버(4)
|  | Nick | github ID | MBTI |
| --- | --- | --- | --- |
| BE | Tany | juni8453 | ISTP |
|  | Sally | sally-ksh | INTJ |
| FE | 옐로우 | sangbeomheo | INFP |
|  | Jamie | mina-gwak | ISFJ |


---

[팀별 일정 공유표](https://docs.google.com/presentation/d/1TldOx7uXfZGjRzDtaXrcWvS8JRQyYwl3OTWYIrAuxYc/edit?usp=sharing)

---
#### 📌 `팀 그라운드 룰`
1. 데일리 스크럼 시간에 두 마디 이상 꼭 말하기.
2. 6시 퇴근시간 지키기.
3. 회의는 필요할때 유연하게 진행
4. 오후 5:30 에 모여서 각 팀 별 진행사항 파악, 공유시간 가지기.

#### 📚 `Git Branch 전략`
1. **main**(기준) 역할은 `team-14` 브랜치이다.
2. **main** 에서 개발할 브랜치인 `develop` 을 생성한다. 
    - PR 용으로 사용하는 FE, BE develop 브랜치가 있다
    - 개발자들은 이 브랜치를 베이스로 개발한다
    - 예) BE 는 `develop-BE` 를 베이스로 기능개발 브랜치를 딴다.

1. 개발할 기능이 생기면 **issue** 를 작성한다
    **issue convention** 참고
2. 생성된 issue 고유번호로 feature 를 생성한다
    예) issue 고유번호가 #1 인 경우 `feature-1`

```text
main
 ㄴ develop
     ㄴ develop-BE
         ㄴ feature-1
         ㄴ feature-2

     ㄴ develop-FE
         ㄴ feature-1
         ㄴ feature-2
```
---
#### 📚 `Issue 컨벤션`
```text
제목: [FEAT] (iOS) 기능제목

## 💡 issue
[FEAT] CollectionView 구현

## 📝 todo
[ ] 작업1
[ ] 작업2
[ ] 작업3
```
#### 📚 `Commit 컨벤션`
- `feat`: 새로운 기능을 추가할 경우
- `fix`: 버그를 고친 경우
- `docs`: 문서 수정한 경우
- `style`: 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
- `refactor`: 프로덕션 코드 리팩터링
- `test`: 테스트 추가, 테스트 리팩터링 (프로덕션 코드 변경 없음)
- `chore`: 빌드 테스크 업데이트, 패키지 매니저 설정할 경우 (프로덕션 코드 변경 없음)
- `design`: CSS 등 사용자 UI 디자인 변경

```text
키워드: 작업 제목 (#이슈번호)
//공백//
자세한 내용 

예) 
feat: 컬렉션뷰 ViewController 에 적용 (#1)

Todo list 를 보여줄 컬렉션뷰를 ViewController 에 적용했다.
```