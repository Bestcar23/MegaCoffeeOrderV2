# 메가커피 실시간 주문 헬퍼

여러 사용자의 주문이 화면 상단 **실시간 주문 현황**에 누적 표시되도록 수정한 Vite + React + Firebase 웹앱입니다.

## 핵심 수정 사항

- 주문 저장 문서 ID를 로그인 UID가 아니라 `주문자 성명` 기준으로 저장합니다.
- 여러 사용자가 각자 선택한 메뉴가 Firestore `userOrders` 컬렉션에 저장됩니다.
- `onSnapshot` 실시간 구독으로 모든 주문자의 주문을 화면 상단에 즉시 누적 표시합니다.
- 같은 주문자가 메뉴를 다시 선택하면 해당 주문자의 주문만 갱신됩니다.
- 메뉴 삭제 시 해당 메뉴를 선택한 주문도 자동 제외됩니다.

## Vercel 배포 설정

- Framework Preset: `Vite`
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

## 환경 변수

Vercel > Project Settings > Environment Variables에 아래 값을 등록합니다.

```txt
VITE_FIREBASE_CONFIG
```

Value 예시:

```json
{"apiKey":"...","authDomain":"...firebaseapp.com","projectId":"...","storageBucket":"...appspot.com","messagingSenderId":"...","appId":"..."}
```

## Firebase 설정 체크

Authentication에서 Anonymous 로그인을 활성화해야 합니다.

Firestore Rules는 테스트 단계에서 아래처럼 설정할 수 있습니다.

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/{document=**} {
      allow read, write: if true;
    }
  }
}
```

운영 단계에서는 학교/부서 상황에 맞게 접근 권한을 제한하세요.


## Vercel 빌드 오류 수정 안내

`Cannot find module 'tailwindcss'` 오류가 발생하지 않도록 `tailwindcss`, `postcss`, `autoprefixer`를 devDependencies에 추가했습니다.


## 🔧 실시간 주문 누적 점검

여러 사람의 주문이 상단 실시간 주문 현황에 누적되지 않으면 Firebase Console에서 아래 항목을 확인하세요.

1. Authentication → Sign-in method → Anonymous 사용 설정
2. Firestore Database 생성 여부 확인
3. Firestore Rules에 `firestore.rules` 내용을 반영
4. Vercel 환경변수 `VITE_FIREBASE_CONFIG`가 실제 Firebase 웹앱 설정 JSON인지 확인

이번 버전은 이전 배포본의 `choices` 저장 형식과 새 배포본의 `menuId` 저장 형식을 모두 읽도록 수정되어, 서로 다른 버전을 사용 중인 주문도 함께 누적 표시됩니다.


## v1.9.0 주문 누적 방식 수정

- 주문 문서는 사용자 UID가 아니라 주문자 성명 기준으로 저장됩니다.
- 한 브라우저에서 이름을 바꿔도 이전 사람의 메뉴가 새 이름으로 자동 복사되지 않습니다.
- 이름을 선택한 뒤 메뉴를 누르면 해당 이름의 주문으로 저장됩니다.
- 같은 브라우저에서 A 선생님 주문 후 B 선생님 이름으로 변경하여 대리 주문해도 주문 현황에 A, B가 각각 누적됩니다.
- 다른 브라우저/다른 기기에서 들어온 주문도 Firestore `userOrders` 컬렉션을 통해 실시간 누적됩니다.

### Firebase 필수 설정

1. Authentication > Sign-in method에서 Anonymous 로그인을 활성화합니다.
2. Firestore Database를 생성합니다.
3. `firestore.rules` 내용을 Firebase Console > Firestore Rules에 반영하고 게시합니다.
