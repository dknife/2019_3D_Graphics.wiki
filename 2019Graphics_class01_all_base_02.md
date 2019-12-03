### main.py
``` python
# import packages
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

def disp():
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 300./200, 0.1, 1000)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)
    glRotatef(45, 0, 0, 1)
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

    # MainLoop 진입
    glutMainLoop()

main()
```