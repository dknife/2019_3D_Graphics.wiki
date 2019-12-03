### Light.py
``` python
# import packages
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
        glLightfv(light, GL_SPOT_CUTOFF, cut_off)
        glLightfv(light, GL_SPOT_DIRECTION, direction)

    def set_location(self, light_number, loc):
        light = GL_LIGHT0 + light_number
        glLightfv(light, GL_POSITION, loc)

```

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

### main.py
``` python
# import packages
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

import Light
import Texture

myLight = Light.Light()
tex1 = Texture.Texture()
tex2 = Texture.Texture()

angle = 0

def keyboard(key, x, y):
    if key is b' ':
        exit(0)

def idle():
    global angle
    angle += 0.1
    glutPostRedisplay()

def reshape(w, h):
    glViewport(0, 0, w, h)
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    gluPerspective(60, w/h, 0.1, 1000)

def disp():
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    global angle
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    glPushMatrix()
    glTranslatef(-1,0,0)
    glRotatef(angle, 1, 1, 1)
    tex1.apply_texture()
    glutSolidTeapot(1.0)
    glPopMatrix()

    glPushMatrix()
    glTranslatef(1, 0, 0)
    glRotatef(angle, 1, 1, 1)
    tex2.apply_texture()
    glutSolidTeapot(1.0)
    glPopMatrix()

    glFlush()

def init():
    glEnable(GL_DEPTH_TEST)
    myLight.enable()
    myLight.turn_on(0)
    myLight.turn_on(1)
    myLight.turn_on(2)
    myLight.set_color(0,[1,0,0,1])
    myLight.set_color(1,[0,1,0,1])
    myLight.set_color(2,[0,0,1,1])
    myLight.set_location(0, [-2, 0, 1, 1])
    myLight.set_location(1, [ 0, 0, 2, 1])
    myLight.set_location(2, [ 2, 0, 1, 1])

    tex1.create_texture('sky.jpg', 'camouflage.jpg')
    tex1.set_auto_coord(0, GL_SPHERE_MAP)
    tex1.set_auto_coord(1, GL_OBJECT_LINEAR)
    tex2.create_texture('sky.jpg', 'camouflage.jpg')
    tex2.set_auto_coord(0, GL_OBJECT_LINEAR)
    tex2.set_auto_coord(1, GL_SPHERE_MAP)



def main():
    # Window 설정
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowPosition(200, 200)
    glutInitWindowSize(300, 200)
    glutCreateWindow(b'Final Window')

    init()

    # Callback 설정
    # display, idle, reshape, keyboard
    glutDisplayFunc(disp)
    glutReshapeFunc(reshape)
    glutIdleFunc(idle)
    glutKeyboardFunc(keyboard)

    # MainLoop 진입
    glutMainLoop()

main()
```