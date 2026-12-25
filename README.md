# Cyberpunk Dungeon World Bot

## 기술 스택
- Python 3.10+
- discord.py 2.x
- SQLite
- Render Background Worker + Persistent Disk (`/data`)

## 명령어

### 판정 / 캐릭터 시트
- `/palette`: 기존 버튼형 명령어 팔레트
- `/check`: 공개 기본 2d6 판정
- `/ability_check`: 캐릭터 시트 능력치 보정치를 적용한 공개 2d6 판정
- `/roll`: 공개 자유 주사위
- `/sheet_create`: 캐릭터 시트 생성/수정
- `/sheet_show`: 본인 시트 또는 지정한 멤버의 시트 공개 조회
- `/help`: 도움말

### 사용자 공용 주사위 팔레트
- `/팔레트`: 팔레트 선택 및 실행 메뉴
- `/팔레트 추가`: 이름과 주사위 식으로 팔레트 생성
- `/팔레트 수정`: 기존 팔레트의 주사위 식 및 이름 수정
- `/팔레트 삭제`: 공개 확인 버튼을 거쳐 삭제
- `/팔레트 목록`: 등록된 팔레트 공개 목록
- `/팔레트 실행`: 이름으로 팔레트 즉시 실행
- `/팔레트 선택`: 선택 메뉴로 팔레트 실행

팔레트는 서버별로 저장되며 서버의 모든 플레이어가 생성·수정·삭제·실행할 수 있습니다. 주사위 식 예시: `1d14+1d4`, `2d6+2`, `1d20-1`. 실행 결과에는 각 주사위 값과 최종 합계가 공개됩니다.

## 판정 결과
- 10 이상: 완전 성공
- 7~9: 부분 성공
- 6 이하: 실패

능력치 보정치는 기존 던전월드 구간을 그대로 사용합니다.

## 데이터 저장 / 호환성
- `character_sheets` 테이블을 삭제하거나 재생성하지 않습니다.
- `roll_history` 테이블을 사용해 판정 기록을 저장합니다.
- `palettes` 테이블을 추가해 서버별 팔레트를 저장합니다.
- 기존 SQLite 파일을 그대로 사용하면 캐릭터 시트 데이터가 유지됩니다.

**중요:** Render에서 기존 데이터가 있는 Persistent Disk를 계속 사용해야 합니다. 새 디스크를 만들면 기존 DB 파일은 자동으로 이전되지 않습니다.

## 로컬 실행
1. Python 3.10 이상 설치
2. `pip install -r requirements.txt`
3. `DISCORD_BOT_TOKEN` 환경변수 설정
4. `python bot.py`

## Render 배포
`render.yaml`은 Background Worker, `/data` Persistent Disk, `DB_PATH=/data/cyberpunk_dw.sqlite3`를 설정합니다. Render 환경변수에 `DISCORD_BOT_TOKEN`을 등록하세요.

## Discord 명령어 그룹 안내
Discord의 슬래시 명령어 그룹은 루트(`/팔레트`)만 단독 실행하는 방식이 아니라 하위 명령어를 선택하는 구조입니다. 따라서 선택 메뉴를 열 때는 `/팔레트 선택`을 사용하세요. 생성·수정·삭제·목록·실행은 같은 `/팔레트` 그룹 아래에서 선택할 수 있습니다.
