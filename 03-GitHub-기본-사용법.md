# GitHub 기본 사용법

이 문서는 Git과 GitHub를 처음 접하는 임직원을 대상으로, 레포지토리 개념부터 Clone·Commit·Push·Pull 기본 흐름, 브랜치와 Pull Request, Issue 활용법까지 실무자가 바로 따라할 수 있는 수준으로 단계별로 안내합니다.

## 1. 기본 개념

### 1-1. Git이란

Git은 프로젝트의 모든 변경 내용을 기록하고 추적하는 버전 관리 시스템(Version Control System)입니다. 누가, 언제, 무엇을, 왜 변경했는지 기록으로 남기며, 필요하면 언제든지 이전 버전으로 되돌릴 수 있습니다.

### 1-2. 핵심 용어

| 용어 | 설명 |
|------|------|
| **레포지토리(Repository)** | 프로젝트와 관련된 모든 파일, 폴더, 그리고 각 파일의 수정 기록을 모아 놓은 저장 공간(줄여서 "레포"라고도 부름) |
| **커밋(Commit)** | 변경 사항을 저장하는 행위. 특정 시점의 프로젝트 상태를 스냅샷처럼 기록하며, "무엇을 왜 바꿨는지" 설명하는 메시지를 함께 남김 |
| **클론(Clone)** | 원격 서버(GitHub)에 있는 프로젝트 전체(파일과 기록)를 내 컴퓨터로 복사해 오는 작업 |
| **푸시(Push)** | 내 컴퓨터에서 만든 변경 사항(커밋)을 원격 서버(GitHub)에 업로드하는 작업 |
| **풀(Pull)** | 원격 서버(GitHub)의 최신 변경 사항을 내 컴퓨터로 내려받아 반영하는 작업 |
| **브랜치(Branch)** | 기본 코드(main)에 영향을 주지 않고 별도로 작업할 수 있는 독립된 작업 흐름 |
| **Pull Request(PR)** | 한 브랜치에서 작업한 변경 사항을 다른 브랜치(주로 main)에 반영해 달라고 제안하고 리뷰받는 절차 |
| **이슈(Issue)** | 버그, 기능 요청, 할 일 등을 기록하고 추적하는 게시물 |

## 2. 레포지토리 생성

> **주의**: `github.com` 메인 화면이나 본인 개인 대시보드에서 저장소를 생성하면, Owner(소유자)가 회사 조직이 아닌 **본인 개인 계정으로 기본 선택되어 있는 경우가 흔합니다.** 이를 그대로 생성하면 업무용 코드가 개인 저장소에 저장되어 회사 자산에서 누락됩니다. 아래 2-1 절차를 따라 반드시 조직 화면에서 생성하고, 2-2에서 Owner를 재확인하시기 바랍니다.

### 2-1. 조직 저장소 화면으로 접속하기(권장 경로)

1. 회사 업무 시에는 GitHub 메인 화면 대신 조직 저장소 목록 페이지(`https://github.com/royalnco`)로 직접 접속합니다. 이 주소를 웹 브라우저 즐겨찾기(북마크)로 등록해 두면 매번 실수 없이 접근할 수 있습니다.
2. 조직 페이지의 **Repositories**(저장소) 탭을 클릭합니다.
3. 초록색 **New**(신규) 버튼을 클릭합니다. 이 경로로 생성하면 Owner가 자동으로 조직(`royalnco`)으로 지정됩니다.

### 2-2. 저장소 생성 절차

1. 레포지토리 이름을 입력합니다(예: `hello-world`).
2. **화면 최상단의 Owner(소유자) 항목이 `royalnco`로 되어 있는지 반드시 확인합니다.** 만약 본인 GitHub 사용자명으로 되어 있다면, 드롭다운을 클릭하여 `royalnco`로 변경합니다.
3. 필요하면 설명(Description)을 추가합니다.
4. 공개(Public) 또는 비공개(Private) 여부를 선택합니다. 회사 업무용 레포지토리는 원칙적으로 **Private**로 생성합니다.
5. **Add a README file**(README 추가) 옵션을 체크하는 것을 권장합니다. README는 프로젝트를 처음 접하는 사람에게 설명을 제공하는 문서입니다.
6. **Create repository**를 클릭하여 생성을 완료합니다.

### 2-3. 실수로 개인 계정에 저장소를 만든 경우

이미 개인 계정 소유로 저장소를 만들었다면, 아래 절차로 조직에 이전(Transfer)할 수 있습니다.

1. 해당 저장소의 **Settings**로 이동합니다.
2. 페이지 하단 "위험 영역(Danger Zone)"에서 **Transfer**(전송)를 선택합니다.
3. 이전할 조직명(`royalnco`)과 확인 문구를 입력하여 이전을 완료합니다.

> 저장소 이전에는 원본 저장소에 대한 Admin 권한과 대상 조직에서 저장소를 만들 수 있는 권한이 필요합니다. 절차가 막히거나 확신이 서지 않으면 관리자(정보관리팀)에게 문의하시기 바랍니다.

## 3. Clone / Commit / Push / Pull 기본 흐름

레포지토리를 만든 뒤에는 아래 흐름으로 작업합니다: **클론(가져오기) → 수정 → 커밋(저장) → 푸시(업로드)**, 그리고 다른 사람의 변경 사항을 받아올 때는 **풀(동기화)**을 사용합니다.

### 3-1. Clone (레포지토리를 내 컴퓨터로 복사)

1. GitHub 레포지토리 페이지에서 초록색 **Code** 버튼을 클릭합니다.
2. HTTPS 주소를 복사합니다.
3. 터미널(명령 프롬프트/PowerShell/Git Bash 등)에서 아래 명령을 실행합니다.

```
git clone https://github.com/조직명/레포지토리명.git
```

4. 명령이 완료되면 레포지토리 전체(파일 + 변경 기록)가 내 컴퓨터에 복사됩니다.

### 3-2. 변경 후 Commit (저장)

1. 클론한 폴더 안에서 파일을 수정합니다.
2. 터미널에서 변경 사항을 확인합니다.

```
git status
```

3. 변경된 파일을 커밋 대상으로 추가합니다.

```
git add 파일명
```
전체 변경 파일을 한 번에 추가하려면 `git add .`을 사용합니다.

4. 커밋 메시지와 함께 변경 사항을 저장합니다.

```
git commit -m "변경 내용을 설명하는 메시지"
```

### 3-3. Push (원격 서버에 업로드)

```
git push origin 브랜치명
```

이 명령을 실행하면 내 컴퓨터에서 만든 커밋이 GitHub의 원격 레포지토리에 업로드되어 다른 팀원도 볼 수 있게 됩니다.

### 3-4. Pull (원격 서버의 최신 내용 받아오기)

다른 팀원이 먼저 작업을 푸시했을 수 있으므로, 작업을 시작하기 전이나 푸시하기 전에는 항상 최신 내용을 받아오는 것이 좋습니다.

```
git pull origin 브랜치명
```

## 4. 브랜치와 Pull Request

### 4-1. 브랜치를 사용하는 이유

기본 브랜치(`main`)를 직접 수정하지 않고, 별도의 브랜치를 만들어 작업하면 기존 코드에 영향을 주지 않으면서 새로운 기능을 추가하거나 수정할 수 있습니다. 작업이 끝나면 Pull Request를 통해 `main`에 병합(Merge)합니다.

### 4-2. 새 브랜치 만들기

```
git checkout -b 새브랜치명
```

또는 GitHub 웹 화면에서 레포지토리 상단의 브랜치 드롭다운을 클릭하고 새 브랜치명을 입력하여 생성할 수도 있습니다.

### 4-3. Pull Request 생성 절차 (웹 인터페이스)

1. 작업한 브랜치를 GitHub에 Push합니다.
2. 레포지토리 페이지 상단에 표시되는 노란색 배너에서 **Compare & pull request**(비교 및 끌어오기 요청)를 클릭합니다.
3. 변경 내용을 병합할 대상 브랜치(base, 보통 `main`)와 내가 작업한 브랜치(compare)가 올바른지 확인합니다.
4. Pull Request의 제목과 설명을 작성합니다. 어떤 변경을 왜 했는지 명확히 적습니다.
5. **Create pull request**(끌어오기 요청 만들기)를 클릭합니다. 아직 작업이 끝나지 않았다면 드롭다운에서 **Create draft pull request**(초안 끌어오기 요청)를 선택할 수도 있습니다.

> 참고: GitHub CLI를 사용하는 경우 `gh pr create --base main --title "제목" --body "설명"` 명령으로도 동일하게 생성할 수 있습니다. 퍼블릭 레포지토리는 소스 브랜치에 대한 쓰기 권한이 필요하며, 조직 소유 레포지토리는 해당 조직의 멤버여야 합니다.

### 4-4. Pull Request 리뷰 절차

1. 레포지토리의 **Pull requests** 탭에서 검토할 PR을 클릭합니다.
2. **Files changed**(변경된 파일) 탭을 열어 수정 사항을 확인합니다. 파일이 많다면 한 번에 하나씩 검토하는 것이 좋습니다.
3. 특정 줄에 의견이 있으면 줄 번호에 마우스를 올려 표시되는 파란색 주석 아이콘을 클릭하고 코멘트를 남깁니다.
4. 구체적인 코드 수정을 제안하려면 **Suggest changes** 기능을 사용할 수 있습니다. 작성자가 이 제안을 그대로 커밋에 반영할 수 있습니다.
5. 검토를 마쳤으면 화면 상단의 **Review changes**(변경 내용 검토) 버튼을 클릭하고 다음 중 하나를 선택하여 제출합니다.
   - **Comment**(코멘트): 승인/반려 없이 일반 의견만 남길 때
   - **Approve**(승인): 변경 내용에 동의할 때
   - **Request changes**(변경 요청): 병합 전에 반드시 수정이 필요할 때

### 4-5. 병합(Merge)

리뷰가 승인되고 필요한 조건(리뷰 승인 수, 상태 검사 통과 등)을 모두 만족하면 **Merge pull request** 버튼을 눌러 `main` 브랜치에 병합합니다. 병합 후에는 더 이상 필요 없는 작업 브랜치를 삭제하는 것이 저장소를 깔끔하게 유지하는 데 도움이 됩니다.

## 5. Issue 활용법

Issue(이슈)는 버그, 기능 요청, 할 일 등을 기록하고 추적하는 데 사용합니다.

### 5-1. Issue 생성 방법

**레포지토리에서 직접 생성**

1. 레포지토리 페이지에서 **Issues** 탭을 클릭합니다.
2. **New issue**(새 이슈)를 클릭합니다.
3. 제목과 상세 설명을 입력하고, 필요하면 담당자(Assignee), 라벨(Label), 마일스톤(Milestone)을 지정합니다.
4. **Submit new issue**를 클릭하여 등록합니다.

**기타 생성 방법**

| 방법 | 설명 |
|------|------|
| 코멘트/코드에서 생성 | Pull Request나 파일의 특정 줄에서 "Reference in new issue"를 선택해 해당 코드와 연결된 이슈 생성 |
| GitHub CLI | `gh issue create --title "제목" --body "설명"` 명령으로 생성 |

### 5-2. 활용 팁

- 작업 범위가 큰 이슈는 이슈 본문에 체크리스트(할 일 목록)를 작성해 진행 상황을 추적할 수 있습니다.
- 이슈 작성 중 유사한 기존 이슈가 있으면 GitHub가 자동으로 중복 이슈를 제안해 주므로, 중복 등록 전에 먼저 확인하는 것이 좋습니다.
- Pull Request 설명에 `Closes #이슈번호`를 적으면 해당 PR이 병합될 때 관련 이슈가 자동으로 닫힙니다.

## 참고 자료

- [Git 정보](https://docs.github.com/ko/get-started/using-git/about-git)
- [Hello World 가이드](https://docs.github.com/ko/get-started/start-your-journey/hello-world)
- [레포지토리 빠른 시작](https://docs.github.com/ko/repositories/creating-and-managing-repositories/quickstart-for-repositories)
- [레포지토리 이전하기](https://docs.github.com/ko/repositories/creating-and-managing-repositories/transferring-a-repository)
- [Pull Request 만들기](https://docs.github.com/ko/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [Pull Request에서 제안된 변경 내용 검토하기](https://docs.github.com/ko/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/reviewing-proposed-changes-in-a-pull-request)
- [이슈 생성하기](https://docs.github.com/ko/issues/tracking-your-work-with-issues/using-issues/creating-an-issue)

---
Last Updated: 2026-08-26
