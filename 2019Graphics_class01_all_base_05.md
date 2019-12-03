### Light.py
``` python
# import packages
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
        glLightfv(light, GL_SPOT_CUTOFF, cut_off)
        glLightfv(light, GL_SPOT_DIRECTION, direction)

    def set_location(self, light_number, loc):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_POSITION, loc)

```

### main.py
``` python
# import packages
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import Light

myLight = Light.Light()
angle = 0

def keyboard(key, x, y):
    if key is b' ':
        exit(0)

def idle():
    global angle
    angle += 1
    glutPostRedisplay()

def reshape(w, h):
    glViewport(0, 0, w, h)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, w/h, 0.1, 1000)

def disp():
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    global angle
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)
    glRotatef(angle, 0, 0, 1)
    glutSolidTeapot(1.0)
    glFlush()

def init():
    glEnable(GL_DEPTH_TEST)
    myLight.enable()
    myLight.turn_on(0)
    myLight.turn_on(1)
    myLight.turn_on(2)
    myLight.set_color(0,[1,0,0,1])
    myLight.set_color(1,[0,1,0,1])
    myLight.set_color(2,[0,0,1,1])
    myLight.set_location(0, [-2, 0, 1, 1])
    myLight.set_location(1, [ 0, 0, 2, 1])
    myLight.set_location(2, [ 2, 0, 1, 1])


def main():
    # Window 설정
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowPosition(200, 200)
    glutInitWindowSize(300, 200)
    glutCreateWindow(b'Final Window')

    init()

    # Callback 설정
    # display, idle, reshape, keyboard
    glutDisplayFunc(disp)
    glutReshapeFunc(reshape)
    glutIdleFunc(idle)
    glutKeyboardFunc(keyboard)

    # MainLoop 진입
    glutMainLoop()

main()
```