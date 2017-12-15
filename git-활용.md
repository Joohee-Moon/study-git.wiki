## alias
명령을 완벽하게 입력하지 않으면 Git은 알아듣지 못한다. 

Git의 명령을 전부 입력하는 것이 귀찮다면 git config를 사용하여 각 명령의 Alias을 쉽게 만들 수 있다. 

아래는 Alias을 만드는 예이다.

```
$ git config --global alias.st status
$ git config --global alias.ll 'log --all --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit' // 모든 브랜치의 log 보기
$ git config --global alias.lb 'log --color --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit' // 현재 브랜치의 log 보기
```
- 참고 : https://git-scm.com/book/ko/v1/Git%EC%9D%98-%EA%B8%B0%EC%B4%88-%ED%8C%81%EA%B3%BC-%ED%8A%B8%EB%A6%AD#Git-Alias

## stash
stash는 작업 디렉토리와 인덱스의 현재 상태를 안전하게 저장해둘 수 있는 명령이다. 

진행 중이던 작업 내용을 커밋하기 애매한 상황에 git stash로 저장해두고, 다른 브랜치로 이동하여 작업한 뒤에 다시 돌아와 복구하여 작업을 이어나갈 수 있다. 

또, 저장한 내용을 다른 브랜치로 옮기는 것도 충분히 가능하다.

stash 명령은 기본적으로 추적 중인 파일만 저장한다.
- 추적 중이지 않은 파일을 저장하거나
- 추적 중이지 않은 파일과 추적 중인 파일을 같이 저장하려면

stash –u 또는 -a 옵션을 붙여준다. 두 옵션 모두 실행 결과는 같다.

```
$ git stash
```


## 히스토리 수정하기

### 1. commit --amend
마지막 커밋을 수정할 수 있다. 

실수로 일부 파일이 누락되어 커밋된 경우, 커밋 메시지를 잘못 작성한 경우 등에서 사용한다.

```
$ git commit --amend
```

### 2. reset
reset 명령은 HEAD를 이전 상태로 되돌리고 과거부터 다시 시작한다. 

reset은 필수 옵션이 있는데, 바로 리셋 모드(reset mode)이다.

#### 2.1. 작업 디렉토리를 유지하며 되돌리기 (--mixed)

--mixed로 입력하지 않아도 기본으로 적용되는 모드이다. 

mixed 모드는 작업 디렉토리는 유지하면서 인덱스를 HEAD와 함께 되돌린다.

```
$ git reset 커밋id
```

#### 2.2. 작업 디렉토리, 인덱스를 유지하며 되돌리기 (--soft)
현재의 인덱스 상태와 작업 디렉토리 내용을 그대로 보존한 채 커밋만 취소할 경우 사용한다. 

사용 방식에 따라 git commit --amend와 비슷하게 사용할 수 있다.

```
$ git reset --soft 커밋id
```

#### 2.3. 작업 디렉토리, 인덱스를 유지하지 않고 되돌리기 (--hard)
작업했던 내용을 모두 버릴 때만 의도적으로 사용해야 한다. 

작업 디렉토리와 인덱스를 모두 유지하지 않고 되돌리기 때문이다.

```
$ git reset --hard 커밋id
```

### 3. revert
reset의 경우 취소된 커밋이 이력에 남지 않는다. 

하지만 revert 명령의 경우 취소에 대한 이력을 남긴다. 즉, 취소를 커밋으로 처리한다.

```
$ git revert 커밋id
```

### 4. cherry-pick
다른 브랜치의 특정 커밋을 반영하고 싶을 때 사용한다.

```
$ git cherry-pick 커밋id
$ git cherry-pick 적용하고 싶은 커밋의 직전 커밋id..커밋id // 여러 개 커밋을 반영하고 싶을 때
```

### 5. rebase

#### 5.1. rebase -i HEAD~n
커밋을 나누고, 합치고, 지우고, 순서를 바꾸는 등 여러 유용한 기능이 있다. 

완료되면 커밋 id 값이 바뀌므로, push하여 원격 저장소에 반영된 커밋을 대상으로는 rebase 하지 않는 것이 좋다.

원격 저장소에 반영된 커밋을 rebse 했을 경우, 강제(-f) push가 필요하다.

```
$ git rebse -i HEAD~3 // 마지막 커밋부터 직전 3개의 커밋을 rebase, 필요한 커밋의 수만큼 숫자를 변경하여 사용한다.
```

* pick

  기본적으로 선택되는 옵션으로 변화를 주지 않고, 커밋을 그대로 사용한다.

* reword

  커밋 내용은 바뀌지 않고 커밋 메시지를 변경할 기회를 준다.

* edit

  pick과 비슷하지만 일시 정지한 후 커밋을 추가 혹은 삭제할 수 있다.

* squash

  두 개 이상의 커밋을 단일 커밋으로 합칠 수 있다. 적용된 커밋은 이전 커밋으로 합쳐지게 된다.

* fixup

  squash와 비슷하지만 커밋 메시지는 생략(삭제)된다. 앞선 커밋의 메시지가 사용된다.

* exec

  커밋에 대해 원하는 쉘 명령어를 실행할 수 있다.

* drop

  커밋을 삭제한다.

이 명령어들은 각 커밋 별로 적용할 수 있다. 적용하고자 하는 커밋 id 앞에 명령어를 바꿔주면 된다. 

기본적으로 적용되어 있는 명령어는 pick이다. 

커밋 간의 순서를 바꾸고자 한다면 커밋 id 라인의 순서를 변경해주면 된다.

merge와 달리 rebase는 충돌을 해결한 후 커밋을 하지 않아도 된다. 

add 후 rebase --continue 명령을 통해 rebase가 완료될 때까지 진행한다. 

중지하고 싶으면 --abort를 입력하면 된다.


#### 5.2. rebase 브랜치명 브랜치명

```
$ git rebase develop feature/test
```

rebase 명령 뒤에 브랜치명 2개를 차례대로 입력한다. 

feature/test 브랜치를 develop 브랜치에서 생성하였고, 생성한 시점 이후에 develop 브랜치에 변경 사항이 생겼을 경우에 사용하면 3-ways merge가 발생하지 않아 히스토리를 선형화하여 관리할 수 있다.

관리하는 브랜치가 많아지고 커밋이 쌓일수록, merge에 merge를 하여 merge 커밋이 많아지고, 히스토리를 한눈에 파악하기가 어려워진다. 

#### 5.3. pull --rebase
특정 브랜치에서 협업 중에, 로컬 브랜치의 변경사항을 원격 저장소 브랜치에 push 했는데, pull 받으라는 메시지와 함께 push가 실패할 때가 있다. 

이는 원격 저장소 브랜치에 다른 작업자가 먼저 push를 했기 때문에 발생한다. 이 때 pull을 하게 되면 3-ways merge가 발생하여 아래와 같은 merge 커밋이 생긴다.

```
Merge remote-tracking branch 'origin/develop' into develop // 예) develop 브랜치
```

이 때, 원격저장소와 같은 브랜치에서 아래처럼 입력하면 3-ways merge가 발생하지 않고, 원격저장소 브랜치의 변경사항을 pull 받은 후 내 로컬 브랜치의 변경사항을 원격 저장소 마지막 커밋 이후의, 새로운 커밋으로 만들어준다.

```
$ git pull --rebase
```

아직 원격저장소에 push 하지 않은 로컬 브랜치의 변경 사항을 원격 저장소의 브랜치 기준으로 rebase하여 커밋 순서를 맞춘 다음 원격 저장소에 올리는 습관을 가지면 히스토리 파악이 용이한 선형화 된 저장소 관리를 할 수 있다.

## reflog
reset을 하면 커밋 히스토리에서 커밋이 사라지기도 한다. head가 가리키는 커밋이 바뀔 때마다 git은 자동으로 그 커밋이 무엇인지 기록한다. 이것을 reflog라고 한다. 

```
$ git reflog
c2e3326 HEAD@{0}: rebase finished: returning to refs/heads/develop
c2e3326 HEAD@{1}: rebase: rebase_5
6fa5d93 HEAD@{2}: rebase: checkout feature/rebase
b1d8083 HEAD@{3}: reset: moving to b1d8083
a8f77f4 HEAD@{4}: merge feature/rebase: Merge made by the 'recursive' strategy.
b1d8083 HEAD@{5}: commit: rebase_5
2bb906a HEAD@{6}: checkout: moving from feature/rebase to develop
...
```

내가 했던 명령에 대한 커밋 id와 HEAD@{n} 가 표시되고, stash 명령처럼 스택 방식으로 동작한다. 이를 활용해서 내가 원하는 지점으로 얼마든지 이동할 수 있다.

reflog는 커밋 히스토리에서 확인되지 않는 지점으로 이동하고 싶을 때 매우 유용하다. reflog가 업데이트되는 내역은 다음과 같다.

* clone 
* push
* commit
* branch
* rebase
* reset, revert
* checkout 
