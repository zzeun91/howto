### git repo
* https://github.com
	+ ID: zzeun91
	+ PW: 소문자+숫자+기호
* PAT (Personla Access Token) 생성 및 등록
	+ GitHub에서 PAT 생성
	+ 로컬에서 인증
```
$ gh auth login
```
* git 등록 방법
	+ GitHub에서 새 저장소를 만든다
	+ 로컬에서 git 생성하고, remote와 연결한다
```
$ cd howto
$ git init
$ vim README.md
$ git add README.md
$ git commit README.md
$ git branch -M main
// GitHub에서 새 저장소를 만든다
$ git remote add origin https://github.com/zzeun91/howto.git
$ git push -u origin main
```
