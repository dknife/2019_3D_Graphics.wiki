``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def axes():
    glBegin(GL_LINES)
    glColor3f(1.0, 0.0, 0.0)
    glVertex3f(0.0, 0.0, 0.0)
    glVertex3f(1.0, 0.0, 0.0)
    glColor3f(0.0, 1.0, 0.0)
    glVertex3f(0.0, 0.0, 0.0)
    glVertex3f(0.0, 1.0, 0.0)
    glColor3f(0.0, 0.0, 1.0)
    glVertex3f(0.0, 0.0, 0.0)
    glVertex3f(0.0, 0.0, 1.0)
    glEnd()

def disp():
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    ## camera를 변경해 보자.
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    #glOrtho(-2, 2, -2, 2, -1, 0)
    gluPerspective(60.0, 1.0, 0.1, 100)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1, 0, 6, 0, 0, 0, 0, 1, 0)

    axes()

    # 노란 주전자
    glColor3f(1.0, 1.0, 0.0)
    glutWireTeapot(0.5)

    # 하늘색 주전자
    glTranslatef(1, 0, 0)
    glColor3f(0.0, 1.0, 1.0)
    glutWireTeapot(0.5)

    # 빨간 주전자 - ??????
    glTranslatef(-1.0, 0.0, 0.0)
    glTranslatef(1, 1, 0)
    glRotatef(180, 0, 0, 1)
    glColor3f(1.0, 0.0, 0.0)
    glutWireTeapot(0.5)

    # 흰색 주전자는?
    glRotatef(-180, 0, 0, 1)
    glTranslatef(-1, -1, 0)
    glTranslatef(0, 1, 0)
    glRotatef(180, 0, 0, 1)
    glColor3f(1.0, 1.0, 1.0)
    glutWireTeapot(0.5)

    glFlush()

def GLinit():
    glClearColor(0.5, 0.5, 0.5, 1.0) # RGBA
    glEnable(GL_DEPTH_TEST)

def main():
    ## 윈도 초기화
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH)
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