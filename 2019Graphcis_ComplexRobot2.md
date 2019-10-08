``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math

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

def cameraLensSet():
    # camera lens 설정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()  # 기본 렌즈 설정
    gluPerspective(60, 1.0, 0.1, 100)  # y 시야각, 종횡비, 가까운 면, 먼 면

def drawRobotArm(r, g, b):
    axes()
    glColor3f(r, g, b)
    glutWireCube(1.0)

def disp():

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(4, 6.5, 8.0,
        0.0, 2.5, 0.0, 0.0, 1.0, 0.0)

    axes()

    ### CTM을 변경하자..

    axes()
    # Floor
    glColor3f(0.5, 0.5, 0.5)
    glBegin(GL_QUADS)
    glVertex3f(-10, 0, -10)
    glVertex3f(-10, 0,  10)
    glVertex3f( 10, 0,  10)
    glVertex3f( 10, 0, -10)
    glEnd()

    # Body (크기: 3.0, 1.0, 3.0 )
    glTranslatef(0.0, 0.5, 0.0)
    glPushMatrix()
    glScalef(3.0, 1.0, 3.0)
    drawRobotArm(0.0, 0.0, 1.0)
    glPopMatrix()

    # Arm1 (크기 0.3, 3.0, 0.3 )
    glTranslatef(0.0, 0.5, 0.0)
    glRotatef(0, 0.0, 0.0, 1.0)
    glTranslatef(0.0, 1.5, 0.0)
    glPushMatrix()
    glScalef(0.3, 3.0, 0.3)
    drawRobotArm(1.0, 1.0, 1.0)
    glPopMatrix()

    # Arm2 (크기: 0.3, 2.0, 0.3)
    glTranslatef(0.0, 1.5, 0.0)
    glRotatef(-45, 0.0, 0.0, 1.0)
    glTranslatef(0.0, 1.0, 0.0)
    glPushMatrix()
    glScalef(0.3, 2.0, 0.3)
    drawRobotArm(1.0, 1.0, 0.0)
    glPopMatrix()

    #################################### A
    glPushMatrix()               ################# push A
    # Hand1
    glTranslatef(0.0, 1.0, 0.0)  ####### B
    glRotatef(45, 0.0, 0.0, 1.0) ####### C
    glTranslatef(0.0, 0.5, 0.0)  ####### D
    glPushMatrix()               ################# push D
    glScalef(0.2, 1.0, 0.4)      ####### E
    drawRobotArm(1.0, 0.0, 1.0)
    glPopMatrix()                ################# pop ( D - popped )
    #################################### D
    glPopMatrix()  ################# pop ( A - popped )

    #################################### A
    glPushMatrix()  ################# push A
    # Hand2
    glTranslatef(0.0, 1.0, 0.0)  ####### B
    glRotatef(-45, 0.0, 0.0, 1.0)  ####### C
    glTranslatef(0.0, 0.5, 0.0)  ####### D
    glPushMatrix()  ################# push D
    glScalef(0.2, 1.0, 0.4)  ####### E
    drawRobotArm(1.0, 0.0, 1.0)
    glPopMatrix()  ################# pop ( D - popped )
    #################################### D
    glPopMatrix()  ################# pop ( A - popped )

    glFlush()

def GLinit():
    glLineWidth(2)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glColor3f(1.0, 0.0, 0.0)
    glEnable(GL_DEPTH_TEST) # z-buffer를 이용한 depth test를 수행하도록 "enable"

def main():
    ## 윈도 초기화
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH) # depth 버퍼 추가하도록 지정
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