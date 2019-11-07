``` python
# OpenGL을 사용할 수 있도록 모듈을 import 한다
from OpenGL.GLUT import *
from OpenGL.GL import *
from OpenGL.GLU import *
import math

mat_diff = [1.0, 1.0, 0.0]
mat_spec = [0.0, 1.0, 0.0]
mat_ambient = [0.0, 0.0, 0.0]
mat_shin = 128.

lit_diff = [1.0, 1.0, 1.0]
lit_spec = [1.0, 1.0, 1.0]
lit_ambient = [1.0, 1.0, 1.0]
## 집중광원을 위한 특성
lit_cutoff = 30.0
lit_dir = [0.0, 0.0, -1.0]

lit_position0 = [-2.0, 2.0, 4.0, 1.0]
lit_position1 = [-2.0, 2.0, 4.0, 1.0]

def material_set() :
    glMaterialfv(GL_FRONT, GL_DIFFUSE, mat_diff)
    glMaterialfv(GL_FRONT, GL_SPECULAR, mat_spec)
    glMaterialf(GL_FRONT, GL_SHININESS, mat_shin)
    glMaterialfv(GL_FRONT, GL_AMBIENT, mat_ambient)

def light_set():
    glLightfv(GL_LIGHT0, GL_DIFFUSE, [1.0, 0.0, 0.0])
    glLightfv(GL_LIGHT0, GL_SPECULAR, lit_spec)
    glLightfv(GL_LIGHT0, GL_AMBIENT, lit_ambient)
    glLightfv(GL_LIGHT0, GL_SPOT_DIRECTION, lit_dir)
    glLightf(GL_LIGHT0, GL_SPOT_CUTOFF, lit_cutoff)
    glLightfv(GL_LIGHT1, GL_DIFFUSE, [0.0, 1.0, 0.0])
    glLightfv(GL_LIGHT1, GL_SPECULAR, lit_spec)
    glLightfv(GL_LIGHT1, GL_AMBIENT, lit_ambient)
    glLightfv(GL_LIGHT1, GL_SPOT_DIRECTION, lit_dir)
    glLightf(GL_LIGHT1, GL_SPOT_CUTOFF, lit_cutoff)

def light_position():
    glLightfv(GL_LIGHT0, GL_POSITION, lit_position0)
    glLightfv(GL_LIGHT1, GL_POSITION, lit_position1)

def cameraLensSet():
    # camera lens 설정
    glMatrixMode(GL_PROJECTION)
    glLoadIdentity()  # 기본 렌즈 설정
    gluPerspective(60, 1.0, 0.1, 100)  # y 시야각, 종횡비, 가까운 면, 먼 면

angle = 0.0

def draw_light() :
    glDisable(GL_LIGHTING)
    glPointSize(10)
    glBegin(GL_POINTS)
    glVertex3fv(lit_position0[0:3])
    glVertex3fv(lit_position1[0:3])
    glEnd()
    glEnable(GL_LIGHTING)

def disp():
    global angle

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()
    gluLookAt(0, 0, 10.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)

    angle += 0.01
    lit_position0[0] = math.sin(angle)*2.
    lit_position0[1] = math.cos(angle)*2.
    lit_position1[0] = math.cos(angle) * 2.
    lit_position1[1] = math.sin(angle) * 2.
    light_position()

    # draw something here
    for x in range(-5, 6):
        for y in range(-5, 6):
            glPushMatrix()
            glTranslatef(x, y, 0)
            glutSolidSphere(0.5, 130, 130)
            glPopMatrix()

    draw_light()


    glFlush()

def GLinit():
    glLineWidth(2)
    glClearColor(0.0, 0.0, 0.0, 1.0) # RGBA
    glEnable(GL_DEPTH_TEST) # z-buffer를 이용한 depth test를 수행하도록 "enable"
    glEnable(GL_LIGHTING)
    glEnable(GL_LIGHT0)
    glEnable(GL_LIGHT1)

    material_set()
    light_set()

def main():
    ## 윈도 초기화
    glutInit(sys.argv)
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGBA | GLUT_DEPTH) # depth 버퍼 추가하도록 지정
    glutInitWindowPosition(0, 0)
    glutInitWindowSize(400, 400)
    ## 윈도 생성
    glutCreateWindow(b"My OpenGL Window")

    GLinit()

    ## 콜백 함수 등록
    glutDisplayFunc(disp)
    glutIdleFunc(disp)

    ## 메인 루프 진입
    glutMainLoop()

main()
```