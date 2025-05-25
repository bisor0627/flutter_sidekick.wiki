# 🚀 macOS Flutter 개발 환경 설정 가이드 (필수 요소 사전 설치됨 기준)

> ✅ 사전 설치 완료: Homebrew / iTerm2 / Oh My Zsh / Git + SSH / VS Code  
> ⛳ 목표: Flutter SDK + iOS(Xcode) + Android Studio 완전 구성


## ✅ 1. Flutter SDK 설치 및 PATH 등록

```bash
git clone https://github.com/flutter/flutter.git ~/flutter
echo 'export PATH="$PATH:$HOME/flutter/bin"' >> ~/.zshrc
source ~/.zshrc
```

Flutter 정상 동작 여부 확인:

```bash
flutter --version
# 또는
flutter doctor
```

`flutter doctor` 예상 출력

<img width="602" alt="KakaoTalk_Photo_2025-05-25-16-33-57" src="https://github.com/user-attachments/assets/ecd02ecf-85a4-4cb2-8fad-3274e77a94f5" />

## ✅ 2. Xcode 설치 및 개발 도구 설정

1. App Store에서 Xcode 설치
2. 설치 후 아래 명령어 실행:

```bash
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -runFirstLaunch
sudo xcodebuild -license
```

> `xcodebuild not found, exit code 72` 에러 해결됨


## ✅ 3. CocoaPods 설치 (iOS Flutter 플러그인용)

```bash
brew install cocoapods
brew upgrade cocoapods
```

설치 확인:

```bash
pod --version
```


## ✅ 4. Android Studio 설치 및 Android SDK 구성

```bash
brew install --cask android-studio
```

Android Studio 실행 후:

- SDK Manager → Android SDK, cmdline-tools, platform-tools 설치
- 환경변수 등록 (필요 시):

```bash
echo 'export ANDROID_HOME=$HOME/Library/Android/sdk' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/emulator' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/tools' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/tools/bin' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/platform-tools' >> ~/.zshrc
source ~/.zshrc
```

Android SDK 라이선스 동의:

```bash
flutter doctor --android-licenses
```


## ✅ 5. Chrome 설치 (Flutter Web용)

```bash
brew install --cask google-chrome
```

설치했는데도 flutter doctor에서 Chrome을 못 찾는다면:

```bash
echo 'export CHROME_EXECUTABLE="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"' >> ~/.zshrc
source ~/.zshrc
```


## ✅ 6. Flutter Doctor로 최종 점검

```bash
flutter doctor -v
```

모든 항목이 `[✓]` 로 나와야 설정 완료


## 📌 참고

- Flutter 패키지 캐시 경로:

  ```text
  ~/.pub-cache/hosted/pub.dartlang.org/
  ```

- iOS 플러그인 관련 이슈 발생 시:

  ```bash
  cd ios
  pod install
  ```