``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

# global variable
angle = 0

def drawAxes():
    glBegin(GL_LINES)
    glColor3f(1, 0, 0)
    glVertex3f(0, 0, 0)
    glVertex3f(1, 0, 0)
    glColor3f(0, 1, 0)
    glVertex3f(0, 0, 0)
    glVertex3f(0, 1, 0)
    glColor3f(0, 0, 1)
    glVertex3f(0, 0, 0)
    glVertex3f(0, 0, 1)
    glEnd()

def keyboard(key, x, y):
    exit(1)

def disp():
    global angle
    angle += 0.1

    glClear(GL_COLOR_BUFFER_BIT)
    # 투영행렬의 설정: P
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 100)
    # 모델뷰(modelview) 행렬의 설정: M
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(2,2,3, 0,0,0,  0,1,0)
    glRotate(angle, 0, 1, 0) # angle, axis_x, axis_y, axix_z

    drawAxes()
    # v' = PMv
    glBegin(GL_TRIANGLES)
    glColor3f(1, 1, 0)
    glVertex3f( .0,  .5,  .5)
    glVertex3f(-.5, -.5,  .5)
    glVertex3f( .5, -.5,  .5)
    glColor3f(0, 1, 1)
    glVertex3f( .0,  .5, -.5)
    glVertex3f(-.5, -.5, -.5)
    glVertex3f( .5, -.5, -.5)
    glEnd()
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
    glutKeyboardFunc(keyboard)

    ## 메인 루프 진입
    glutMainLoop()

main()
```