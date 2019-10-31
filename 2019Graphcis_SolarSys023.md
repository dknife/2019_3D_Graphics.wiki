``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math

angle = 0.0

def drawCircle(radius):
    twopi = 3.141592 * 2.0
    step = twopi / 100
    glColor3f(1.0, 1.0, 1.0)
    glBegin(GL_LINE_LOOP)
    for i in range(0, 100):
        theta = step*i
        x, z = radius*math.cos(theta), radius*math.sin(theta)
        glVertex3f(x, 0.0, z)
    glEnd()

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

def drawSphere(radius, r, g, b):
    #axes()
    glColor3f(r, g, b)
    glutWireSphere(radius, 20, 20)

def disp():
    global angle

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함
    angle += 0.01

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(4, 6.5, 8.0,
        0.0, 0.0, 0.0, 0.0, 1.0, 0.0)

    # The Sun
    drawSphere(1.0, 1.0, 0.5, 0.0)

    glPushMatrix()

    # A Lonely Planet
    r = 3.0
    drawCircle(r)
    glRotatef(angle, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle*2.5, 0, 1, 0)
    drawSphere(0.1, 0.0, 0.5, 1.0)

    # A Moon
    r = 0.3
    drawCircle(r)
    glRotatef(angle, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle*2.5, 0, 1, 0)
    drawSphere(0.05, 1.0, 0.5, 1.0)

    glPopMatrix()

    glPushMatrix() ### entering mercury
    # Mercury
    r = 2.0
    drawCircle(r)
    glRotatef(angle*2.123, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle, 0, 1, 0)
    drawSphere(0.2, 0.0, 0.5, 1.0)
    glPopMatrix() ### exit from mercury

    glPushMatrix()
    # Jupiter
    r = 4.5
    drawCircle(r)
    glRotatef(angle * 2.123, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle, 0, 1, 0)
    drawSphere(0.6, 1.0, 0.5, 1.0)

    glPushMatrix()
    # a moon of Jupiter
    r = 0.8
    drawCircle(r)
    glRotatef(angle, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle * 2.5, 0, 1, 0)
    drawSphere(0.05, 1.0, 0.5, 1.0)
    glPopMatrix()

    glPushMatrix()
    # another moon of Jupiter
    r = 0.9
    drawCircle(r)
    glRotatef(angle*13.2, 0, 1, 0)
    glTranslatef(r, 0.0, 0.0)
    glRotatef(angle * 2.5, 0, 1, 0)
    drawSphere(0.05, 1.0, 0.5, 1.0)
    glPopMatrix()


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