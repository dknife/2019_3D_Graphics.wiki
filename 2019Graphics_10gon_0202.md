``` python
import math
def drawStar(r = 1.0, x = 0.0, y = 0.0):
    glBegin(GL_POLYGON)
    for i in range(10):
        angle = i*360/10
        radian = math.radians(angle)
        if i % 2 == 0: # i가 짝수
            radius = r * 0.5
        else:
            radius = r
        star_x = radius * math.cos(radian) + x
        star_y = radius * math.sin(radian) + y

        glVertex3f(star_x, star_y, 0.0)
        print(angle)
    glEnd()

```