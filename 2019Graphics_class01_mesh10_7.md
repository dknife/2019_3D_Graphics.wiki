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

    def load(self, filename, ply = False, normalized = False):
        print("load:", filename)
        with open(filename, "rt") as mesh:
            # 정점 정보 읽기
            self.nV = int(next(mesh))
            self.verts = np.zeros(shape=(self.nV*3, ), dtype='f')
            self.norms = np.zeros(shape=(self.nV * 3,), dtype='f')

            for i in range(self.nV):
                self.verts[i*3:i*3+3] = next(mesh).split()

            X = self.verts[0::3]
            Y = self.verts[1::3]
            Z = self.verts[2::3]
            center = np.array([
                X.max() + X.min(), Y.max() + Y.min(), Z.max() + Z.min()]) / 2.0
            maxLen = np.array([
                X.max() - X.min(), Y.max() - Y.min(), Z.max() - Z.min()]).max()


            if normalized:
                for i in range(self.nV):
                    # 모든 점의 좌표를 새로 수정
                    self.verts[i*3: i*3 + 3] = \
                        (self.verts[i*3: i*3 + 3]- center)/maxLen

            # 면 정보 읽기
            self.nF = int(next(mesh))
            self.faces = np.zeros(shape=(self.nF*3, ), dtype='i')
            for i in range(self.nF):
                if ply is True:
                    dummy, i0, i1, i2 = next(mesh).split()
                else:
                    i0, i1, i2 = next(mesh).split()
                self.faces[i*3:i*3+3] = [i0, i1, i2]

            self.setNormals()

    def setNormals(self):
        # 모든 면에 대해 법선을 계산한다.
        for i in range(self.nF):
            i0, i1, i2 = self.faces[i * 3:i * 3 + 3]
            p0 = self.verts[i0 * 3:i0 * 3 + 3]
            p1 = self.verts[i1 * 3:i1 * 3 + 3]
            p2 = self.verts[i2 * 3:i2 * 3 + 3]
            u = p1 - p0
            v = p2 - p0
            N = np.cross(u, v)
            # 각 면이 가진 법선을 그 면을 구성하는 정점에 누적한다.
            self.norms[i0 * 3:i0 * 3 + 3] += N
            self.norms[i1 * 3:i1 * 3 + 3] += N
            self.norms[i2 * 3:i2 * 3 + 3] += N
        # 각 정점의 법선을 정규화한다.
        for i in range(self.nV):
            length = np.linalg.norm(self.norms[i * 3: i * 3 + 3])
            self.norms[i*3: i*3+3] /= length

    def drawFaces(self):
        # 각 면을 그리자
        glBegin(GL_TRIANGLES)
        for i in range(self.nF):
            i0, i1, i2 = self.faces[i * 3:i * 3 + 3]

            glNormal3fv(self.norms[i0 * 3:i0 * 3 + 3])
            glVertex3fv(self.verts[i0 * 3:i0 * 3 + 3])

            glNormal3fv(self.norms[i1 * 3:i1 * 3 + 3])
            glVertex3fv(self.verts[i1 * 3:i1 * 3 + 3])

            glNormal3fv(self.norms[i2 * 3:i2 * 3 + 3])
            glVertex3fv(self.verts[i2 * 3:i2 * 3 + 3])

        glEnd()

    def drawFaces_fast(self):
        # 각 면을 그리자
        # vertex array 활성화
        glEnableClientState(GL_VERTEX_ARRAY)
        # normal array 활성화
        glEnableClientState(GL_NORMAL_ARRAY)
        # vertex pointer 설정
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        # normal pointer 설정
        glNormalPointer(GL_FLOAT, 0, self.norms)
        # draw elements
        glDrawElements(GL_TRIANGLES, self.nF * 3, GL_UNSIGNED_INT, self.faces)

    def drawWire_fast(self):
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawElements(GL_TRIANGLES, self.nF * 3, GL_UNSIGNED_INT, self.faces)

    def drawWire(self):
        # 각 면을 그리자
        for i in range(self.nF):
            glBegin(GL_LINE_LOOP)
            i0, i1, i2 = self.faces[i*3:i*3+3]
            glVertex3fv(self.verts[i0*3:i0*3+3])
            glVertex3fv(self.verts[i1*3:i1*3+3])
            glVertex3fv(self.verts[i2*3:i2*3+3])
            glEnd()

    def drawWire_fast(self):
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawElements(GL_TRIANGLES, self.nF * 3, GL_UNSIGNED_INT, self.faces)

    def drawPoints(self):
        glPointSize(2)
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3: i*3+3])
        glEnd()

    def drawPoints_fast(self):
        glDisable(GL_LIGHTING)
        glPointSize(2)
        glEnableClientState(GL_VERTEX_ARRAY)
        glVertexPointer(3, GL_FLOAT, 0, self.verts)
        glDrawArrays(GL_POINTS, 0, self.nV)


```

### main.py
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import Mesh
import random
import math

my_mesh = Mesh.Mesh()
my_mesh.load("cow.txt", ply = True, normalized = True)

angle =0.0
time_e = 0.0
bToggle = True

def key(c, x, y):
    global bToggle
    if c is b' ':
        if bToggle:
            bToggle = False
        else:
            bToggle = True

def disp():
    global angle, bToggle, time_e
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, 1.0, 0.1, 10000)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(10.0, 10.0, 10.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    angle += 1.1
    time_e += 0.05

    random.seed(1)
    for x in range(-15, 16):
        for z in range(-15, 16):
            glPushMatrix()
            glTranslatef(x, 0, z)
            angle = 360*math.sin(random.random()+random.random()*time_e)

            if bToggle:
                glRotatef(angle, 0, 1, 0)
                my_mesh.drawFaces_fast()
            else:
                glRotatef(angle, 0, 1, 0)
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
    glutKeyboardFunc(key)

    glutMainLoop()


main()
```