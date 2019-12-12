### Light.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

class Light:
    def __init__(self):
        pass
    def enable(self):
        glEnable(GL_LIGHTING)
    def disable(self):
        glDisable(GL_LIGHTING)
    def turn_on(self, light_number):
        glEnable(GL_LIGHT0 + light_number)
    def turn_off(self, light_number):
        glDisable(GL_LIGHT0 + light_number)

    def set_color(self, light_number, rgba_vector):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_DIFFUSE, rgba_vector)
        glLightfv(light, GL_SPECULAR, rgba_vector)

    def spot_parameters(self, light_number, cut_off, direction):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_SPOT_DIRECTION, direction)
        glLightfv(light, GL_SPOT_CUTOFF, cut_off)

    def set_location(self, light_number, loc):
        glLightfv(GL_LIGHT0 + light_number, GL_POSITION, loc)

```


### main.py
``` python

## Graphics Window를 생성하자

# OpenGL 관련 모듈 임포트
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import Light

angle = 0.0
myLight = Light.Light()

def GLinit():
    glEnable(GL_DEPTH_TEST)
    myLight.enable()
    myLight.turn_on(0)
    myLight.turn_on(1)
    myLight.set_color(0, [1, 0, 0, 1])
    myLight.set_color(1, [0, 1, 0, 1])



def keyboard(k, x, y):
    if k is b' ':
        exit(0)

def idle():
    global angle
    angle += 0.1
    # 강제로 display event를 발생시키자
    glutPostRedisplay()

def reshape(w, h):
    # viewport
    glViewport(0, 0, w, h)
    # lens 설정 - Projection Matrix의 수정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, w/h, 0.1, 1000.0)

def disp():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    # 관찰 위치 변경 - Modelview Matrix의 수정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0, 2, 2, 0, 0, 0, 0, 1, 0)
    myLight.set_location(0, [-2, 0, 0, 1])
    myLight.set_location(1, [ 2, 0, 0, 1])
    myLight.spot_parameters(1, 25, [-1, 0, 0])

    glRotatef(angle, 0, 1, 0)
    glutSolidTeapot(1.0)
    glFlush()

def main():
    # glut 초기화
    glutInit(sys.argv)

    # window 관련 설정
    glutInitDisplayMode(GLUT_SINGLE|GLUT_RGBA|GLUT_DEPTH)
    glutInitWindowSize(300, 300)
    glutInitWindowPosition(200, 200)
    glutCreateWindow(b'Final Example')

    GLinit()

    # callback 등록
    glutDisplayFunc(disp)
    glutReshapeFunc(reshape)
    glutKeyboardFunc(keyboard)
    glutIdleFunc(idle)

    ### Event Loop으로 진입
    glutMainLoop()

main()



```