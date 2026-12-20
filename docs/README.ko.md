**Language / 语言:** [English](../README.md) · [简体中文](README.zh-CN.md) · [Italiano](README.it.md) · [日本語](README.ja.md) · **한국어**

# 阅读记录 (Reading Records) 프로젝트 문서

이 프로젝트는 iOS 플랫폼을 위해 개발된 디지털 독서 관리 도구로, 사용자에게 효율적이고 개인적인 독서 진행률 추적 및 데이터 관리 솔루션을 제공하는 것을 목표로 합니다. 이 시스템은 Apple의 최신 SwiftUI 프레임워크와 SwiftData 데이터베이스를 사용하여 구축되었으며, MVVM 아키텍처 패턴을 엄격하게 따릅니다.

### 1. 프로젝트 개요
* **개발 기간**: 2026년 4월 18일 ~ 2026년 4월 25일
* **핵심 목표**: 다수의 책을 읽을 때 진행률을 정량화하기 어렵고 데이터가 손실되기 쉬운 문제를 해결합니다.

### 2. 기술 스택 및 환경 요구 사항

#### 2.1 기술 사양
* **프로그래밍 언어**: Swift 5.10
* **UI 프레임워크**: SwiftUI
* **데이터베이스**: SwiftData (Core Data의 발전형)
* **내보내기 형식**: JSON (JavaScript Object Notation)
* **통신 컴포넌트**: MessageUI (이메일 피드백 시스템 용)

#### 2.2 실행 환경
* **IDE**: Xcode 17.0 이상
* **운영 체제**: iOS 17.0 이상
* **권장 하드웨어**: iPhone 15 Pro 이상의 시뮬레이터 또는 실제 기기

### 3. 기능 모듈 설명

#### 3.1 도서 및 진행률 관리
* **구조화된 저장소**: 제목, 저자, 출판사 및 ISBN 관련 정보를 포함한 도서 메타데이터를 저장합니다.
* **원자적 기록**: 모든 독서 진행률은 독립적인 `ReadingLog` 객체로 기록되며, 시스템은 알고리즘을 통해 현재 페이지 수와 진행률(%)을 실시간으로 계산합니다.
* **종속 삭제 (Cascade)**: `@Relationship(deleteRule: .cascade)`를 사용하여 도서 삭제 시 관련된 독서 기록도 자동으로 삭제되도록 하여 데이터베이스의 무결성을 유지합니다.

#### 3.2 데이터 백업 및 복원 (Data Portability)
* **내보내기 로직**: 전체 `[Book]` 객체 그래프를 JSON 문자열로 직렬화하고, `UIActivityViewController`를 통해 기기 간 공유를 지원합니다.
* **가져오기 로직**: 시스템 수준의 파일 선택인 `.fileImporter`를 지원하며, 안전한 데이터 복원을 구현합니다.

#### 3.3 다국어 지원 (i18n)
* **동적 전환**: 시스템 설정과 독립적인 앱 내 언어 전환 로직으로 **중국어 간체**, **영어**, **이탈리아어**, **일본어**, **한국어**를 지원합니다.
* **리소스 관리**: String Catalogs (`.xcstrings`)를 기반으로 정밀한 다국어 텍스트 매칭을 제공합니다.

### 4. 프로젝트 디렉토리 구조

```text
./
├── 阅读记录/                 # 메인 앱 디렉토리
│   ├── ____App.swift       # 앱 진입점
│   ├── Models/             # 핵심 데이터 모델 (Book, ReadingInsights)
│   ├── Views/              # UI 프레젠테이션 계층
│   │   ├── ContentView.swift & MainTabView.swift
│   │   ├── Book/           # 도서 목록, 편집 및 진행률 컴포넌트
│   │   ├── History/        # 독서 기록 및 태그 관리
│   │   ├── Profile/        # 사용자 설정 및 데이터 관리
│   │   └── Statistics/     # 통계 차트, 배지 및 타임라인
│   ├── Managers/           # 비즈니스 로직 계층
│   ├── Resources/          # 다국어 리소스 (Localizable.xcstrings)
│   └── Assets.xcassets/    # 정적 리소스 (아이콘, 색상 등)
└── 阅读记录.xcodeproj        # Xcode 프로젝트 파일
```

### 5. 설치 및 실행 가이드
1. **저장소 복제**:
   ```bash
   git clone https://github.com/Vesaluna/ReadingRecords.git
   ```
2. **프로젝트 실행**: 루트 디렉토리에 있는 `阅读记录.xcodeproj` 파일을 두 번 클릭합니다.
3. **환경 설정**: Xcode 상단 툴바에서 적절한 iOS 17+ 시뮬레이터(iPhone 15 Pro 권장)를 선택합니다.
4. **빌드 및 실행**: `Command + R`을 눌러 앱을 실행합니다.

### 6. 개발 표준 요약
* **성능 최적화**: `@Query` 속성 래퍼를 사용하여 효율적인 데이터베이스 검색을 구현합니다.
* **보안**: 가져오기 과정에서 엄격한 유형 검증 및 예외 처리(`do-catch`)를 수행하여 손상된 JSON 파일로 인한 앱 충돌을 방지합니다.
* **상호 작용**: 주요 작업에 `UIImpactFeedbackGenerator` 햅틱 피드백을 통합하여 사용자 경험을 향상시킵니다.

### 7. 참고 자료 및 감사의 말

#### 7.1 기술 문서 및 언어 사양
* **[Swift 공식 문서 (중국어판)](https://swift.readthedocs.io/zh-cn/latest/)**: 프로젝트의 핵심 로직, 문법 및 설계 아키텍처의 주요 참고 자료입니다.
* **[Apple Developer Documentation](https://developer.apple.com/documentation/)**: SwiftUI 프레임워크, SwiftData 및 iOS 시스템 API에 대한 심층 학습 자료입니다.

#### 7.2 AI 지원 협력
* **[Google Gemini](https://gemini.google.com/)**: **AI 보조 개발자**로서 코드 리팩토링, 다국어 현지화(IT/JA/KO), 디버깅 및 문서 작성을 지원했습니다.
* **[Nano Banana 2 (Gemini 3 Flash Image)](https://gemini.google.com/)**: 앱의 시각 자료, UI 콘셉트 디자인 및 아이콘 초안 생성을 보조했습니다.

### 8. 라이선스 및 고지 사항

#### 8.1 오픈 소스 라이선스
* 본 프로젝트는 **[MIT License](../LICENSE)**를 따릅니다. 원본 저작권 고지 및 라이선스 고지 사항을 포함하는 조건 하에 본 소프트웨어를 자유롭게 사용, 복제, 수정 및 배포할 수 있습니다.

#### 8.2 학술 고지
* 본 프로젝트는 **학술 교류** 및 **과제 제출** 목적으로만 제작되었습니다.
* 개발자는 본 소프트웨어 사용으로 인해 발생하는 어떠한 직간접적인 손실에 대해서도 책임을 지지 않습니다.
