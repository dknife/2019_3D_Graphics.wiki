``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np
import math

texture = []
time_elapsed = 0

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

def drawQuad() :
    global time_elapsed

    time_elapsed += 0.0001

    glActiveTexture(GL_TEXTURE1)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(time_elapsed, 0, 0)
    glActiveTexture(GL_TEXTURE2)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(0, -time_elapsed, 0)
    A = 0.03
    s = A*math.sin(time_elapsed*10)
    c = A*math.cos(time_elapsed*10)

    glBegin(GL_QUADS)
    glMultiTexCoord2fv(GL_TEXTURE0, [0, s])
    glMultiTexCoord2fv(GL_TEXTURE1, [0, 0])
    glMultiTexCoord2fv(GL_TEXTURE2, [0, 0])
    glVertex3fv([-1, 1, 0])
    glMultiTexCoord2fv(GL_TEXTURE0, [0, 1+c])
    glMultiTexCoord2fv(GL_TEXTURE1, [0, 1])
    glMultiTexCoord2fv(GL_TEXTURE2, [0, 1])
    glVertex3fv([-1,-1, 0])
    glMultiTexCoord2fv(GL_TEXTURE0, [1, 1+s*c])
    glMultiTexCoord2fv(GL_TEXTURE1, [1, 1])
    glMultiTexCoord2fv(GL_TEXTURE2, [1, 1])
    glVertex3fv([ 1,-1, 0])
    glMultiTexCoord2fv(GL_TEXTURE0, [1, 0+c])
    glMultiTexCoord2fv(GL_TEXTURE1, [1, 0])
    glMultiTexCoord2fv(GL_TEXTURE2, [1, 0])
    glVertex3fv([ 1, 1, 0])
    glEnd()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)

def myDisplay():

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    drawQuad()

    glFlush()

    return

def GLInit() :
    global texture

    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)

    texture = glGenTextures(3)

    glActiveTexture(GL_TEXTURE0)
    glEnable(GL_TEXTURE_2D)
    glBindTexture(GL_TEXTURE_2D, texture[0])
    prepare_texture('pebbles.jpg')

    glActiveTexture(GL_TEXTURE1)
    glEnable(GL_TEXTURE_2D)
    glBindTexture(GL_TEXTURE_2D, texture[1])
    prepare_texture('water.jpg')

    glActiveTexture(GL_TEXTURE2)
    glEnable(GL_TEXTURE_2D)
    glBindTexture(GL_TEXTURE_2D, texture[2])
    prepare_texture('sharks.jpg')

    glMultiTexCoord2fv(0, [0, 0])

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