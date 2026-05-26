# From Labs to World — 네이버랩스 글로벌 캠페인 프로젝트

> 고려대 미디어학부 팀 프로젝트 | 발표: 6/16~18 | 심사: 네이버랩스 브랜딩 담당자

## 프로젝트 구조

```
naverlabs-campaign/
├── .cursor/rules/          ← Cursor AI 에이전트 룰 (수정하지 마세요)
│   ├── 00-project-context.mdc    공통 맥락 (★ 워크숍 후 이것만 수정)
│   ├── 01-market-analysis.mdc    에이전트 #1 룰
│   ├── 02-consumer-interview.mdc 에이전트 #2 룰
│   ├── 03-persona-positioning.mdc 에이전트 #3~4 룰
│   └── 05-creative.mdc           에이전트 #5 룰
├── outputs/                ← 각 에이전트의 산출물 (여기에 결과물 저장)
│   ├── 01-market-analysis.md
│   ├── 02-consumer-interviews.md
│   ├── 03-personas.md
│   ├── 04-positioning.md
│   └── 05-creative-brief.md
└── README.md               ← 지금 보고 있는 파일
```

## 시작하기

### 1. 사전 준비
- [x] Git 설치 확인
- [x] Cursor IDE 설치
- [ ] 팀워크숍 완료 (아이디어 결정)

### 2. 프로젝트 클론
```bash
git clone [레포 URL]
cd naverlabs-campaign
```

### 3. Cursor로 열기
```bash
cursor .
```

### 4. 워크숍 결과 입력
`.cursor/rules/00-project-context.mdc` 파일을 열어 "최종 결정 사항" 섹션을 채우세요.

## 작업 순서

| 순서 | 에이전트 | 담당자 | 입력 | 산출물 |
|------|---------|--------|------|--------|
| 1 | #1 시장 분석 | | 00-context | outputs/01 |
| 2 | #2 소비자 인터뷰 | | 00-context + 01 | outputs/02 |
| 3 | #3 페르소나 | | 00~02 | outputs/03 |
| 4 | #4 포지셔닝 | | 00~03 | outputs/04 |
| 5 | #5 크리에이티브 | | 00~04 전부 | outputs/05 |

## 작업 방법

1. 자기 담당 에이전트의 `outputs/0X-*.md` 파일을 Cursor에서 열기
2. Cursor Chat(⌘+L)에서 대화 시작 — 룰이 자동 적용됨
3. AI와 대화하며 산출물 완성
4. 완료 후 Git commit & push
5. 다음 담당자에게 알려주기

## 역할 분담

| 역할 | 이름 | 담당 |
|------|------|------|
| PM (총괄) | | Rule 관리, 품질 검수, 에이전트 간 연결 |
| 에이전트 #1 | | 시장 분석 |
| 에이전트 #2 | | 소비자 인터뷰 |
| 에이전트 #3 | | 페르소나 |
| 에이전트 #4 | | 포지셔닝 |
| 에이전트 #5 | | 크리에이티브 |

## 품질 체크리스트

각 에이전트 산출물 완료 시 PM이 확인:
- [ ] 이전 에이전트 산출물과 일관성 있는가?
- [ ] 로봇 스펙의 한계를 넘는 내용은 없는가?
- [ ] 근거 없는 수치를 확정적으로 쓰지 않았는가?
- [ ] "→ 다음 에이전트에 넘길 핵심 정보"가 명확한가?
- [ ] 최종 발표 스토리라인과 부합하는가?

## Git 사용법 (간단 버전)

```bash
# 작업 시작 전: 최신 내용 받기
git pull

# 작업 완료 후: 저장하기
git add .
git commit -m "에이전트 #1 시장분석 완료"
git push
```

## 문의
프로젝트 관련 문의는 팀 카톡방에서!
