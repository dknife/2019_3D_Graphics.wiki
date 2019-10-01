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
    # camera lens 설정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity() # 기본 렌즈 설정
    gluPerspective(60, 1.0, 0.1, 100) # y 시야각, 종횡비, 가까운 면, 먼 면
    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(
        0.0, 0.0, 3.0,
        0.0, 0.0, 0.0,
        0.0, 1.0, 0.0
    )  # 눈의 위치 ex,ey,ez , 목표 위치 tx,ty,tz, 상향벡터 ux,uy,uz

    axes()
    glColor3f(0.0, 0.0, 1.0)
    glutWireTeapot(0.5)
    glFlush()

def GLinit():
    glLineWidth(4)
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