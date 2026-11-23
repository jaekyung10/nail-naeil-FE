
<div align="center">

# 💅 NailNaeil

### Your Nails, Your Style

**나만의 네일 디자인을 찾고, 견적을 비교하고, 예약하는 네일 서비스**

<br>

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Hilt](https://img.shields.io/badge/Hilt-4285F4?style=for-the-badge&logo=google&logoColor=white)
![Retrofit](https://img.shields.io/badge/Retrofit-48B983?style=for-the-badge&logo=square&logoColor=white)

<br>

**Nail Project | Android Team**


</div>

---

## 💗 About NailNaeil

**NailNaeil(네일내일)**은 사용자가 원하는 네일 디자인을 업로드하고, 여러 네일샵의 견적을 비교하여 예약할 수 있도록 돕는 Android 서비스입니다.

디자인 탐색부터 견적 요청, 네일샵 선택, 예약 관리까지 하나의 흐름으로 연결합니다.

<br>

## ✨ Key Features

| 기능 | 설명 |
|---|---|
| 🔐 **Authentication** | 회원가입, 로그인 및 온보딩 |
| 🏠 **Home** | 네일 디자인 탐색 및 주요 기능 접근 |
| 🎨 **Design Magazine** | 다양한 네일 디자인 탐색 |
| 📸 **Estimate Request** | 원하는 디자인 사진 업로드 및 견적 요청 |
| 💌 **Estimate Management** | 네일샵별 견적 응답 및 상태 확인 |
| 📍 **Shop Details** | 네일샵 상세 정보 및 견적 비교 |
| 📅 **Reservation** | 예약 내역 확인 및 변경·취소 |
| 👤 **My Page** | 사용자 정보 관리 (기존 README 기준 미완성) |

<br>

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| **Language** | Kotlin |
| **Platform** | Android |
| **Architecture** | MVVM |
| **UI** | XML View, Material Design 3 |
| **Asynchronous** | Coroutines, Flow |
| **Networking** | Retrofit2, OkHttp3 |
| **Dependency Injection** | Hilt |
| **Image Loading** | Glide |
| **Build Tool** | Gradle |
| **Collaboration** | Git, GitHub |

**SDK:** Min SDK 24 / Target SDK 36

<br>

## 📱 Service Flow

```text
[회원가입 / 로그인]
        │
        ▼
      [홈]
        │
        ├── 디자인 매거진
        ├── 주소 설정
        │
        ▼
    [견적 요청]
        │
        ├── 01. 디자인 사진 업로드
        ├── 02. 시술 및 견적 정보 입력
        ├── 03. 탐색 범위 지정
        └── 04. 최종 확인
        │
        ▼
      [견적함]
        │
        ├── 요청 및 응답 상태 확인
        ├── 네일샵 견적 비교
        └── 네일샵 상세 정보
        │
        ▼
     [예약 관리]
        │
        ├── 확정된 예약
        ├── 예약 변경 / 취소
        └── 지난 예약
```

<br>

## 📁 Project Structure

주요 아키텍처 구성은 다음과 같습니다.

```text
com.example.nailnaeil/
├── ui/
│   ├── login/          # 로그인 화면 및 ViewModel
│   ├── home/           # 홈 화면 및 ViewModel
│   └── common/         # 공통 UI
│
├── data/
│   ├── repository/     # Repository 구현
│   ├── remote/         # API 및 DTO
│   └── local/          # 로컬 데이터 영역
│
├── domain/
│   └── model/          # 도메인 모델
│
└── util/               # 공통 유틸리티
```

<br>

## 👥 Team Members

| Name | Role | GitHub |
|---|---|---|
| 이원영 | Android Leader | [@sjieys](https://github.com/sjieys) |
| 성가윤 | Android Developer | [@yunviia](https://github.com/yunviia) |
| 배재경 | Android Developer | [@jaekyung10](https://github.com/jaekyung10) |
| 유예은 | Android Developer | [@Yeeun102](https://github.com/Yeeun102) |

<br>

## 🚀 Getting Started

### Requirements

- Android Studio Meerkat 이상
- Android SDK 36
- 프로젝트 Gradle 설정에 호환되는 JDK

### Installation

**1. Clone Repository**

```bash
git clone https://github.com/Nail-Project/nail-naeil-FE.git
cd nail-naeil-FE
```

**2. Open in Android Studio**

프로젝트를 Android Studio에서 열고 Gradle Sync를 진행합니다.

**3. Configure API Keys**

필요한 경우 `local.properties`에 환경 설정을 추가합니다.

```properties
NAVER_CLIENT_ID=your_client_id
NAVER_CLIENT_SECRET=your_client_secret
```

실제 API 설정값은 공개 레포지토리에 업로드하지 않습니다.

**4. Build & Run**

Android 에뮬레이터 또는 실제 기기에서 `app` 모듈을 실행합니다.

<br>

## 🌿 Git Branch Strategy

| Branch | Description |
|---|---|
| `main` | 배포 브랜치 |
| `develop` | 통합 개발 브랜치 |
| `feat/#issue-feature` | 신규 기능 개발 |
| `fix/#issue-bug` | 버그 수정 |

<br>

## 📝 Commit Convention

| Type | Description |
|---|---|
| `feat` | 새로운 기능 추가 |
| `fix` | 버그 수정 |
| `refactor` | 코드 리팩터링 |
| `style` | 코드 스타일 수정 |
| `chore` | 설정 및 기타 작업 |
| `docs` | 문서 수정 |
| `test` | 테스트 코드 추가 |

**Example**

```text
feat: 로그인 화면 구현 (#2)
fix: 예약 화면 오류 수정 (#5)
refactor: ViewModel 로직 분리 (#8)
```

<br>

## 🤝 Collaboration Rules

- `main` / `develop` 브랜치 직접 push 지양
- Issue 기반 기능 브랜치 생성
- Pull Request 템플릿 작성
- 최소 1명 이상의 코드 리뷰 후 병합
- Kotlin 네이밍 컨벤션 준수
- 공통 코드 및 컴포넌트 변경 시 팀원 공유

---

<div align="center">

### 💅 NailNaeil

**Find Your Style, Make Your Nails.**

Made with 💗 by **Nail Project**

</div>
