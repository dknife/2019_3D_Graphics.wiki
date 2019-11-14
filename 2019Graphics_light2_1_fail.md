``` python
    # draw something here
    for i in range(-5, 6):
        for j in range(-5, 6):
            glPushMatrix()
            glTranslatef(i, j, 0.0)
            glColor3f(random.random(), random.random(), random.random())
            glutSolidSphere(0.5, 120, 120)
            glPopMatrix()

    glFlush()
```