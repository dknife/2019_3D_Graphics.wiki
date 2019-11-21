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
            self.verts = np.zeros(shape=(self.nV*3, ), dtype = 'f')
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

    def drawFaces(self):
        # 각 면을 그리자
        glBegin(GL_TRIANGLES)
        for i in range(self.nF):
            i0, i1, i2 = self.faces[i * 3:i * 3 + 3]
            p0 = self.verts[i0 * 3:i0 * 3 + 3]
            p1 = self.verts[i1 * 3:i1 * 3 + 3]
            p2 = self.verts[i2 * 3:i2 * 3 + 3]
            p0p1 = p1 - p0
            p0p2 = p2 - p0
            N = np.cross(p0p1, p0p2)
            N = N / np.linalg.norm(N)
            glNormal3fv(N)
            glVertex3fv(p0)
            glNormal3fv(N*0.5)
            glVertex3fv(p1)
            glNormal3fv(N*1.5)
            glVertex3fv(p2)
        glEnd()

    def drawWire(self):
        # 각 면을 그리자
        for i in range(self.nF):
            glBegin(GL_LINE_LOOP)
            i0, i1, i2 = self.faces[i*3:i*3+3]
            glVertex3fv(self.verts[i0*3:i0*3+3])
            glVertex3fv(self.verts[i1*3:i1*3+3])
            glVertex3fv(self.verts[i2*3:i2*3+3])
            glEnd()

    def drawPoints(self):
        glPointSize(2)
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3: i*3+3])
        glEnd()

```