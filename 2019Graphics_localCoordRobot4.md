``` python

# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math
angle = 0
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
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0, 0.5, 10.0,
        0.0, 0.5, 0.0, 0.0, 1.0, 0.0)

    axes()
    ### CTM을 변경하자..
    angle += 0.001
    theta = math.sin(angle)*45


    # 팔 1
    # CTM = X
    glPushMatrix() # Pushed X
    glScalef(0.5, 2.0, 0.5)
    # CTM = XS
    drawRobotArm(1.0, 1.0, 0.0)
    glPopMatrix()
    # Popped X
    # CTM = X

    glPushMatrix() ### 팔 1의 상태 저장

    # 팔 2
    glTranslatef(0.0, 1.0, 0.0)
    glRotatef(theta, 0, 0, 1)
    glTranslatef(0.0, 1.5, 0.0)
    glPushMatrix()
    glScalef(0.3, 3.0, 0.3)
    drawRobotArm(1.0, 0.0, 0.0)
    glPopMatrix()

    # 팔 3
    glPushMatrix() ### 팔 3을 그리기 전 상태를 저장
    glTranslatef(0.0, 1.5, 0.0)
    glRotatef(theta, 0, 0, 1)
    glTranslatef(0.0, 0.5, 0.0)
    glPushMatrix()
    glScalef(0.1, 1.0, 0.1)
    drawRobotArm(1.0, 1.0, 1.0)
    glPopMatrix()
    glPopMatrix() ### 팔 3을 그리기 전 상태로 돌아가기

    # 팔 4
    glTranslatef(0.0, 1.5, 0.0)
    glRotatef(-theta, 0, 0, 1)
    glTranslatef(0.0, 0.5, 0.0)
    glPushMatrix()
    glScalef(0.1, 1.0, 0.1)
    drawRobotArm(1.0, 1.0, 1.0)
    glPopMatrix()

    glPopMatrix()  # 팔 1의 상태를 불러 오기

    glRotatef(-90, 0, 0, 1)
    glTranslatef(0, 1, 0)
    glPushMatrix()
    glScalef(0.5, 2.0, 0.5)
    drawRobotArm(1.0, 1.0, 1.0)
    glPopMatrix()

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