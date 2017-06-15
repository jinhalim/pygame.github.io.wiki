# 2017 1학기 PYGAME TETRIS
## 2016003954 진하림


----------
 **소개**
* 과제로 시작했지만 점점 혼란으로 빠진 이상한 테트리스입니다.
* 사용 언어: python
* 사용 os: mac os

----------

**시작 화면**
![시작 화면](https://github.com/jinhalim/pygame.github.io/blob/master/tetrs_pygame/newpygame/%EC%8B%9C%EC%9E%91%ED%99%94%EB%A9%B4.png)

**메인화면**
![메인화면](https://github.com/jinhalim/pygame.github.io/blob/master/tetrs_pygame/newpygame/%EB%A9%94%EC%9D%B8%20%ED%99%94%EB%A9%B4.png)
**알고리즘 순서도**
![알고리즘 순서도](https://github.com/jinhalim/pygame.github.io/blob/master/tetrs_pygame/newpygame/tetris.png)

----------
#### 기능소개
* 총 8개의 피스가 있다.
* 피스의 색을 랜덤을 선택하게 한다.
* 플레이 시작시 노래 start
* paused 누르면 노래가 멈추고 플레이도 멈춘다
* score가 5씩 증가 할때마다 레벨이 오르고 떨어지는 속도가 증가 
* 완성된 줄을 없애고 그 위의 줄을 아래로 내린다.
* pygame이 닫히기 직전 'http://weavesilk.com’ 에 들어가면서 종료한다.
* 두가지 모드가 있다.
* tetris와 shooting ,don’t on mouse라는 곳에 마우스를 올리면 파란색의 네모가 글자 주위를 감싼다.
*  그리고 don’t on mouse에 마우스가 올라가면 paused와 같은 상태가 되고 no!!!!라는 큰 글자와 20이 되면 강제 종료한다. 
* tetris에 마우스를 올리면 이미지가 뜨고 그곳을 클릭하면 tetris 모드로 변경된다.
* shooting를 클릭시 shooting모드가 된다.
* 만약 다른 모드 도중에 다른 모드로 변경하면 이전 블록인 두개는 그대로 내려온다.
* 플레이 시 와 일시정지 일때 왼쪽 위쪽에 이미지가 바뀐다.
* screen에 스코어, 레벨, 모드에 대한 설명이 적혀있다 
* 게임 시작시 아무 버튼을 눌러야 실행이 된다.
* 게임 오버시 다시 게임을 시작하고 싶으면 아무 키를 누르면 된다.
* 더 이상 게임을 안하고 싶으면  QUIT또는 esc 를 누르면 된다.

tetris 모드

 1. 피스가 떨어지고 특정키를 누르면 오른쪽, 왼쪽, 아래로 움직일수 있다. 
 2. 특정 키를 눌러 피스의 모양을 회전시킬수 있다.
 3. 회전한 블록이 아래로 쌓인다.
 4. 완성된 블록의 줄은 사라지고 그 위에 있는 줄들은 아래로 내려가게 된다.
 5. 스페이스바를 누르면 바로 아래로 내려간다

shooting모드

 1. 빔(피스)으로 MIN이라는 피스만 내려온다.
 2. 빔(피스)이(가) 바닥에 닿거나 아래 피스에 닿으면 사라짐
 3. 특정 키로는 빔(피스)의 y좌표를 변경할 수 없다.

----------
**사용자 메뉴얼**

* ESC,QUIT: 종료 (특정 사이트가 나온다)
* 화살표위쪽, w: 피스 회전
* 화살표왼쪽, a: 피스 왼쪽으로 이동
* 화살표오른쪽, d:피스 오른쪽으로 이동
* 화살표아래쪽, s:피스 아래쪽으로 더 빠르게 이동
* p: 노래와 게임을 일시중지 한다
* 스페이스바:내려오는 중인 피스를 바닥에 바로 내려가게 이동 시킴
* tetris 클릭: 이미지가 띄워지고 tetris 모드 실행
* shooting 클릭: 이미지가 띄워지고 shooting 모드 실행
* (shooting 모드에는 화살표왼쪽, a: 피스를 왼쪽으로 이동, 화살표 오른쪽, d:피스 오른쪽으로 이동이 없다.)

----------
진하림 깃허브 https://github.com/jinhalim/pygame.github.io