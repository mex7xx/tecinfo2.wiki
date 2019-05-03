How to configure timer
https://github.com/esp8266/Arduino/issues/4579

timer Bib
https://github.com/esp8266/Arduino/blob/master/cores/esp8266/Arduino.h

example
https://circuits4you.com/2018/01/02/esp8266-timer-ticker-example/

- **TIM_DIV1 = 0**   : 80MHz (80 ticks/us - 104857.588 us max)
- **TIM_DIV16 = 1**  : 5MHz (5 ticks/us - 1677721.4 us max)
- **TIM_DIV256 = 3** : 312.5Khz (1 tick = 3.2us - 26843542.4 us max)

- #define TIM_SINGLE	0 //on interrupt routine you need to write a new value to start the timer again
- #define TIM_LOOP	1 //on interrupt the counter will start with the same value again