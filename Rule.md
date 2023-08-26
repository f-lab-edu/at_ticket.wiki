<html>
<body>

# 코드 컨벤션
* 네이버 code style 적용을 적용한다 [(네이버 코드 컨벤션)](https://naver.github.io/hackday-conventions-java/)
* 플러그인을 사용하여 코드 컨벤션을 유지한다.

<h1>API URL 규칙</h1>
<h3>1. HTTP method + 리소스(명사)를 기본으로 한다. 행위(동사)는 지양한다.</h3>


회원 리스트 조회 | [GET] /users
-- | --
회원 상세 조회 | [GET] /users/{usersId}
회원 가입 | [POST] /users
회원 정보 수정 | [PATCH] /users/{usersId}
회원 탈퇴 | [DELETE] /users/{usersId}


<h3>2. 리소스는 복수형으로 한다.</h3>
<pre><code>**회원 조회** 
- [GET] /user/{userId}   (x)
- [GET] /users/{userId}  (O)
</code></pre>
<h3>3. HTTP method로 표현하기 어려운 경우 예외적으로 행위를 허용한다.</h3>
<pre><code>상품 **정보 복제**
/products/{productId}/duplicating  (x)
/products/{productId}/duplicate    (o)
</code></pre>
<h3>4. 소문자를 사용한다.</h3>
<pre><code>**회원 조회** 
- [GET] /USERS/{userId}  (x)
- [GET] /users/{userId}  (O)
</code></pre>
<h3>5. 구분자로 ‘-’을 사용한다.</h3>
<pre><code>[GET] /my_page (x)
[GET] /my-page (o)
</code></pre>
<!--EndFragment-->
</body>
</html>