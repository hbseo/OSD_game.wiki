# 테트리스

[![License](https://img.shields.io/badge/license-GPLv3-green.svg)](http://www.gnu.org/licenses/gpl-3.0.html)
![Laguage](https://img.shields.io/badge/python-3.6.0-blue.svg)
![Laguage](https://img.shields.io/badge/pygame-1.9.3-blue.svg)

## 소개  
- 7종류의 블럭이 랜덤하게 내려옵니다.
- 특정 키를 눌러 블럭을 회전시킬 수 있습니다.
- 회전한 블럭이 아래에 쌓입니다.
- 한 줄 가득 블럭이 쌓이면 그 줄이 지워집니다.

## 조작 키  
- a, 왼쪽 방향키 : 블럭을 왼쪽으로 한칸 이동시킨다  
- d, 오른쪽 방향키 : 블럭을 오른쪽으로 한칸 이동시킨다  
- w, 위쪽 방향키 : 블럭을 오른쪽으로 90도 회전시킨다  
- s, 아래쪽 방향키 : 블럭을 아래쪽으로 한칸 이동시킨다  
- 스페이스바 : 블럭을 아래쪽으로 떨군다  
- p : 게임을 일시정지한다  
- q : 스킬을 사용한다  
- m : 배경음악을 키고 끈다  

## 실행 방법  

**MacOS**
```
pip3 install pygame
python3 Tetris.py
```    
**Windows / Linux**  
```
pip install pygame
python Tetris.py
```