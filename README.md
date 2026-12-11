# 오픈소스 기여 포트폴리오 (Flutter · iOS)

내가 직접 고쳐서 머지된 Flutter 오픈소스 기여를 **채용 담당자도, 엔지니어도** 읽을 수 있게 정리한 문서입니다.
각 기여는 **SBI(상황 → 행동과 판단 → 영향)** 순서로 쓰고, 비개발자도 이해할 수 있게 **비유(ELI5)와 그림**을 붙였습니다.

---

## 30초 요약

> [!TIP]
> 시간이 없으시면 이 섹션만 보셔도 됩니다.

- **무엇을:** Flutter **공식 패키지 1건**, 커뮤니티 플러그인 **4건**이 머지됐고, 방치된 패키지 **1개**는 포크해서 직접 유지보수하고 있습니다.
- **왜:** Flutter가 iOS 빌드 방식을 바꾸는 시기(CocoaPods → SPM)에 **많이 쓰이는데 대응이 안 된 플러그인**과, **3년 넘게 안 고쳐진 공식 패키지 버그**를 골라 해결했습니다.
- **어떻게:** 모든 PR에서 **기존 사용자를 깨뜨리지 않는 것**을 최우선으로 두고, **새로 지원하는 경로와 기존 경로를 둘 다** 빌드해서 검증했습니다.

| 지표 | 값 |
|---|---|
| 머지된 PR | **5건** (공식 `flutter/packages` 1 + 커뮤니티 4) |
| 기여한 패키지의 월 다운로드 | `image_picker` 약 **500만** · `flutter_foreground_task` 약 **21.9만** · `image_gallery_saver_plus` 약 **13.6만** · `flutter_jailbreak_detection_plus` 약 **6.3만** |
| 해결한 가장 오래된 이슈 | 2023년 8월에 열려 **약 3년 2개월** 동안 열려 있던 공식 이슈 |
| 직접 배포한 패키지 | `flutter_mute_plus` · pub.dev **160/160 pub points** |
| 기존 사용자에게 깨지는 변경 | **0건** |

## 이 기여로 보여 드리는 역량

| 역량 | 근거 | 바로가기 |
|---|---|---|
| **문제의 진짜 원인 찾기** | 증상(무한 로딩) 대신 원인(타입 정보와 실제 디코딩 가능 여부의 불일치)을 고침 · 원본 수정 PR에도 숨어 있던 버그 2개 발견 | [1](#c1), [6](#c6) |
| **하위 호환 설계** | 새 경로를 추가하되 기존 경로는 그대로 · 새 에러를 만들지 않고 기존 에러 규칙 재사용 · 설정 파일 수정 0줄 | [1](#c1), [2](#c2), [5](#c5) |
| **검증 습관** | 새 경로와 기존 경로를 각각 빌드 · 회귀 테스트 · `pod lib lint` · 검증 못 한 부분은 못 했다고 명시 | [1](#c1), [5](#c5), [6](#c6) |
| **대형 오픈소스 프로세스 완주** | Google CLA, 머지 충돌 2번, 테스트 프레임워크 이전에 맞춘 테스트 이전, CI 전체 통과 | [1](#c1) |
| **협업 커뮤니케이션** | 응답 없는 메인테이너에게 세 번 정중히 리마인드, 유지보수를 돕겠다고 제안 → 머지 후 추가 기여 요청을 받음 | [5](#c5) |
| **오너십** | 아무도 안 고치는 패키지를 포크해서 직접 배포하고 관리 | [6](#c6) |

## 기여 목록

| # | 패키지 | 한 줄 요약 | 결과 |
|---|---|---|---|
| 1 | [flutter/packages `image_picker_ios`](#c1) | 못 읽는 사진을 고르면 앱이 멈추던 3년 된 버그 수정 | Merged, 0.8.13+10 배포 |
| 2 | [`flutter_foreground_task`](#c2) | ObjC + Swift 섞인 플러그인에 SPM 지원 추가 | Merged, v11.0.0 배포 |
| 3 | [`image_gallery_saver_plus`](#c3) | 잘못 적힌 `Package.swift` 한 줄 때문에 깨지던 빌드 수정 | Merged |
| 4 | [`is_lock_screen2`](#c4) | SPM 지원 추가, 4일 만에 머지 | Merged, v2.1.0 배포 |
| 5 | [`flutter_jailbreak_detection_plus`](#c5) | 외부 의존성까지 포함한 SPM 지원, 4개월 끈기로 머지 | Merged, v1.10.8 배포 |
| 6 | [`flutter_mute_plus`](#c6) | 방치된 패키지를 포크해서 고치고 직접 배포 | pub.dev 1.1.0, 160/160 pub points |

---

## 읽는 법

모든 항목이 **같은 순서**로 되어 있습니다.

| 순서 | 내용 | 누구를 위한 것 |
|---|---|---|
| **S** 상황 | 무슨 문제가 있었고, 누가 영향을 받았나 | 모두 |
| **B** 행동과 판단 | 내가 한 일, 그리고 **왜 그렇게 판단했는지** | 모두 |
| **I** 영향 | 결과와 숫자 | 모두 |
| 비유와 그림 | 기술 용어를 일상 비유로, Before 위 / After 아래 | 비개발자 |
| 기술 상세 (접혀 있음) | 파일, 버전, 검증 명령 | 엔지니어 |

그림은 모두 같은 색 규칙을 씁니다.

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

---

## 배경: 왜 지금 SPM이었나 (2~5번 공통)

**S · 상황**

- Flutter 3.44부터 iOS 빌드의 기본 방식이 **CocoaPods에서 Swift Package Manager(SPM)로** 바뀌었습니다.
- CocoaPods 중앙 저장소(trunk)는 **2026년 12월 2일부터 읽기 전용**이 된다고 공지됐습니다.
- SPM을 지원하지 않는 플러그인을 쓰는 앱은 **빌드할 때마다 SPM을 끄는 옵션**(`--disable-swift-package-manager`)을 붙여야 합니다. 플러그인 하나 때문에 앱 전체가 새 방식으로 못 넘어가는 셈입니다.

그래서 **많이 쓰이지만 SPM 대응이 안 된 플러그인 4개**를 골라, **같은 날(2026-06-26)** PR을 열었습니다.

| 비유 (ELI5) | 실제로는 |
|---|---|
| **레고 성** | iOS 앱 |
| **레고 부품 상자** | 플러그인 |
| **예전 택배 회사** / 송장 | CocoaPods / `.podspec` |
| **새 택배 회사** / 송장 | SPM / `Package.swift` |
| 기본 택배 회사가 새 회사로 바뀌는 중 | Flutter가 SPM을 기본으로 전환. `Package.swift`가 없으면 경고, 나중엔 에러 예정 |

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
> 2~5번의 공통 원칙: **새 택배(SPM)로도 배달되게 하되, 예전 택배(CocoaPods)를 쓰던 사람은 아무것도 바꿀 필요 없게.**

### 공통 해결 패턴: "상자 두 개" 전략

새 택배(SPM)는 **"한 상자에는 한 나라 말(언어)로 된 부품만"** 받습니다. Objective-C와 Swift가 섞인 상자는 거절당해요.
그래서 **Swift만 담은 새 상자**를 하나 더 만들어 SPM으로 보내고, 원래 상자는 **손대지 않고** CocoaPods로 보냅니다.

**왜 이 방법을 골랐나:** 원래 상자를 Swift로 다 바꾸는 방법도 있지만, 그러면 지금 CocoaPods로 잘 쓰고 있는 사용자까지 위험해집니다. **새 경로는 추가만 하고 기존 경로는 건드리지 않는** 쪽이 메인테이너가 받아들이기도, 사용자가 안심하고 업데이트하기도 쉽습니다.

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

<details>
<summary><b>2, 4, 5번 차이점 비교 (엔지니어용)</b></summary>

| | 2. `flutter_foreground_task` | 4. `is_lock_screen2` | 5. `flutter_jailbreak_detection_plus` |
|---|---|---|---|
| 새 SPM 타깃 | `Sources/flutter_foreground_task` | `Sources/is_lock_screen2` | `Sources/flutter_jailbreak_detection_plus` |
| SPM 최소 iOS | 12.0 | 12.0 | 11.0 (`IOSSecuritySuite` 기준) |
| `pluginClass` | Swift 클래스로 등록 | Swift 클래스로 등록 | **수정 없음** (같은 이름으로 만듦) |
| 이 PR만의 포인트 | umbrella header 대신 `import` 직접 명시 | 공식 `flutter/packages#6677` 패턴 참고 | 외부 의존성 `IOSSecuritySuite`도 SPM으로 |
| 검증 | SPM 켠 빌드 / 끈 빌드 | SPM 켠 빌드 / 끈 빌드 | SPM 켠 빌드 / 끈 빌드 + `pod lib lint` |

</details>

---

<a id="c1"></a>

## 1. 3년 된 버그를 Flutter 공식 패키지에서 고침 · `image_picker_ios`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![pub.dev 0.8.13+10](https://img.shields.io/badge/pub.dev-0.8.13%2B10-0175C2) ![image_picker 월 다운로드 약 500만](https://img.shields.io/badge/image__picker_%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_500%EB%A7%8C-555555) ![이슈 약 3년 2개월](https://img.shields.io/badge/%EC%9D%B4%EC%8A%88-%EC%95%BD_3%EB%85%84_2%EA%B0%9C%EC%9B%94-cf222e)

[PR #12267](https://github.com/flutter/packages/pull/12267) · Fixes [flutter/flutter#132154](https://github.com/flutter/flutter/issues/132154)

> [!NOTE]
> **한 줄로:** 못 읽는 사진(AVIF 등)을 고르면 앱이 하염없이 기다리던 문제를, 앱이 처리할 수 있는 **명확한 에러**로 바꿨습니다.

**S · 상황**

- `image_picker`는 Flutter 앱에서 사진을 고를 때 쓰는 **공식 패키지**입니다 (월 약 500만 다운로드).
- 2023년 8월, "iOS에서 AVIF 사진을 고르면 **로딩이 끝나지 않고 응답이 없다**, 앱을 껐다 켜는 것 말고 방법이 없다"는 이슈가 올라왔고, 그 뒤로 **약 3년 동안 열려** 있었습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| 증상이 아니라 **원인**을 정의: "iOS 사진 선택기는 '이미지'라고 알려주지만, 실제로는 iOS가 못 읽는 데이터를 줄 수 있다" | 로딩만 끊는 식으로 고치면 다른 포맷에서 또 같은 일이 생김. **'못 읽으면 실패로 끝낸다'** 는 규칙을 넣어야 근본 해결 |
| 새 에러를 만들지 않고 **이미 있던 `invalid_image` 에러를 재사용** | 앱 개발자들이 이미 처리하고 있는 에러라서, **코드 수정 없이** 업데이트만 하면 혜택을 받음. 공개 API 문서도 바꿀 필요 없음 |
| **회귀 테스트** 추가: 실패 시 결과를 돌려주지 않는지, 작업이 매달려 있지 않고 끝나는지 | "다시는 같은 문제가 안 생긴다"를 말이 아니라 테스트로 증명 |
| 공식 레포 절차를 **끝까지 완주**: CLA 서명, 머지 충돌 2번 해결, 커밋 이메일 정리, 기존 테스트가 Swift Testing으로 옮겨진 데 맞춰 내 테스트도 이전 | 공식 레포는 코드만 맞다고 머지되지 않음. 리뷰어가 기다리지 않게 요청이 오면 바로 대응 |

**I · 영향**

- 2026-10-08 머지, `image_picker_ios 0.8.13+10`으로 배포. **약 3년 2개월 열려 있던 이슈가 닫혔습니다.**
- 이제 앱은 무한 로딩 대신 에러를 받아서 사용자에게 "이 사진은 쓸 수 없어요" 같은 안내를 할 수 있습니다.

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

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| | 내용 |
|---|---|
| **원인** | `PHPicker`는 `UTTypeImage`를 따르는 타입이라고 알려주면서도, 실제로는 `UIImage`가 디코딩하지 못하는 데이터를 줄 수 있음. 기존 코드는 `nil` 이미지로 계속 진행 |
| **변경** | 사진을 저장하는 `NSOperation`에서 `UIImage`가 `nil`이면 기존 `invalid_image` 에러로 작업 종료 |
| **검증** | 회귀 테스트(콜백이 경로를 돌려주지 않는지, `NSOperation`이 끝나는지) · `flutter_plugin_tools` format / analyze / dart-test / native-test / validate / license-check · `dart pub publish --dry-run` |
| **호환성** | 기존 에러 규칙 재사용, 공개 API 문서 변경 없음 |

</details>

---

<a id="c2"></a>

## 2. ObjC + Swift 섞인 플러그인에 SPM 지원 추가 · `flutter_foreground_task`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v11.0.0](https://img.shields.io/badge/release-v11.0.0-0175C2) ![월 다운로드 약 21.9만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_21.9%EB%A7%8C-555555) ![diff +1,276줄 / 24파일](https://img.shields.io/badge/diff-%2B1%2C276%EC%A4%84_%2F_24%ED%8C%8C%EC%9D%BC-555555)

[PR #387](https://github.com/Dev-hwang/flutter_foreground_task/pull/387)

> [!NOTE]
> **한 줄로:** [상자 두 개 전략](#공통-해결-패턴-상자-두-개-전략)으로 SPM 지원을 추가했습니다. CocoaPods 사용자는 아무것도 안 바꿔도 됩니다.

**S · 상황**

- 앱이 백그라운드에서도 작업을 계속하게 해 주는 플러그인입니다 (월 약 21.9만 다운로드).
- iOS 코드가 Objective-C와 Swift로 섞여 있어서 SPM이 받아 주지 않았습니다. [배경](#배경-왜-지금-spm이었나-25번-공통)처럼, 이 플러그인을 쓰는 앱은 SPM으로 넘어갈 수 없었습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| Swift 파일만 모은 **SPM 전용 타깃을 새로 추가**, 기존 `ios/Classes`는 그대로 | 기존 CocoaPods 사용자에게 **깨지는 변경 0**. 메인테이너도 위험 부담 없이 머지 가능 |
| 원래 자동으로 import되던 것(umbrella header)에 기대던 **파일 3개를 찾아 `import`를 직접 명시** | 새 타깃에선 자동 import가 없어서, 빌드는 돼도 숨은 의존이 남아 있으면 바로 깨짐. 의존 관계를 **눈에 보이게** 만듦 |
| SPM **켠 빌드와 끈 빌드를 둘 다** 확인 | 새 경로만 확인하면 기존 경로가 깨졌는지 모름. "둘 다 된다"가 이 PR의 약속 |

**I · 영향**

- 2026-08-14 머지, **v11.0.0**에 포함되어 배포. 이 플러그인을 쓰는 앱이 SPM으로 넘어갈 수 있게 됐습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 | 상자에 Objective-C 부품과 Swift 부품이 섞여 있어서 새 택배가 거절 | SPM은 한 타깃에 언어를 섞을 수 없음 |
| 해결 | Swift 부품만 담은 **새 상자**를 SPM으로, 원래 상자는 CocoaPods로 | Swift 전용 SPM 타깃 추가, `ios/Classes` 유지 |
| 덤 | 원래 상자는 "Flutter 부품이랑 알림 부품은 원래 같이 있는 거야"라고 믿고 있었는데, 새 상자엔 그런 게 없어서 **이름표를 직접 붙임** | umbrella header가 해 주던 import 대신 `import Flutter` / `import UserNotifications` 명시 |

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

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| | 내용 |
|---|---|
| **원인** | SPM은 한 타깃 안에 Objective-C와 Swift를 섞을 수 없음 |
| **변경** | `ios/flutter_foreground_task/Package.swift` 추가 (swift-tools-version 5.9, iOS 12.0) · Swift 전용 타깃 `Sources/flutter_foreground_task/` · podspec iOS 8.0 → 12.0 · `pubspec.yaml`의 iOS `pluginClass`를 Swift 클래스로 직접 등록 · `ForegroundTask.swift`, `ForegroundTaskLifecycleListeners.swift`에 `import Flutter`, `NotificationPermissionManager.swift`에 `import UserNotifications` |
| **검증** | `flutter build ios --no-codesign` SPM 켠 상태 / 끈 상태 **둘 다 성공** |
| **호환성** | Breaking change 없음. CocoaPods 동작 그대로 |

</details>

---

<a id="c3"></a>

## 3. 한 줄짜리 설정 실수로 깨지던 빌드 수정 · `image_gallery_saver_plus`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![월 다운로드 약 13.6만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_13.6%EB%A7%8C-555555)

[PR #3](https://github.com/ArmanKT/image_gallery_saver_plus/pull/3)

> [!NOTE]
> **한 줄로:** `Package.swift`에 잘못 적힌 의존성 한 줄 때문에 SPM을 쓰는 **모든 앱의 빌드가 깨지던** 문제를, 그 줄을 지워서 고쳤습니다.

**S · 상황**

- 사진과 영상을 갤러리에 저장하는 플러그인입니다 (월 약 13.6만 다운로드).
- SPM 설정 파일은 이미 있었지만, **존재하지 않는 폴더**(`../FlutterFramework`)에 의존하라고 적혀 있었습니다. 그래서 SPM을 켠 앱은 **빌드 자체가 실패**했습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| 잘못된 의존성과 참조를 **삭제** | Flutter 플러그인은 Flutter를 의존성으로 적지 않음. Flutter가 **빌드할 때 스스로 끼워 넣기** 때문 |
| 추측 대신 **레퍼런스로 확인**: Flutter 공식 SPM 가이드, `url_launcher_ios`, `live_activities` 같은 잘 관리되는 플러그인과 대조 | "지워도 된다"를 내 판단이 아니라 **검증된 표준 패턴**으로 설명할 수 있어야 메인테이너가 믿고 머지함 |
| 최소 iOS 버전을 기존 podspec과 맞춤 (13.0 → 12.0) | SPM과 CocoaPods가 **같은 기기 범위**를 지원해야 경로에 따라 결과가 달라지지 않음 |

**I · 영향**

- 2026-07-14 머지 (PR 오픈 후 약 3주). SPM을 쓰는 앱에서 이 플러그인 때문에 빌드가 깨지던 문제가 사라졌습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 문제 | 송장에 **"옆집에서 Flutter 부품도 받아 오세요"** 라고 적혀 있는데, 그 옆집은 **존재하지 않음** | `Package.swift`가 없는 경로 `../FlutterFramework`에 의존 |
| 결과 | 택배 기사가 옆집을 못 찾고 **배달 전체가 실패** | 패키지 resolve 실패, SPM을 쓰는 모든 앱 빌드 실패 |
| 해결 | Flutter 부품은 Flutter가 **알아서 끼워 주니까** 그 줄을 지움 | 잘못된 의존성 삭제. Flutter는 빌드할 때 자동 주입 |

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

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| | 내용 |
|---|---|
| **원인** | `.package(name: "FlutterFramework", path: "../FlutterFramework")` 선언. 해당 패키지가 없어 SPM resolve 실패 |
| **변경** | `FlutterFramework` 패키지 의존성과 product 참조 삭제 · 최소 iOS 13.0 → 12.0 (podspec과 일치) |
| **검증** | Flutter 공식 SPM 템플릿, `live_activities`, `url_launcher_ios`의 `Package.swift`와 구조 대조 |
| **호환성** | Flutter 공식 플러그인 SPM 템플릿과 같은 구조 |

</details>

---

<a id="c4"></a>

## 4. 같은 패턴을 빠르게 재적용 · `is_lock_screen2`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v2.1.0](https://img.shields.io/badge/release-v2.1.0-0175C2) ![diff +409 / -148줄](https://img.shields.io/badge/diff-%2B409_%2F_--148%EC%A4%84-555555) ![리뷰 4일 만에 머지](https://img.shields.io/badge/%EB%A6%AC%EB%B7%B0-4%EC%9D%BC_%EB%A7%8C%EC%97%90_%EB%A8%B8%EC%A7%80-1a7f37)

[PR #10](https://github.com/Wing-Li/flutter_is_lock_screen2/pull/10)

> [!NOTE]
> **한 줄로:** 2번과 같은 문제를 [상자 두 개 전략](#공통-해결-패턴-상자-두-개-전략)으로 해결했고, **4일 만에** 머지됐습니다.

**S · 상황**

- 화면이 잠겼는지 확인하는 플러그인으로, 2번과 똑같이 Objective-C와 Swift가 섞여 있어 SPM이 받아 주지 않았습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| 2번에서 검증한 패턴을 그대로 적용, Swift 단일 SPM 타깃 추가 | 이미 검증된 해법을 **일관되게** 쓰면 리뷰어가 이해하기 쉽고 실수도 줄어듦 |
| PR 설명에 Flutter 공식 레포의 **비슷한 머지 사례**(`flutter/packages#6677`)를 근거로 첨부 | 리뷰어가 "이 방식이 맞나?"를 스스로 확인할 수 있게 해서 리뷰 시간을 줄임 |
| podspec 최소 iOS 11.0 → 12.0, `pluginClass`를 Swift 클래스로 등록 | SPM과 CocoaPods의 지원 범위와 진입점을 맞춤 |

**I · 영향**

- 2026-06-26 오픈, **2026-06-30 머지** (4일). **v2.1.0**에 포함되어 배포.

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

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| | 내용 |
|---|---|
| **원인** | SPM은 한 타깃 안에 Objective-C와 Swift를 섞을 수 없음 |
| **변경** | `ios/is_lock_screen2/Package.swift` 추가 (swift-tools-version 5.9, iOS 12.0) · `Sources/is_lock_screen2/SwiftIsLockScreenPlugin.swift` · podspec iOS 11.0 → 12.0 · `pluginClass` Swift 클래스로 등록 |
| **검증** | `flutter build ios --no-codesign` SPM 켠 상태 / 끈 상태 **둘 다 성공** |
| **호환성** | Breaking change 없음. CocoaPods 경로(`ios/Classes`) 그대로 |

</details>

---

<a id="c5"></a>

## 5. 외부 의존성까지 SPM으로, 4개월의 끈기 · `flutter_jailbreak_detection_plus`

![PR Merged](https://img.shields.io/badge/PR-Merged-8250df) ![release v1.10.8](https://img.shields.io/badge/release-v1.10.8-0175C2) ![월 다운로드 약 6.3만](https://img.shields.io/badge/%EC%9B%94_%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%95%BD_6.3%EB%A7%8C-555555) ![diff +49줄 / 3파일](https://img.shields.io/badge/diff-%2B49%EC%A4%84_%2F_3%ED%8C%8C%EC%9D%BC-555555)

[PR #9](https://github.com/yazanalkamsheh/flutter_jailbreak_detection_plus/pull/9)

> [!NOTE]
> **한 줄로:** 탈옥 감지 플러그인에 SPM 지원을 추가하면서, 꼭 필요한 외부 보안 라이브러리(`IOSSecuritySuite`)까지 SPM으로 받아 오게 했습니다.

**S · 상황**

- iPhone이 탈옥됐는지 검사하는 보안 플러그인입니다 (월 약 6.3만 다운로드).
- 2, 4번처럼 언어가 섞여 있었고, 하나가 더 있었습니다. 검사에 꼭 필요한 **외부 라이브러리가 CocoaPods 설정에만** 적혀 있었습니다.
- 리뷰 승인은 받았지만 메인테이너의 응답이 **두 달 넘게** 없었습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| `IOSSecuritySuite`를 SPM 의존성으로 추가 (2.2.0 이상) | 플러그인만 SPM으로 와도 핵심 라이브러리가 안 오면 **동작하지 않음**. 기능 단위로 끝까지 연결 |
| SPM 경로만 iOS 11.0, CocoaPods는 기존 10.0 **그대로** | 외부 라이브러리의 SPM 패키지가 iOS 11부터 지원. 새 경로는 가능한 범위로 맞추고, **기존 사용자의 지원 범위는 줄이지 않음** |
| 새 클래스 이름을 기존과 **똑같이** 지음 | 플러그인 설정(`pubspec.yaml`)을 **한 글자도 안 바꿔도** 됨. 변경 범위가 작을수록 리뷰와 머지가 쉬움 |
| 검증 결과를 **있는 그대로** 보고: 통과한 것과, 내 변경과 무관하게 원래 실패하던 테스트를 구분해서 적음 | 리뷰어가 "이 실패가 내 PR 때문인가?"를 고민하지 않게 함 |
| 응답 없는 메인테이너에게 **세 번 정중하게 리마인드**. 마지막엔 유지보수를 돕겠다고 제안하고, 그만둔 거라면 패키지에 표시해 달라고 부탁 | 재촉이 아니라 **사용자와 메인테이너 모두에게 도움이 되는 선택지**를 제시 |

**I · 영향**

- 2026-10-27 메인테이너가 SPM 빌드를 직접 확인하고 머지, 같은 날 **v1.10.8** 배포.
- 메인테이너가 앞으로도 PR을 보내 달라며 **추가 기여를 요청**했습니다.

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

### 머지까지의 과정

```mermaid
timeline
    06-26 : PR 오픈
    07-27 : 리뷰 승인
    08-06 : 1차 리마인드
    09-10 : 2차 리마인드 : 수정할 부분이 있는지 질문
    09-30 : 마지막 리마인드 : 유지보수를 돕겠다고 제안
    10-27 : 메인테이너가 SPM 빌드 확인 후 머지 : 같은 날 v1.10.8 배포
```

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| | 내용 |
|---|---|
| **원인** | ObjC + Swift 혼합 타깃, 그리고 `IOSSecuritySuite` 의존성이 CocoaPods에만 선언됨 |
| **변경** | `ios/flutter_jailbreak_detection_plus/Package.swift` 추가 (swift-tools-version 5.9, iOS 11.0) · `IOSSecuritySuite` SwiftPM 의존성 (`from: "2.2.0"`) · 기존 `flutter_jailbreak_detection` method channel을 그대로 등록하는 Swift 클래스 (`jailbroken`, `developerMode`) · SwiftPM 빌드 폴더 `.gitignore` |
| **검증** | `swift package dump-package` · `flutter build ios --simulator` SPM 켠 상태 / 끈 상태 **둘 다 성공** · `pod lib lint` 2가지 설정으로 통과 · `dart analyze` |
| **호환성** | Dart API, Android, CocoaPods 파일 변경 없음 · `pubspec.yaml` 수정 없음 · podspec 최소 iOS 10.0 유지 |

</details>

---

<a id="c6"></a>

## 6. 방치된 패키지를 포크해서 직접 관리 · `flutter_mute_plus`

![pub version](https://img.shields.io/pub/v/flutter_mute_plus?color=0175C2) ![pub points](https://img.shields.io/pub/points/flutter_mute_plus) ![역할 메인테이너](https://img.shields.io/badge/%EC%97%AD%ED%95%A0-%EB%A9%94%EC%9D%B8%ED%85%8C%EC%9D%B4%EB%84%88-1a7f37)

[pub.dev](https://pub.dev/packages/flutter_mute_plus) · [GitHub](https://github.com/TeddyYeung/flutter_mute_plus) · [Flutter Gems 등록 신청](https://github.com/fluttergems/fluttergems/pull/1013)

> [!NOTE]
> **한 줄로:** 2021년 이후 멈춘 `flutter_mute`를 포크해서, 커뮤니티 수정을 **검증해 합치고** 숨은 버그까지 고쳐 **160/160 pub points**로 다시 배포했습니다.

**S · 상황**

- `flutter_mute`는 기기의 무음/진동 모드를 확인하고 바꾸는 패키지입니다. 마지막 배포가 **2021년 12월(0.0.4)** 이고, 그 뒤로 이슈와 PR에 응답이 없었습니다.
- 지금 도구로는 **Android(AGP 8+) 빌드 실패, iOS(Xcode 16+) 컴파일 에러, SPM 미지원 경고**가 났습니다.
- 여러 사람이 고친 PR을 보냈지만 하나도 머지되지 않아, 고친 버전을 쓰려면 git 포크에 직접 의존해야 했습니다.

**B · 행동과 판단**

| 한 일 | 왜 그렇게 했나 |
|---|---|
| PR을 하나 더 보내는 대신 **포크해서 pub.dev에 새 이름으로 배포** | 메인테이너가 응답하지 않으니 PR은 머지될 길이 없음. 사용자에게 필요한 건 **버전이 관리되는 설치 가능한 패키지** |
| 커뮤니티 PR을 그대로 합치지 않고 **하나씩 검증** | SPM PR은 그대로 쓰면 컴파일 에러(`QuartzCore` import 누락)가 났고, Android PR은 오래된 빌드 스크립트를 그대로 두고 있었음 |
| 아무도 몰랐던 버그 수정: `openNotificationPolicySettings()`가 **영원히 안 끝나던** 문제 | Android 쪽이 결과를 안 보내서 `await`가 끝나지 않았음. 고치고 단위 테스트로 고정 |
| 채널, 패키지, 클래스 이름을 바꿔 **원본과 같이 설치해도 충돌 없게**, Dart API는 그대로 | 옮겨 오는 사람은 **import 한 줄만** 바꾸면 됨. 이전 비용을 최소화 |
| 검증 못 한 부분(실제 iPhone의 무음 스위치)은 **못 했다고 README에 명시** | 사용자가 위험을 알고 선택할 수 있게 함 |

**I · 영향**

- pub.dev **1.1.0**, **160/160 pub points**. 1.1.0에서는 무음 모드가 바뀔 때 알려 주는 스트림 API도 추가했습니다.
- git 포크 대신 pub.dev의 정식 패키지로 설치할 수 있게 됐습니다.

| 단계 | 비유 (ELI5) | 실제로는 |
|---|---|---|
| 상황 | 동네 장난감이 2021년 이후 **고쳐 주는 사람이 없어서** 새 놀이터에서 작동 안 함 | `flutter_mute` 0.0.4: 최신 Android, Xcode, SPM에서 문제 |
| 막힘 | 다른 아이들이 고친 부품을 보내도 주인이 **받아 주지 않음** | 수정 PR들이 머지되지 않음 |
| 해결 | 장난감을 **복제**해서 그 부품을 끼우고, 아무도 몰랐던 고장까지 고쳐 **새 이름으로** 내놓음 | fork → 커뮤니티 PR 검증 후 반영 + 버그 2개 추가 수정 → `flutter_mute_plus` 배포 |
| 쓰는 법 | 노는 방법은 똑같음 | Dart API 동일, **import 한 줄만 변경** |

```mermaid
flowchart TB
    subgraph BEFORE["flutter_mute 0.0.4 · 2021년 이후 멈춤"]
        direction LR
        I1["Android<br/>AGP 8+ 빌드 실패"]:::bad ~~~ I2["iOS<br/>Xcode 16+ 컴파일 에러"]:::bad ~~~ I3["SPM<br/>미지원 경고"]:::bad ~~~ I4["숨은 버그<br/>아무도 모르던 2개"]:::bad
    end
    PRS["커뮤니티 수정 PR<br/>(머지 안 됨)"]:::same
    subgraph AFTER["flutter_mute_plus · pub.dev 160/160 pub points"]
        direction LR
        F1["Android<br/>AGP 8 / 9 빌드 성공"]:::good ~~~ F2["iOS<br/>Xcode 16+ 컴파일 성공"]:::good ~~~ F3["SPM<br/>지원 + CocoaPods 유지"]:::good ~~~ F4["숨은 버그<br/>2개 수정 + 테스트"]:::good
    end
    BEFORE ==>|"fork"| AFTER
    PRS -.->|"검증 후 반영"| AFTER
    classDef bad fill:#ffebe9,stroke:#cf222e,color:#1f2328
    classDef good fill:#dafbe1,stroke:#1a7f37,color:#1f2328,stroke-width:2px
    classDef same fill:#f6f8fa,stroke:#8c959f,color:#1f2328
    classDef pod fill:#ddf4ff,stroke:#0969da,color:#1f2328
    classDef spm fill:#fbefff,stroke:#8250df,color:#1f2328
    classDef app fill:#fff8c5,stroke:#9a6700,color:#1f2328
    style BEFORE fill:transparent,stroke:#cf222e,stroke-dasharray:5 5
    style AFTER fill:transparent,stroke:#1a7f37
```

<details>
<summary><b>기술 상세 (엔지니어용)</b></summary>

| 영역 | 문제 | 해결 |
|---|---|---|
| Android | AGP 8 이상에서 빌드 실패 | 빌드 스크립트를 Kotlin DSL로 옮기고 `namespace`, Java/Kotlin 17, compileSdk 36 적용. AGP 8.9.1 / 9.0.1에서 예제 APK 빌드 확인 |
| iOS | Xcode 16 이상에서 `TARGET_OS_SIMULATOR`를 못 찾음 | `#if targetEnvironment(simulator)`로 교체 |
| iOS (SPM) | SPM 미지원 | `Package.swift` 추가, 리소스를 `Bundle.module`로 로드. iOS 18 시뮬레이터 통합 테스트 통과 |
| **새로 발견** · iOS | 원본 SPM PR을 그대로 쓰면 `CACurrentMediaTime`을 못 찾는 컴파일 에러 | 빠져 있던 `QuartzCore` import 추가 |
| **새로 발견** · Android | `openNotificationPolicySettings()`가 영원히 안 끝남 (Android가 결과를 안 보냄) | 결과를 돌려주도록 수정, Dart 단위 테스트 추가 |
| 배포 | 원본과 함께 설치하면 충돌 | method channel, Android 패키지, iOS 클래스 이름 변경 |
| 문서 | README 예제가 실제 API와 다름 | 예제 수정 |

</details>

---

## 정리: 내가 일하는 방식

| 원칙 | 이렇게 생각합니다 | 대표 사례 |
|---|---|---|
| **원인을 고친다** | 증상만 막으면 같은 문제가 다른 모습으로 돌아온다 | [1](#c1), [6](#c6) |
| **기존 사용자를 깨뜨리지 않는다** | 새 방식은 추가하고, 예전 방식은 그대로 둔다. 바꾸는 범위가 작을수록 모두가 안전하다 | [2](#c2), [4](#c4), [5](#c5) |
| **두 경로 모두 증명한다** | "될 것 같다"가 아니라 새 경로와 기존 경로를 각각 빌드해서 보여 준다. 못 한 검증은 못 했다고 쓴다 | [2](#c2), [5](#c5), [6](#c6) |
| **끝까지 가져간다** | 머지와 배포까지가 기여다. 절차와 기다림도 일의 일부다 | [1](#c1), [5](#c5) |
