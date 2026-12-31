# 꿀템썰 링크 모음 (kkultem-links)

`꿀템썰` 유튜브·인스타그램·틱톡 영상에 소개된 제품·숙소 링크를 번호로 찾아보는 모바일 최적화 링크 페이지입니다.

- 라이브: https://tkdalsgamjya-cmd.github.io/kkultem-links/
- 저장소: https://github.com/tkdalsgamjya-cmd/kkultem-links
- 구성: `index.html` (페이지), `items.json` (링크 데이터), `avatar.png` (프로필 로고), `README.md`

## 새 링크 추가하는 방법

`items.json`의 `items` 배열 맨 끝에 객체 하나를 추가합니다.

```json
{
  "number": "002",
  "title": "제품명 (EP.02)",
  "subtitle": "영상 제목·한 줄 썰",
  "category": "식품",
  "url": "https://link.coupang.com/a/...",
  "video_url": "https://www.instagram.com/reel/..."
}
```

- `number`: 에피소드 고유 번호 3자리 (`001`, `002`, …). 페이지에서 `1` 또는 `001`로 검색됩니다.
- `category`: `식품` / `생활·꿀템` / `숙소·여행` 중 하나.
- `url`: 쿠팡 파트너스 간편링크(또는 제휴 링크). **비워 두면** 버튼이 `🔗 링크 준비 중` 비활성 상태로 표시됩니다. `http://`·`https://`로 시작하는 주소만 링크로 열립니다.
- `video_url`: 영상 링크(인스타그램 릴스 등). 있으면 `▶ 영상 보기` 버튼이 표시됩니다.

수정 후 커밋·푸시하면 GitHub Pages(`main` 브랜치 `/`)에 1~2분 안에 반영됩니다.

```bash
cd /workspace/projects/kkultem-links
git add items.json
git commit -m "Add [002] 제품명"
git push
```

## 페이지 특징

- 상단 고정 쿠팡 파트너스 대가성 문구
- 번호(`001`, `1`)·제품명(`불닭`) 실시간 검색
- 카테고리 탭: `전체` / `식품` / `생활·꿀템` / `숙소·여행`
- 다크/화이트 모드 토글 (우측 상단 ☀️/🌙)
- 모바일 100% 최적화, 외부 라이브러리·폰트 의존 없음
