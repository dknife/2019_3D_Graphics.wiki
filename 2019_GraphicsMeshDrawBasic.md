### myMesh.txt
```
4
0.0 1.0 -1.0
-1.0 0.0 0.0
0.0 1.0 1.0
1.0 0.0 0.0
2
0 1 2
0 2 3
```

### Mesh.py
``` python
### 구현을 해 보자...
```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
import numpy as np


def disp():

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(1.0, 1.0, 2.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)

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