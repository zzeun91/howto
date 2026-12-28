### cloudflare 시작하기
* 프로젝트 만들기
```
$ npx cf@latest init car-wash
// 설치 여부를 물으면 y, 패키지 매니저는 npm을 선택하세요.
// subdomain은 zzeun으로 설정한다
```
* 내 컴퓨터에서 실행
```
$ cd car-wash
$ npm run dev
// 브라우져에서 확인: http://localhost:5173/
```
* 배포
```
$ npx cf auth login
$ npm run deploy
```
* 서버 주소
	+ https://car-wash.zzeun.workers.dev
* 문서
	+ https://developers.cloudflare.com/workers/
