# **파이썬 LED 테스트 While을 통헤서 반복**
# **할짓없는 중딩의 잡글 잡글**
[GPIO]   23LED/24LED

________________________________________________________[소스 해석]

led =0 
선언문.

while led <20
20번을 계속 반복한다.


led = led + 1
출력에서의 1을 계속 추가하며 20이 되면 꺼진다.

GPIO.setup(23,GPIO.OUT)

GPIO.setup(24,GPIO.OUT)

GPIO의 번호를 설정한다.



GPIO.output(23,GPIO.HIGH)

GPIO.output(24,GPIO.LOW)
time.sleep(0.5)  

LED를 껏다키는 소스 HIGH는 ON LOW는 OFF같은 설정.

time.sleep(0.5)는 0.5초마다 껏다 켯다.


________________________________________________________ [Phython 소스코드]

`import time
import RPi.GPIO as GPIO

from colorama import init
init()



GPIO.setmode(GPIO.BCM) 

GPIO.setup(23,GPIO.OUT)
GPIO.setup(24,GPIO.OUT)

led=0
while led < 20:
    led = led + 1

    from colorama import Fore, Back, Style
    
    print (Fore.CYAN + "[SYS]LED Python Running...[%d  ]" % led)

    GPIO.output(23,GPIO.HIGH)
    GPIO.output(24,GPIO.LOW)
    time.sleep(0.5)  

    GPIO.output(24,GPIO.HIGH)
    GPIO.output(23,GPIO.LOW)
    time.sleep(0.5) `
________________________________________________________


