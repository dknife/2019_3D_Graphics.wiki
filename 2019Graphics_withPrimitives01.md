``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math

def drawCircle(n_points): # draw n-gon
    twopi = 3.141592 * 2.0
    step = twopi / n_points
    glBegin(GL_POLYGON)
    for i in range(0, n_points):
        angle = step*i
        x, y = math.cos(angle), math.sin(angle)
        glVertex3f(x, y, 0.0)
    glEnd()
"""
def drawCircle():
    glBegin(GL_POLYGON)
    radius = 0.25
    dx, dy = 0.5, 0.75
    for angle in range(0, 360):
        r = math.radians(angle)
        x = radius * math.cos(r) + dx
        y = radius * math.sin(r) + dy
        glVertex3f(x, y, 0.0)
    glEnd()
"""

def disp():
    glClear(GL_COLOR_BUFFER_BIT)

    drawCircle(6)

    glBegin(GL_QUADS)
    # roof
    glColor3f(1.0, 1.0, 0.0)
    glVertex3f(-0.7, 0.5, 0.0)
    glVertex3f(-1.0, 0.3, 0.0)
    glVertex3f( 0.0, 0.3, 0.0)
    glVertex3f(-0.3, 0.5, 0.0)
    # building
    glColor3f(0.0, 1.0, 1.0)
    glVertex3f(-0.8, 0.3, 0.0)
    glVertex3f(-0.8, 0.0, 0.0)
    glVertex3f(-0.2, 0.0, 0.0)
    glVertex3f(-0.2, 0.3, 0.0)
    glEnd()
    glFlush()

def GLinit():
    ## 버퍼 지우기 색 지정 (그리기와 관련된 초기화)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glLineWidth(1)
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