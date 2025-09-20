from machine import Pin
from time import sleep
button=Pin(2,Pin.IN)
led=Pin(1,Pin.OUT)
while True:
    a=button.value()
    print(a)
    if a==0:
        led.value(1)
    else:
        led.value(0)
