``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import random

material_diffuse = [1.0, 1.0, 0.0, 1.0]
material_specular = [1.0, 1.0, 1.0, 1.0]
material_ambient = [0.0, 0.0, 0.0, 1.0]
material_shininess = [125.0]

light_diffuse = [1.0, 1.0, 0.0, 1.0]
light_specular = [1.0, 1.0, 1.0, 1.0]
light_ambient = [0.0, 0.0, 0.0, 0.0]
light_position = [2.0, 2.0, 2.0, 1.0]

def drawMyCube():
    a = [-0.5, 0.5, -0.5]
    b = [-0.5, 0.5,  0.5]
    c = [ 0.5, 0.5,  0.5]
    d = [ 0.5, 0.5, -0.5]
    e = [-0.5,-0.5, -0.5]
    f = [-0.5,-0.5, 0.5]
    g = [ 0.5,-0.5, 0.5]
    h = [ 0.5,-0.5, -0.5]
    # draw 6 quads
    glBegin(GL_QUADS)
    # TOP
    # normal vector?
    glNormal3f(0, 1, 0)
    glVertex3fv(a); glVertex3fv(b); glVertex3fv(c); glVertex3fv(d)
    # bottom
    glNormal3f(0, -1, 0)
    glVertex3fv(h); glVertex3fv(g); glVertex3fv(f); glVertex3fv(e)
    # left
    glNormal3f(-1, 0, 0)
    glVertex3fv(a); glVertex3fv(e); glVertex3fv(f); glVertex3fv(b)
    # right
    glNormal3f(1, 0, 0)
    glVertex3fv(c); glVertex3fv(g); glVertex3fv(h); glVertex3fv(d)
    # front
    glNormal3f(0, 0, 1)
    glVertex3fv(b); glVertex3fv(f); glVertex3fv(g); glVertex3fv(c)
    # back
    glNormal3f(0, 0, -1)
    glVertex3fv(d); glVertex3fv(h); glVertex3fv(e); glVertex3fv(a)
    glEnd()

def LightAndMaterialSet():
    glLightfv(GL_LIGHT0, GL_DIFFUSE, light_diffuse)
    glLightfv(GL_LIGHT0, GL_SPECULAR, light_specular)
    glLightfv(GL_LIGHT0, GL_AMBIENT, light_ambient)

    glMaterialfv(GL_FRONT, GL_DIFFUSE, material_diffuse)
    glMaterialfv(GL_FRONT, GL_SPECULAR, material_specular)
    glMaterialfv(GL_FRONT, GL_AMBIENT, material_ambient)
    glMaterialfv(GL_FRONT, GL_SHININESS, material_shininess)

def LightPositioning():
    glLightfv(GL_LIGHT0, GL_POSITION, light_position)

def cameraLensSet():
    # camera lens 설정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()  # 기본 렌즈 설정
    gluPerspective(60, 1.0, 0.1, 100)  # y 시야각, 종횡비, 가까운 면, 먼 면

angle = 0.0

def disp():
    global angle

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()
    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(0.0, 0.0, 4.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    LightPositioning()

    angle += 0.05

    glPushMatrix()
    glTranslatef(-1.0, 0.0, 0.0)
    glRotatef(angle, 1.2, -0.5, -0.8)
    glutSolidCube(1.0)
    glPopMatrix()

    glPushMatrix()
    glTranslatef(1.0, 0.0, 0.0)
    glRotatef(angle, 1.2, -0.5, -0.8)
    drawMyCube()
    glPopMatrix()


    glFlush()

def GLinit():
    glLineWidth(2)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glEnable(GL_DEPTH_TEST) # z-buffer를 이용한 depth test를 수행하도록 "enable"
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_LIGHT1)
    glEnable(GL_COLOR_MATERIAL)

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

    ## 메인 루프 진입
    glutMainLoop()

main()
```