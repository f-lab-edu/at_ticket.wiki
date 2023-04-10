<html>
<body>
<!--StartFragment--><h2>API URL 규칙</h2>
<hr>
<ol>
<li>
<p>HTTP method + 리소스(명사형)를 기본으로 한다.</p>


회원 리스트 조회 | [GET] /users
-- | --
회원 상세 조회 | [GET] /users/{usersId}
회원 가입 | [POST] /users
회원 정보 수정 | [PATCH] /users/{usersId}
회원 탈퇴 | [DELETE] /users/{usersId}


</li>
<li>
<p>리소스는 복수형으로 한다.</p>
<pre><code>회원 리스트 조회 

- [GET] /user  (x)
- [GET] /users (O)
</code></pre>
</li>
</ol>
<!--EndFragment-->
</body>
</html>