# meeting-summary

회의록/미팅노트/인터뷰 기록을 구조화된 요약 마크다운으로 변환하는 Claude Code 스킬.

## 기능

- 다양한 형태의 노트 수용 (Q&A, 자유 메모, 불릿 포인트, 녹취록)
- 핵심 논의사항, 결정사항, 액션아이템 자동 추출
- `YYMMDD-제목.md` 형식으로 파일 저장

## 설치

```bash
# Claude Code 스킬 디렉토리에 클론
git clone https://github.com/daht-mad/meeting-summary.git ~/.claude/skills/meeting-summary
```

## 사용법

Claude Code에서:

```
/meeting-summary
```

또는:

```
회의록 요약해줘
미팅 요약해줘
노트 요약해줘
```

회의록 텍스트를 붙여넣으면 구조화된 요약을 생성합니다.

## 출력 형식

| 섹션 | 내용 |
|------|------|
| 메타 정보 | 일시, 참석자, 목적 |
| 핵심 논의사항 | 맥락과 주요 포인트 |
| 결정사항 | 결정 내용과 근거 |
| 액션아이템 | 담당, 내용, 기한 |
| 기타 메모 | 보류 안건, 뉘앙스 |

## 라이선스

MIT
