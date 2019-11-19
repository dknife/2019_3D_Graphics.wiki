``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
from PIL import Image
import numpy as np

angle = 0.0

def loadImage(fileName):
    img = Image.open(fileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    return imgW, imgH, img_data

def loadTexture(fname):
    imgW, imgH, myImage = loadImage(fname)

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 imgW, imgH, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_T, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MIN_FILTER, GL_LINEAR)

def PrepareTexture() :
    global tex
    tex = glGenTextures(2)

    glBindTexture(GL_TEXTURE_2D, tex[0])
    loadTexture('china.jpg')

    glBindTexture(GL_TEXTURE_2D, tex[1])
    loadTexture('mountains_sphere.jpg')

    # 2d texture 매핑을 활성화
    glEnable(GL_TEXTURE_2D)

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)

def myDisplay():
    global angle, tex

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    angle += 0.1
    glRotatef(angle, 0, 1, 1)
    #drawQuad()
    glTranslatef(-0.75, 0.0, 0.0)
    glBindTexture(GL_TEXTURE_2D, tex[0])
    glutSolidTeapot(0.5)
    glTranslatef(1.5, 0.0, 0.0)
    glBindTexture(GL_TEXTURE_2D, tex[1])
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    #glutSolidTeapot(0.5)
    glutSolidSphere(1.0, 30, 30)
    glDisable(GL_TEXTURE_GEN_S)
    glDisable(GL_TEXTURE_GEN_T)

    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    PrepareTexture()
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)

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