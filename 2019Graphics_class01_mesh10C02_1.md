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
        self.minX = 100000000000000.0
        self.maxX = -100000000000000.0
        self.minY = 100000000000000.0
        self.maxY = -100000000000000.0
        self.minZ = 100000000000000.0
        self.maxZ = -100000000000000.0
        self.center = [0,0,0]
        self.maxLen = 0

    def load(self, filename, ply = False, normalized = False):
        print("load:", filename)
        with open(filename, "rt") as mesh:
            # 정점 정보 읽기
            self.nV = int(next(mesh))
            self.verts = np.zeros(shape=(self.nV*3, ), dtype = 'f')
            for i in range(self.nV):
                x, y, z = np.array(next(mesh).split(), dtype = 'f')
                if x < self.minX: self.minX = x
                if x > self.maxX: self.maxX = x
                if y < self.minY: self.minY = y
                if y > self.maxY: self.maxY = y
                if z < self.minZ: self.minZ = z
                if z > self.maxZ: self.maxZ = z
                self.verts[i*3:i*3+3] = [x, y, z]

            print(self.minX, self.maxX, self.minY, self.maxY, self.minZ, self.maxZ)
            self.center[0] = (self.maxX + self.minX)/2.0
            self.center[1] = (self.maxY + self.minY)/2.0
            self.center[2] = (self.maxZ + self.minZ)/2.0
            dx = self.maxX - self.minX
            dy = self.maxY - self.minY
            dz = self.maxZ - self.minZ
            self.maxLen = dx
            if self.maxLen < dy: self.maxLen = dy
            if self.maxLen < dz: self.maxLen = dz

            if normalized:
                for i in range(self.nV):
                    # 모든 점의 좌표를 새로 수정
                    x, y, z = self.verts[i*3: i*3 + 3]
                    x = x - self.center[0]
                    y = y - self.center[1]
                    z = z - self.center[2]
                    x /= self.maxLen
                    y /= self.maxLen
                    z /= self.maxLen
                    self.verts[i*3: i*3 + 3] = [x, y, z]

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

