# readme-req

파이썬 스크립트가 있는 폴더를 분석해 `README.md`와 `requirements.txt`를 만들거나 갱신하는 Claude Code 스킬입니다. 동작 규칙은 [SKILL.md](skills/readme-req/SKILL.md)에 있습니다.

## 설치

아래 명령 중 하나를 실행합니다. 같은 이름의 스킬이 이미 있으면 덮어씁니다.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\readme-req" | Out-Null
irm https://raw.githubusercontent.com/Oztalun/readme-req-skill/HEAD/skills/readme-req/SKILL.md -OutFile "$HOME\.claude\skills\readme-req\SKILL.md"
```

macOS / Linux:

```bash
curl -fsSL --create-dirs -o ~/.claude/skills/readme-req/SKILL.md https://raw.githubusercontent.com/Oztalun/readme-req-skill/HEAD/skills/readme-req/SKILL.md
```

Node.js가 있으면 `skills` CLI로도 설치할 수 있습니다.

```bash
npx skills add Oztalun/readme-req-skill --skill readme-req -g -a claude-code
```

## 사용법

```text
/readme-req [./폴더] [readme|req] [언어]
```

모든 인자는 생략할 수 있고, 순서와 상관없이 값으로 판별합니다.

| 인자 | 값 | 생략하면 |
| --- | --- | --- |
| 폴더 | `./` 또는 `../`로 시작하는 폴더 경로 (파일 경로나 `*.md` 같은 패턴은 불가) | 현재 작업 경로 |
| 대상 | `readme` 또는 `req` | 둘 다 |
| 언어 | 아래 언어 코드 | `kr` |

| 코드 | 언어 | 코드 | 언어 |
| --- | --- | --- | --- |
| `kr` | 한국어 | `id` | 인도네시아어 |
| `en` | 영어 | `de` | 독일어 |
| `es` | 스페인어 | `ar` | 아랍어 |
| `pt` | 포르투갈어(브라질) | `zh` | 중국어 간체 |
| `it` | 이탈리아어 | `ja` | 일본어 |
| `fr` | 프랑스어 | `hi` | 힌디어 |

### 예시

| 명령어 | 동작 |
| --- | --- |
| `/readme-req` | 현재 폴더에 한국어 README와 requirements.txt 생성 |
| `/readme-req ./07_groq` | `07_groq` 폴더 정리 |
| `/readme-req req` | requirements.txt만 생성 |
| `/readme-req ./07_groq readme en` | `07_groq` 폴더에 영어 README만 생성 |

## 동작 방식

- `.py`와 `.ipynb` 파일을 읽고, 표준 라이브러리와 로컬 모듈을 뺀 외부 패키지를 모읍니다.
- 설치된 버전을 `pip show`로 확인해 `requirements.txt`에 적습니다. 설치되지 않은 패키지는 이름만 적습니다.
- 분석할 스크립트가 없으면 파일을 만들지 않습니다.
- 외부 패키지가 없으면 `requirements.txt`를 만들지 않습니다.

## 기존 파일 처리

- 양식이 있는 README는 `기존 구조 유지 / 기준 형식으로 교체 / 그대로 두기` 중에서 고르게 합니다.
- README의 언어가 지정 언어와 다르면 번역해서 구조를 유지할지, 새 형식으로 교체할지 묻습니다.
- 그 밖의 기존 파일은 덮어쓰기 전에 확인합니다.

## 안전 규칙

- 스크립트를 실행하지 않습니다. 실행하는 명령은 `pip show`와 `python --version`뿐입니다.
- `.env`는 열지 않고, README에는 환경 변수의 키 이름만 적습니다.
- 대상 폴더 밖의 파일은 읽거나 수정하지 않습니다.
