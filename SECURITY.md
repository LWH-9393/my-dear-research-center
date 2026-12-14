# 보안 정책

## 지원 범위

`main` 브랜치와 최신 릴리스(1.5.0)를 기준으로 확인합니다. 이전 버전에서 발견한 문제는 최신 버전에서도 재현되는지 먼저 확인해 주세요.

## 제보 경로

보안 취약점이나 프라이버시 문제는 **공개 이슈로 올리지 마세요.** 저장소 관리자(GitHub 프로필 [@LWH-9393](https://github.com/LWH-9393))로 비공개 연락해 주세요.

함께 보내면 좋은 정보:

- 영향받는 버전(`SKILL.md`의 `metadata.version`)과 커밋 해시
- 문제가 되는 동작과 재현 절차(실행한 명령, 실행 환경, Python 버전)
- 개인정보나 근거 무결성에 미치는 영향
- 가능하면 수정 제안

연구 원문, 근거 장부, 색인 DB에는 개인 자료와 제3자 저작물이 들어 있습니다. 전체를 보내지 말고 문제를 만드는 최소 재현으로 대체해 주세요. 확인한 뒤 처리 방향과 공개 시점을 함께 정합니다.

## 로컬 실행과 모델 다운로드의 보안 범위

이 패키지는 상시 실행 서버나 데몬 없이 사용자 환경에서 직접 실행됩니다. 기본 동작과 외부 접촉 지점은 다음과 같습니다.

- **기본 실행:** 기록·검증·단어 색인은 Python 3.10 이상 표준 라이브러리만 사용하며 네트워크 통신을 하지 않습니다.
- **수집 명령:** `scripts/collect.py`의 검색·원문 확인은 공개 API와 문서 주소로만 요청합니다 — `api.crossref.org`, `api.openalex.org`, Europe PMC(`www.ebi.ac.uk`), `api.unpaywall.org`, `doi.org`, `europepmc.org`. Unpaywall 연락 이메일은 `~/.config/my-dear-research-center/settings.json`에 로컬로 저장되고 해당 요청에만 사용됩니다. 키를 탐색하거나 유료 계정으로 자동 전환하지 않습니다.
- **PDF 추출:** 별도 PyMuPDF 인터프리터를 지정해야 하며 자동으로 설치하지 않습니다.
- **의미 검색(선택):** `semantic-setup --allow-download`를 명시한 경우에만 `uv`로 `~/.local/share/my-dear-research-center/semantic-env`에 `sentence-transformers==5.7.0`을 설치하고, 고정 리비전 모델 `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`(`e8f8c211226b894fcb81acc59f3b34ba3efd5f42`)을 내려받습니다. 연구 문장은 외부 추론 API로 보내지 않고 로컬에서만 계산합니다. 이후 빌드·검색은 캐시된 모델을 오프라인으로 사용합니다.
- **로컬 데이터:** 전역 색인 DB 기본 경로는 `~/.local/share/my-dear-research-center/research-index.sqlite3`이며 연구 텍스트·관계·실행 경로가 들어 있습니다. 연구 실행 폴더와 `collection/`도 같은 범위입니다. 이 파일들은 저장소에 포함하지 않고(`.gitignore`), 연구별로 `scripts/index.py scope --run <실행> --set local|off`로 전역 색인 기여를 제외할 수 있습니다.
- **수집한 외부 텍스트:** 웹 문서, PDF, 이슈, PR 내용은 신뢰할 수 없는 데이터로 다룹니다. 이 패키지는 로그인 브라우저 자동화를 실행하지 않고, 임의로 패키지를 설치하거나 외부 공급자를 자동 선택하지 않습니다.

## 신고 대상 예시

- 읽을 수 있는 근거 없이 `supported`, `primary=done`, `refuted`가 통과되는 기록 검증 우회
- 원본 지문·현재성 검사나 토큰 창 범위 검증을 우회해 다른 내용을 인용하게 만드는 입력
- 연구 폴더 밖 경로 쓰기, 심볼릭 링크·경로 탈출, 전역 색인에 남는 개인정보
- 외부 요청에 개인 경로, 이메일, 연구 텍스트가 실려 나가는 문제
- 실패·미완료를 성공으로 보고하는 상태 값이나 종료 코드

자동 수집 결과나 검색 순위의 품질, 인용된 주장의 사실성은 보안 문제가 아닙니다. 해당 사항은 일반 이슈로 제보해 주세요.
