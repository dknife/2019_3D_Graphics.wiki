``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def disp():
    glClear(GL_COLOR_BUFFER_BIT)
    glFlush()

def main() :
    ## OpenGL을 사용해 봅시다.
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA)
    glutInitWindowPosition(0, 0)
    glutInitWindowSize(400, 400)
    glutCreateWindow(b"My OpenGL Window")
    glClearColor(0.0, 0.0, 1.0, 1.0) # RGBA
    glutDisplayFunc(disp)

    glutMainLoop()

main()
```