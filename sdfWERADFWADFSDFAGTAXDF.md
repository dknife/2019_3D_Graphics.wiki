``` python
from PIL import Image
import numpy as np

tex = [0,0]

def loadImage(fileName):
    img = Image.open(fileName)
    img_data = np.array(list(img.getdata()), np.uint8)
    imgW, imgH = img.size[0], img.size[1]

    return imgW, imgH, img_data
```