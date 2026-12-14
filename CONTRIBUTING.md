# 기여 안내

이 저장소는 Codex가 사용하는 연구 스킬 패키지입니다. 연구 계약은 `SKILL.md`, 세부 절차는 `references/`에 있습니다. 변경은 그 계약을 약화하지 않는 방향이어야 하며, 문서와 코드가 서로 다른 말을 하게 두지 않습니다.

## 이슈 제보

- 재현에 필요한 만큼만 적습니다: 스킬 버전(`SKILL.md`의 `metadata.version`), 커밋 해시, 운영체제, Python 버전, 실행한 명령, 반환된 상태와 종료 코드.
- 연구 실행 폴더, 근거 장부, 전역 색인 DB(`research-index.sqlite3`), 수집한 원문에는 개인 자료와 제3자 저작물이 들어 있습니다. 공개 이슈에 그대로 올리지 말고 같은 문제를 만드는 최소 재현으로 대체합니다.
- 보안 취약점이나 프라이버시 문제는 공개 이슈 대신 [SECURITY.md](SECURITY.md)의 경로로 제보합니다.

## 변경 제안

1. `main`에서 브랜치를 만들고 변경 범위를 좁게 유지합니다. 열려 있는 PR과 겹치는 대규모 재작성은 이슈로 먼저 논의합니다.
2. 표준 라이브러리 회귀시험을 실행합니다. 네트워크와 모델을 쓰지 않으며 Python 3.10 이상에서 동작합니다.

```bash
python3 -B -m unittest discover -s evals -p 'test_*.py'
```

   실제 고정 리비전 토크나이저 검사는 선택 사항이고 Transformers가 있는 별도 환경이 필요합니다. 기본 실행은 캐시만 사용합니다.

```bash
python3 evals/check_tokenizer.py
python3 evals/check_tokenizer.py --allow-download
```

   GitHub CI는 Python 3.10·3.12·3.14 회귀시험과 토크나이저 검사를 분리해 실행합니다(`.github/workflows/regression.yml`).
3. 커밋 메시지는 현재 이력의 접두어를 따릅니다: `fix:`, `test:`, `ci:`, `chore:`, `docs:`.
4. PR 본문에는 변경 목적, 호환성·보존 영향(색인 스키마, 벡터, 기록 형식, 상태 코드), 실제 수행한 검증과 **미수행 범위**를 적습니다.

## 근거 검증 원칙

- 주장과 수치는 실제로 실행한 결과에만 근거해 적습니다. 실행하지 않은 모델 검색 순위나 에이전트 연구 행동 평가는 미수행으로 남깁니다.
- 회귀시험의 `CharacterTokenizer`와 가짜 벡터는 시험 장치입니다. 이를 실제 언어 검색 성능으로 표현하지 않습니다(`evals/rubric.md`).
- 실패를 통과로 바꾸기 위해 검사 범위나 증거 수준을 낮추지 않습니다. 평가 기준은 결과를 본 뒤 바꾸지 않습니다.
- 구조 검사 통과는 사실의 진실성, 실제 정독, 독립 검토를 보증하지 않습니다. 새 검사를 추가하면 이 한계를 같은 문서에 함께 적습니다.
- 기록 형식, 명령, 상태 코드가 바뀌면 `README.md`, `SKILL.md`, 해당 `references/` 문서를 같은 PR에서 갱신합니다.

## 저장소에 넣지 않는 것

연구 실행 폴더(`work/`), 수집 저장소(`collection/`), 색인 DB(`*.sqlite3`), 의미 환경(`semantic-env/`), 개인 설정(`.env`, `~/.config/my-dear-research-center/settings.json`)은 포함하지 않습니다. `.gitignore`가 일부를 막지만 커밋 전에 `git status`로 확인합니다.

상류 코드, 모델 가중치, 개인 환경은 포함하지 않습니다. 방법론 출처 고지는 `references/third-party-notices.txt`를 따릅니다.

## 라이선스

기여는 `LICENSE`의 MIT 라이선스로 배포되는 데 동의하는 것으로 봅니다.
