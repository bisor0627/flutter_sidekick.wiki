# 🛠️ VS Code 설정 가이드 for Flutter 개발

Flutter 개발을 위한 VS Code 설정 예시입니다.

본 문서는 다음과 같은 상황을 기준으로 작성되었습니다:

- 📦 [`flutter-extension-pack`](https://marketplace.visualstudio.com/items?itemName=MrChetan.flutter-extension-pack) 설치 완료
- 🎨 [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) 사용 중
- 🧩 `settings.json`에 Dart/Flutter 관련 설정 포함

## ✅ 기본 설정 요약

### 1. Material Icon Theme 활성화

아이콘 테마 변경:

```json
"workbench.iconTheme": "material-icon-theme"
```

적용 방법:

1. VS Code 좌측 하단 톱니바퀴 아이콘 클릭 → 설정(Preferences)
2. 검색창에 "icon theme" → Material Icon Theme 선택

### 2. Flutter/Dart 개발에 유용한 설정

`settings.json` 내 Dart 관련 설정 항목:

```json
"[dart]": {
    "editor.formatOnSave": true,
    "editor.formatOnType": true,
    "editor.rulers": [80],
    "editor.selectionHighlight": false,
    "editor.suggestSelection": "first",
    "editor.tabCompletion": "onlySnippets",
    "editor.wordBasedSuggestions": "off"
}
```

✨ 상세 설명:

| 설정 항목                  | 설명                                         |
|----------------------------|----------------------------------------------|
| editor.formatOnSave        | 저장 시 자동 포맷팅                          |
| editor.formatOnType        | 입력 중 자동 포맷팅                          |
| editor.rulers              | 80자 기준선 가시화 (코드 스타일 가이드용)    |
| editor.selectionHighlight  | 선택 영역과 동일한 단어 강조 비활성화        |
| editor.suggestSelection    | 추천 항목 중 첫 번째를 기본 선택              |
| editor.tabCompletion       | Tab 키로 스니펫 자동완성만 허용              |
| editor.wordBasedSuggestions| 단어 기반 자동완성 비활성화 (Dart에서는 불필요한 추천 줄임) |

✍️ **settings.json 수정 방법**

1. Command Palette 열기: `Cmd + Shift + P`
2. 명령어 입력: `Preferences: Open Settings (JSON)`
3. 사용자 설정 파일(`settings.json`)을 직접 수정

공식 문서: [VS Code Settings Documentation](https://code.visualstudio.com/docs/getstarted/keybindings)