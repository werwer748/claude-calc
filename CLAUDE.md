# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

단일 HTML 파일(`index.html`)로 구성된 계산기 웹앱. 빌드 도구, 번들러, 패키지 매니저 없음.

## Running

```bash
open index.html
```

## Architecture

`index.html` 한 파일에 HTML / CSS / JS가 모두 포함된 구조.

**계산기 상태 (JS 전역 변수)**
- `current` — 현재 입력 중인 숫자 문자열
- `previous` — 연산자 입력 전 저장된 피연산자
- `operator` — 현재 선택된 연산자 (`+`, `-`, `*`, `/`)
- `shouldReset` — 다음 숫자 입력 시 `current`를 초기화할지 여부 (연산자 입력 직후 true)

**주요 함수**
- `input(digit)` — 숫자 입력
- `setOp(op)` — 연산자 설정, 연속 계산 시 `calculate(true)` 선행 호출
- `calculate(silent)` — 계산 수행. `silent=true`이면 expression 표시 안 함 (연속 연산용)
- `updateDisplay(val)` — 12자 초과 시 `toPrecision`으로 축약

## Design System

**픽셀/도트 레트로 테마**
- 폰트: `Press Start 2P` (Google Fonts CDN)
- 배경: 크림색(`#fdf6e3`) + 도트 패턴 (`radial-gradient`)
- 버튼 그림자: `box-shadow: 3px 3px 0 <border-color>` (픽셀 3D 효과), 클릭 시 `translate(2px, 2px)`
- LCD 디스플레이: 연두색(`#c8e6a0`) + CSS 스캔라인 오버레이

**버튼 색상 규칙**
| 클래스 | 용도 | 배경색 |
|--------|------|--------|
| `.btn-num` | 숫자 | 흰색 |
| `.btn-op` | 연산자 | 노란색 `#ffe082` |
| `.btn-fn` | AC / +/− / % | 하늘색 `#b3e5fc` |
| `.btn-eq` | = | 코랄 `#ff7043` |

## TODO

작업 진행 현황은 `TODO.md` 참조. 완료 항목은 `[o]`, 미완료는 `[ ]`로 표시.ㅇ

## 프롬프트 대화 언어 규칙

한글로 답변하고 코드 설명도 한국어로 작성. 기술 용어는 영어로 유지 (예: "box-shadow", "toPrecision").