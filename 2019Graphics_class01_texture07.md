``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

from PIL import Image
import numpy as np

###################### texture handle 준비
texture = []
angle = 0.0

def loadImage(file_name):
    img = Image.open(file_name)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]
    return imgW, imgH, img_data

def prepare_texture() :
    global textures

    #################### texture 핸들 2개를 생성
    textures = glGenTextures(2)

    # texture mapping 활성화
    glEnable(GL_TEXTURE_2D)

    # textures[0] 핸들에 대한 텍스처 설정
    # texture image 준비
    glBindTexture(GL_TEXTURE_2D, textures[0])
    imgW, imgH, my_image = loadImage('ararat.jpg')

    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0,
                 GL_RGB, GL_UNSIGNED_BYTE,
                 my_image)
    # texture 파라미터 설정
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)

    # texture[1] 설정
    # texture image 준비
    glBindTexture(GL_TEXTURE_2D, textures[1])
    imgW, imgH, my_image = loadImage('spheremap.jpg')

    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, imgW, imgH, 0,
                 GL_RGB, GL_UNSIGNED_BYTE,
                 my_image)
    # texture 파라미터 설정
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR)
    glTexParameterf(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR)

def drawQuad() :
    glBegin(GL_QUADS)
    glTexCoord2fv([0,0])
    glVertex3fv([-1, 1, 0])
    glTexCoord2fv([0,1])
    glVertex3fv([-1,-1, 0])
    glTexCoord2fv([1,1])
    glVertex3fv([ 1,-1, 0])
    glTexCoord2fv([1,0])
    glVertex3fv([ 1, 1, 0])
    glEnd()

def myReshape(w, h) :
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()
    aspRatio = w / h
    gluPerspective(60, aspRatio, 0.1, 10)
    glViewport(0, 0, w, h)

def myDisplay():
    global textures, angle

    angle += 0.1

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0,0,4, 0,0,0, 0,1,0)

    ##################### 원하는 텍스쳐 바인드
    glBindTexture(GL_TEXTURE_2D, textures[0])
    glPushMatrix()
    glTranslatef(-1,0,0)
    glRotatef(angle, 1,1,1)
    glDisable(GL_TEXTURE_GEN_S)
    glDisable(GL_TEXTURE_GEN_T)
    drawQuad()
    glPopMatrix()

    ##################### 원하는 텍스쳐 바인드
    glBindTexture(GL_TEXTURE_2D, textures[1])
    glPushMatrix()
    glTranslatef(1, 0, 0)
    glRotatef(angle, 1, 1, 1)
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    glutSolidTeapot(0.8)
    #glutSolidSphere(1.0, 30, 30)
    glPopMatrix()


    glFlush()

    return

def GLInit() :
    # clear color setting
    glClearColor(0, 0, 0, 1)
    glEnable(GL_DEPTH_TEST)
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    prepare_texture()
    # 텍스처 좌표의 자동 생성을 활성화
    glEnable(GL_TEXTURE_GEN_S)
    glEnable(GL_TEXTURE_GEN_T)
    # 텍스처 좌표 생성 방법 설정
    glTexGenf(GL_S, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)
    glTexGenf(GL_T, GL_TEXTURE_GEN_MODE, GL_SPHERE_MAP)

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