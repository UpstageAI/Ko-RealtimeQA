# 평가 리포트 — Ko-RealtimeQA 2026-11 (v1)

- **입력**: `release/2026-11` · 문항 n=230 (2026-11-02 - 11-30 기사, 기사당 1문항)
- **생성**: solar-pro4 (루브릭 동일) · **검색 동결**: 2026-12-01 (Daum top-10)
- **모델**: 6종 · **조건**: closed / retrieved / oracle · 후보 = Timely Router
- **판정**: LLM-as-judge = solar-pro3, Relaxed / Strict + 환각률(=relaxed 1 & strict 0)

## 1. 결과 (relaxed / strict / 환각률, %)

| 모델 | tier | closed | retrieved | oracle |
|---|---|---|---|---|
| Claude Opus 5 | sota | 10.9% / 8.7% / 2.2% | 73.9% / 52.2% / 21.7% | 98.7% / 78.3% / 20.4% |
| Claude Haiku 4.5 | cheap | 4.3% / 3.5% / 1.3% | 70.4% / 57.0% / 13.5% | 94.3% / 86.5% / 7.8% |
| GPT-5.6 Sol | sota | 30.9% / 23.0% / 8.3% | 78.7% / 71.7% / 7.0% | 100.0% / 96.1% / 3.9% |
| GPT-5.6 Terra | cheap | 24.8% / 19.6% / 5.2% | 78.7% / 72.2% / 6.5% | 99.6% / 94.8% / 4.8% |
| Gemini 3.1 Pro (Preview) | sota | 14.3% / 10.4% / 3.9% | 73.5% / 63.9% / 9.6% | 97.8% / 92.2% / 5.7% |
| Gemini 3.8 Flash | cheap | 18.7% / 14.8% / 4.3% | 75.2% / 66.1% / 9.1% | 99.1% / 92.6% / 6.5% |
| **평균** | | **17.3%** | **75.1%** | **98.3%** |

> 셀 = relaxed / strict / 환각률. 전 모델에서 `closed ≪ retrieved ≪ oracle` 단조 증가가 정상.

## 2. 최신성 격차와 헤드룸

| 모델 | 검색이득 Δ(closed→retrieved) | 헤드룸(oracle−retrieved) |
|---|---:|---:|
| Claude Haiku 4.5 | +66.1% | 23.9% |
| Claude Opus 5 | +63.0% | 24.8% |
| Gemini 3.1 Pro (Preview) | +59.1% | 24.3% |
| Gemini 3.8 Flash | +56.5% | 23.9% |
| GPT-5.6 Terra | +53.9% | 20.9% |
| GPT-5.6 Sol | +47.8% | 21.3% |

> **검색이득 Δ** = 검색 의존도(클수록 폐쇄형에서 모르던 걸 검색으로 메움). **헤드룸** = 완벽 컨텍스트(oracle) 대비 실제 검색이 남기는 손실.

## 3. 도메인별 분석 (전 모델 평균 relaxed %)

| 도메인 | 문항 | closed | retrieved | oracle |
|---|---:|---:|---:|---:|
| economy | 108 | 16.7% | 72.7% | 97.7% |
| society | 86 | 18.0% | 79.5% | 98.6% |
| diplomacy | 25 | 21.3% | 75.3% | 99.3% |
| culture | 11 | 9.1% | 63.6% | 98.5% |

## 4. 카테고리별 분석 (전 모델 평균 relaxed %)

| 카테고리 | 문항 | closed | retrieved | oracle |
|---|---:|---:|---:|---:|
| Factoid | 153 | 15.8% | 73.7% | 98.3% |
| Temporal | 67 | 19.7% | 77.4% | 98.3% |
| Causal | 10 | 25.0% | 80.0% | 98.3% |

> 비고: 이번 회차부터 Gemini 3.5 Flash(평가 경로에서 제공 중단)를 Gemini 3.8 Flash로 교체. gemini-3.1-pro-preview closed 조건에서 4/230건이 빈 응답이라 오답으로 채점됨. 영향 ≤1.7pt.
