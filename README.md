# 오픈소스 기여 ELI5 정리

내가 직접 고쳐서 머지된 Flutter 오픈소스 기여를 **"다섯 살에게 설명하듯(ELI5)"** 비유와 그림으로 정리한 문서입니다.

## 읽는 법

모든 항목은 **같은 순서, 같은 색**으로 되어 있어서 한 번만 익히면 끝까지 같은 방식으로 읽을 수 있습니다.

| 순서 | 내용 | 보는 포인트 |
|---|---|---|
| 1 | 배지 + 한 줄 요약 | 결과부터 먼저 |
| 2 | 비유 ↔ 실제 | 왼쪽 비유가 오른쪽 기술 용어와 같은 줄에 대응 |
| 3 | 그림 (Before 위, After 아래) | 빨간색이 초록색으로 바뀐 부분만 보면 됨 |
| 4 | 기술 상세 | 항상 **원인 / 변경 / 검증 / 호환성** 4줄 |

```mermaid
flowchart LR
    L1["문제 / 실패"]:::bad
    L2["새로 추가 / 성공"]:::good
    L3["변경 없음"]:::same
    L4["CocoaPods"]:::pod
    L5["SPM"]:::spm
    L6["iOS 앱"]:::app
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
```

## 한눈에 보기

| # | 패키지 | 유형 | 한 줄 요약 | 결과 |
|---|---|---|---|---|
| 1 | [flutter/packages `image_picker_ios`](#1-flutterpackages--image_picker_ios) | 버그 수정 | 못 읽는 사진을 고르면 앱이 멈추던 버그 수정 | Merged, 0.8.13+10 배포 |
| 2 | [`flutter_foreground_task`](#2-flutter_foreground_task) | SPM 지원 | ObjC + Swift 섞인 플러그인에 SPM 지원 추가 | Merged, v11.0.0 배포 |
| 3 | [`image_gallery_saver_plus`](#3-image_gallery_saver_plus) | SPM 빌드 수정 | 잘못 적힌 `Package.swift` 한 줄 때문에 깨지던 빌드 수정 | Merged |
| 4 | [`is_lock_screen2`](#4-is_lock_screen2) | SPM 지원 | SPM 지원 추가 (CocoaPods 유지) | Merged, v2.1.0 배포 |
| 5 | [`flutter_jailbreak_detection_plus`](#5-flutter_jailbreak_detection_plus) | SPM 지원 | 탈옥 감지 플러그인에 SPM 지원 추가 (외부 의존성까지 SPM으로) | Merged, v1.10.8 배포 |
| 6 | [`flutter_mute_plus`](#6-flutter_mute_plus-직접-관리하는-패키지) | 패키지 유지보수 | 방치된 패키지를 포크해서 고치고 직접 배포 | pub.dev 1.1.0, 160/160 pub points |

---

## 먼저 알아두면 좋은 배경: CocoaPods와 SPM

| 비유 (ELI5) | 실제로는 |
|---|---|
| **레고 성** | iOS 앱 |
| **레고 부품 상자** | 플러그인 |
| **예전 택배 회사** / 송장 | CocoaPods / `.podspec` |
| **새 택배 회사** / 송장 | SPM (Swift Package Manager) / `Package.swift` |
| 기본 택배 회사를 새 회사로 바꾸는 중 | Flutter가 SPM을 기본으로 전환 중. `Package.swift`가 없으면 경고, 나중에 에러가 될 예정 |

```mermaid
flowchart LR
    P["플러그인<br/>(부품 상자)"]:::same
    P -->|"송장: .podspec"| C["CocoaPods<br/>(예전 택배)"]:::pod
    P -->|"송장: Package.swift"| S["SPM<br/>(새 택배)"]:::spm
    C --> A["iOS 앱<br/>(레고 성)"]:::app
    S --> A
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
```

> [!IMPORTANT]
> 2~5번 기여의 공통 목표: **새 택배(SPM)로도 배달되게 하되, 예전 택배(CocoaPods)를 쓰던 사람은 아무것도 바꿀 필요 없게.**

### 공통 패턴: "상자 두 개" 전략 (2, 4, 5번)

새 택배(SPM)는 **"한 상자에는 한 나라 말(언어)로 된 부품만"** 받습니다. Objective-C와 Swift가 섞인 상자는 거절당해요.
그래서 **Swift만 담은 새 상자**를 하나 더 만들어 SPM으로 보내고, 원래 상자는 **손대지 않고** CocoaPods로 보냅니다.

```mermaid
flowchart TB
    subgraph BEFORE["Before: 섞인 상자 하나"]
        direction LR
        O1["ios/Classes<br/>ObjC 래퍼 + Swift 구현"]:::same -->|"빌드 성공"| C1["CocoaPods"]:::pod
        O1 -.->|"거절: 한 타깃에 언어 섞기 불가"| S1["SPM"]:::bad
    end
    subgraph AFTER["After: 상자 두 개"]
        direction LR
        O2["ios/Classes (변경 없음)<br/>ObjC 래퍼 + Swift 구현"]:::same -->|"그대로"| C2["CocoaPods"]:::pod
        N2["Sources/플러그인이름 (새로 추가)<br/>Swift 구현만"]:::good -->|"새로 가능"| S2["SPM"]:::spm
        C2 --> APP["iOS 앱"]:::app
        S2 --> APP
    end
    BEFORE ~~~ AFTER
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style BEFORE fill:transparent,stroke:#cf222e,stroke-dasharray:5 5
    style AFTER fill:transparent,stroke:#1a7f37
```

세 PR은 같은 패턴이고, **다른 점만** 모으면 아래와 같습니다.

| | 2. `flutter_foreground_task` | 4. `is_lock_screen2` | 5. `flutter_jailbreak_detection_plus` |
|---|---|---|---|
| 새 SPM 타깃 | `Sources/flutter_foreground_task` | `Sources/is_lock_screen2` | `Sources/flutter_jailbreak_detection_plus` |
| SPM 최소 iOS | 12.0 | 12.0 | 11.0 (`IOSSecuritySuite` 기준) |
| `pluginClass` | Swift 클래스로 등록 | Swift 클래스로 등록 | **수정 없음** (같은 이름으로 만듦) |
| 이 PR만의 포인트 | umbrella header 대신 `import` 직접 명시 | podspec 최소 iOS 11.0 → 12.0 | 외부 의존성 `IOSSecuritySuite`도 SPM으로 |
| 검증 | SPM 켠 빌드 / 끈 빌드 | SPM 켠 빌드 / 끈 빌드 | SPM 켠 빌드 / 끈 빌드 + `pod lib lint` |

---

## 1. flutter/packages · `image_picker_ios`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![pub.dev 0.8.13+10](https://img.shields.io/badge/pub.dev-0.8.13%2B10-0175C2) ![image_picker 월 다운로드 약 500만](https://img.shields.io/badge/image__picker_%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_500%EB%A7%8C-555555) ![이슈 2023년부터 열려 있던 버그](https://img.shields.io/badge/%EC%9D%B4%EC%8A%88-2023%EB%85%84%EB%B6%80%ED%84%B0_%EC%97%B4%EB%A0%A4_%EC%9E%88%EB%8D%98_%EB%B2%84%EA%B7%B8-cf222e)

[PR #12267](https://github.com/flutter/packages/pull/12267) · Fixes [flutter/flutter#132154](https://github.com/flutter/flutter/issues/132154)

> [!NOTE]
> **한 줄로:** 못 읽는 사진(AVIF 등)을 고르면 앱이 하염없이 기다리던 문제를, **명확한 에러**로 바꿨습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 부탁 | 도우미에게 "사진 하나 골라서 액자에 넣어줘" | `pickImage()` 호출 |
| 문제 | 고른 사진이 액자에 안 들어가는 **이상한 형식(AVIF)**. 도우미는 빈 액자를 든 채 가만히 있거나, "다 했어요!"라고 함 | `UIImage` 디코딩 결과가 `nil`인데 그대로 진행. 응답이 없거나 성공처럼 처리됨 |
| 해결 | **"이 사진은 액자에 못 넣어요"** 라고 분명히 말해 줌 | 기존 `invalid_image` 에러로 `FlutterError` 반환 |

```mermaid
sequenceDiagram
    participant A as Flutter 앱
    participant P as image_picker_ios
    participant D as UIImage 디코더
    A->>P: pickImage() (AVIF 사진 선택)
    P->>D: 이 데이터로 이미지 만들어줘
    D-->>P: nil (못 읽음)
    rect rgba(207, 34, 46, 0.15)
    Note over A,D: Before
    P--xA: 응답 없음, 또는 저장 성공처럼 처리
    Note over A: 로딩이 끝나지 않음
    end
    rect rgba(26, 127, 55, 0.15)
    Note over A,D: After
    P-->>A: FlutterError(invalid_image)
    Note over A: 에러를 받아 사용자에게 안내 가능
    end
```

### 기술 상세

| | 내용 |
|---|---|
| **원인** | `PHPicker`는 `UTTypeImage` 타입이라고 알려주면서도, 실제로는 `UIImage`가 디코딩하지 못하는 데이터를 줄 수 있음 |
| **변경** | 사진을 저장하는 `NSOperation`에서 `UIImage`가 `nil`이면 기존 `invalid_image` 에러로 작업 종료 |
| **검증** | 회귀 테스트 추가: 콜백이 경로를 돌려주지 않는지, `NSOperation`이 정상적으로 끝나는지 확인 (Swift Testing) |
| **호환성** | 새 API 없이 **이미 있는 에러 규칙을 재사용** |

### 머지까지의 과정

```mermaid
timeline
    07-22 : PR 오픈 : Google CLA 서명
    09-03 ~ 09-04 : upstream 변경으로 생긴 머지 충돌 해결
    09-22 ~ 09-28 : 커밋 작성자 이메일을 CLA 등록 이메일로 수정 : 버전 재조정
    10-01 ~ 10-02 : 다시 생긴 충돌 해결 : ObjC 테스트가 Swift Testing으로 옮겨진 데 맞춰 내 테스트도 이전
    10-03 : CI 전체 통과 (iOS 네이티브 테스트 포함)
    10-08 : 머지 : 0.8.13+10 pub.dev 배포
```

---

## 2. `flutter_foreground_task`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v11.0.0](https://img.shields.io/badge/release-v11.0.0-0175C2) ![월 다운로드 약 21.9만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_21.9%EB%A7%8C-555555) ![diff +1,276줄 / 24파일](https://img.shields.io/badge/diff-%2B1%2C276%EC%A4%84_%2F_24%ED%8C%8C%EC%9D%BC-555555)

[PR #387](https://github.com/Dev-hwang/flutter_foreground_task/pull/387)

> [!NOTE]
> **한 줄로:** ObjC + Swift가 섞인 플러그인에 [상자 두 개 전략](#공통-패턴-상자-두-개-전략-2-4-5번)으로 SPM 지원을 추가했습니다. CocoaPods 사용자는 그대로.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 | 상자에 Objective-C 부품과 Swift 부품이 섞여 있어서 새 택배가 거절 | SPM은 한 타깃에 언어를 섞을 수 없음 |
| 해결 | Swift 부품만 담은 **새 상자**를 SPM으로, 원래 상자는 CocoaPods로 | Swift 전용 SPM 타깃 추가, `ios/Classes` 유지 |
| 덤 | 원래 상자는 "Flutter 부품이랑 알림 부품은 원래 같이 있는 거야"라고 믿고 있었는데, 새 상자엔 그런 게 없어서 **이름표를 직접 붙임** | umbrella header가 해 주던 import가 없어서 `import Flutter` / `import UserNotifications` 명시 |

```mermaid
flowchart TB
    subgraph BEFORE["Before"]
        direction LR
        O1["ios/Classes<br/>ObjC 래퍼 + Swift 구현"]:::same -->|"빌드 성공"| C1["CocoaPods"]:::pod
        O1 -.->|"거절: 언어 섞기 불가"| S1["SPM"]:::bad
    end
    subgraph AFTER["After"]
        direction LR
        O2["ios/Classes (변경 없음)<br/>ObjC 래퍼 + Swift 구현"]:::same --> C2["CocoaPods"]:::pod
        N2["Sources/flutter_foreground_task (새로 추가)<br/>Swift 구현만<br/><b>+ import Flutter</b><br/><b>+ import UserNotifications</b>"]:::good --> S2["SPM"]:::spm
        C2 --> APP["iOS 앱"]:::app
        S2 --> APP
    end
    BEFORE ~~~ AFTER
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style BEFORE fill:transparent,stroke:#cf222e,stroke-dasharray:5 5
    style AFTER fill:transparent,stroke:#1a7f37
```

### 기술 상세

| | 내용 |
|---|---|
| **원인** | SPM은 한 타깃 안에 Objective-C와 Swift를 섞을 수 없음 |
| **변경** | `ios/flutter_foreground_task/Package.swift` 추가 (swift-tools-version 5.9, iOS 12.0) · Swift 파일만 모은 SPM 타깃 · `pubspec.yaml`의 iOS `pluginClass`를 Swift 클래스로 바로 등록 · umbrella header에 기대던 파일 3개에 `import Flutter` / `import UserNotifications` 명시 |
| **검증** | SPM 켠 빌드 / 끈 빌드(CocoaPods) **둘 다 성공** |
| **호환성** | 기존 사용자에게 깨지는 변경 없음 |

---

## 3. `image_gallery_saver_plus`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![월 다운로드 약 13.6만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_13.6%EB%A7%8C-555555)

[PR #3](https://github.com/ArmanKT/image_gallery_saver_plus/pull/3)

> [!NOTE]
> **한 줄로:** `Package.swift`에 잘못 적힌 의존성 한 줄 때문에 SPM을 쓰는 모든 앱의 빌드가 깨지던 문제를, 그 줄을 지워서 고쳤습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 | 송장에 **"옆집에서 Flutter 부품도 받아 오세요"** 라고 적혀 있는데, 그 옆집은 **존재하지 않음** | `Package.swift`가 없는 경로 `../FlutterFramework`에 의존 |
| 결과 | 택배 기사가 옆집을 못 찾고 **배달 전체가 실패** | 패키지 resolve 실패, SPM을 쓰는 모든 앱 빌드 실패 |
| 해결 | Flutter 부품은 Flutter가 **알아서 끼워 주니까** 그 줄을 지움 | 잘못된 의존성 삭제. Flutter 프레임워크는 빌드할 때 자동 주입 |

```mermaid
flowchart TB
    subgraph BEFORE["Before"]
        direction LR
        PS1["Package.swift"]:::same -->|"의존성: ../FlutterFramework"| X["존재하지 않는 폴더"]:::bad
        X -->|"resolve 실패"| F1["SPM을 쓰는 모든 앱<br/>빌드 실패"]:::bad
    end
    subgraph AFTER["After"]
        direction LR
        PS2["Package.swift<br/>(잘못된 의존성 삭제)"]:::good --> R["resolve 성공"]:::good
        R --> B2["앱 빌드 성공"]:::good
        FL["Flutter"]:::same -.->|"빌드할 때 자동 주입"| B2
    end
    BEFORE ~~~ AFTER
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style BEFORE fill:transparent,stroke:#cf222e,stroke-dasharray:5 5
    style AFTER fill:transparent,stroke:#1a7f37
```

### 기술 상세

| | 내용 |
|---|---|
| **원인** | 있지도 않은 `FlutterFramework` 패키지 의존성과 product 참조 |
| **변경** | 잘못된 의존성 / product 참조 삭제 · 최소 iOS 버전을 podspec과 같게 맞춤 (13.0 → 12.0) |
| **검증** | 패키지 resolve와 앱 빌드 성공 |
| **호환성** | Flutter 공식 플러그인 SPM 템플릿과 같은 구조 (`url_launcher_ios` 등과 같은 패턴) |

---

## 4. `is_lock_screen2`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v2.1.0](https://img.shields.io/badge/release-v2.1.0-0175C2) ![diff +409 / -148줄](https://img.shields.io/badge/diff-%2B409_%2F_--148%EC%A4%84-555555)

[PR #10](https://github.com/Wing-Li/flutter_is_lock_screen2/pull/10)

> [!NOTE]
> **한 줄로:** 2번과 같은 문제, 같은 해결. [상자 두 개 전략](#공통-패턴-상자-두-개-전략-2-4-5번)을 그대로 적용했습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 | Objective-C와 Swift가 섞인 상자라서 새 택배가 거절 | SPM은 한 타깃에 언어를 섞을 수 없음 |
| 해결 | Swift만 담은 새 상자는 SPM으로, 기존 상자는 CocoaPods로 | Swift 단일 SPM 타깃 추가, `ios/Classes` 유지 |

```mermaid
flowchart LR
    subgraph AFTER["After"]
        direction LR
        O["ios/Classes (변경 없음)<br/>ObjC 래퍼 + Swift 구현"]:::same --> CP["CocoaPods"]:::pod
        N["Sources/is_lock_screen2 (새로 추가)<br/>SwiftIsLockScreenPlugin.swift"]:::good --> SPM["SPM"]:::spm
        CP --> APP["iOS 앱"]:::app
        SPM --> APP
    end
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style AFTER fill:transparent,stroke:#1a7f37
```

### 기술 상세

| | 내용 |
|---|---|
| **원인** | SPM은 한 타깃 안에 Objective-C와 Swift를 섞을 수 없음 |
| **변경** | `Package.swift` 추가 (swift-tools-version 5.9, iOS 12.0), Swift 단일 타깃 · podspec 최소 iOS 11.0 → 12.0 · `pluginClass`를 Swift 클래스로 등록 |
| **검증** | SPM 켠 빌드 / 끈 빌드 **둘 다 성공** |
| **호환성** | CocoaPods 경로(`ios/Classes`) 변경 없음 |

---

## 5. `flutter_jailbreak_detection_plus`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v1.10.8](https://img.shields.io/badge/release-v1.10.8-0175C2) ![월 다운로드 약 6.3만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_6.3%EB%A7%8C-555555) ![diff +49줄 / 3파일](https://img.shields.io/badge/diff-%2B49%EC%A4%84_%2F_3%ED%8C%8C%EC%9D%BC-555555)

[PR #9](https://github.com/yazanalkamsheh/flutter_jailbreak_detection_plus/pull/9)

> [!NOTE]
> **한 줄로:** [상자 두 개 전략](#공통-패턴-상자-두-개-전략-2-4-5번)에 더해, 탈옥 검사용 외부 부품 `IOSSecuritySuite`까지 SPM으로 받아 오게 했습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 1 | 2, 4번처럼 Objective-C와 Swift가 섞인 상자 | SPM은 한 타깃에 언어를 섞을 수 없음 |
| 문제 2 | 탈옥 검사용 **다른 회사 부품**이 꼭 같이 와야 하는데, 예전 송장에만 적혀 있고 새 송장은 아예 없음 | `IOSSecuritySuite` 의존성이 podspec에만 있고 `Package.swift` 없음 |
| 해결 | 새 상자를 만들고 새 송장에 **"이 부품도 같이 받아 오세요"** 라고 적음 | Swift 전용 SPM 타깃 + `IOSSecuritySuite` SPM 의존성 |
| 덤 | 새 상자 안 부품 이름을 원래 부품과 **똑같이** 지어서 설정을 한 글자도 안 바꿈 | 클래스 이름 = `pluginClass` → `pubspec.yaml` 수정 없음 |

```mermaid
flowchart LR
    subgraph AFTER["After"]
        direction LR
        ISS["IOSSecuritySuite<br/>(외부 의존성)"]:::same
        O["ios/Classes (변경 없음)<br/>ObjC 래퍼 + Swift 구현"]:::same
        N["Sources/flutter_jailbreak_detection_plus (새로 추가)<br/>FlutterJailbreakDetectionPlugin.swift"]:::good
        ISS -.->|"podspec 의존성 (기존)"| O
        ISS ==>|"Package.swift 의존성 2.2.0 이상 (새로)"| N
        O --> CP["CocoaPods"]:::pod
        N --> SPM["SPM"]:::spm
        CP --> APP["iOS 앱"]:::app
        SPM --> APP
    end
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style AFTER fill:transparent,stroke:#1a7f37
```

### 기술 상세

| | 내용 |
|---|---|
| **원인** | ObjC + Swift 혼합 타깃, 그리고 `IOSSecuritySuite` 의존성이 CocoaPods에만 선언됨 |
| **변경** | `ios/flutter_jailbreak_detection_plus/Package.swift` 추가 (swift-tools-version 5.9) · `IOSSecuritySuite`를 SwiftPM 의존성으로 추가 (`from: "2.2.0"`) · 기존 `flutter_jailbreak_detection` method channel을 그대로 등록하는 Swift 클래스 추가 (`jailbroken`, `developerMode`) |
| **검증** | SPM 켠 빌드 / 끈 빌드 **둘 다 성공**, `pod lib lint` 통과 |
| **호환성** | Dart API, Android, CocoaPods 파일 변경 없음 · `pubspec.yaml` 수정 없음 · `IOSSecuritySuite` Swift 패키지가 iOS 11부터 지원해서 SPM 경로만 iOS 11.0, podspec은 기존 10.0 그대로 |

### 머지까지의 과정

```mermaid
timeline
    06-26 : PR 오픈
    07-27 : 리뷰 승인
    08-06 ~ 09-30 : 메인테이너 응답이 없어 세 번 정중하게 리마인드 : 마지막 커밋이 2025년 10월이라 유지보수 가능 여부도 확인
    10-27 : 메인테이너가 SPM 빌드를 직접 확인하고 머지 : 같은 날 v1.10.8 pub.dev 배포
```

---

## 6. `flutter_mute_plus` (직접 관리하는 패키지)

![pub version](https://img.shields.io/pub/v/flutter_mute_plus?color=0175C2) ![pub points](https://img.shields.io/pub/points/flutter_mute_plus) ![역할 메인테이너](https://img.shields.io/badge/%EC%97%AD%ED%95%A0-%EB%A9%94%EC%9D%B8%ED%85%8C%EC%9D%B4%EB%84%88-1a7f37)

[pub.dev](https://pub.dev/packages/flutter_mute_plus) · [GitHub](https://github.com/TeddyYeung/flutter_mute_plus) · [Flutter Gems 등록 신청](https://github.com/fluttergems/fluttergems/pull/1013)

> [!NOTE]
> **한 줄로:** 2021년 이후 방치된 `flutter_mute`를 포크해서, 커뮤니티 수정과 새로 찾은 버그 수정을 합쳐 **160/160 pub points**로 다시 배포했습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 상황 | 동네 장난감이 2021년 이후 **고쳐 주는 사람이 없어서** 새 놀이터에서 작동 안 함 | `flutter_mute` 0.0.4: 최신 Android, Xcode, SPM에서 문제 |
| 막힘 | 다른 아이들이 고친 부품을 보내도 주인이 **받아 주지 않음** | 수정 PR들이 머지되지 않음 |
| 해결 | 장난감을 **복제**해서 그 부품을 끼우고, 아무도 몰랐던 고장까지 고쳐 **새 이름으로** 내놓음 | fork → 커뮤니티 PR 반영 + 버그 2개 추가 수정 → `flutter_mute_plus` 배포 |
| 쓰는 법 | 노는 방법은 똑같음 | Dart API 동일, **import 한 줄만 변경** |

```mermaid
flowchart LR
    subgraph BEFORE["flutter_mute 0.0.4 (2021년 이후 멈춤)"]
        direction TB
        I1["Android: AGP 8 이상 빌드 실패"]:::bad
        I2["iOS: Xcode 16 이상 컴파일 에러"]:::bad
        I3["SPM 미지원 경고"]:::bad
        I4["아무도 몰랐던 버그 2개"]:::bad
    end
    subgraph AFTER["flutter_mute_plus"]
        direction TB
        F1["AGP 8 / 9 빌드 성공"]:::good
        F2["Xcode 16+ 컴파일 성공"]:::good
        F3["SPM 지원 + CocoaPods 유지"]:::good
        F4["버그 2개 수정 + 테스트"]:::good
    end
    I1 --> F1
    I2 --> F2
    I3 --> F3
    I4 --> F4
    PRS["다른 사람들이 보낸 수정 PR<br/>(머지 안 됨)"]:::same -.->|"반영"| AFTER
    AFTER --> PUB["pub.dev 배포<br/>160/160 pub points"]:::good
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style BEFORE fill:transparent,stroke:#cf222e,stroke-dasharray:5 5
    style AFTER fill:transparent,stroke:#1a7f37
```

### 무엇을 고쳤나

| 영역 | 문제 | 해결 |
|---|---|---|
| Android | AGP 8 이상에서 빌드 실패 | 빌드 스크립트를 Kotlin DSL로 옮기고 `namespace`, Java/Kotlin 17, compileSdk 36 적용 |
| iOS | Xcode 16 이상에서 `TARGET_OS_SIMULATOR`를 못 찾음 | `#if targetEnvironment(simulator)`로 교체 |
| iOS (SPM) | SPM 미지원 | `Package.swift` 추가, 리소스를 `Bundle.module`로 로드 |
| **새로 발견** · iOS | 원본 SPM PR을 그대로 쓰면 `CACurrentMediaTime`을 못 찾는 컴파일 에러 | 빠져 있던 `QuartzCore` import 추가 |
| **새로 발견** · Android | `openNotificationPolicySettings()`가 영원히 안 끝남 (Android가 결과를 안 보냄) | 결과를 돌려주도록 수정, Dart 단위 테스트 추가 |
| 배포 | 원본과 함께 설치하면 충돌 | method channel, Android 패키지, iOS 클래스 이름 변경 |
| 문서 | README 예제가 실제 API와 다름 | 예제 수정 |

---

## 공통으로 보여 주는 것

```mermaid
mindmap
  root((기여 스타일))
    하위 호환
      CocoaPods 경로 유지
      Dart API 그대로
    검증
      SPM 켠 빌드와 끈 빌드 둘 다 확인
      회귀 테스트와 단위 테스트 추가
    끝까지 마무리
      CLA와 충돌 해결
      리뷰 반영
      배포까지 확인
    생태계 관점
      방치된 패키지 포크
      커뮤니티 수정 반영
```

| 원칙 | 의미 | 대표 사례 |
|---|---|---|
| **기존 사용자를 깨뜨리지 않기** | 새 방식을 추가하면서도 예전 방식은 그대로 둠 | 2, 4, 5번 CocoaPods 경로 유지 · 6번 Dart API 동일 |
| **두 경로 모두 검증하기** | SPM과 CocoaPods를 각각 빌드해서 확인 | 2, 4, 5번 SPM 켠/끈 빌드 |
| **끝까지 가져가기** | CLA, 충돌 해결, 테스트 이전 같은 절차를 끝까지 마무리하고 배포까지 확인 | 1번 공식 Flutter 레포 머지 · 5번 리마인드 후 머지 |
