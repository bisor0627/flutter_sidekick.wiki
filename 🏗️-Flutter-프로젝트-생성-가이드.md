# 🏗️ Flutter 프로젝트 생성 가이드 (`flutter create` 명령어 설명)

Flutter 프로젝트를 생성하기 위한 명령어 `flutter create`에 대한 실용적인 안내입니다.  
Swift 개발자가 Flutter 학습을 시작할 때, 가장 먼저 접하게 되는 명령입니다.

## ✅ 기본 명령어

```bash
flutter create <project-name>
```

- 지정한 `<project-name>` 디렉토리에 새로운 Flutter 앱이 생성됩니다.
- 기존 디렉토리에서 실행 시, 누락된 파일을 복구합니다.

## ⚙️ 주요 옵션 정리

| 옵션                | 설명                                                        |
|---------------------|-------------------------------------------------------------|
| --project-name      | Dart 패키지 명 규칙에 맞는 프로젝트 이름 지정                |
| --description       | pubspec.yaml에 들어갈 프로젝트 설명 문구                     |
| --org               | 번들 ID / Java 패키지에 사용될 조직 이름 (ex: com.example)   |
| --android-language  | Android 코드 언어 선택: kotlin(기본) 또는 java               |
| --ios-language      | iOS 코드 언어 선택: swift 또는 objc(기본)                    |
| --platforms         | 생성할 플랫폼 지정 (예: android,ios,web)                     |
| --template          | 프로젝트 템플릿 선택 (아래 템플릿 종류 참고)                  |
| --[no-]pub          | 생성 직후 flutter pub get 실행 여부                          |
| --[no-]overwrite    | 기존 파일이 있을 경우 덮어쓰기 여부                          |
| --sample=샘플ID       | Flutter API 문서에서 제공하는 샘플 코드 ID 지정              |

## 🧩 자주 사용되는 템플릿 (--template)

| 템플릿      | 설명                                                    |
|-------------|-------------------------------------------------------|
| app         | 기본 Flutter 앱 (기본값)                               |
| module      | 기존 네이티브 앱에 포함될 Flutter 모듈 생성            |
| plugin      | 플랫폼별 네이티브 코드를 포함한 플러그인 생성          |
| plugin_ffi  | dart:ffi 기반 네이티브 연동 플러그인 생성              |
| package     | 순수 Dart 코드 패키지 생성                             |
| skeleton    | 예전 버전 커뮤니티 베스트프랙티스 앱 템플릿 (비권장)   |

## 💡 예시: Flutter-Sidekick 프로젝트 생성 명령

```bash
flutter create \
  --project-name=flutter_sidekick \
  --org=com.rini.dev \
  --description="Cross-learning companion for Flutter ↔ Swift" \
  --android-language=kotlin \
  --ios-language=swift \
  --platforms=android,ios,web \
  flutter_sidekick
```

## ✍️ 꿀팁: 빈 템플릿 생성 (--empty)

```bash
flutter create --empty my_clean_app
```

불필요한 주석 없이, 매우 단순한 main.dart만 포함된 앱을 생성합니다.

## 🔍 샘플 코드로 프로젝트 생성 (--sample)

```bash
flutter create --sample=material.AppBar.1 sample_appbar
```

Flutter 공식 API 문서에 있는 샘플 코드를 기본 앱으로 생성합니다.  
샘플 ID 확인: [Flutter API Samples](https://api.flutter.dev/flutter/material/AppBar-class.html)

## 🧪 옵션 없이 기본 앱 생성 시 결과

- 기본 템플릿: app
- 기본 플랫폼: android, ios, web, macos, linux, windows (환경 지원 시)
- Android: Kotlin
- iOS: Objective-C

[📎 참고 문서](https://docs.flutter.dev/packages-and-plugins/developing-packages)