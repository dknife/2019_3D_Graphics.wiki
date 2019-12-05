``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

time_elapsed = 0.0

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

def drawQuad(t) :

    glActiveTexture(GL_TEXTURE0)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(-t, -t, 0)
    glScalef(2.0, 2.0, 0.0)
    glActiveTexture(GL_TEXTURE2)
    glMatrixMode(GL_TEXTURE)
    glLoadIdentity()
    glTranslatef(t, t, 0)

    glBegin(GL_QUADS)
    glMultiTexCoord2f(GL_TEXTURE0, 0, 0)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 0)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 0)
    glVertex3fv([-1, 1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 0, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 0, 1)
    glMultiTexCoord2f(GL_TEXTURE2, 0, 1)
    glVertex3fv([-1,-1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 1, 1)
    glMultiTexCoord2f(GL_TEXTURE1, 1, 1)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 1)
    glVertex3fv([ 1,-1, 0])
    glMultiTexCoord2f(GL_TEXTURE0, 1, 0)
    glMultiTexCoord2f(GL_TEXTURE1, 1, 0)
    glMultiTexCoord2f(GL_TEXTURE2, 1, 0)
    glVertex3fv([ 1, 1, 0])
    glEnd()

def myDisplay():
    global time_elapsed

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,3, 0,0,0, 0,1,0)

    drawQuad(time_elapsed)
    time_elapsed += 0.0001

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
    prepare_texture('caustic.jpg')

    glActiveTexture(GL_TEXTURE2)
    glEnable(GL_TEXTURE_2D)
    glBindTexture(GL_TEXTURE_2D, texture[2])
    prepare_texture('caustic.jpg')

    # MultiTexCoord2f 오류를 막기 위해 처음에 한 번 호출하기....
    glMultiTexCoord2f(0, 0, 0)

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