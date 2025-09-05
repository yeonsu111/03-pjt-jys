# SSAFY 14기 관통프로젝트_03

# 🎬 Movie Community Web Project

Bootstrap을 활용해 **영화 추천 커뮤니티 웹 서비스**의 기본 페이지들을 구현


---

## 📌 구현 과정

### 1️⃣ Navbar & Login Modal
- Bootstrap Navbar Component로 상단 고정 메뉴 구현  
- Home / Community / Login 메뉴 추가  
- Login 버튼 클릭 시 Modal 창 팝업 → form을 이용한 로그인 UI 구성  
---
![캡쳐](./skeleton/images/b1.png)
---
![캡쳐](./skeleton/images/a1.png)
---
![캡쳐](./skeleton/images/b2.png)
---
![캡쳐](./skeleton/images/a2.png)


👉 **학습한 내용**:  
- `fixed-top` 속성으로 스크롤해도 항상 보이게 만들 수 있음  
- 반응형 메뉴 전환(`navbar-expand-lg`) 구조 이해  

---

### 2️⃣ Header (Carousel)
- Bootstrap Carousel Component 활용  
- 3장의 이미지(header1.jpg ~ header3.jpg)로 자동 순환되는 슬라이드 구현  
- 화면 크기에 따라 최대 width 조정 (`1320px` 제한, 미만일 경우 100%)  

👉 **새로 배운 것**:  
- `@media` 쿼리를 활용해 특정 해상도 이상/이하에서 스타일을 다르게 적용  
- 이미지에 `object-fit: cover`를 주면 화면 비율에 맞게 꽉 차게 보임 🌟  

---

### 3️⃣ Section (영화 카드 목록)
- Bootstrap Card Component로 영화 정보 카드 6개 구성  
- 포스터 + 제목 + 설명 표시  
- 반응형 레이아웃  
  - <768px: 1개  
  - ≥768px: 2개  
  - ≥992px: 3개  

👉 **어려웠던 부분**:  
- 카드 높이를 동일하게 맞추는 부분 → `h-100` 속성으로 해결 👍  

---

### 4️⃣ Community Page (Aside + Section + Pagination)
- **Aside**: List Group 메뉴 (Box Office, Movies, Genres, Actors)  
- **Section**: 커뮤니티 글 목록  
  - ≥992px: Table 형식  
  - <992px: Article 카드 형식  
- **Pagination**: 항상 중앙 정렬된 Bootstrap Pagination 추가  

---
![사진](./skeleton/images/b3.png)
---
![사진](./skeleton/images/a3.png)
---

👉 **배운 점**:  
- 같은 데이터를 화면 크기에 따라 전혀 다르게 보여주는 **반응형 UI 설계** 💡  
- `d-none d-lg-block`, `d-lg-none` 클래스를 활용해 화면 크기별 요소 제어 가능  

---

## 💭 느낀 점
- Bootstrap의 다양한 컴포넌트를 활용하면 빠르게 프로토타입을 만들 수 있다는 점을 깨달음 🚀  
- 단순히 예쁘게 만드는 것보다 **반응형**과 **사용자 편의성**을 고려하는 것이 중요하다고 느낌  
- 구현 과정에서 **HTML5 시맨틱 태그(`<header>`, `<section>`, `<aside>`)**를 적절히 활용할 수 있어 의미 있는 마크업 구조를 배울 수 있었음  

---


✨ **결론**:  
처음엔 Bootstrap 클래스와 반응형 규칙을 적용하는 게 조금 헷갈렸지만,  
직접 페이지를 만들면서 **손에 익히는 학습법**의 중요성을 다시 느꼈다.  
무엇보다 "구현 → 문제 → 해결" 과정을 반복하며 성취감을 얻을 수 있었다 💪😆

