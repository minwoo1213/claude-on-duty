# 🤖 Slack-Ops on a Tiny VM

> 1GB RAM 클라우드 VM 한 대에 **Claude Code(헤드리스)** 를 올리고, **Slack을 유일한 UI**로 삼아
> 대화형 에이전트 · 업계 뉴스 브리프 · 생활 비서 · 서버 헬스체크를 운영하는 개인 자동화 인프라입니다.

<!-- 아키텍처 이미지 준비되어 업로드함 -->
<img width="1344" height="756" alt="architecture" src="https://github.com/user-attachments/assets/922b0761-87e6-45fe-a97e-d26b494883d1" />

## 구성

| 서비스 | 하는 일 | 실행 | 스택 |
|---|---|---|---|
| **slack-agent** | Slack에서 봇을 멘션하면 VM의 Claude Code가 작업을 수행하고 스레드에 답장 | 상시 | Node.js · Slack Bolt(Socket Mode) · systemd |
| **av-digest** | 자율주행 업계 기업 뉴스를 수집·선별·요약해 브리프 발송 | 매일 09:00 · 14:00 | Python · systemd timer |
| **daily-assistant** | 날씨·미세먼지 브리핑 / VM 헬스체크 리포트 | 매일 07:00 / 00:00 | Python · cron |

세 서비스는 하나의 Slack 앱과 하나의 Claude 구독 토큰을 공유하고, 용도별 채널로 나눠 발송합니다.

```mermaid
flowchart LR
    subgraph Slack["📱 Slack"]
        C1["#claude"]
        C2["#market-brief"]
        C3["#weather"]
        C4["#server-health"]
    end
    subgraph VM["☁️ Cloud VM · Ubuntu 24.04 · 1GB RAM"]
        SA["slack-agent"]
        AV["av-digest"]
        DA["daily-assistant"]
        CC["Claude Code<br/>(headless)"]
    end
    subgraph EXT["🌐 Data"]
        GN["Google News RSS"]
        OM["Open-Meteo"]
    end
    C1 <-- "mention / reply" --> SA
    SA -- "prompt" --> CC
    GN --> AV -- "summarize" --> CC
    AV --> C2
    OM --> DA --> C3 & C4
```

## 주요 특징

**slack-agent**
- 스레드 하나가 Claude 세션 하나 — 같은 스레드에서 이어 물으면 맥락이 유지됩니다.
- 작업 중에는 스레드에 진행 상태(경과 시간, 사용 중인 도구, 예상 소요)를 실시간으로 갱신합니다.
- 에이전트가 VM 전체 권한을 가지므로 경계를 Slack 쪽에 둡니다: 채널·사용자 허용 목록(비어 있으면 시작 거부), 셸을 거치지 않는 프로세스 실행으로 명령 주입 차단, 자식 프로세스에 토큰 미전달.

**av-digest**
- 국내외 뉴스를 모아 중복을 제거하고, Claude가 기업 기사 10건을 골라 한 줄 요약과 "오늘의 흐름"을 붙입니다.
- 소스나 요약 엔진이 실패해도 나머지는 발송하고, 실패 사유를 메시지 하단에 표시합니다.

**daily-assistant**
- 2개 지역의 기온·강수·미세먼지·옷차림을 아침마다 브리핑합니다.
- 자정에는 디스크·메모리·서비스 상태·SSH 공격 시도 등을 점검하고, 날씨 봇이 하루 넘게 조용하면 경고합니다.

**공통**
- Claude는 API 키 대신 구독 + 장기 OAuth 토큰으로 호출 — 헤드리스 VM의 로그인 만료 문제를 해결하고 비용을 고정합니다.
- Slack Socket Mode로 공인 IP·인바운드 포트 없이 이벤트를 받습니다.
- Python 서비스는 표준 라이브러리만 사용합니다(`pip install` 없음).
- 비밀값은 각 서비스의 `.env`(권한 600)에만 두고 버전 관리에 포함하지 않습니다.
