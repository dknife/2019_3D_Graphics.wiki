``` python
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *

def PrepareTexture() :
    myImage = [
        [255, 0, 0, 255, 255, 0, 0, 255, 0, 0, 0, 255],
        [255, 0, 0, 255, 255, 0, 0, 255, 0, 0, 0, 255],
        [255, 0, 0, 255, 255, 0, 0, 255, 0, 0, 0, 255],
        [255, 0, 0, 255, 255, 0, 0, 255, 0, 0, 0, 255]
    ]
    imgW = 4
    imgH = 4

    # texture image 생성
    glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB,
                 imgW, imgH, 0, GL_RGB,
                 GL_UNSIGNED_BYTE, myImage)

    # texture 매핑 옵션 설정
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_S, GL_CLAMP)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_WRAP_T, GL_CLAMP)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MAG_FILTER, GL_NEAREST)
    glTexParameterf(GL_TEXTURE_2D,
                    GL_TEXTURE_MIN_FILTER, GL_NEAREST)
    # 2d texture 매핑을 활성화
    glEnable(GL_TEXTURE_2D)
```