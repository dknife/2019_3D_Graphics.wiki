``` python
def disp():
    glClear(GL_COLOR_BUFFER_BIT)
    ## 두 개의 행렬 모드 사용
    glMatrixMode(GL_PROJECTION) ##### Matrix P
    glLoadIdentity()
    glOrtho(-2, 2, -2, 2, -1, 1)

    glMatrixMode(GL_MODELVIEW)  ##### Matrix M
    glLoadIdentity()
    glRotatef(45, 0.0, 0.0, 1.0)

    random.seed(123)
    for i in range(1500):
        r = 0.02*random.random()
        x = 2.0*random.random() - 1.0
        y = 2.0*random.random() - 1.0
        drawStar(r, x, y)      ##### Coordinates X

    #### 관측되는 좌표 C = P * M * X

    glFlush()
```