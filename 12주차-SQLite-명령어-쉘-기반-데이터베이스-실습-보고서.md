# 📘 12주차 SQLite 명령어 쉘 기반 데이터베이스 실습 보고서

---

## 📌 1. 실습 목표

본 실습은 SQLite의 명령어 쉘(`sqlite3.exe`)을 활용하여
데이터베이스 생성 → 테이블 생성 → 데이터 삽입 및 조회 → 기본키 제약조건 확인 → DB 파일 저장 및 불러오기 과정을 수행함으로써
**SQL과 데이터베이스의 기본 작동 원리**를 이해하는 것을 목표로 한다.

---

## 📌 2. 실습 환경

* Windows PC
* SQLite Tools (`sqlite-tools-win-x64-xxxxx.zip`)
* `sqlite3.exe` 실행 환경
* 실습 폴더: `C:\sqlite_practice`

---

## 📌 3. 실습 준비

### ✔ SQLite 다운로드

SQLite 공식 다운로드 페이지에서
`sqlite-tools-win-x64-xxxxx.zip` 파일을 다운로드한다.

📸 **스크린샷 #0 — 다운로드 페이지**

![다운로드 화면](https://github.com/user-attachments/assets/2db56959-102c-42e4-a17e-b85c0e311b2c)

---

### ✔ 실습 폴더 구성

1. `C:\sqlite_practice` 폴더 생성
2. 압축 해제 후 `sqlite3.exe` 포함 파일들을 해당 폴더에 복사

📸 **스크린샷 #1 — sqlite3.exe가 포함된 폴더 화면**

![sqlite 폴더 화면](https://github.com/user-attachments/assets/a3953180-9386-47a9-8650-0791f54e7e05)

---

## 📌 4. SQLite 실행

폴더에서 `sqlite3.exe`를 실행하면 다음 메시지가 출력된다.

```
Connected to a transient in-memory database.
sqlite>
```

📸 **스크린샷 #2 — SQLite 실행 화면**

![SQLite 실행 화면](https://github.com/user-attachments/assets/f4724292-6aa7-4dae-ac98-997e92dc2e15)

---

## 📌 5. 테이블 생성

아래 SQL을 입력하여 `department` 테이블을 생성한다.

```sql
CREATE TABLE department (
    departid INT NOT NULL,
    name VARCHAR(32) NOT NULL,
    numstudent INT NULL,
    PRIMARY KEY (departid)
);
```

테이블 생성 확인:

```sql
.table
```

출력:

```
department
```

📸 **스크린샷 #3 — CREATE TABLE + .table 결과**

![테이블 생성 화면](https://github.com/user-attachments/assets/8ce12abc-d4ff-486d-bf56-2c0b5dcc37f2)

---

## 📌 6. 데이터 삽입 및 조회

### ✔ 첫 레코드 삽입

```sql
INSERT INTO department VALUES (1, '컴퓨터정보공학과', 40);
```

### ✔ 데이터 조회

```sql
SELECT * FROM department;
```

출력:

```
1|컴퓨터정보공학과|40
```

📸 **스크린샷 #4 — INSERT + SELECT 결과**

![INSERT 결과](https://github.com/user-attachments/assets/2e72bf90-d277-420b-aa8f-ae88a314b848)

---

## 📌 7. 중복 기본키 오류 확인

중복된 departid(1)를 입력해 오류를 확인한다.

```sql
INSERT INTO department VALUES (1, '컴퓨터시스템공학과', 80);
```

출력:

```
Error: UNIQUE constraint failed: department.departid
```

📸 **스크린샷 #5 — UNIQUE 오류 화면**

![기본키 오류 화면](https://github.com/user-attachments/assets/d4b6ae80-36fb-4d13-9772-5a5430aa5485)

---

## 📌 8. 정상 데이터 추가 삽입

```sql
INSERT INTO department VALUES (2, '컴퓨터시스템공학과', 80);
INSERT INTO department VALUES (3, '컴퓨터정보통신공학과', 120);
```

전체 데이터 조회:

```sql
SELECT * FROM department;
```

출력:

```
1|컴퓨터정보공학과|40
2|컴퓨터시스템공학과|80
3|컴퓨터정보통신공학과|120
```

📸 **스크린샷 #6 — 전체 SELECT 결과**

![전체 조회 결과](https://github.com/user-attachments/assets/220623fa-63fc-4dd7-901a-2668b4a18e62)

---

## 📌 9. 데이터베이스 파일 저장 및 불러오기

### ✔ DB 저장

```sql
.save univ
```

📸 **스크린샷 #7 — .save 실행 화면**

![save 화면](https://github.com/user-attachments/assets/a13c6b1a-da9f-4aa3-918d-45db450f7ed0)

---

### ✔ SQLite 종료 및 파일 불러오기

```sql
.quit
```

실행 후 다시 실행하여:

```sql
.open univ
.tables
SELECT * FROM department;
```

출력:

```
department
1|컴퓨터정보공학과|40
2|컴퓨터시스템공학과|80
3|컴퓨터정보통신공학과|120
```

📸 **스크린샷 #8 — .open + .tables + SELECT 결과**

![open 결과](https://github.com/user-attachments/assets/2cf5075a-ffd6-4fe2-9717-dbb7c7480829)

---

## 📌 10. 실습 결과 요약

* SQLite에서 테이블 생성, 데이터 삽입 및 조회 과정을 수행했다.
* 기본키 제약조건(UNIQUE constraint)이 어떻게 동작하는지 직접 확인했다.
* `.save`와 `.open`을 통해 메모리 DB를 파일 DB로 저장하고 다시 불러오는 방법을 익혔다.

---

## 📌 11. 실습 소감

SQLite를 사용해 SQL 명령어를 직접 실행해 보면서
데이터베이스의 구조와 동작 방식을 직관적으로 이해할 수 있었다.
특히 중복 키 오류와 DB 파일 저장 과정은 SQL의 핵심 개념을 명확하게 익히는 데 도움이 되었다.