``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def display():
    return

def main():
    glutInit(sys.argv)
    glutInitWindowSize(250, 250)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"OpenGL Start")
    glutDisplayFunc(display)
    glutMainLoop()

main()

```