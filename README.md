# 🍳 조합키친 (Combo Kitchen)

> 재료를 직접 골라 셰프에게 맡기는 **조합 레스토랑 모바일 반응형 키오스크 주문 시스템**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green)

<br>

## 📋 소개

**조합키친**은 손님이 직접 원하는 재료를 골라 주방장에게 조리를 맡기는 컨셉의 레스토랑을 위한 태블릿 모바일 반응형 키오스크 주문 시스템입니다.

회전초밥처럼 **컨베이어 벨트 위의 재료를 드래그하여 냄비에 넣는** 직관적인 UI로, 누구나 쉽고 재미있게 주문할 수 있습니다.

> ⚠️ 비상업 프로젝트입니다.

<br>

## ✨ 주요 기능

### 🍣 컨베이어 벨트 재료 선택
- 2줄 트랙이 서로 반대 방향으로 회전
- 3D 접시 디자인 (광택, 그림자, 내부 링)
- **드래그 앤 드롭**으로 냄비에 재료 투입
- 터치 탭으로도 추가 가능 (태블릿 호환)
- 속도 조절 (느림 / 보통 / 빠름 / 정지)
- 카테고리별 필터링

### 🍲 냄비 시스템
- 벨트 사이에 위치한 시각적 냄비
- 재료 투입 시 떨어지는 애니메이션
- 김(steam) 이펙트
- 실시간 재료 수 & 가격 표시
- 냄비 안 재료 클릭으로 제거

### 🔥 인기 조합 & 셰프 추천
- 미리 구성된 인기 메뉴 원터치 주문
- 셰프추천 / 인기 / NEW 배지 표시
- 관리자 모드에서 자유롭게 편집

### 🛒 장바구니 & 주문
- 여러 요리 동시 주문
- 재료비 / 조리비 / 옵션비 분리 표시
- 주문 확인 모달
- 상세 영수증 생성

### ⚙️ 관리자 모드
- **재료 관리**: 카테고리 추가/삭제, 재료 추가/수정/삭제
- **인기조합 관리**: 조합 추가/수정/삭제 (재료 칩 선택 UI)
- 모든 변경사항 `localStorage`에 자동 저장

<br>

## 🚀 사용 방법

### GitHub Pages로 바로 사용

1. 이 저장소를 **Fork** 합니다
2. Settings → Pages → Source를 `main` 브랜치로 설정
3. `https://[사용자명].github.io/combo-kitchen/` 에서 접속

### 로컬에서 실행

```bash
git clone https://github.com/[사용자명]/combo-kitchen.git
cd combo-kitchen
# 아무 웹서버로 실행하거나 index.html을 브라우저에서 직접 열기
open index.html
```

> 별도의 빌드, 의존성 설치가 필요 없습니다. **단일 HTML 파일**로 동작합니다.

<br>

## 🖥 사용 환경

| 환경 | 지원 |
|------|------|
| 태블릿 (iPad, Galaxy Tab 등) | ✅ 최적화 |
| 데스크탑 브라우저 | ✅ |
| 모바일 | ⚠️ 기본 지원 (세로 화면 시 제한적) |

<br>

## 📁 프로젝트 구조

```
combo-kitchen/
├── index.html    ← 전체 앱 (HTML + CSS + JS 단일 파일)
├── README.md
└── LICENSE
```

<br>

## 🎨 커스터마이징

### 재료 & 가격 수정
관리자 모드(⚙️ 버튼)에서 UI로 직접 수정하거나, `index.html` 내 `ING` 객체를 편집합니다.

### 조리법 수정
`index.html` 내 `MTH` 배열을 편집합니다.

```javascript
const MTH = [
  { name: '볶음', emoji: '🔥', desc: '센 불에 빠르게', price: 200 },
  // ...
];
```

### 브랜드 변경
HTML 상단의 `조합키친` 텍스트와 `brand-ic` 이모지를 변경합니다.

<br>

## 📄 라이선스

MIT License — 자유롭게 사용, 수정, 배포할 수 있습니다.
