## 🗓️ **보고 기간: 6주차** (2025.04.09 ~ 2025.04.15)

## ✅ 진행 사항

### 🎨 프론트엔드
#### 마이페이지 2차 퍼블리싱

- 헤더 ( 프로필 / 캘린더 ) 두 개 app/components 에 재사용 가능하게 빼기
<img src="https://github.com/user-attachments/assets/a0c3af76-1c5c-4233-88d3-e4efb405b6ad" alt=사진1 width="300" height="150">
<div>
    <img src="https://github.com/user-attachments/assets/92de7f97-f7e7-4057-8e6a-bfde19f03a03" alt=사진2 width="300"><br>
    <img src="https://github.com/user-attachments/assets/8e2e8b14-a39b-4430-8053-88f772055fe6" alt=사진3 width="300">
<div>

- 마이페이지 내 신체 정보 수정버튼
<img src="https://github.com/user-attachments/assets/44af2665-f349-4110-bca8-ed94bae8abc9" alt=사진4 width="350">
<img src="https://github.com/user-attachments/assets/e16bd3e1-d92b-4312-83c0-a3ec7b4cc4af" alt=사진5 width="350"><br>
<img src="https://github.com/user-attachments/assets/9d72097a-8b12-4bad-b0e5-e1ed3ccfb877" alt=사진6 width="350">
<img src="https://github.com/user-attachments/assets/b46cb1ff-4f1d-4268-a72c-a0e396974ee7" alt=사진7 width="500">

- 프로필 변경과 프로필 히스토리 
<img src="https://github.com/user-attachments/assets/c1c9012e-da4f-4b71-90b8-ad245d93077e" alt=사진8 width="400">
<img src="https://github.com/user-attachments/assets/b8bca071-32b7-42b0-872a-cddda63a8135" alt=사진9 width="400">
<img src="https://github.com/user-attachments/assets/a16f7ebd-f8c5-4b98-aa3b-1fb10c797088" alt=사진10 width="350">
<img src="https://github.com/user-attachments/assets/6b039221-b2af-49c6-9626-18b3c8401cff" alt=사진11 width="500">

### 🔧 백엔드
- **회원 관련 응답 코드 수정**
    - 기존 회원일 경우 `200 OK`, 신규 회원일 경우 `201 Created` 응답을 반환하도록 로직 개선
    - **200 OK**
      <p/><img width="800" alt="스크린샷 2025-04-14 211729" src="https://github.com/user-attachments/assets/dda0feba-c09a-46d3-9393-d6c9d7537c18" />

    - **201 Created**
      <p/><img width="800" alt="스크린샷 2025-04-14 211627" src="https://github.com/user-attachments/assets/4b39520b-2698-48c6-910e-e56864216ddb" />

* **추가 정보 입력 기능 구현**
    - **추가 정보 입력**

      <p/><img width="800" alt="스크린샷 2025-04-16 133637" src="https://github.com/user-attachments/assets/de9fde71-287d-4287-9c62-32dc399bcefb" />


- **마이페이지 기능 구현**
    - **신체 정보 조회 API** 구현 완료
      <p/><img width="800" alt="스크린샷 2025-04-16 오후 1 28 33" src="https://github.com/user-attachments/assets/95a89c50-b931-4798-907e-70aab79de3d8" />

    - **신체 정보 그래프 데이터 조회 API** 구현 완료
      <p/><img width="800" alt="스크린샷 2025-04-16 오후 1 25 09 1" src="https://github.com/user-attachments/assets/38bb3123-d939-44b4-bd1f-c07c15c0d172" />
      
    - **신체 정보 수정 API** 구현 완료
      <p/><img width="800" alt="스크린샷 2025-04-16 오후 1 30 08" src="https://github.com/user-attachments/assets/bc34e339-12bb-4a9c-a18d-6f7e2db6910b" />

- **마이페이지 남은 작업**
    - S3에 프로필 이미지 업로드 기능 구현 예정
    - 프론트엔드와 연동

## 🎯 7주차 목표

### ✅ 공통
- 중간 발표

### 🎨 프론트엔드
- 프로필 히스토리 문제 해결
- 골격근량 / 체지방률 그래프 ( 수직 막대 차트 / 선형 차트 )
- 메인 페이지 퍼블리싱

### 🔧 백엔드
- 마이페이지 완성 & 프론트엔드와 연동
- 운동 루틴 페이지 구현 시작
- 운동 기록 api 구현


