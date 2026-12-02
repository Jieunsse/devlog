# devlog

공개 학습 기록 저장소입니다. 포트폴리오·기술 블로그 사이트([Jieunsse/jieunsse-blog](https://github.com/Jieunsse/jieunsse-blog))의 원본 기록을 여기에 둡니다.

민감 정보는 올리지 마세요. 반드시 [RULES.md](./RULES.md)를 읽은 뒤에 기록을 추가하세요.

## 이 레포의 목적

학습과 개발을 하면서 생긴 짧은 기록을 남깁니다. BlogBot은 이 기록을 수집해 블로그 글과 포트폴리오 초안으로 가공하고, `jieunsse-blog`에 draft pull request를 엽니다. 게시 여부는 사용자가 검토한 뒤에 결정합니다.

## 기록 방법

1. [templates/devlog-entry.md](./templates/devlog-entry.md)를 복사합니다.
2. `logs/YYYY/MM/YYYY-MM-DD-slug.md` 경로에 저장합니다. 예: `logs/2026/12/2026-12-02-nextjs-mdx.md`
3. 올리기 전에 [RULES.md](./RULES.md)의 금지 항목에 해당하지 않는지 확인합니다.

하루 몇 줄이면 충분합니다. 정리되지 않은 메모도, 민감 정보만 빼면 여기에 둬도 됩니다.

## BlogBot이 하는 일

- 매주 이 레포의 기록을 읽고 글감 후보(제목안, 근거 기록, 예상 독자)를 제안합니다.
- 사용자가 고른 항목만 `jieunsse-blog`에 초안 PR로 만듭니다.
- 회사 코드, 내부 정보, 비밀, 개인 정보로 보이는 내용은 초안에 넣지 않고 사용자에게 확인합니다.
- 원본 기록을 `jieunsse-blog`에 그대로 복사하지 않습니다.

## 비밀 검사

실수로 키가 올라가지 않도록 GitHub secret scanning과 push protection을 설정에서 켜 주세요. 이 레포에는 gitleaks GitHub Actions 워크플로도 포함되어 있습니다.
