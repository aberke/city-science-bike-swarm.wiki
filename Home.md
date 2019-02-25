Welcome to the city-science-bike-swarm wiki!

To-do. Add pulsing to LED's. Here is a simple sinusoidal modulation loop...


```
float wavelength = 5000.0;       #adjust this to change duration of pulse
float waveheight = 128.0;        #assuming 8 bit channel 

void loop()
{
 float x = millis() / wavelength;
 int value = waveheight + waveheight * sin (x * 2.0 * PI);
 >> Write value to LED pin here <<
}
```