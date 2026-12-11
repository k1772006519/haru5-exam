# Contributing to 하루5문제 (Haru5)

Thank you for considering a contribution. This project is a Korean civil-service exam prep app. Please read this file before opening an issue or a pull request.

기여해 주셔서 감사합니다. 이슈나 PR을 열기 전에 이 문서를 먼저 읽어 주세요.

## How to contribute / 기여 방법

1. **Open an issue first** for anything larger than a typo fix — a new feature, a new exam track, or a bulk question change. Use the issue templates in `.github/ISSUE_TEMPLATE/`.
2. **Fork the repository**, make your change on a branch, and open a pull request using the PR template in `.github/PULL_REQUEST_TEMPLATE.md`.
3. **Keep changes small and reviewable.** One PR should do one thing.
4. **Do not include personal information** (real name, phone number, email address) in issues, PRs, or code.

## Question verification rule / 문항 검증 규칙 (필수)

This is a hard rule for this project:

- **A question is added to the app only after its AI verification is complete. Do not add unverified questions.**
- **문항은 AI 검증이 모두 완료된 뒤에만 앱에 반영합니다. 검증이 끝나지 않은 문항은 반영하지 않습니다.**
- Do not edit the live app file directly with an unverified change. Propose the change in an issue or PR first, and apply it in the next version.
- Every question must cite its source: the official past-paper origin (e.g. 인사혁신처 `gongmuwon.gosi.kr`, 경찰청 `gosi.police.go.kr`). Do not invent question text, answers, explanations, or statistics.
- If a question's passage is too long for the Shorts format, it is excluded from Shorts — it is not shortened by inventing a shorter passage.

## What we accept / 받는 기여

- Bug reports (use the bug report template)
- Question error reports — wrong answer, wrong explanation, wrong source citation (use the question-error template, and include the question ID if you know it)
- Documentation fixes (README, CHANGELOG, comments)
- UI / accessibility improvements that do not change question data

## What we do not accept / 받지 않는 기여

- Fabricated questions, fabricated statistics, fabricated contributors or usage numbers
- Unverified questions added straight to the app
- Changes that add personal information, credentials, or payment details
- Large rewrites without an issue discussion first

## Pull request process / PR 절차

1. Fill in the PR template: what changed, why, how it was tested, and which issue it closes (if any).
2. For question changes, list the source and the verification status.
3. A maintainer reviews the PR. Merging is at the maintainer's discretion; meeting a checklist does not guarantee a merge.

## Code of conduct / 행동 규칙

Be respectful. Do not post other people's personal information. Report security issues privately — see [SECURITY.md](SECURITY.md), not a public issue.
