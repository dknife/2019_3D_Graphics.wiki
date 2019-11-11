### 간략화된 코드
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Mesh:
    def __init__(self):
        self.nV = 0
        self.nF = 0


    def load(self, filename, ply=False, normalize=False):
        with open(filename, "rt") as mesh:
            self.nV = int(next(mesh))
            print(self.nV)
            self.verts = np.zeros(shape=(self.nV * 3,), dtype='f')
            for i in range(self.nV):
                start = i * 3
                self.verts[start:start+3] = next(mesh).split()

            X = self.verts[0::3]
            Y = self.verts[1::3]
            Z = self.verts[2::3]
            center = np.array([X.mean(), Y.mean(), Z.mean()])
            length = np.array([X.max()-X.min(), Y.max()-Y.min(), Z.max()-Z.min()])
            maxLen = length.max()

            if normalize is True:

                # 모든 좌표에 대해
                for i in range(self.nV):
                    self.verts[i * 3: i * 3 + 3] = (self.verts[i * 3: i * 3 + 3] - center) / maxLen

            self.nF = int(next(mesh))
            print(self.nF)
            self.faces = np.zeros(shape=(self.nF * 3,), dtype='i')
            for i in range(self.nF):
                start = i * 3
                if ply is False:
                    self.faces[start: start + 3] = next(mesh).split()
                else:
                    i0, i1, i2, i3 = next(mesh).split()
                    self.faces[start: start + 3] = [i1, i2, i3]

    def drawPoints(self):
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i * 3:i * 3 + 3])
        glEnd()

    def drawWire(self):
        for i in range(self.nF):
            glBegin(GL_LINE_LOOP)
            i0, i1, i2 = self.faces[i * 3: i * 3 + 3]
            glVertex3fv(self.verts[i0 * 3: i0 * 3 + 3])
            glVertex3fv(self.verts[i1 * 3: i1 * 3 + 3])
            glVertex3fv(self.verts[i2 * 3: i2 * 3 + 3])
            glEnd()
```

### 이전 코드
``` python
from OpenGL.GLUT import *
from OpenGL.GLU import *
from OpenGL.GL import *

import numpy as np

class Mesh:
    def __init__(self):
        self.nV = 0
        self.nF = 0
        self.mx =  100000000000000000.0
        self.Mx = -100000000000000000.0
        self.my =  100000000000000000.0
        self.My = -100000000000000000.0
        self.mz =  100000000000000000.0
        self.Mz = -100000000000000000.0

    def load(self, filename, ply = False, normalize = False):
        with open(filename, "rt") as mesh:
            self.nV = int(next(mesh))
            print(self.nV)
            self.verts = np.zeros(shape=(self.nV*3, ), dtype='f')
            for i in range(self.nV):
                start = i*3
                x, y, z = np.array(next(mesh).split(), dtype='f')
                if self.mx > x: self.mx = x
                elif self.Mx < x: self.Mx = x
                if self.my > y: self.my = y
                elif self.My < y: self.My = y
                if self.mz > z: self.mz = z
                elif self.Mz < z: self.Mz = z
                self.verts[start: start + 3] = [x, y, z]
            print(self.mx, self.Mx, self.my, self.My, self.mz, self.Mz)
            center = [(self.mx + self.Mx)/2.0, (self.my+self.My)/2.0, (self.mz+self.Mz)/2.0]
            length = [self.Mx-self.mx, self.My-self.my, self.Mz-self.mz]

            if normalize is True:
                # 가장 긴 축의 길이를 찾는다.
                if length[0] >= length[1]:
                    maxLen = length[0]
                else:
                    maxLen = length[1]
                if length[2] > maxLen:
                    maxLen = length[2]

                # 모든 좌표에 대해
                for i in range(self.nV):
                    x, y, z = self.verts[i*3: i*3+3]
                    # 물체의 중심이 원점으로 옮겨지도록 이동한다.
                    x -= center[0]
                    y -= center[1]
                    z -= center[2]
                    # 가장 긴 축이 1이 되도록 크기를 바꾼다.
                    x /= maxLen
                    y /= maxLen
                    z /= maxLen
                    self.verts[i*3:i*3+3] = [x, y, z]


            self.nF = int(next(mesh))
            print(self.nF)
            self.faces = np.zeros(shape=(self.nF*3, ), dtype='i')
            for i in range(self.nF):
                start = i*3
                if ply is False:
                    self.faces[start: start+3] = next(mesh).split()
                else:
                    i0, i1, i2, i3 = next(mesh).split()
                    self.faces[start: start+3] = [i1, i2, i3]




    def drawPoints(self):
        glBegin(GL_POINTS)
        for i in range(self.nV):
            glVertex3fv(self.verts[i*3:i*3+3])
        glEnd()

    def drawWire(self):
        
        for i in range(self.nF):
            glBegin(GL_LINE_LOOP)
            i0, i1, i2 = self.faces[i * 3: i * 3 + 3]
            glVertex3fv(self.verts[i0 * 3: i0 * 3 + 3])
            glVertex3fv(self.verts[i1 * 3: i1 * 3 + 3])
            glVertex3fv(self.verts[i2 * 3: i2 * 3 + 3])
            glEnd()
```