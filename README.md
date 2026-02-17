# 🦁 숫자 동물원 (Number Zoo)

아이를 위한 숫자 학습 PWA 게임

## 📁 파일 구조
```
number-zoo/
├── index.html          ← 게임 본체 (싱글 HTML)
├── manifest.json       ← PWA 설정
├── sw.js              ← 서비스워커 (오프라인 지원)
├── icon-192.png       ← 앱 아이콘 (192x192)
├── icon-512.png       ← 앱 아이콘 (512x512)
├── icon-maskable.png  ← Android 적응형 아이콘
└── apple-touch-icon.png ← iOS 홈화면 아이콘
```

## 🚀 GitHub Pages 배포 (5분)

### 1. GitHub 레포 만들기
```bash
# 이 폴더에서
git init
git add .
git commit -m "🦁 숫자 동물원"
```

### 2. GitHub에 Push
```bash
# GitHub에서 새 레포 생성 (number-zoo)
git remote add origin https://github.com/본인계정/number-zoo.git
git branch -M main
git push -u origin main
```

### 3. Pages 활성화
1. GitHub 레포 → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** / **(root)** 선택
4. Save

### 4. 접속!
`https://본인계정.github.io/number-zoo`

## 📱 아이폰 홈화면 추가 (앱처럼 사용)
1. Safari에서 위 URL 접속
2. **공유 버튼** (□↑) 탭
3. **홈 화면에 추가** 선택
4. "숫자 동물원" 확인 후 **추가**

→ 이제 앱처럼 전체화면으로 실행되고, 오프라인에서도 작동!

## 🔄 업데이트 방법
1. `index.html` 수정
2. `sw.js` 에서 `CACHE_NAME` 버전 올리기 (예: `number-zoo-v2`)
3. git push
4. 사용자가 다음 접속 시 자동 업데이트

## 🎮 게임 모드
- 🔍 숫자 찾기 (1~100)
- 🐾 몇 마리? (동물 세기)
- 📐 순서 맞추기 (1~100)
- 🛗 엘리베이터 (층 찾기)
- ⚖️ 크기 비교
- ➕ 더하기
- 🧩 빈칸 채우기
- 🎯 10 만들기
