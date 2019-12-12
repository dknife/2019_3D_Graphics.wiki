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
        self.n_textures = 0
        self.auto_coord = [-1, -1]

    def create_texture(self, file1, file2=''):
        self.tex = glGenTextures(2)

        glActiveTexture(GL_TEXTURE0)
        glBindTexture(GL_TEXTURE_2D, self.tex[0])
        prepare_texture(file1)
        self.n_textures += 1
        if file2 is not '':
            glActiveTexture(GL_TEXTURE1)
            glBindTexture(GL_TEXTURE_2D, self.tex[1])
            prepare_texture(file2)
            self.n_textures += 1

    def set_auto_coord(self, stage, option):
        self.auto_coord[stage] = option

    def apply_texture(self):
        for i in range(self.n_textures) :
            glActiveTexture(GL_TEXTURE0 + i)
            glEnable(GL_TEXTURE_2D)
            glBindTexture(GL_TEXTURE_2D, self.tex[i])

```

### main.py
``` python

## Graphics Window를 생성하자

# OpenGL 관련 모듈 임포트
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import Light
import Texture

angle = 0.0
myLight = Light.Light()
myTexture = Texture.Texture()

def GLinit():
    glEnable(GL_DEPTH_TEST)
    myLight.enable()
    myLight.turn_on(0)
    myLight.turn_on(1)
    myLight.set_color(0, [1, 1, 1, 1])
    myLight.set_color(1, [1, 1, 1, 1])

    myTexture.create_texture('textures/sand.jpg', 'textures/caustic.jpg')



def keyboard(k, x, y):
    if k is b' ':
        exit(0)

def idle():
    global angle
    angle += 0.1
    # 강제로 display event를 발생시키자
    glutPostRedisplay()

def reshape(w, h):
    # viewport
    glViewport(0, 0, w, h)
    # lens 설정 - Projection Matrix의 수정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, w/h, 0.1, 1000.0)

def disp():
    global angle
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    # 관찰 위치 변경 - Modelview Matrix의 수정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0, 2, 2, 0, 0, 0, 0, 1, 0)
    myLight.set_location(0, [-2, 0, 2, 1])
    myLight.set_location(1, [ 2, 0, 2, 1])


    myTexture.apply_texture()
    glRotatef(angle, 0, 1, 0)
    glutSolidTeapot(1.0)
    glFlush()

def main():
    # glut 초기화
    glutInit(sys.argv)

    # window 관련 설정
    glutInitDisplayMode(GLUT_SINGLE|GLUT_RGBA|GLUT_DEPTH)
    glutInitWindowSize(300, 300)
    glutInitWindowPosition(200, 200)
    glutCreateWindow(b'Final Example')

    GLinit()

    # callback 등록
    glutDisplayFunc(disp)
    glutReshapeFunc(reshape)
    glutKeyboardFunc(keyboard)
    glutIdleFunc(idle)

    ### Event Loop으로 진입
    glutMainLoop()

main()

```

### Light.py
``` python
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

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
        glLightfv(light, GL_SPOT_DIRECTION, direction)
        glLightfv(light, GL_SPOT_CUTOFF, cut_off)

    def set_location(self, light_number, loc):
        glLightfv(GL_LIGHT0 + light_number, GL_POSITION, loc)

```
