Welcome to the city-science-bike-swarm wiki!

To-do. Add pulsing to LED's. Here is a simple sinusoidal modulation loop...


```
float wavelength = 5000.0;

void loop()
{
 float x = millis() / wavelength;
 int value = 128.0 + 128 * sin (x * 2.0 * PI);
 analogWrite(ledPin,value);
}
```