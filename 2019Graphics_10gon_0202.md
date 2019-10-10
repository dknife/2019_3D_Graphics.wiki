``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math
import random

def drawStar(r = 1.0, x = 0.0, y = 0.0):
    glBegin(GL_POLYGON)
    for i in range(10):
        angle = i*360/10
        radian = math.radians(angle)
        if i % 2 == 0: # i가 짝수
            radius = r * 0.5
        else:
            radius = r
        star_x = radius * math.cos(radian) + x
        star_y = radius * math.sin(radian) + y

        glVertex3f(star_x, star_y, 0.0)
        print(angle)
    glEnd()

def disp():
    glClear(GL_COLOR_BUFFER_BIT)
    drawStar(0.3, 0.5, 0.5)
    drawStar(0.2, -0.5, 0.5)
    drawStar(0.4, 0.5, -0.5)
    drawStar(0.1, -0.5, -0.5)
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