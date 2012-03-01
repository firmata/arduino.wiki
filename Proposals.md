## Shift
To add...

## Stepper
To add...

## Analog Reference.
Set the analogReference value on an I/O board via a client library:

0  START_SYSEX (0xF0)  
1  ANALOG_REFERENCE (0x66)  
2  REFERENCE_TYPE (0: DEFAULT, 1: INTERNAL, 2: INTERNAL1V1, 3: INTERNAL2V56, 4: EXTERNAL)  
3  END_SYSEX (0xF7)

_Note: maybe analogReference is too specific to Arduino / AVR?_