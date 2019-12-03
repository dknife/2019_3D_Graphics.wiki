### main.py
``` python
# import packages
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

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

def main():
    # Window 설정
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowPosition(200, 200)
    glutInitWindowSize(300, 200)
    glutCreateWindow(b'Final Window')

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