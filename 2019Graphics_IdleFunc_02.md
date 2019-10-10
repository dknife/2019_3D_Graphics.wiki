``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
from math import *
import random
# random.random() : [0,1] 난수 ... 예: 0.2312
# random.randint(a, b): [a, b] 사이의 임의의 정수

angle = 0.0

def drawAxes():
    glBegin(GL_LINES)
    glColor3f(1.0, 0.0, 0.0); glVertex3f(0.0, 0.0, 0.0); glVertex3f(1.0, 0.0, 0.0)
    glColor3f(0.0, 1.0, 0.0); glVertex3f(0.0, 0.0, 0.0); glVertex3f(0.0, 1.0, 0.0)
    glColor3f(0.0, 0.0, 1.0); glVertex3f(0.0, 0.0, 0.0); glVertex3f(0.0, 0.0, 1.0)
    glEnd()

def drawStar(r = 1.0, x = 0.0, y = 0.0):
    glBegin(GL_POLYGON)
    for i in range(10):
        angle = i*360/10
        radian = radians(angle)
        if i % 2 == 0: # i가 짝수
            radius = r * 0.5
        else:
            radius = r
        star_x = radius * cos(radian) + x
        star_y = radius * sin(radian) + y

        glVertex3f(star_x, star_y, 0.0)
    glEnd()

def disp():
    global angle
    
    glClear(GL_COLOR_BUFFER_BIT)
    ## 두 개의 행렬 모드 사용
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    glOrtho(-2, 2, -2, 2, -1, 1)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    angle += 1.0
    glRotatef(-angle, 0.0, 1.0, 0.0)

    drawAxes()

    random.seed(123)
    for i in range(1500):
        r = 0.02*random.random()
        x = 2.0*random.random() - 1.0
        y = 2.0*random.random() - 1.0
        drawStar(r, x, y)
    glFlush()

def GLinit():
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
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
    glutIdleFunc(disp)

    ## 메인 루프 진입
    glutMainLoop()

main()
```