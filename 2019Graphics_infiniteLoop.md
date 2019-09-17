```
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

## OpenGL을 사용해 봅시다.

glutInit(sys.argv)
glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA)
glutInitWindowPosition(0, 0)
glutInitWindowSize(400, 400)
glutCreateWindow(b"My OpenGL Window")

## Window가 계속 떠 있도록 무한 루프를 돌아야 한다.
while True:
    a = 1  # 의미없는 일
    
```