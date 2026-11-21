# 신규 PC 설치와 기존 설정 병합

이 문서는 설치를 맡은 에이전트의 시작점이다. 저장소는 **부분 설정과 소스**를
제공하며, 복제만으로 설치가 끝나지 않는다. 기존 사용자 설정을 통째로 덮어쓰지 않는다.
Codex CLI 0.163.0, OpenCode 1.18.33, Magpie 0.1.1603에서 확인한 절차이며,
다른 버전에서는 해당 기기의 `--help`와 공식 문서로 지원 여부를 먼저 확인한다.

## 1. 적용 전 확인

1. 사용자가 요청한 앱과 기능, OS, 설치 버전, 실행 중인 세션을 확인한다.
   테마·외부 서비스 연결은 선택 사항이며 전부 설치한다고 가정하지 않는다.
2. 실제 설정 위치를 확인한다. 기본값은 `~/.codex`, `~/.config/opencode`,
   `~/.config/magpie`, `~/.claude`지만 `CODEX_HOME`, XDG 또는 별도 실행 설정으로
   달라질 수 있다. 실행 중인 서비스와 CLI가 같은 홈을 쓰는지도 확인한다.
3. 수정할 파일과 키, 유지할 항목을 먼저 설명한다. 대상 파일을 Git 밖의 비공개
   디렉터리에 백업하고 복원 경로를 기록한다. 백업에는 인증정보가 있을 수 있다.
4. 공식 배포 경로로 도구를 설치한다. [OpenCode](https://opencode.ai/docs/), [Codex](https://developers.openai.com/codex/)
   설치 안내와 현재 패키지 출처를 확인하고, 기존 런타임을 임의로 교체하지 않는다.

## 2. 안전한 병합

- `codex/config.toml`은 기존 TOML을 파싱해서 선택한 키·테이블만 병합한다.
  같은 테이블을 단순히 뒤에 붙이지 않는다. provider, 기본 main model, 인증·권한,
  프로젝트 trust, MCP, 개인 경로와 기존 사용자 지침을 보존한다.
- `codex/agents/`의 선택한 역할 파일과 `prompts/`를 실제 Codex 홈으로 설치한다.
  기존 동명 파일은 diff를 보고 병합한다. `AGENTS.md`의 `RTK.md` 참조를 함께
  충족시키고, 다른 사용자 지침이나 무관한 에이전트를 삭제하지 않는다.
- `opencode/opencode.json`, `tui.json`, agents, commands, plugins는 선택해서
  실제 OpenCode 설정 위치에 병합한다. 배열은 중복을 검토하고 기존 항목을 보존한다.
  `tui.json`에는 JSONC 주석이 있으므로 일반 JSON 파서로 재작성하지 않는다.
  `commands/`와 `snippet/`는 사용 중인 명령/스니펫 방식에 맞춰 선택한다.
- `magpie/providers.public.json`은 `~/.config/magpie/providers.json`의 부분 설정이다.
  JSON 가져오기가 없으므로 공개 파일의 그룹 정의를 검토한 뒤 `magpie group add`로
  멤버부터 만들고 `magpie group set`·`magpie group rule add`로 라우팅과 규칙을 재현한다.
  기존 provider·계정·키 설정을 보존하고 무관한 로컬 그룹을 삭제하지 않는다.
  그룹 id는 `group/<id>` 참조와 일치해야 한다. Codex 역할이 이 ID를 쓸 수 있도록
  로컬 Magpie 연동과 Codex 모델 목록을 확인한다. OpenCode 역할은
  `magpie/group/<id>`를 쓰므로 `opencode/opencode.json`의 `magpie` provider를
  병합하고 `baseURL`(`http://127.0.0.1:3425/v1`)을 실제 Magpie 주소에 맞춘다.
  그룹 설치나 역할 파일 복사만으로 기존 클라이언트 연결을 바꾸지 않는다.
- Claude Code는 [pstack 구성](../claude/README.md)을 사용한다. 먼저
  `magpie/pstack-groups.public.json`의 그룹 3개를 만들고 `claude/settings.public.json`의
  선택한 키를 사용자 설정에 병합한다. pstack과 Claude Code의 Superpowers를 함께 켠다.
  Magpie CLI에서도 haiku/sonnet/opus를 각각 pstack-explore/code/reasoning 그룹에 연결한다.
  메인 모델·인증정보·gateway·hooks·다른 플러그인 설정은 보존한다.
- `claude/rules/pstack-models.md`를 `~/.claude/rules/`에 설치한다. 실제 모델과 reasoning은
  Jev가 선택한다. 역할 파일의 high는 추론 활성화용이며 실제 effort 고정값이 아니다.
  Explore·Plan은 동명 파일의 diff를 보고 병합한다. worker·sp-*는 별도의 에이전트
  진입점이므로 pstack 역할과 합치거나 그룹을 삭제하지 않는다. 사용할 워크플로에
  해당하는 에이전트와 그룹을 함께 설치한다.
- GPT-6.2 Sol과 Astra가 연결한 Codex 계정에서 사용 가능한지 확인한다. Go의 Extra Usage가 켜져 있으면
  한도 소진 후에도 종량제 잔액이 쓰일 수 있다. Muse의 학습 사용 동의와 DeepSeek의
  허용 지역은 계정에서 별도로 확인하며 자동으로 변경하지 않는다.
- `herdr/config-gpui.local.toml`은 `~/.config/herdr/config-gpui.local.toml`에 키별로
  병합한다. 테마·배경·기존 단축키를 통째로 덮어쓰지 않는다. 이 파일은 GPUI용이며
  `herdr-app`은 읽지 않는다.
- `herdr/themes/`의 `dot-agents-kanagawa-lotus.json`과
  `dot-agents-kanagawa-wave.json`을 `~/.config/herdr-app/themes/`에 복사한다.
  색은 `themes/apps/terminals/ghostty/`와 같다. 사용 중인 레이아웃 루트에만
  `"theme": { "light": "dot-agents-kanagawa-lotus", "dark": "dot-agents-kanagawa-wave" }`를
  넣는다. 레이아웃의 다른 키는 유지한다. 시스템 라이트/다크를 따른다.
- `herdr/keys.omarchy.json`은 Herdr 데스크톱 앱(`herdr-app`)용이다. 대상은
  `~/.config/herdr-app/keys.json`의 `global`이며, 나열된 키만 덮어쓴다.
  이 파일은 앱 기본 키맵 전체가 아니다. 파일이 없으면 앱이 기본 키맵을 만들 때까지
  기다린 뒤 병합한다. 없는 파일을 이 내용만으로 만들면 나머지 기본 키가 사라진다.
  Omarchy/Linux에서만 적용한다. macOS는 `config-gpui.local.toml`의 `cmd` 단축키를 유지한다.
- `default`는 Codex의 기본 **subagent 역할**이다. 메인 세션 모델 변경 여부는
  별도 클라이언트 연동 설정으로 확인한다. 역할 문서 복사만으로 메인 모델을 바꾸지 않는다.

## 3. 파일 밖에서 필요한 인증과 환경

인증은 대상 PC에서 수행한다. 다른 PC의 OAuth 저장소·키체인·플러그인 캐시·
DB를 복사하지 않으며 키 값을 채팅, Git, 명령 로그나 검증 보고서에 출력하지 않는다.

| 항목 | 대상 PC에서 할 일 |
| --- | --- |
| OpenAI / ChatGPT | Codex와 Magpie의 계정 연결 절차에 따라 인증한다. 구독 로그인과 플랫폼 API 과금을 혼동하지 않는다. |
| Anthropic | Magpie에서 사용할 Claude 계정을 연결하고 그룹에 지정된 모델에 접근할 수 있는지 확인한다. |
| OpenCode Go | Go 계정/API 키를 로컬로 연결한다. Magpie의 `opencode-go/*`는 유료 Go 사용량을 소비한다. |
| TypeSafe Jev | Magpie에서 그룹의 Jev 분류기를 사용하려면 [TypeSafe](https://typesafe.ai/) 키를 `TYPESAFE_API_KEY`로 전달하거나 사용 중인 Magpie의 계정 연결 절차로 등록한다. |
| Context7 MCP | `CONTEXT7_API_KEY`를 OpenCode 프로세스에 전달한다. Codex 연결은 해당 PC의 MCP/플러그인 방식으로 별도 구성한다. |
| Notion MCP | 선택한 경우 `NOTION_TOKEN`을 전달하고 필요한 페이지 접근만 연결한다. 미사용이면 이 MCP를 비활성화한다. 로컬 명령 실행에는 Node/npx가 필요하다. |
| Figma Desktop MCP | 선택한 경우 Figma Desktop의 MCP를 켜고 `127.0.0.1:3845` 연결을 확인한다. 데스크톱 앱/지원이 없으면 비활성화하거나 공식 원격 방식을 별도로 설정한다. |

환경변수는 **실제 실행 프로세스**에 전달되어야 한다. 터미널의 `export`가
GUI·로그인 서비스·이미 실행 중인 프록시에 자동 적용되지는 않는다. OS의 비공개
credential/environment 방식으로 등록하고, 필요한 서비스만 사용자와 조율해 재시작한다.
키 존재 여부만 확인하며 값을 출력하지 않는다. 저장된 키를 사용할 때는 같은 키를
여러 위치에 중복 저장할 필요가 없다.

Jev 라우팅도 판단을 위해 제한된 작업 컨텍스트를 TypeSafe로 보낼 수 있다.
대상 PC의 작업·데이터 정책에 맞는지 확인하며, 키 등록만으로 이 경계를 생략하지 않는다.

Codex 플러그인은 [PLUGINS.md](../codex/PLUGINS.md), Superpowers와 커밋 스킬 등
워크플로 의존성은 [SUPERPOWERS.md](SUPERPOWERS.md)를 확인한다. 설치 경로는
대상 PC에서 찾아 사용하고 캐시 버전의 절대 경로를 복사하지 않는다. OpenCode의
선택한 플러그인·provider 패키지와 `plugins/rtk.ts` 의존성도 설치 여부를 확인한다.
RTK는 선택 사항이며 없으면 일반 명령을 사용한다. `commandcode` provider와
`build` 등 primary agent의 직접 모델은 Magpie 역할 그룹과 별도이므로 사용 시 따로 인증한다.

## 4. OpenCode native free 모델

free 모델을 쓰려면 대상 PC의 `opencode models`로 현재 목록을 확인하고
**OpenCode agent의 native 모델 선택자**로 개별 지정한다.
free 목록·가용성·데이터 보존 정책은 바뀔 수 있으므로 현재 제공자 정책과 작업을 확인한다.
이 랩탑의 비-ZDR 허용 결정을 다른 PC의 모든 작업에 자동 적용하지 않는다.

## 5. 완료 검증과 인계

1. 병합 전후 diff로 요청한 키·파일만 달라졌는지 확인한다. JSON/JSONC/TOML,
   역할 frontmatter, Magpie 그룹 ID와 설치된 provider/model/effort를 검증한다.
2. `codex doctor --summary`, `opencode models magpie`, 선택한 MCP·플러그인의
   상태를 확인한다.
   새 클라이언트 세션에서 역할을 확인한다. resume 세션은 기존 모델·지침 상태가
   남을 수 있으므로 별도로 확인하며 새 설정 적용을 가정하지 않는다.
3. 사용량을 최소화한 합성 프롬프트로 실제 선택한 provider와 native free 경로를
   확인한다. Magpie 그룹은 응답 성공뿐 아니라 실제 선택된 모델도 확인한다.
4. 테마는 [themes/README.md](../themes/README.md)와 OS별 가이드에 따라 선택한다.
   `python3 themes/scripts/generate.py --check`는 생성물 검증이며 설치·화면 검증은
   별도다. 브라우저 native host 등록, Paseo 플러그인 활성화·테마 선택, Omarchy
   사용자 hook은 각 가이드의 기기별 단계가 필요하다. package 소유 파일을 덮어쓰지 않는다.
5. 변경 파일, 백업/복원 위치, 검증 결과, 미인증·미설치·미검증 항목을 인계한다.
   실패하면 해당 변경만 복원하고 다른 설정을 유지한다. 정적 검증 통과를 모든 계정과
   OS에서의 실행 성공으로 표현하지 않는다.
