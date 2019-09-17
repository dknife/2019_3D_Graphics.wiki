``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def disp():
    glClear(GL_COLOR_BUFFER_BIT)
    glBegin(GL_LINES)
    glVertex3f(0.0,  0.0, 0.)
    glVertex3f(0.5, -0.5, 0.)
    glEnd()
    glFlush()

def GLinit():
    ## 버퍼 지우기 색 지정 (그리기와 관련된 초기화)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glLineWidth(5)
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