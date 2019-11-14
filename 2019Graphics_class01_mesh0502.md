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

    def load(self, filename, ply = False):
        print("load:", filename)
        with open(filename, "rt") as mesh:
            # 정점 정보 읽기
            self.nV = int(next(mesh))
            self.verts = np.zeros(shape=(self.nV*3, ), dtype = 'f')
            for i in range(self.nV):
                x, y, z = next(mesh).split()
                self.verts[i*3:i*3+3] = [x, y, z]
            # 면 정보 읽기
            self.nF = int(next(mesh))
            self.faces = np.zeros(shape=(self.nF*3, ), dtype='i')
            for i in range(self.nF):
                if ply is True:
                    dummy, i0, i1, i2 = next(mesh).split()
                else:
                    i0, i1, i2 = next(mesh).split()
                self.faces[i*3:i*3+3] = [i0, i1, i2]

    def drawWire(self):
        glDisable(GL_LIGHTING)

        # 각 면을 그리자
        for i in range(self.nF):
            glBegin(GL_LINE_LOOP)
            i0, i1, i2 = self.faces[i*3:i*3+3]
            glVertex3fv(self.verts[i0*3:i0*3+3])
            glVertex3fv(self.verts[i1*3:i1*3+3])
            glVertex3fv(self.verts[i2*3:i2*3+3])
            glEnd()

        glEnable(GL_LIGHTING)

    def drawPoints(self):
        glDisable(GL_LIGHTING)
        glPointSize(2)
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3: i*3+3])
        glEnd()
        glEnable(GL_LIGHTING)
```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import Mesh

my_mesh = Mesh.Mesh()
my_mesh.load("galleon.txt", ply = True)

angle =0.0
def disp():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 10000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(50.0, 50.0, 150.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    #gluLookAt(3.0, 3.0, 3.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    angle += 1.1
    glRotatef(angle, 0, 1, 0)
    my_mesh.drawWire()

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