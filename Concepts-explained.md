# Deadtime

Bluejay/Blheli_S hardware modulates motor windings voltage using a pwm waveform. When a phase is being switched it is driving a pwm signal to a half bridge arm (Q1 in the image below) and a complementary pwm to the same half bridge leg (Q2 below):

![imagen](https://github.com/bird-sanctuary/bluejay/assets/2889851/3a6a03e9-cd7e-4b20-91fb-5fad78c1f055)

Switching doesn't happen immediately so Q1 and Q2 cannot be driven with pwm and complementary pwm respectively at the same time, otherwise there would be a short moment in time when Q1 and Q2 might be open at the same time letting current go directly between VCC and GND (shoot throught). For this reason BLDC ESCs insert a time between the commutation of Q1 and Q2 called deadtime. Inserting deadtime prevents shoot throught.

Every mosfet model in the market has its own deadtime value. Manufacturers mount always the same mosfet model in their ESCs. For this reason each ESC model in the market has it's own deadtime for the whole ESC part.

# PWM cycle and Deadtime

Bluejay/Blheli_S hardware uses center aligned PWM, so deadtime is inserted at the beginning and the end of the PWM duty. This way Deadtime is substracted to PWM duty. For example, if the necessary deadtime takes 816us and PWM duty takes 4000us this deadtime will reduce effective PWM by about a 20%, what means that until duty is below 20% the effective duty is 0.

![imagen](https://github.com/bird-sanctuary/bluejay/assets/2889851/0f9b1fee-10c2-48f0-a22f-3eadc2708272)

# PWM resolution and Deadtime

Bluejay/Blheli_S takes system clock 49Mhz as PCA (Programmable Counter Array, used to generate PWM signal) clock source. This peripheral has several bit resoultion options to generate PWM waveforms. When choosing 8bit resolution PCA is capable of producing a 96Khz waveform, when choosing 9bit PCA produces a 48khz waveform and when using 10bit it produces a 24khz waveform.

Bluejay/Blheli_S uses 1/49000000 seconds (20,4ns) units to configure deadtime, so deatime values are directly substracted to PWM duty producing an effective PWM duty equals to duty - deadtime.

For this reason the effective resolution is PWM resolution minus deadtime. For example, when using 96khz frequency 8bit resolution is used. If for example we have a 40 deadtime esc the effective resolution is 256 - 40. This is over 15% resolution diluded simply because of deadtime.

This loss of resolution is what causes issues when starting motors in Bluejay using high frequency PWM and ESCs with high deadtimes. PWM deadtime can be corrected, but Bluejay runs in EFM8BB21 8bit MCU, that is not able to do calculations fast enough to implement this correction.
