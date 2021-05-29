# issue Template

<!-- 
상대방을 이해시킬 수 있는 정도의 커뮤니케이션이라면, 템플릿은 절대적으로 따르지 않아도 됩니다.
다만, (간단 혹은 복잡한) 이슈에 따라서 최소한의 규칙을 통해 상대방의 이해를 돕는 커뮤니케이션을 지향합니다.
-->

<!--- 현재 프로젝트 상황에 대해서 설명 (있는 그대로) -->
### AS-IS

<!--- 이슈가 마무리 되었을 때의 프로젝트 상황에 대한 설명 (미래의) -->
### TO-BE

# commit Template

<br>--- 커밋 컨벤션 ---
<br>[현재 이슈 번호] 주제(Class/File명) : 본문 꼬리말 (관련 이슈 번호)
<br>예) [#1] feat : 회원가입 기능 (#2)

--- 주제 List ---
<br>feat : 새로운 기능 추가</br>
<br>fix : 버그 수정</br>
<br>refactor : 프로덕션 코드 리펙토링, 새로운 기능이나 버그 수정없이 현재 구현을 개선한 경우</br>
<br>style : 코드 포맷팅(오타 수정, 변수명 변경등), 세미콜론 누락, 코드 변경이 없는 경우</br>
<br>docs : 문서 추가, 수정, 삭제</br>
<br>test : 테스트코드, 리펙토링 테스트 코드 추가, 수정, 삭제</br>
<br>chore : 빌드 업무 수정, 패키지 매니저 수정</br>
<br>comment : 필요한 주석 추가 및 변경</br>
<br>rename : 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우</br>
<br>remove : 파일을 삭제하는 작업만 수행하는 경우</br>

<br>--- 주제 ---</br>
<br>1. 주제 작성시 50자 이내로 작성합니다.</br>
<br>2. 제목 끝에 마침표를 넣지 않습니다.</br>
<br>3. 제목은 명령문으로 사용하며 과거형을 사용하지 않습니다.</br>
<br>4. 주제의 괄호안에 적는 Class/File명은 선택사항이므로 작성할 필요는 없습니다.</br>

<br>--- 본문 ---</br>
<br>1. 본문 작성시 제목과 본문 사이를 빈 행으로 구분합니다.</br>
<br>2. 각 행은 길이는 72자 이하로 제한합니다.</br>
<br>3. 어떻게 보다는 무엇과 왜를 설명합니다.</br>
<br>4. 본문 내용은 선택사항이므로 모든 커밋에 본문 내용을 작성할 필요는 없습니다.</br>

<br>--- 꼬리말 ---</br>
<br>1. 관련 이슈를 참조하는데 사용됩니다.</br>
<br>2. 관련된 이슈 번호를 적고, 여러개 적어도 상관 없습니다.</br>
<br>3. 선택사항이므로 모든 커밋에 꼬리말을 작성할 필요는 없습니다.</br>

# pull Request Template

<!--- The issue this PR addresses (이 PR이 다루는 문제) -->
Fixes #6

* 어떤 이슈에 해당하는 PR 인지 명시하여 해결하려는 문제가 무엇이었는지 파악하기 쉽게 했습니다.
* 내용의 형식은 우리가 심각하게 지켜야 할 규칙이 있지 않기 때문에 템플릿에 내용을 끼워 맞추면서 리소스를 낭비하는 것 보다 자유도를 주어 작성하도록 했습니다.
    * 만약 우리 프로젝트에 규칙이 생기고 커뮤니케이션에 문제가 생기면 템플릿에 필히 작성해야 하는 항목을 추가하는 방향으로 진행하려 합니다.

해당 키워드는 PR 을 생성할 때, 본문에 `Fixies #6` 처럼 적어 놓으면 리뷰가 끝나고, 성공적으로 `merge`가 이루어지면 해당 이슈가 자동으로 닫히게 됩니다.

</br>

깃헙 공식 문서에서는 [Linking a pull request to an issue](https://docs.github.com/en/github/managing-your-work-on-github/managing-your-work-with-issues-and-pull-requests/linking-a-pull-request-to-an-issue) 로 설명하고 있습니다.

1.  PR 에 단순히 이슈 번호로 (어떤 이슈에 대한 PR인지) 연결하는 기능
2.  _to automatically close the issue when the pull request is merged._ 
(PR이 병합 될 때 자동으로 문제를 닫습니다.)

두가지 기능을 제공하고 있습니다.

</br>

❗️ 주의할 점은 자동으로 이슈를 닫는 2번 기능인데, PR 이 **'default branch'** 로 병합 되어야 동작합니다.

> **'default branch'**
보통 Repository 를 생성하면 'default branch' 는 `main` 이 됩니다.
우리 프로젝트의 경우 'default branch' 를 `develop` 으로 변경했습니다.

</br>

또한 PR을 생성하고 PR 페이지에서 우측 옵션 중  'Linked issues' 라는 것이 있는데 여기서 병합 시, 닫고자 하는 이슈를 클릭해 주면 됩니다.

![Screen Shot 2021-05-22 at 1 06 11 AM](https://user-images.githubusercontent.com/20623970/119166695-e7ffdd80-ba99-11eb-80bf-9ad4d38089ee.png)

</br>

+ 'Fixies' 키워드 말고도 아래의 키워드를 사용할 수 있습니다.

```
- close
- closes
- closed
- fix
- fixes
- fixed
- resolve
- resolves
- resolved
```
