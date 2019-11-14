``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math
import random

material_diffuse = [0.5, 0.5, 1.0, 1.0]
material_specular = [1.0, 1.0, 0.0, 1.0]
material_ambient = [0.1, 0.0, 0.0, 1.0]
material_shininess = [125.0]

light_diffuse0 = [1.0, 1.0, 0.0, 1.0]
light_diffuse1 = [1.0, 1.0, 1.0, 1.0]
light_specular = [1.0, 1.0, 1.0, 1.0]
light_ambient = [1.0, 0.0, 0.0, 1.0]
light_position0 = [0.0, 0.0, 2.0, 1.0]
light_position1 = [0.0, 0.0, 2.0, 1.0]
light_cutoff = 20.0
light_spot_direction = [0.0, 0.0, -1.0]

def drawLight(light_pos, light_color):
    glDisable(GL_LIGHTING)
    glPointSize(10)
    glColor4fv(light_color)
    glBegin(GL_POINTS)
    glVertex3f(light_pos[0], light_pos[1], light_pos[2])
    glEnd()
    glEnable(GL_LIGHTING)

def LightAndMaterialSet():
    glLightfv(GL_LIGHT0, GL_DIFFUSE, light_diffuse0)
    glLightfv(GL_LIGHT0, GL_SPECULAR, light_specular)
    glLightfv(GL_LIGHT0, GL_AMBIENT, light_ambient)
    glLightfv(GL_LIGHT0, GL_SPOT_CUTOFF, light_cutoff)
    glLightfv(GL_LIGHT0, GL_SPOT_DIRECTION, light_spot_direction)
    glLightfv(GL_LIGHT1, GL_DIFFUSE, light_diffuse1)
    glLightfv(GL_LIGHT1, GL_SPECULAR, light_specular)
    glLightfv(GL_LIGHT1, GL_AMBIENT, light_ambient)
    glLightfv(GL_LIGHT1, GL_SPOT_CUTOFF, light_cutoff)
    glLightfv(GL_LIGHT1, GL_SPOT_DIRECTION, light_spot_direction)

    glMaterialfv(GL_FRONT, GL_DIFFUSE, material_diffuse)
    glMaterialfv(GL_FRONT, GL_SPECULAR, material_specular)
    glMaterialfv(GL_FRONT, GL_AMBIENT, material_ambient)
    glMaterialfv(GL_FRONT, GL_SHININESS, material_shininess)

def LightPositioning():
    glLightfv(GL_LIGHT0, GL_POSITION, light_position0)
    glLightfv(GL_LIGHT1, GL_POSITION, light_position1)


def cameraLensSet():
    # camera lens 설정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()  # 기본 렌즈 설정
    gluPerspective(60, 1.0, 0.1, 100)  # y 시야각, 종횡비, 가까운 면, 먼 면

def key(c, x, y):
    global light_position0, light_position1
    if c == b'w':
        light_position0[1] += 0.1
    elif c == b's':
        light_position0[1] -= 0.1
    elif c == b'a':
        light_position0[0] -= 0.1
    elif c == b'd':
        light_position0[0] += 0.1
    elif c == b'i':
        light_position0[2] -= 0.1
    elif c == b'k':
        light_position0[2] += 0.1
    elif c == b'W':
        light_position1[1] += 0.1
    elif c == b'S':
        light_position1[1] -= 0.1
    elif c == b'A':
        light_position1[0] -= 0.1
    elif c == b'D':
        light_position1[0] += 0.1
    elif c == b'I':
        light_position1[2] -= 0.1
    elif c == b'K':
        light_position1[2] += 0.1

def disp():
    global light_position0, light_position1, light_diffuse0, light_diffuse1

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(0.0, 0.0, 20.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    LightPositioning()

    drawLight(light_position0, light_diffuse0)
    drawLight(light_position1, light_diffuse1)

    # draw something here
    random.seed(1123)
    for i in range(-5, 6):
        for j in range(-5, 6):
            glPushMatrix()
            glTranslatef(i, j, 0.0)
            glMaterialfv(GL_FRONT, GL_DIFFUSE, [random.random(), random.random(), random.random(), 1.0])
            glMaterialfv(GL_FRONT, GL_SPECULAR, [random.random(), random.random(), random.random(), 1.0])
            glMaterialfv(GL_FRONT, GL_SHININESS, [128.0*random.random()])
            glutSolidSphere(0.5, 120, 120)
            glPopMatrix()

    glFlush()

def GLinit():
    glLineWidth(2)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glEnable(GL_DEPTH_TEST) # z-buffer를 이용한 depth test를 수행하도록 "enable"
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_LIGHT1)

    LightAndMaterialSet()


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
    glutKeyboardFunc(key)

    ## 메인 루프 진입
    glutMainLoop()

main()
```