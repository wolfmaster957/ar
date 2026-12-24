# 목소리 마법사

목소리로 주문을 외쳐 싸우는 3D 마법 게임입니다. AR 모드와 일반 모드가 있고, 방 번호로 만나 1대1 온라인 대전을 할 수 있습니다.
게임 전체가 `index.html` 한 파일에 들어 있습니다.

## 온라인 대전 켜기 (Firebase)

1. <https://console.firebase.google.com> 에서 프로젝트를 만듭니다. (Google 애널리틱스는 꺼도 됩니다. 요금제는 무료인 Spark 그대로 둡니다.)
2. 왼쪽 메뉴에서 **Realtime Database**를 찾아 **데이터베이스 만들기**를 누릅니다. 위치는 가까운 곳(싱가포르)을 고르고, **잠금 모드**로 시작합니다.
3. **규칙** 탭의 내용을 모두 지우고 이 저장소의 `database.rules.json` 내용을 붙여 넣은 뒤 **게시**를 누릅니다.
4. **데이터** 탭 위쪽에 보이는 주소(`https://...firebasedatabase.app` 또는 `https://...firebaseio.com`)를 `index.html`의 `FIREBASE_URL`에 넣습니다.

데이터베이스 주소는 비밀번호가 아니라서 공개되어도 됩니다. 접근은 위의 규칙이 막습니다.
비밀 키(서비스 계정 JSON 파일)는 필요 없으니 만들거나 올리지 마세요.

## 공개하기 (GitHub Pages)

저장소의 **Settings → Pages**에서 Branch를 `main`, 폴더를 `/ (root)`로 고르고 저장합니다.
무료 계정에서는 저장소가 공개(public)여야 합니다.
