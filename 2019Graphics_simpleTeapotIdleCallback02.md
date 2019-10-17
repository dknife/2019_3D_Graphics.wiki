``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

angle = 0 # 전역 변수

def disp():
    global angle
    angle += 0.1

    glClear(GL_COLOR_BUFFER_BIT)
    ## camera를 변경해 보자.
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    #glOrtho(-2, 2, -2, 2, -1, 0)
    gluPerspective(60.0, 1.0, 0.1, 100)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(3, 3, 3, 0, 0, 0, 0, 1, 0)
    glRotatef(angle, 0, 0, 1)

    glColor3f(0.0, 0.0, 1.0)
    glutWireTeapot(1.0)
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
    glutIdleFunc(disp)

    ## 메인 루프 진입
    glutMainLoop()

main()
```