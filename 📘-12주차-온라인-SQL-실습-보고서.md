<p>온라인 SQL 테스트 사이트를 활용하여 SQL의 기본 구조, 데이터 조회·삽입·수정·삭제(DML) 명령을 직접 실행해보고 결과를 캡처하여 데이터베이스 작동 원리를 이해하는 것을 목표로 한다.</p>
<hr>
<h1>1. 실습 환경</h1>
<ul>
<li>
<p>실습 사이트: <strong><a href="https://sqltest.net/">https://sqltest.net/</a></strong></p>
</li>
<li>
<p>선택한 DBMS: <strong>MySQL 5.6</strong></p>
</li>
<li>
<p>실습 화면 구성:</p>
<ul>
<li>
<p>좌측: SQL Script (초기 예제 테이블 자동 생성 영역)</p>
</li>
<li>
<p>우측: SQL Query (직접 실행하는 DML 명령 입력 영역)</p>
</li>
<li>
<p>하단: Result 영역(실행 결과 표시)</p>
</li>
</ul>
</li>
</ul>
<hr>
<h1>2. 실습 내용</h1>
<hr>
<h2>✅ A-1. 테이블 구조 확인 (DESCRIBE)</h2>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">DESCRIBE mysql_test_a;
</code></pre>
<p><strong>결과 확인 내용</strong></p>
<ul>
<li>
<p>id: int unsigned, primary key, auto_increment</p>
</li>
<li>
<p>firstname: varchar(30), NOT NULL</p>
</li>
<li>
<p>lastname: varchar(30), NOT NULL</p>
</li>
<li>
<p>email: varchar(50), NULL</p>
</li>
<li>
<p>reg_date: timestamp</p>
</li>
</ul>
<p>
-----<img width="1442" height="927" alt="image" src="https://github.com/user-attachments/assets/2597f795-61c0-49c4-a55d-861448e12622" />
</em></p>
<hr>
<h2>✅ A-2. 전체 데이터 조회 (SELECT *)</h2>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">SELECT * FROM mysql_test_a;
</code></pre>
<p><strong>결과 요약</strong></p>
<ul>
<li>
<p>초기 데이터: id=1, firstname=John, lastname=Doe 등 기본 데이터 1개 조회됨</p>
</li>
</ul>
<p>
-----<img width="1442" height="794" alt="image" src="https://github.com/user-attachments/assets/eb9a6796-f072-442e-814d-bca2afdb94f1" />
</em></p>
<hr>
<h1>3. 데이터 조작 언어(DML) 실습</h1>
<hr>
<h2>✅ B-1. 데이터 입력 (INSERT)</h2>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">INSERT INTO mysql_test_a (id, firstname, lastname, email)
VALUES (6, 'JunSung', 'Test', 'test@test.com');
</code></pre>
<p><strong>확인용 SELECT</strong></p>
<pre><code class="language-sql">SELECT * FROM mysql_test_a;
</code></pre>
<p><strong>결과 요약</strong></p>
<ul>
<li>
<p>id=6인 새로운 레코드 정상 삽입됨</p>
</li>
</ul>
-----<p>
<img width="1442" height="767" alt="image" src="https://github.com/user-attachments/assets/faf26a73-eaa5-48fe-b974-9f7a3e2f01c9" />
</em></p>
<hr>
<h2>✅ B-2. 데이터 수정 (UPDATE)</h2>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">UPDATE mysql_test_a
SET email = 'new_email@test.com'
WHERE id = 1;
</code></pre>
<p><strong>확인용 SELECT</strong></p>
<pre><code class="language-sql">SELECT * FROM mysql_test_a;
</code></pre>
<p><strong>결과 요약</strong></p>
<ul>
<li>
<p>id=1의 email 값이 정상적으로 수정됨</p>
</li>
<li>
<p>수정된 값: <a href="mailto:new_email@test.com">new_email@test.com</a></p>
</li>
</ul>
---<p>
<img width="1442" height="1027" alt="image" src="https://github.com/user-attachments/assets/2a6a04b7-041d-43ed-a454-f08305248dd1" />
</em></p>
<hr>
<h2>✅ B-3. 조건 조회 (SELECT WHERE)</h2>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">SELECT firstname, email
FROM mysql_test_a
WHERE id &gt;= 3;
</code></pre>
<p><strong>결과 요약</strong></p>
<ul>
<li>
<p>테이블에 id≥3 데이터가 없으면 결과는 빈 테이블로 출력됨</p>
</li>
<li>
<p>이는 조건 조회가 정확히 적용되었다는 의미임</p>
</li>
</ul>
----<p>
<img width="1442" height="843" alt="image" src="https://github.com/user-attachments/assets/b815d53a-28a1-40c2-849c-7e1b31801bbe" />
</em></p>
<hr>
<h2>✅ B-4. 데이터 삭제 (DELETE)</h2>
<p>먼저 테스트용 데이터(id=6)을 삭제함.</p>
<p><strong>실행한 SQL</strong></p>
<pre><code class="language-sql">DELETE FROM mysql_test_a
WHERE id = 6;
</code></pre>
<p><strong>확인용 SELECT</strong></p>
<pre><code class="language-sql">SELECT * FROM mysql_test_a;
</code></pre>
<p><strong>결과 요약</strong></p>
<ul>
<li>
<p>id=6 레코드 삭제 완료</p>
</li>
<li>
<p>최종적으로 id=1만 남아 있음</p>
</li>
</ul>
<p>
<img width="1440" height="908" alt="image" src="https://github.com/user-attachments/assets/70068087-0152-4779-b868-3f1587c8b0a6" />
</em></p>
<hr>
<h1>4. 개념 정리</h1>
<hr>
<h2>📌 관계 스키마(Relation Schema) vs 속성(Attribute)</h2>

개념 | 설명
-- | --
관계 스키마(Relation Schema) | 테이블 전체의 구조를 정의한 것. 테이블 이름과 포함될 속성들의 이름·자료형·제약조건 등을 포함하는 설계도
속성(Attribute) | 테이블을 구성하는 열(Column) 하나를 의미하며, 데이터의 종류를 나타냄. 예: id, firstname, email

<html>
<body>
<!--StartFragment--><p data-start="2370" data-end="2424">➡ 쉽게 말하면,<br data-start="2379" data-end="2382">
<strong data-start="2382" data-end="2424">관계 스키마 = 테이블의 설계도 / 속성 = 설계도 안에 있는 각 열</strong></p>
<hr data-start="2426" data-end="2429">
<h2 data-start="2431" data-end="2454">📌 DELETE vs DROP 차이</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
명령어 | 역할
-- | --
DELETE | 테이블의 **데이터(튜플)**만 삭제. 구조는 남아 있음
DROP | 테이블 자체를 삭제함. 구조 + 데이터 모두 사라짐

</div></div><!--EndFragment-->
</body>
</html>

<p>➡ 정리:<br>
<strong>DELETE = 내용만 지운다 / DROP = 테이블 자체를 없앤다</strong></p>
<hr>
<h1>5. 실습 소감</h1>
<p>이번 실습을 통해 기본적인 SQL 명령들이 어떻게 동작하는지 직접 실행해보며 확인할 수 있었다.<br>
특히 INSERT, UPDATE, DELETE가 실제로 테이블에 어떤 변화를 만드는지<br>
결과 화면을 보며 이해할 수 있어 데이터베이스 조작의 흐름을 쉽게 익힐 수 있었다.</p>
