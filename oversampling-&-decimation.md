(original content [here](https://thecavepearlproject.org/2017/02/27/enhancing-arduinos-adc-resolution-by-dithering-oversampling/) and [here](https://hackaday.com/2015/01/25/when-adding-noise-helps/) )

If you’re curious about [oversampling](https://en.wikipedia.org/wiki/Oversampling), it’s a good read. 

In oversampling, instead of taking the bare minimum number of samples you need you take extra samples and average them together. But as was demonstrated, this only works if you’ve got enough noise in the system already. If you don’t, you can actually make your output more accurate by adding noise on the input. That’s the counterintuitive bit.

At first bounce, the method appeared to be incredibly simple, to get n extra bits of resolution, you need to read the ADC four to the power of n times.  Generally you have to add three extra bits (43= 128 samples) to see approximately an order of magnitude improvement in your real world resolution. With thermistor dividers, you typically get about 0.1°C from the default ADC readings, and 128 samples bumps that to 0.012°C.  Taking (46= 4096) samples would bump that up to ~0.0015°C.

I usually over-sample one power more than needed for my target resolution, so I’d use for four extra bits to be sure of that order of magnitude improvement, which requires the sum of 44= 256 readings:

`
uint32_t extraBits=0;    // use an unsigned integer or the bit shifting goes wonky
for (int k = 0; k< 255; k++) {
extraBits = extraBits +analogRead(AnalogInputPin);
}
`
which is then decimated by [bit shifting](http://playground.arduino.cc/Code/BitMath#bit_shift) right by n positions:

`
Oversampled ADC reading = (extraBits >> 4);
`
This combination lets you infer the sub-LSB information provided there is enough random noise in the signal for the lowest ADC bits to toggle up and down while you gather those readings. But without the noise, all of the original ADC readings are the same, and the oversampling technique [does not work](http://forum.arduino.cc/index.php?topic=91042.0).

A 4.7MΩ/0.1uF RC combination would take the 3.3v 480Hz PWM on D6 and bring it down to  ~3.6mv peak to peak. The little 10nf coupling cap prevents the pins DC voltage from affecting the thermistor reading, and the 2k2 bridge resistor prevents the dither signal from being grounded out when the 10K NTC thermistor resistance gets very low. 
[![](https://github.com/aeonSolutions/OpenScience-Dataverse-API-C-library/blob/main/images/oversampling.png)](http://www.falstad.com/circuit/circuitjs.html?cct=$+1+0.000005+0.2954511527092107+24+5+50%0AO+384+240+464+240+1%0Ag+192+320+192+352+0%0AR+192+128+112+128+0+2+480+3.3+3.3+0.020071286397934786+0.5%0Ac+192+128+192+176+0+1e-8+2.7332661515828303%0Aw+336+240+384+240+0%0Ar+384+240+384+320+0+10000%0Ar+384+240+384+176+0+47000%0AR+384+176+432+176+0+0+40+3.3+0+0+0.5%0Aw+384+320+192+320+0%0Ar+192+176+192+240+0+4700000%0Aw+192+240+240+240+0%0AO+192+240+128+240+1%0Ar+240+240+336+240+0+2200%0Ac+192+240+192+320+0+1e-7+0.5756127453439246%0Ao+2+64+0+4099+10+0.00009765625+0+2+2+3%0Ao+11+64+0+12290+0.5846258036875651+0.0001+1+1%0A)

To figure out how fast your ADC is running:

' System clock / prescalar = ADC clock,  ADC clock /13 = # of ADC reads/second

The core clock speed on 3.3v promini style boards is 8 MHz, providing:

' 8 MHz / 64 = 125 kHz /13 ticks    = 9600 /sec      (256 reads =27.6ms, 1024 =106ms, 4096 =426ms)  (default) 
' 8 MHz / 32 = 250 kHz /13             = 19230 /sec     (256 reads = 13ms,  1024=53ms, 4096=200ms)
' 8 MHz / 16 = 500 kHz /13             = 38000 /sec     (256 reads = 6.7ms, 1024=27ms, 4096=108ms)
' 8 MHz /   8 = 1 MHz /13                 = 76900 /sec     (256 reads = 3.3ms, 1024=13ms, 4096=53ms)
