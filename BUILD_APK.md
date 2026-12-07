# AI 웹툰 스튜디오 – APK 빌드 방법 (Capacitor)

## 준비물
- Node.js 18+
- Android Studio (JDK 17 포함, SDK 설치)

## 빌드
```bash
cd ai-webtoon-studio
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android @capacitor/filesystem @capacitor/share
npx cap add android          # capacitor.config.json, www/index.html 사용
npx cap sync android
```
### 방법 A: Android Studio
`npx cap open android` → 메뉴 **Build > Build Bundle(s)/APK(s) > Build APK(s)**

### 방법 B: 명령어
```bash
cd android && ./gradlew assembleDebug
```
결과: `android/app/build/outputs/apk/debug/app-debug.apk` → 폰으로 복사해 설치 (설정에서 "알 수 없는 앱 설치" 허용)

## 배포용 (서명)
Android Studio **Build > Generate Signed Bundle/APK** → 키스토어 생성 후 release APK/AAB 생성.

## 참고
- `CapacitorHttp` 설정으로 앱에서는 CORS 제한 없이 모든 이미지 API 호출 가능. (브라우저에서 index.html 직접 열면 Stability 등은 CORS로 막힐 수 있음)
- 기본값은 키 불필요(무료 Pollinations 서비스). Claude·GPT·Imagen 등 유료 AI는 앱 설정에서 키 입력 후 선택.
- 이미지 저장: PNG 내보내기 → 공유 시트로 저장/전송.
