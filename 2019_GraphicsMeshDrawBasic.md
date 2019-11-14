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
    def __init__(self):
        self.nV = 0
        self.nF = 0


    def load(self, filename):

        with open(filename, "rt") as mesh :

            # 정점 정보 읽기
            self.nV = int(next(mesh))
            print(self.nV)
            self.verts = np.zeros(shape=(self.nV*3,), dtype='f')
            for i in range(self.nV) :
                x,y,z = (next(mesh)).split()
                self.verts[i*3: i*3+3] = [x,y,z]



            # 면 정보 읽기
            self.nF = int(next(mesh))
            print(self.nF)
            self.faces = np.zeros(shape=(self.nF*3,), dtype="i")
            for i in range(self.nF):
                i0, i1, i2 = (next(mesh)).split()
                self.faces[i*3:i*3+3] = [i0, i1, i2]

        print(self.verts)
        print(self.faces)


    def drawPoints(self):
        glPointSize(10)
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3:i*3+3])
        glEnd()

```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

from math import *
import numpy as np


def myDisplay():
    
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


def main(arg) :
    # opengl glut initialization
    glutInit(arg)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Let There Be Light")

    GLInit()

    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


main()
```