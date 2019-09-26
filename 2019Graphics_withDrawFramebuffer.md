``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def display():
    glClear(GL_COLOR_BUFFER_BIT)

    glBegin(GL_TRIANGLES)
    glColor3f(1,0,0)
    glVertex3f(0.0, 0.5, 0.0)
    glVertex3f(-.5, 0.0, 0.0)
    glVertex3f(0.5, 0.0, 0.0)
    glEnd()
    glFlush()

def main():
    glutInit(sys.argv)
    glutInitWindowSize(250, 250)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"OpenGL Start")
    glutDisplayFunc(display)
    glClearColor(0.5, 0.5, 0.5, 1.0)
    glutMainLoop()

main()


```