``` python
def drawStar():
    glBegin(GL_LINE_LOOP)
    for i in range(10):
        angle = i*360/10
        radian = math.radians(angle)
        if i % 2 == 0: # i가 짝수
            r = 0.5
        else:
            r = 1.0
        x = r * math.cos(radian)
        y = r * math.sin(radian)

        glVertex3f(x, y, 0.0)
        print(angle)
    glEnd()
```