# 1. 이슈 생성

새로운 기능을 개발하거나 버그를 발견했을 때 이슈를 생성합니다.

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FzCVJb%2FbtsQPqsOChN%2FAAAAAAAAAAAAAAAAAAAAAAw4xQp1KGzuU6WBJTL0H4s8foovXj4DASOL01G9rsMr%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3Dvuw0JZljCqlRk0xoVKGjfTH027Y%253D)

`New issue` 버튼을 누른 뒤 이슈 템플릿을 선택합니다.

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FzMYMu%2FbtsQMZb9Vfc%2FAAAAAAAAAAAAAAAAAAAAAP97dc_TkD6zn2HnihxAGS0B_9ZB38vwvXKCwIv7qnX8%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3D7MfnX80JhRpPRujZuw0fHGhELFs%253D)

**노란 영역**

- 이슈 타이틀, 설명을 작성합니다.

**주황 영역**

- `Assigness` → 담당자 설정
- `Labels` → 이슈에 맞게 라벨 자동 선택
- `Type` → 이슈에 맞는 타입 선택
    - Bug
    - Feature
    - Task
- Projects → `Rolling - 롤링` 선택
- Milestone → `Rolling 프로젝트` 선택

# 2. 프로젝트 연동

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FcMnKrm%2FbtsQONIwAaA%2FAAAAAAAAAAAAAAAAAAAAABsnUwvM0RciZAZWEgmXQJbHzx9ybqs5Qk3pkTU9PRiQ%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3DSUrpIW9T7iy0Bvk0bkSh%252BGXNs24%253D)

이슈 생성 후 우측 패널에서 `Start Date`와 `End Date`, `Status`를 선택합니다.

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2Fb2OD0K%2FbtsQM0PEL00%2FAAAAAAAAAAAAAAAAAAAAAHU3JuZ0cckynFfFXGhe11jNGUVg9UzO0NtAyNKjVuzl%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3DXtaAnRWUujFFNqfY5MV3jLWDJaY%253D)

[프로젝트 페이지](https://github.com/orgs/Sprint-19-Rolling/projects/1/views/1)와 연동된 모습을 확인할 수 있습니다.

작업 진행 중이라면 `In Progress`로 옮겨주세요!

# 3. PR과 관련된 이슈

```markdown
<!-- PR 제목은 생성한 이슈와 동일하게 작성해 주세요. ex) ✨ Feat: 로그인 페이지 UI 구현 -->

## 🔗 이슈 번호
<!-- PR과 연관된 이슈 번호를 작성해 주세요. ex) #1 -->
<!-- 이슈가 해결되지 않은 상태로 PR을 업로드한다면 close를 지워주세요. -->

- close #이슈번호

## ✨ 작업한 내용
<!-- 작업한 내용을 작성해 주세요 .-->

## 💁 Review Point
<!-- 코드리뷰가 필요한 부분이 있다면 작성해 주세요. -->

## 💡 참고사항
<!-- 추가로 작성할 내용이 있다면 작성해 주세요. -->
```

PR을 올릴 때는 PR 템플릿을 사용합니다.

```
- close #1 // 자동으로 이슈가 닫힙니다.
- #1 // 아직 해결하지 못하고 PR을 올리는 경우 close를 제거해주세요.
```

작업을 완료하고 PR을 올릴 때 연관된 issue의 번호를 작성해 주세요.

`close`를 입력하면 자동으로 이슈가 닫히고

Projects의 상태가 `Done`로 변화합니다.

# 4. PR과 연관되지 않은 이슈

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2Fr8zqZ%2FbtsQMJtSfkT%2FAAAAAAAAAAAAAAAAAAAAAKqAtanG_P1OrRjMbzBT4FC0WeRK7WG6HK9_DyxUR5Uu%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3D3uwhsxMDBgvVNUrJUrtVJEiIHHo%253D)

작업을 완료하고 `Close issue` 버튼을 누르면

자동으로 Projects의 상태가 `Done`으로 변화합니다.

# 5. 마일스톤

![image.png](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdna%2FUU6vJ%2FbtsQOb30j0j%2FAAAAAAAAAAAAAAAAAAAAAHv5EfhJpfujqHvSPf-1oKhUG0fnT3ELtpEneL7Fpk4x%2Fimg.png%3Fcredential%3DyqXZFxpELC7KVnFOS48ylbz2pIh7yKj8%26expires%3D1759244399%26allow_ip%3D%26allow_referer%3D%26signature%3Dm5F7BmZL2z3%252FhuMqDMHgZ2qihhA%253D)

마일스톤은 이슈 등록 시 연결만 해주면 자동으로 반영됩니다.