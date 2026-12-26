# Relay Test

Wiring test for a relay module: switches the relay on and off every two seconds
through PD5, with the usual transistor and flyback diode on the driver side.

## Hardware

- Relay control: PD5.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `Main.c` — pin setup and the toggle loop.
- `MDIO/` — the DIO driver used by every project in this series
  (`MDIO_Interface.h`, `MDIO_Config.h`, `MDIO_Private.h`, `MDIO_Program.c`, plus
  `BIT_MATH.h` and `STD_Types.h`).
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf Main.c MDIO/MDIO_Program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
