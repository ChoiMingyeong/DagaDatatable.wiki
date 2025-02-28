며칠째 삽질만 하던 github pages로 정적 호스팅을 성공했다.

해결한 문제는 다음과 같다.
1. dotnet publish -c Release -o release 후 wwwroot 내에 있는 모든 파일을 배포할 폴더 위치에 옮겨야했다.
2. index.html 내의 <base href="/" /> 부분이 route하는 위치를 변경해주어야 했다.
3. 배포할 폴더 위치에 .nojekyll 이라는 빈 파일이 필요하였다.
4. 배포할 폴더를 /root로 지정하니 폴더 구조가 너무 번잡해져서 /docs에 배포하는 것으로 설정을 수정하였다.

* 2번의 문제는 솔루션 자체에서 wwwroot 폴더의 index.html에서 <base href="~" />를 사용하는 것으로 변경하여 publish 및 개발 환경 모두에서 사용할 수 있도록 수정하였다.
* 1, 3, 4의 문제를 해결하기 위해 publish.bat이라는 파일을 만들었다.

<p>
`@echo`

`if not exist "docs" (`
	`mkdir docs`
`)`

if not exist "docs\.nojekyll" (    
	type nul > "docs\.nojekyll"
)

dotnet publish -c Release -o release
xcopy release\wwwroot docs /E

pause`
</p>