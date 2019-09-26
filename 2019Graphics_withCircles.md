``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math

def drawNGon(n, radius, dx, dy):
    glColor3f(1, 1, 1)
    glBegin(GL_POLYGON)
    for i in range(0, n):
        rad = 3.141592*2 * i/n
        x = radius * math.cos(rad)
        y = radius * math.sin(rad)
        glVertex3f(x + dx, y + dy, 0.0)
    glEnd()



def drawCircle(radius, dx, dy):
    glColor3f(1, 1, 1)
    glBegin(GL_POLYGON)
    for angle in range(0, 360):
        rad = math.radians(angle)
        x = radius*math.cos(rad)
        y = radius*math.sin(rad)
        glVertex3f(x + dx, y + dy, 0.0)
    glEnd()


def display():
    glClear(GL_COLOR_BUFFER_BIT)

    drawCircle(0.25, 0.5, 0.5)
    drawNGon(6,0.15, -.5, 0.75)
    glBegin(GL_TRIANGLES)
    glColor3f(1,0,0)
    glVertex3f(0.0, 0.5, 0.0)
    glVertex3f(-.5, 0.0, 0.0)
    glVertex3f(0.5, 0.0, 0.0)
    glEnd()

    glBegin(GL_QUADS)
    glColor3f(1, 1, 0)
    glVertex3f(-.5, 0.0, 0.0)
    glVertex3f(-.5, -.5, 0.0)
    glVertex3f(0.5, -.5, 0.0)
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
    glPointSize(5)
    glutMainLoop()

main()


```