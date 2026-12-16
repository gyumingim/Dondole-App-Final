# 돈돌 (Dondole)

부모와 아이가 함께 쓰는 **금융 교육 앱**. 아이는 하루 지출·기부를 기록하고 금융 퀴즈를 풀고, 부모는 아이 기록을 보며 피드백을 준다.
React Native(Expo 53) 앱이며 서버 코드는 이 저장소에 없다.

## 실행

Node.js 와 폰의 Expo Go(또는 안드로이드/iOS 에뮬레이터)가 필요하다.

```bash
git clone https://github.com/gyumingim/Dondole-App-Final.git && cd Dondole-App-Final
npm install
npm start            # QR 코드를 Expo Go 로 찍기
npm run android      # 안드로이드
npm run web          # 브라우저
```

## 서버 연결

`utils/api.ts` 의 `BASE_URL` 이 서버 주소다. 적혀 있는 주소는 개발 당시의 서버이고 지금 살아 있는지 확인하지 않았다. **자기 서버를 만들고 이 값을 바꿔야** 로그인 이후 화면이 동작한다.
로그인하면 받은 토큰을 기기(AsyncStorage)에 저장하고 모든 요청에 `Authorization: Bearer` 로 붙인다. 필요한 API 는 `screens/` 의 `api.get` / `api.post` 호출을 찾으면 나온다.

## 구조

| 경로 | 내용 |
|---|---|
| `App.tsx` | 시작점. 글꼴·로그인 상태 불러오기, 화면 목록 |
| `utils/api.ts` | 서버 주소, 토큰 처리 |
| `components/Styled.tsx` | 공통 스타일 부품 |
| `screens/` | 공통 화면: 로그인, 하루 기록, 달력, 기부, 금융 퀴즈 |
| `screens/child/` | 아이: 가입, 홈, 일간·주간 피드백 |
| `screens/parent/` | 부모: 아이 연결·선택, 지출·고정 지출, 퀴즈 기록, 피드백 작성 |
| `assets/` | 그림, 글꼴 |

## 알려진 문제와 이어서 할 일

1. 서버 주소가 코드에 박혀 있고 `http` 다. 환경 변수로 빼고 `https` 로 바꾼다.
2. 토큰을 암호화 없이 저장한다. `expo-secure-store` 로 바꾸는 것이 좋다.
3. `app/page.tsx` 는 쓰지 않는 파일로 보인다. 확인 후 정리.
4. 자동 시험이 없다.

초기 화면 시제품은 [Dondole-App2](https://github.com/gyumingim/Dondole-App2).
