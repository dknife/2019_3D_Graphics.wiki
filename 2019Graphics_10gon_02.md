``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math
def drawStar():
    glBegin(GL_LINE_LOOP)
    for i in range(10):
        angle = i*360/10
        radian = math.radians(angle)
        x = math.cos(radian)
        y = math.sin(radian)
        glVertex3f(x, y, 0.0)
        print(angle)
    glEnd()

def disp():
    glClear(GL_COLOR_BUFFER_BIT)
    drawStar()
    glFlush()

def GLinit():
    glClearColor(0.0, 1.0, 0.0, 1.0) # RGBA
    glColor3f(1.0, 0.0, 0.0)

def main():
    ## 윈도 초기화
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA)
    glutInitWindowPosition(0, 0)
    glutInitWindowSize(400, 400)
    ## 윈도 생성
    glutCreateWindow(b"My OpenGL Window")

    GLinit()

    ## 콜백 함수 등록
    glutDisplayFunc(disp)

    ## 메인 루프 진입
    glutMainLoop()

main()
```