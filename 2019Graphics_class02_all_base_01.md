``` python

## Graphics Window를 생성하자

# OpenGL 관련 모듈 임포트
from OpenGL.GL import *
from OpenGL.GLU import *
from OpenGL.GLUT import *

angle = 0.0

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
    glClear(GL_COLOR_BUFFER_BIT)
    # 관찰 위치 변경 - Modelview Matrix의 수정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(2, 2, 2, 0, 0, 0, 0, 1, 0)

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

    # callback 등록
    glutDisplayFunc(disp)
    glutReshapeFunc(reshape)
    glutKeyboardFunc(keyboard)
    glutIdleFunc(idle)

    ### Event Loop으로 진입
    glutMainLoop()

main()



```