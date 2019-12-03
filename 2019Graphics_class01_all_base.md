
### Light.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

class Light:

    def __init__(self):
        pass

    def enable(self):
        glEnable(GL_LIGHTING)

    def disable(self):
        glDisable(GL_LIGHTING)

    def turn_on(self, light_number):
        glEnable(GL_LIGHT0 + light_number)

    def turn_off(self, light_number):
        glDisable(GL_LIGHT0 + light_number)

    def set_color(self, light_number, rgba_vector):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_DIFFUSE, rgba_vector)
        glLightfv(light, GL_SPECULAR, rgba_vector)

    def spot_parameters(self, light_number, cut_off, direction):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_SPOT_CUTOFF, cut_off)
        glLightfv(light, GL_SPOT_DIRECTION, direction)

    def set_location(self, light_number, loc):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_POSITION, loc)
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


### Texture.py
``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

# 1.V texture enable : glEnable(GL_TEXTURE_2D)
# 2.V texture image load : Pillow package, Image.load
# 3.V texture image setting : glTexImage2D ( cpu image -> gpu texture memory)
# 4.V texture parameter setting : glTexParameters... WRAP, Filter setting

# basic functions

def prepare_texture(filename):
    img = Image.open(filename)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0, GL_RGB, GL_UNSIGNED_BYTE, img_data)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)

class Texture:
    def __init__(self):
        self.n_texture = 0
        self.auto_coord = [-1, -1]

    def create_texture(self, file1, file2=''):
        self.tex = glGenTextures(2)

        glActiveTexture(GL_TEXTURE0)
        glBindTexture(GL_TEXTURE_2D, self.tex[0])
        prepare_texture(file1)
        self.n_texture += 1
        if file2 is not '':
            glActiveTexture(GL_TEXTURE1)
            glBindTexture(GL_TEXTURE_2D, self.tex[1])
            prepare_texture(file2)
            self.n_texture += 1

    def set_auto_coord(self, stage, option):
        self.auto_coord[stage] = option

    def apply_texture(self):

        for i  in range(self.n_texture):
            glActiveTexture(GL_TEXTURE0 + i)
            glEnable(GL_TEXTURE_2D)
            glBindTexture(GL_TEXTURE_2D, self.tex[i])
            if self.auto_coord[i] is not -1:
                glEnable(GL_TEXTURE_GEN_S)
                glEnable(GL_TEXTURE_GEN_T)
                glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, self.auto_coord[i])
                glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, self.auto_coord[i])





```