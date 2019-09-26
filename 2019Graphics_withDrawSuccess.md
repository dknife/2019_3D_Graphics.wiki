``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def display():
    glBegin(GL_TRIANGLES)
    glVertex3f(0.0, 0.5, 0.0)
    glVertex3f(-.5, 0.0, 0.0)
    glVertex3f(0.5, 0.0, 0.0)
    glEnd()
    glFlush()

def main():
    glutInit(sys.argv)
    glutInitWindowSize(250, 250)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"OpenGL Start")
    glutDisplayFunc(display)
    glutMainLoop()

main()
```