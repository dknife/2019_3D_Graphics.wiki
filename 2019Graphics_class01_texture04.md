``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

import random
from PIL import Image
import numpy as np

angle = 0.0
tex = 0

def loadImage(fileName):
    img = Image.open(fileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    return imgW, imgH, img_data

def PrepareTexture() :
    global tex
    imgW, imgH, myImage = loadImage('훔친그림.jpg')

    tex = glGenTextures(1)
    glBindTexture(GL_TEXTURE_2D, tex)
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

    # 2d texture 매핑을 활성화
    glEnable(GL_TEXTURE_2D)

def drawQuad() :
    glBegin(GL_QUADS)
    glTexCoord2fv([0.0, 0.0])
    glVertex3fv([-1, 1, 0])
    glTexCoord2fv([0.0, 2.0])
    glVertex3fv([-1,-1, 0])
    glTexCoord2fv([1.0, 2.0])
    glVertex3fv([ 1,-1, 0])
    glTexCoord2fv([1.0, 0.0])
    glVertex3fv([ 1, 1, 0])
    glEnd()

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
    glBindTexture(GL_TEXTURE_2D, tex)
    glutSolidTeapot(1.0)
    glBindTexture(GL_TEXTURE_2D, 0)
    glutSolidSphere(0.8, 30, 30)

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