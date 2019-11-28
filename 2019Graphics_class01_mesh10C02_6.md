### main.py

``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import Mesh

my_mesh = Mesh.Mesh()
my_mesh.load("sandal.txt", ply = True, normalized = True)

angle =0.0
def disp():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 10000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1.0, 1.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    angle += 1.1
    glRotatef(angle, 0, 1, 0)

    for x in range(-1, 2):
        for z in range(-1, 2):
            glPushMatrix()
            glTranslatef(x, 0, z)
            my_mesh.drawFaces()
            glPopMatrix()
    glutWireCube(1.0)

    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)


def main() :
    # opengl glut initialization
    glutInit(sys.argv)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Let There Be Light")

    GLInit()

    glutDisplayFunc(disp)
    glutIdleFunc(disp)

    glutMainLoop()


main()
```