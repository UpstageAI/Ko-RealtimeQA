# 평가 리포트 — Ko-RealtimeQA 2026-10 (v1)

- **입력**: `release/2026-10` · 문항 n=227 (2026-10-01~30 기사, 기사당 1문항)
- **생성**: solar-pro4 (루브릭 동일) · **검색 동결**: 2026-11-03 (Daum top-10)
- **모델**: 6종 · **조건**: closed / retrieved / oracle · 후보 = Timely Router
- **판정**: LLM-as-judge = solar-pro3, Relaxed / Strict + 환각률(=relaxed 1 & strict 0)

## 1. 결과 (relaxed / strict / 환각률, %)

| 모델 | tier | closed | retrieved | oracle |
|---|---|---|---|---|
| Claude Opus 5 | sota | 13.2% / 10.6% / 3.1% | 77.5% / 60.4% / 17.2% | 98.2% / 81.9% / 16.3% |
| Claude Haiku 4.5 | cheap | 3.1% / 3.1% / 0.0% | 76.7% / 69.6% / 7.0% | 96.5% / 91.2% / 5.7% |
| GPT-5.6 Sol | sota | 36.1% / 28.6% / 7.9% | 83.7% / 80.2% / 3.5% | 99.1% / 94.3% / 4.8% |
| GPT-5.6 Terra | cheap | 29.1% / 26.4% / 3.5% | 82.8% / 76.7% / 6.2% | 100.0% / 96.5% / 3.5% |
| Gemini 3.1 Pro (Preview) | sota | 16.3% / 12.3% / 4.8% | 77.5% / 73.6% / 4.4% | 98.7% / 94.7% / 4.0% |
| Gemini 3.5 Flash | cheap | 22.9% / 19.4% / 4.0% | 76.2% / 70.5% / 5.7% | 98.7% / 93.4% / 5.3% |
| **평균** | | **20.1%** | **79.1%** | **98.5%** |

> 셀 = relaxed / strict / 환각률. 전 모델에서 `closed ≪ retrieved ≪ oracle` 단조 증가가 정상.

## 2. 최신성 격차와 헤드룸

| 모델 | 검색이득 Δ(closed→retrieved) | 헤드룸(oracle−retrieved) |
|---|---:|---:|
| Claude Haiku 4.5 | +73.6% | 19.8% |
| Claude Opus 5 | +64.3% | 20.7% |
| Gemini 3.1 Pro (Preview) | +61.2% | 21.1% |
| GPT-5.6 Terra | +53.7% | 17.2% |
| Gemini 3.5 Flash | +53.3% | 22.5% |
| GPT-5.6 Sol | +47.6% | 15.4% |

> **검색이득 Δ** = 검색 의존도(클수록 폐쇄형에서 모르던 걸 검색으로 메움). **헤드룸** = 완벽 컨텍스트(oracle) 대비 실제 검색이 남기는 손실.

## 3. 도메인별 분석 (전 모델 평균 relaxed %)

| 도메인 | 문항 | closed | retrieved | oracle |
|---|---:|---:|---:|---:|
| economy | 114 | 20.8% | 75.9% | 98.5% |
| society | 88 | 20.1% | 83.7% | 98.9% |
| culture | 19 | 15.8% | 70.2% | 96.5% |
| diplomacy | 6 | 22.2% | 100.0% | 100.0% |

## 4. 카테고리별 분석 (전 모델 평균 relaxed %)

| 카테고리 | 문항 | closed | retrieved | oracle |
|---|---:|---:|---:|---:|
| Factoid | 148 | 17.8% | 78.8% | 99.1% |
| Temporal | 68 | 19.1% | 79.9% | 97.1% |
| Causal | 11 | 57.6% | 77.3% | 100.0% |
