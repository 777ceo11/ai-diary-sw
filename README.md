# AI 일기 감성 분석

하루를 적으면 AI가 감정을 읽고 제목과 공감의 말을 건네는 일기장입니다.

**바로 써 보기:** https://ai-diary-sw.vercel.app

![AI 일기 감성 분석 화면](docs/preview.webp)

## 기능

- 일기를 행복, 슬픔, 분노, 놀람, 평온 중 하나로 분류
- 내용을 요약한 제목 자동 생성
- 다정한 말투의 분석과 공감 메시지
- 일기를 구글 시트에 저장하고 목록으로 다시 보기

## 기술

- Next.js 16, React 19, TypeScript, Tailwind CSS 4
- Vercel AI SDK와 Gemini (`gemini-3.1-flash-lite-preview`), zod로 응답 형식 검증
- Google Apps Script와 구글 시트 (일기 저장)

## 실행

```bash
npm install
npm run dev
```

http://localhost:3000 에서 열립니다.

환경 변수는 `.env.local`에 넣습니다.

| 이름 | 용도 |
|---|---|
| `GOOGLE_GENERATIVE_AI_API_KEY` | Gemini API 키 |
| `NEXT_PUBLIC_APPS_SCRIPT_URL` | 일기를 저장하는 Apps Script 웹 앱 주소 |

## 현재 상태

AI 분석은 정상 작동합니다. 일기를 저장하는 구글 시트 연결은 끊겨 있어 저장과 목록 보기는 되지 않습니다.
