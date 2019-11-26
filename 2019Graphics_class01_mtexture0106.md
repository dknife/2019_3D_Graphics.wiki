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

angle = 0.0
texture = []

def loadImage(fileName):
    img = Image.open(fileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]
    return imgW, imgH, img_data

def prepare_texture(filename):
    w, h, data = loadImage(filename)
    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, w, h, 0, GL_RGB, GL_UNSIGNED_BYTE, data)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)

def myDisplay():
    global angle, texture
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    glRotatef(angle, 1.0, 1.0, 1.0)

    glActiveTexture(GL_TEXTURE2)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glRotatef(angle, 0, 0, 1)
    glScalef(3, 3, 0)

    glutSolidTeapot(1.0)
    angle += 0.1

    glFlush()

    return

def GLInit() :
    global texture

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_TEXTURE_2D)

    texture = glGenTextures(3)

    glActiveTexture(GL_TEXTURE0)
    glEnable(GL_TEXTURE_2D)
    glActiveTexture(GL_TEXTURE1)
    glEnable(GL_TEXTURE_2D)
    glActiveTexture(GL_TEXTURE2)
    glEnable(GL_TEXTURE_2D)

    ### stage 0
    glActiveTexture(GL_TEXTURE0)
    glBindTexture(GL_TEXTURE_2D, texture[0])
    prepare_texture('surface.jpg')
    ### stage 1
    glActiveTexture(GL_TEXTURE1)
    glBindTexture(GL_TEXTURE_2D, texture[1])
    prepare_texture('spheremap.jpg')
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)

    ### stage 2
    glActiveTexture(GL_TEXTURE2)
    glBindTexture(GL_TEXTURE_2D, texture[2])
    prepare_texture('pororo.JPG')
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_EYE_LINEAR)


def main() :
    # opengl glut initialization
    glutInit(sys.argv)

    # window setting
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB | GLUT_DEPTH)
    glutInitWindowSize(600,600)
    glutInitWindowPosition(100, 100)
    glutCreateWindow(b"Texture")

    GLInit()

    glutReshapeFunc(myReshape)
    glutDisplayFunc(myDisplay)
    glutIdleFunc(myDisplay)

    glutMainLoop()


main()
```