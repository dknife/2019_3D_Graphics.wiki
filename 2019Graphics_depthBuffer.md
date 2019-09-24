``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

# 1. Depth Buffer를 준비한다. glutInitDisplayMode
# 2. Depth Buffer를 사용하게 만든다. glEnable(GL_DEPTH_TEST)
# 3. 매 프레임 Depth Buffer를 지워서 새롭게 한다. glClear

# global variables
angle = 0
animationMode = False
zoom = 1.0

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
    global animationMode, zoom
    if key is b" ":
        animationMode = not animationMode
    elif key is b"=":
        zoom *= 0.9
    elif key is b"-":
        zoom *= 1.1



def disp():
    global angle, animationMode, zoom
    if animationMode:
        angle += 0.1

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    # 투영행렬의 설정: P
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60*zoom, 1.0, 0.1, 100)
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
    glutKeyboardFunc(keyboard)

    ## 메인 루프 진입
    glutMainLoop()

main()
```