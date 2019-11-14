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
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Mesh :
    # 내부 변수 - members

    # 내부 함수 - methods
    # 생성자 __init__
    def __init__(self):
        self.nV = 0
        self.nF = 0

    def load(self, filename):
        print("load:", filename)
        with open(filename, "rt") as mesh:
            self.nV = int(next(mesh))

            a = np.array([1, 2, 3])
            b = np.array([2, 1, 2])
            print(a+b)



    def drawPoints(self):
        print("draw")

```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import Mesh

my_mesh = Mesh.Mesh()
my_mesh.load("myMesh.txt")
my_mesh.drawPoints()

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