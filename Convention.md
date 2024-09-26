### Code convention

---

- [Google java format](https://github.com/google/google-java-format)

- Naming convention
    - 도메인명+행위(Create/Read/Update/Delete)+Request/Response)

<h3>Branch Strategy</h3>
<hr>
<ul>
<li>
<p>GitLab Flow</p>

branch | des
-- | --
main | 배포용 브랜치
dev | 개발 머지용 브랜치(from main branch)
feature | 기능 개발용 브랜치(from develop branch)
hotfix | 버그 처리 브랜치(from main branch)


</li>
<li>
<p>신규 기능 개발 브랜치 생성 시 반드시 develop에서 진행</p>
</li>
<li>
<p>develop에 머지 후 featrue 브랜치 제거</p>
</li>
</ul>
<!-- notionvc: cb3dbc3a-532d-42a9-bb96-87a56e3bfe7c -->

### PR Strategy

---

- PR시 팀원의 리뷰가 필요할 경우 요청하기
- PR 내용에는 반드시 해당 기능의 테스트 포함

- PR Template
    
    ```jsx
    <!-- 제목은 `[#이슈번호] 제목` 으로 작성한다. ex) [#8] 결제 기능 -->
    
    ### 🌱 작업 사항 
    
    ### ❓ 리뷰 포인트
    <!-- ex) query가 너무 많이 나가는 것 같아요 -->
    <!-- ex) service 로직 너무 뚱뚱해요 -->
    <!-- ex) 테스트 어떤가요. -->
    ### 🦄 관련 이슈
    resolves #이슈번호 <!-- pr이 머지되면 이슈가 자동으로 close되게 합니다. 만약 자동 close를 하지 않고 이슈만 링크한다면 resolves를 삭제한다.-->
    ```
    

### **Issue Template**

---

```jsx
---
name: bakclog template
about: 프로덕트 백로그를 등록합니다.
title: ''
labels: ''
assignees: ''

---

### 🚀 목적

### 🔗 작업

### ✅ 완료조건

### ⏰ 예상 소요 기간
```

### Commit convention

---

```jsx
🚧 Commit Convention -- 이슈에 트래킹 하고 싶으면 커밋메시지에 #이슈번호 붙이기 
init: branch 추가시 초기 설정
setup: 프로젝트 세팅
add: 새로운 기능 추가
fix: 코드 수정
bug: 버그 수정
docs: 문서 수정
style: 코드 formatting, 세미콜론 누락, 코드 자체의 변경이 없는 경우
refactor: 코드 리팩토링
test: 테스트 코드, 리팩토링 테스트 코드 추가
chore: 패키지 매니저 수정, 그 외 기타 수정 ex) .gitignore
design: CSS 등 사용자 UI 디자인 변경
comment: 필요한 주석 추가 및 변경
rename: 파일 또는 폴더 명을 수정하거나 옮기는 작업만인 경우
remove: 파일을 삭제하는 작업만 수행한 경우
!BREAKING: 커다란 API 변경의 경우
!HOTFIX: 급하게 치명적인 버그를 고쳐야 하는 경우
```

### Server Port

---

- eureka server : 19090
- gateway server : 19091
- user server : 19092
- order server : 19093
- hub server : 19094
- company server : 19095
- auth server : 19096
- delivery server : 19097
- notification server : 19098
