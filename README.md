# 하루5문제 — Haru5

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-v3.10-blue.svg)](CHANGELOG.md)
[![GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-brightgreen.svg)](https://k1772006519.github.io/haru5-exam/)

> **Haru5 — Korean civil-service exam prep, 5 questions a day.**
> A single-file web app for past exam questions (9th-grade, 7th-grade 2nd stage, police, fire service) with flashcards, spaced repetition, and a wrong-answer notebook. No server, no install — open `index.html` in a browser.
>
> **하루5문제 — 공무원 시험 기출 문제 학습 앱.**
> 9급 국가직 · 7급 2차 · 경찰 · 소방 기출 문제를 매일 5문제씩 풀며 준비합니다. 단일 HTML 파일로 동작합니다. 서버도, 설치도 필요 없습니다.

**Live demo:** https://k1772006519.github.io/haru5-exam/
*(GitHub Pages 활성화 후 열리는 링크입니다. 아직 Pages가 활성화되지 않았다면 이 링크는 열리지 않을 수 있습니다.)*

**Current version: v3.10** · **2,900 questions total** (9th-grade: 824) · **1,697 concept notes**

---

## What it is / 어떤 앱인가요

Haru5 is a study app built around official past exam questions published by Korean public exam authorities. It is designed for daily, short study sessions: 5 questions a day, with review scheduled over 1 / 3 / 7 / 14 / 30 days.

하루5문제는 공식 기출 문제 원문을 바탕으로 만든 학습 앱입니다. 하루 5문제씩 풀고, 간격 반복(1 / 3 / 7 / 14 / 30일)으로 복습합니다.

### Exams covered / 다루는 시험

- 9급 국가직 (국어, 2017–2026)
- 7급 2차 (행정법 · 경제학 · 행정학 · 헌법 — 순환 출제, 지문이 긴 문항은 제외)
- 경찰 (경찰학 위주, 형사법 · 헌법 주 1회 확장 시도)
- 소방 (소방관계법규 · 소방학개론 · 행정법총론 — 지문이 긴 문항은 제외)

> Exam dates are estimates unless officially announced. See the notes in the app for the confirmed dates only.
> 시험일은 공식 발표된 것만 확정입니다. 나머지는 예상치입니다.

## Features / 기능

- **Past-exam questions — 2,900 questions** (9th-grade 824 as of v3.10)
- **Concept notes — 1,697 summaries**
- **Flashcards** — flip cards to memorise concepts
- **Spaced repetition** — review schedule at 1 / 3 / 7 / 14 / 30 days
- **Wrong-answer notebook** — add a memo to any question you got wrong and review it later
- **Statistics dashboard** — accuracy by subject, study streak, review progress
- **Pre-written AI explanations** — every question has a pre-written explanation and an error-report function. There is no live LLM call at runtime.

## How to use / 사용 방법

### Option A — Try it in the browser (no install)

1. Open the live demo: https://k1772006519.github.io/haru5-exam/
2. Choose an exam (9급 / 7급 2차 / 경찰 / 소방).
3. Solve 5 questions a day. Your progress is saved in your browser (`localStorage`).

### Option B — Run it locally

1. Download or clone this repository.
2. Open `index.html` in a browser (Chrome / Edge / Safari).
3. Choose an exam and start. No server, no build step, no install.

```bash
git clone https://github.com/k1772006519/haru5-exam.git
cd haru5-exam
# Open index.html in your browser — that's it.
```

### Daily Shorts

The same questions are published as one-question Shorts every morning on YouTube **@haru5munje** — 06:30 9급, 07:00 7급 2차, 07:30 경찰, 08:00 소방 (KST).

- https://www.youtube.com/@haru5munje

## Question sources / 문항 출처

Questions are based on official past exam papers published by:

- 인사혁신처 — `gongmuwon.gosi.kr` (9급 · 7급)
- 경찰청 — `gosi.police.go.kr` (경찰)
- 소방 — `gongmuwon.gosi.kr` 소방 영역 (119gosi.kr is no longer reachable; the official successor is the gongmuwon.gosi.kr fire-service section)

Explanations are pre-written static text, not generated at runtime. See [CONTRIBUTING.md](CONTRIBUTING.md) for the verification rule: **a question is only added to the app after AI verification is complete.**

## Project status / 프로젝트 상태

- **Current release:** v3.10 (2026-12-12) — see [CHANGELOG.md](CHANGELOG.md) and [Releases](https://github.com/k1772006519/haru5-exam/releases)
- **License:** MIT — see [LICENSE](LICENSE)
- **Contributing:** see [CONTRIBUTING.md](CONTRIBUTING.md)
- **Security:** see [SECURITY.md](SECURITY.md)
- **Native app:** Android / iOS native app versions are in preparation. (No release yet — do not treat this as an available download.)

## Contributing / 기여하기

Contributions are welcome — bug reports, question corrections, and documentation fixes. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. In short:

1. Open an issue before a large change.
2. Do not add a question to the app before its AI verification is complete.
3. Do not invent question data, statistics, or sources. Cite the official past-paper source for every question.

## License / 라이선스

MIT License — see [LICENSE](LICENSE).

## Contact / 문의

Please use [GitHub Issues](https://github.com/k1772006519/haru5-exam/issues). Do not include personal information (real name, phone number, email address) in issues or pull requests.
