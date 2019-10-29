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

```