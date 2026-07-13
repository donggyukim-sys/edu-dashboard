# Inside Sales 상담 스킬 — 교육 대시보드

노션·슬랙 자료를 기반으로 만든 아이샵케어 Inside Sales 상담 스킬 교육 자료를 웹 대시보드로 정리한 정적 사이트입니다. 커리큘럼 8개 모듈, 이해도 퀴즈, 롤플레이 실습, 자료 다운로드·링크 허브를 담고 있습니다.

## 구성
```
.
├─ index.html                         # 대시보드 (단일 파일, 외부 의존성 없음)
├─ assets/
│   └─ InsideSales_상담스킬_교육.pptx   # 다운로드용 슬라이드 덱
└─ README.md
```

## 로컬에서 미리 보기
`index.html`을 브라우저로 바로 열면 됩니다. (별도 빌드·서버 불필요)

## GitHub → Vercel 배포 (5분)

### 1) GitHub 레포 만들기 + 푸시
프로젝트 폴더에서:
```bash
git init
git add .
git commit -m "Inside Sales 교육 대시보드"
git branch -M main
# github.com에서 빈 레포(예: inside-sales-edu)를 먼저 만든 뒤:
git remote add origin https://github.com/<본인계정>/inside-sales-edu.git
git push -u origin main
```

### 2) Vercel 연결
1. https://vercel.com 에 GitHub 계정으로 로그인
2. **Add New… → Project** → 방금 만든 레포를 **Import**
3. Framework Preset은 **Other**(정적 사이트), Build/Output 설정은 비워둔 채로 **Deploy**
4. 1분 내로 `https://inside-sales-edu.vercel.app` 형태의 공유 링크가 생성됩니다.

이후 레포에 push하면 Vercel이 자동으로 재배포합니다.

## 참고
- 노션 교육 페이지 링크는 **사내 워크스페이스 권한**이 있어야 열립니다. 외부 공유가 필요하면 노션에서 해당 페이지를 웹 게시(Publish)로 전환하세요.
- 출처: 노션 「Inside Sales 성공률 높이기」, 「세일즈 프로세스」 · 슬랙 #ishopcare_교육_insidesales
