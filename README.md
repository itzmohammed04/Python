from turtle import *
from colorsys import *

bgcolor('black')
pensize(3)
tracer(10)
h = 0.5
s = 1

for j in range(70):
    radius = (100+j)*1.5
    penup()
    goto(0,0)
    pendown()
    for i in range(10):
        color(hsv_to_rgb(h,s,
    1))
        h+=0.0009
        s=0.4+0.4*(i%2)
        for _ in range(5):
            forward(radius)
            right(144)
        right(18)
done()
