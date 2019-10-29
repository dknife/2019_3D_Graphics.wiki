``` python
def drawLight(light_pos, light_color):
    glDisable(GL_LIGHTING)
    glPointSize(10)
    glColor4fv(light_color)
    glBegin(GL_POINTS)
    glVertex3f(light_pos[0], light_pos[1], light_pos[2])
    glEnd()
    glEnable(GL_LIGHTING)
```


``` python
def disp():
    global angle, light_position, light_diffuse

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT) # z-buffer를 쓰려면 여기서 지우기도 포함

    cameraLensSet()

    # camera 위치 설정
    glMatrixMode(GL_MODELVIEW)
    glLoadIdentity()

    gluLookAt(0.0, 0.0, 20.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0)
    angle += 0.001
    cx = math.cos(angle)
    sy = math.sin(angle)
    light_position[0] = cx
    light_position[1] = sy
    LightPositioning()

    drawLight(light_position, light_diffuse)
    # draw something here
    for i in range(-5, 6):
        for j in range(-5, 6):
            glPushMatrix()
            glTranslatef(i, j, 0.0)
            glutSolidSphere(0.5, 20, 20)
            glPopMatrix()

    glFlush()
```