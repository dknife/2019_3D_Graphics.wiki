### Texture.py
``` python
# import packages
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *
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
        for i in range(self.n_texture):
            glActiveTexture(GL_TEXTURE0 + i)
            glEnable(GL_TEXTURE_2D)
            glBindTexture(GL_TEXTURE_2D, self.tex[i])
            if self.auto_coord[i] is not -1:
                glEnable(GL_TEXTURE_GEN_S)
                glEnable(GL_TEXTURE_GEN_T)
                glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, self.auto_coord[i])
                glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, self.auto_coord[i])
```