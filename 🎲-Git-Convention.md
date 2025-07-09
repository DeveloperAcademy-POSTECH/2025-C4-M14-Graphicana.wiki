<h1>0. 브랜치 전략</h1>
<p>&lt;aside&gt;
💡</p>
<p><strong>develop 브랜치에 merge 하세요!</strong></p>
<p>&lt;/aside&gt;</p>
<h3><strong>우리는 Git-Flow 전략을 사용합니다.</strong></h3>
<ul>
<li>main
<ul>
<li>최종적으로 배포되는 branch</li>
</ul>
</li>
<li><strong>develop</strong>
<ul>
<li>개발이 진행되는 branch</li>
<li>배포가 가능할 수준이 되면 release로 merge</li>
</ul>
</li>
<li><strong>feat/#1</strong>
<ul>
<li>기능 개발이 진행되는 branch</li>
<li>기능 개발이 완료되면 develop으로 merge</li>
</ul>
</li>
</ul>
<h3>feature branch 네이밍 규칙</h3>
<p>&lt;aside&gt;
💡</p>
<p><code>feat/#이슈넘버</code></p>
<p>&lt;/aside&gt;</p>
<p>예시)</p>
<pre><code class="language-markdown">feat/#1
</code></pre>
<hr>
<h1>1. 이슈 생성</h1>
<p>이슈를 생성한 후 작업한다</p>
<hr>
<h1><strong>2. 커밋 컨벤션</strong></h1>
<h3>Commit Message 양식</h3>
<pre><code>{TYPE}: {현재형+명령형으로된 간결한 설명}
      // 한 줄 공백
본문   // 선택, 필요 시 추가 설명
</code></pre>
<ul>
<li>커밋 <strong>타입</strong>을 명시합니다.</li>
<li>해당 커밋의 핵심 내용을 요약한 <strong>제목</strong>을 작성합니다. (짧게)</li>
<li>커밋 제목을 영어로 작성할 경우 대문자로 시작하며, <strong>마침표를 붙이지 않습니다.</strong></li>
<li>제목은 <strong>명령문</strong>이 되어야 합니다.</li>
<li>본문은 어떤 작업을 했는지와 <strong>왜</strong> 그렇게 했는지 추가 설명이 필요하다면 작성해주시면 됩니다.</li>
</ul>
<p>예시)</p>
<pre><code class="language-markdown">feat: 유저 로그인 기능 추가

- JWT를 이용한 토큰 발급 로직 구현
- 로그인 실패 시 에러 메시지 반환
</code></pre>
<pre><code class="language-markdown">fix: 회원가입 시 이메일 중복 오류 수정

- 이메일 중복 체크 로직 수정
- 에러 코드 정리
</code></pre>
<pre><code class="language-markdown">style: Prettier 포맷 적용 및 코드 정렬
</code></pre>
<h3>Commit Type</h3>

Commit Type | 설명
-- | --
feat | 새로운 기능 추가 / 수정
fix | 코드 개선 + 버그 수정
design | 에셋 추가
docs | 문서 수정
style | 코드 포맷팅 등 코드 자체에는 변경이 없는 경우
refactor | 코드 리팩터링
test | 테스트 코드 추가 또는 수정
rename | 파일 혹은 폴더명 수정
remove | 파일을 삭제하는 작업만 수행한 경우
add | 리소스, 라이브러리 등 추가
chore | 빌드 설정, 패키지 매니저 설정 등 기타 변경


<hr>
<h1>3. PR</h1>
<h3><strong>PR 네이밍</strong> (명사 형태로작성)</h3>
<ul>
<li>[feat] 기능 단위</li>
<li>[feat, fix] 기능 단위</li>
</ul>
<hr>
<h1>4. Code Review</h1>
<ul>
<li>PR Merge 전  <strong>Approvals</strong> 1명 필수</li>
</ul>
<!-- notionvc: 942d64f9-1a8c-4834-8530-be4841bfa468 -->