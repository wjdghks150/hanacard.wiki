구글에 git을 검색해서 git 들어가기- 한번만 설치해도 된다.

다운로드 for 윈도우 들어감.

Standalone Installer에 있는 64-bit Git for Windows Setup. 설치.

설치후 폴더 안에서 우클릭 후 open Git Bash here 클릭.

![image](https://github.com/jhwan150/basic/assets/163283956/685b3033-f238-4f3f-bcee-dcdcbd4df2f7)


클릭해서 Bash를 열고 나서 유저 이름 설정

-임의로 이름을 넣으면 된다.
```
git config --global user.name "jungwhan"
```
 복사해서 우클릭 후 paste를 클릭(붙여넣기)한다. 

![image](https://github.com/jhwan150/basic/assets/163283956/e3ecc82c-8a3e-42f8-8bb8-fff082ad84e0)

그 후 유저 이메일을 설정하기

-★ 반드시 gibhub가입시 사용한 이메일을 써주어야 한다.
```
git config --global user.email "dkrak3617@gmail.com"
```
복사해서 우클릭 후 paste를 클릭(붙여넣기)한다. 

![image](https://github.com/jhwan150/basic/assets/163283956/4ecc3d17-3b2c-467a-b3e7-fd9dc7171e2a)

-------
정보 확인하기

```
git config --list
```
복사해서 이메일 밑에 넣어준다.

![image](https://github.com/jhwan150/basic/assets/163283956/7a2d7dee-2530-4aa7-9647-281b67272a4a)


/////////////////////////////////////////////////////////////////////////////////

⏫ 위의 내용은 컴퓨터 하나당 한번만 셋팅 해 놓으면 되므로 반복할 필요 없음. 단 한번은 실행 해야 한다. 
----------------------------------------------------------------------------
gitHub에 처음으로 코드 업로드 하기
1.초기화 하는 명령
```
git init
```
git init을 비쥬얼스튜디오의 새터미널에 입력

![image](https://github.com/jhwan150/basic/assets/163283956/9ecee5d0-36e0-4363-9208-cbdf700f3858)


2.추가 할 파일 더하기
```
git add .
```
*.(점)은 모든 파일이라는 의미이다, 선택적으로 올리고 싶으면 add 뒤에 파일 이름을 붙여줌( ex)git add index.html)

3.history 만들기
```
git commit -m "first commit" 
```

/" " 안에는 수정 및 등록에 관환 메모를 적음, 한글도 가능함  * -m은 메세지의 준말임.


```
git branch -M main
```

master 자리에 branch 이름이 main이 된다는 뜻


4.github repository와 내 로컬 프로젝트랑 연결
```
git remote add origin https://github.com/jhwan150/flex-site.git
```
5.github에 올리기
```
git push -u origin main
```



![image](https://github.com/jhwan150/basic/assets/163283956/1af175dd-e418-4665-8a5d-ceb9f0400ae4)

세팅-페이지--루트

완성

![image](https://github.com/jhwan150/basic/assets/163283956/3cc30964-2a80-47a0-9a17-91b429e7ab13)
![image](https://github.com/jhwan150/basic/assets/163283956/27978911-c963-4243-addb-f44fcdfc7166)

---------------------------------------------------------------------------------
👍 github에 계속 업데이트 하는 방법

1.추가할 파일 더하기
```
git add . 
```

2.history 만들기
```
git commit -m "417 업그레이드"
```

3.github에 올리기
```
git push -u origin main
```

