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


# display callback 등록
def disp():
    a = 1

glutDisplayFunc(disp)

## Window가 계속 떠 있도록 glut가 제공하는 루프에 진입
glutMainLoop()
```