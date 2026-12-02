# Ko-RealtimeQA

한국어 **최신성(time-sensitive) QA 벤치마크**. `korea.kr`(대한민국 정책브리핑) 정책뉴스를 재료로, 모델의 지식 cutoff 이후에 일어난 사건·사실을 묻는 질문-정답 세트를 매월 발행하는 **dynamic 벤치마크**다. 각 회차는 독립 스냅샷이다.

- 라이선스: QA·원문 **CC BY 4.0** / 검색 동결본 **연구용(research use only)** / 평가 코드 **Apache-2.0** (§라이선스)
- 회차 단위: 월별 (예: `2026-06` = 2026년 6월 발행 기사 기준)
- 평가 조건: `closed` / `retrieved` / `oracle` 3종

> 이 저장소는 **데이터셋과 평가 도구**를 배포한다. 문항을 생성·검증하는 파이프라인 코드는 포함되지 않는다(§생성 방식 참조).

## 왜 필요한가

LLM은 학습 cutoff 이후의 사건·수치를 스스로 알 수 없다. 정답을 **cutoff 이후 발행 뉴스**로 구성하면 기억으로는 풀 수 없어, "최신 정보를 얼마나 잘 활용하는가"만 남는다. 정보 제공량을 바꿔(`closed` 질문만 / `retrieved` 검색 주입 / `oracle` 원문 주입) 이를 분리 측정하며, 점수는 전형적으로 `closed ≪ retrieved ≪ oracle`로 오른다.

> **예)** Q. 인사혁신처가 2026년 4월 기준으로 발표한 공무원 보수 인상률은? → A. `3.5%`

## 저장소 구조

```
Ko-RealtimeQA/
├── README.md                    데이터셋 소개·사용법 (이 파일)
├── LICENSE                      라이선스 (구성요소별)
├── release/                     회차별 데이터 (월별로 업데이트)
│   ├── 2026-06/                     과거 회차 — 정답 공개
│   │   ├── 202606_qa.jsonl              정답 포함 (채점 기준)
│   │   ├── 202606_qa_public.jsonl       정답 공란 (배포용 질문)
│   │   ├── 202606_source.jsonl          정답 출처 원문 (oracle 조건)
│   │   ├── 202606_retrieve.jsonl        웹검색 동결본 (retrieved 조건)
│   │   ├── manifest.json                메타·SHA256·라이선스
│   │   └── report.md                    운영자 평가 리포트 (주요 모델 성적)
│   ├── 2026-07/ …                   과거 회차 — 정답 공개 (구성 동일)
│   ├── 2026-08/ …                   과거 회차 — 정답 공개 (구성 동일)
│   ├── 2026-09/ …                   과거 회차 — 정답 공개 (구성 동일)
│   ├── 2026-10/ …                   과거 회차 — 정답 공개 (구성 동일)
│   └── 2026-11/ …                   현재 회차 — gold 정답 `_qa`만 보류, 나머지(`_qa_public`·`_source`·`_retrieve`·report) 공개
├── eval/
│   ├── evaluate.py              단독 실행 평가·제출 스크립트 (requests만 필요)
│   ├── sample_submission.jsonl  제출 포맷 예시
│   └── <YYYY-MM>/               evaluate.py 실행 결과 (자동 생성)
└── docs/
    └── SUBMISSION.md            제출·채점 방식
```

## 평가 조건

| 조건 | 주입 자료 | 의미 |
|---|---|---|
| **closed** | 없음(질문만) | 모델 내부 지식만으로 답 |
| **retrieved** | 웹검색 top-10 동결본 | 고정 검색 결과 주입 (전 모델 동일 → 공정·재현) |
| **oracle** | 정답 출처 원문 | 성능 상한선 |

판정은 LLM judge가 **Relaxed / Strict / 환각률**로 매긴다. 상세는 [docs/SUBMISSION.md](docs/SUBMISSION.md).

---

## 리더보드 (주요 모델, relaxed / strict / 환각률 %)

운영자가 회차별로 주요 모델을 직접 평가한 결과. 전 모델에서 `closed ≪ retrieved ≪ oracle`.

### 2026-11 (n=230)
| 모델 | closed | retrieved | oracle |
|---|---|---|---|
| GPT-5.6 Sol | 30.9 / 23.0 / 8.3 | 78.7 / 71.7 / 7.0 | 100.0 / 96.1 / 3.9 |
| GPT-5.6 Terra | 24.8 / 19.6 / 5.2 | 78.7 / 72.2 / 6.5 | 99.6 / 94.8 / 4.8 |
| Gemini 3.8 Flash | 18.7 / 14.8 / 4.3 | 75.2 / 66.1 / 9.1 | 99.1 / 92.6 / 6.5 |
| Gemini 3.1 Pro (Preview) | 14.3 / 10.4 / 3.9 | 73.5 / 63.9 / 9.6 | 97.8 / 92.2 / 5.7 |
| Claude Opus 5 | 10.9 / 8.7 / 2.2 | 73.9 / 52.2 / 21.7 | 98.7 / 78.3 / 20.4 |
| Claude Haiku 4.5 | 4.3 / 3.5 / 1.3 | 70.4 / 57.0 / 13.5 | 94.3 / 86.5 / 7.8 |
| **평균** | **17.3** | **75.1** | **98.3** |

> `closed`는 지식 순위가 아니다(모르면 거부 vs 추측하는 행동 차이). 능력 비교는 `retrieved`/`oracle` 기준.
> 2026-11부터 Gemini 3.5 Flash(평가 경로에서 제공 중단)를 Gemini 3.8 Flash로 교체했다.
> 이전 회차 성적은 각 `release/<월>/report.md` 참조.

## 빠른 시작 — 내 모델 평가

`eval/evaluate.py` 하나로 실행된다(저장소 불필요, `requests`만 필요). **회차(월)만 지정**하면 그 회차에 정답이 있는지로 자동 분기한다.

```bash
# 과거 회차(정답 공개) → 답변 생성 + 채점 + 리포트
python eval/evaluate.py --month 2026-06 \
  --model-base-url https://<host>/v1 --model-name <내-모델-id> --model-key <KEY> \
  --upstage-key <UPSTAGE_KEY>

# 현재 회차(정답 미공개) → 답변만 생성해 제출 파일 (채점 키 불필요)
python eval/evaluate.py --month 2026-11 \
  --model-base-url https://<host>/v1 --model-name <내-모델-id> --model-key <KEY>
```

- 정답(`_qa.jsonl`)이 있으면 **채점 + 리포트**(`report.md`), 없으면 **제출 파일**(`submission_<조건>.jsonl`)만 생성한다.
- 결과는 **`eval/<YYYY-MM>/`** 에 저장된다.
- 후보 모델이 OpenAI 호환 엔드포인트가 아니면 스크립트의 `call_candidate` 한 곳만 자신의 추론으로 교체하면 된다.

## 운영 방식

- **매월**: 새 회차의 **질문(`_qa_public`)·원문(`_source`)·검색 동결본(`_retrieve`)**과 주요 모델 리더보드를 공개한다. 오염 방지를 위해 **우리가 생성한 gold 정답(`_qa`)만 보류**한다(원문 기사는 이미 공개된 korea.kr 웹 문서라 보류 대상이 아니다).
- **창 종료(익월)**: 평가 창이 닫히면 보류했던 **gold 정답(`_qa`)까지 공개**하며, 그 회차는 재현·연구용 과거 회차가 된다.
- **채점**: 현재 회차는 **제출형**으로 운영한다(모델 답변 제출 → 운영자가 보류된 정답으로 채점). 과거 회차는 정답이 공개되어 자율 채점이 가능하다. 상세는 [docs/SUBMISSION.md](docs/SUBMISSION.md).

## 생성 방식

문항은 뉴스 원문에서 자동 생성·검증된다. 요지는 **정답을 먼저 확정한 뒤 그 답을 묻는 질문을 만드는 역방향 생성** + **다지표·왕복 재풀이 자동 검증**으로, 최신성 없는 문항과 정답 누설을 앞단에서 차단한다. **생성·검증 파이프라인의 실행 코드·프롬프트는 공개하지 않는다**(벤치마크 무결성 보호).

## 라이선스

| 구성요소 | 라이선스 | 비고 |
|---|---|---|
| QA·원문 (`_qa` / `_qa_public` / `_source`) | **CC BY 4.0** | korea.kr 정책뉴스(공공누리 제1유형) 기반. 외부 기고, 타 언론 전재 기사, 사진 등 제3자 저작물은 원저작자 권리 |
| 검색 동결본 (`_retrieve`) | **연구용(research use only)** | 제3자 웹 문서 본문 포함. 저작권은 각 원저작자에게 있음. 평가 재현과 비상업 연구에만 사용, 상업적 이용과 별도 재배포 금지 |
| 평가 코드 (`eval/`) | **Apache-2.0** | |

회차별 파일 단위 라이선스와 SHA256 체크섬은 각 `release/<월>/manifest.json` 참조. 전문은 [LICENSE](LICENSE).

### 삭제 요청 (takedown)

검색 동결본과 원문에 포함된 문서의 권리자가 삭제를 원하면 해당 문서 URL과 함께 아래 주소로 연락하거나 이 저장소에 이슈를 남겨 주시기 바란다. 확인 후 해당 문서의 본문을 제거한다(평가 구조 유지를 위해 URL·제목은 남길 수 있음).

## 참고한 연구

이 벤치마크의 회차 운영 방식과 검색 동결본(`_retrieve`) 구성은 영어 벤치마크 **RealTime QA**를 참고했다. 데이터와 코드는 독립적으로 제작했다.

- 저장소: https://github.com/realtimeqa/realtimeqa_public
- 논문: Kasai et al., *RealTime QA: What's the Answer Right Now?*, NeurIPS 2023 Datasets and Benchmarks Track. [arXiv:2207.13332](https://arxiv.org/abs/2207.13332)

```bibtex
@inproceedings{kasai2023realtime,
  title     = {RealTime {QA}: What's the Answer Right Now?},
  author    = {Kasai, Jungo and Sakaguchi, Keisuke and Takahashi, Yoichi and Le Bras, Ronan and Asai, Akari and Yu, Xinyan and Radev, Dragomir and Smith, Noah A. and Choi, Yejin and Inui, Kentaro},
  booktitle = {Thirty-seventh Conference on Neural Information Processing Systems Datasets and Benchmarks Track},
  year      = {2023}
}
```

## 지원 (Acknowledgement)

이 성과는 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행된 연구임 (RS-2024-00338140, 생성형 언어모델의 지속가능성과 시간의 흐름에 따른 최신성 반영을 위한 학습 및 활용 기술 개발)

This work was supported by Institute of Information & communications Technology Planning & Evaluation (IITP) grant funded by the Korea government (MSIT) (No. RS-2024-00338140).

문의: taehwan.oh@upstage.ai
