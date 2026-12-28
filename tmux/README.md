### tmux 설치
* brew를 통한 설치
```
$ brew install tmux
```
### tmux 설정
* file: ~/.tmux.conf
```
$ cat ~/.tmux.conf
// Ctrl+b 대신 Ctrl+a
set -g prefix C-a
unbind C-b
bind C-a send-prefix

// Ctrl+a 두번 누르면 이전 windows로 가게 한다
bind C-a last-window
bind a send-prefix
```
### 간단한 명령어
* session 시작
```
$ tmux new -s demo
```
* session 빠져나오기
	+ Ctrl+a + d
* session 목록
```
$ tmux ls
```
* session 재접속
```
$ tmux attach -t demo
```
* 단축기 모음
```
Ctrl+a + d: 세션 빠져나오기
Ctrl+a + c: 새로운 window 생성
Ctrl+a + %: pane 분할
Ctrl+a + [: 스크롤 모드
Ctrl+a + ,: rename window
Ctrl+a + spacebar: rotate pane
Ctrl+a + n: move next window
Ctrl+a + p: move previous window
Ctrl+a + Ctrl+a: move last window
```

