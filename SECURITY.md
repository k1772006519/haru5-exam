# Security Policy — 하루5문제 (Haru5)

## Supported versions / 지원 버전

| Version | Supported |
| ------- | --------- |
| v3.9 (current) | Yes |
| Older versions | No — please update to the current release |

## Reporting a vulnerability / 취약점 신고

If you find a security vulnerability, **do not open a public GitHub issue**.

보안 취약점을 발견하면 공개 이슈를 열지 말고, 아래 방법으로 비공개로 알려 주세요.

- Open a **private** report via GitHub's "Report a vulnerability" (Security tab → "Report a vulnerability"), or
- Contact the maintainer through a GitHub issue that contains **no vulnerability details** — just ask for a private contact channel.

Please include: what the issue is, where it is (file / version), and how to reproduce it, without including personal data.

## What this app does and does not collect / 개인정보

- This app is a single static HTML file. It has **no server, no account, and no backend**.
- Study progress is saved only in the user's own browser (`localStorage`). It is not sent anywhere by this app.
- This repository contains **no personal information, no credentials, and no payment details**. Do not add any.
- The app contains pre-written explanations. It makes **no live LLM / API call at runtime**.

## Scope / 범위

This policy covers this repository (`k1772006519/haru5-exam`) only. It does not cover the YouTube channel, the native app builds, or any third-party service linked from the README.
