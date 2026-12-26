# 쏘윌아이영어학원 홈페이지 (sowilli.github.io)

쏘윌아이영어학원 홈페이지이자 내부용 관리 포털입니다.

- 공개 페이지: 메인 캘린더(`/`), 선생님·프로그램 소개(`/teachers/`), 자료실(`/resources/`), 웹 입학원서(`/admission/`)
  - 기존 `/calendar/` 주소는 `/`로 리다이렉트됩니다.
- 로그인이 필요한 내부 페이지: 급여 정산(`/payroll/`), 학원 관리·반별 일지(`/timetable/`)

## 로그인 역할 구분

- **관리자 로그인** — 급여 정산(계약서·명세서 PDF·공유), 관리자 총괄, 학생 관리, 반별 일지 열람
- **강사 로그인** — 반별 숙제·Class Report 작성 화면만 열립니다. 급여·시급·관리자 총괄·학생 개인정보 총괄은 열리지 않습니다.
  - 강사 전용 데이터는 별도 암호문(반 이름과 학생 이름만)으로 저장되어 강사 비밀번호로만 열립니다.

## 급여 정산 (`/payroll/`)

- 초기 데이터(강사 명단·시급·시간표)는 AES-256-GCM으로 암호화되어 있으며, 소스에는 평문이 없습니다.
- 정산 내역은 브라우저(localStorage)에 암호화되어 저장되고, 상단 백업 버튼으로 JSON 파일로 보관할 수 있습니다.
- 급여명세서: A4 PDF 저장, **공유하기**(모바일 공유 시트 / 미지원 시 텍스트 복사), 명세서 텍스트 복사
- 계약서 입력: 계약 유형(시급제/월급제)·계약 시급·주당 수업 시간·요일·특강/튜터링 단가를 넣으면 월 기본급이 자동 계산되어 저장됩니다.

## 함께 쓰는 페이지

- 수업·반별 관리(관리자 총괄·교재·CSV/PDF/JSON): https://sowilli.github.io/timetable/
- 강사 로그인(반별 숙제·Class Report): https://sowilli.github.io/timetable/?mode=teacher
- 학생 관리 탭 바로 열기: https://sowilli.github.io/timetable/?tab=students
- 웹 입학원서(공개 페이지, PIN 없음): https://sowilli.github.io/admission/
- 캘린더(공개·메인): https://sowilli.github.io/  (구주소 `/calendar/`는 메인으로 리다이렉트)
- 급여 정산(관리자): https://sowilli.github.io/payroll/
- 선생님·프로그램 소개(공개): https://sowilli.github.io/teachers/
- 자료실(공개 — 겨울특강 포스터·신청서·안내문, 강사·관리자용 링크 모음): https://sowilli.github.io/resources/

## 자료실 (`/resources/`)

- 쏘윌아이영어학원 관련 자료를 모으는 기준 페이지입니다. 새 자료가 생기면 이 페이지에 추가합니다.
- 겨울특강 포스터 3종(통합·초등부·중고등부)은 `resources/posters/`에 원본 PNG와 화면용 `-preview.webp`로 보관합니다.
  - 최종 포스터는 2026-12-17 08:50 저장본(`통합_포스터_최종완성본` → `winter-2027-all.png`) 기준입니다(반명: Grammar Master · Grammar Breakthrough · High School Prime).
- 강사 실명·시급·학생 명단·급여 등 내부 정보가 담긴 원본 파일(xlsx·docx)은 공개 저장소에 올리지 않습니다. 강사·관리자용은 `/payroll/`, `/timetable/` 링크만 겁니다.
