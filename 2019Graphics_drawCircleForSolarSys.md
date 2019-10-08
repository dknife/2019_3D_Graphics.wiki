``` python

def drawCircle(radius): 
    twopi = 3.141592 * 2.0
    step = twopi / 100
    glColor3f(1.0, 1.0, 1.0)    
    glBegin(GL_LINE_LOOP)
    for i in range(0, 100):
        theta = step*i
        x, z = radius*math.cos(theta), radius*math.sin(theta)
        glVertex3f(x, 0.0, z)
    glEnd()
```