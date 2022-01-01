## Libraries
The script makes use of the following external libraries (All available from the Arduino library manager):

- Keyboard
- SPI
- SD
- Wire
- ACROBOTIC_SSD1306

All work out of the box, with the exception of the `ACROBOTIC_SSD1306` which needs to be changed for use with this specific OLED.

## ACROBOTIC_SSD1306

The `ACROBOTIC_SSD1306` library needs a few modifications to get it working with this particular OLED module. 

#### ACROBOTIC_SSD1306.h
The header file will need to have the `SSD1306_Max_Y` variable set to `SSD1306_Max_Y = 31`. This ensures we have the right width.

```
#if defined SSD1306_128_64
    #define SSD1306_Max_X                 127
    #define SSD1306_Max_Y                 31
#endif
```

#### ACROBOTIC_SSD1306.cpp 

##### `init()` Method changes
Add `sendCommand(SSD1306_Max_Y);` to line 32 // This will ensure we apply the width we just set in the header.
Remove `sendCommand(0x3F);` from init()
```
void ACROBOTIC_SSD1306::init(void)
{
  sendCommand(0xAE);            //display off
  sendCommand(0xA6);            //Set Normal Display (default)
  sendCommand(0xAE);            //DISPLAYOFF
  sendCommand(0xD5);            //SETDISPLAYCLOCKDIV
  sendCommand(0x80);            // the suggested ratio 0x80
  sendCommand(0xA8);            //SSD1306_SETMULTIPLEX
  sendCommand(SSD1306_Max_Y);   //Set y width
  sendCommand(0xD3);            //SETDISPLAYOFFSET
  sendCommand(0x0);             //no offset
  sendCommand(0x40|0x0);        //SETSTARTLINE
  sendCommand(0x8D);            //CHARGEPUMP
  sendCommand(0x14);
  sendCommand(0x20);            //MEMORYMODE
  sendCommand(0x00);            //0x0 act like ks0108
  sendCommand(0xA1);            //SEGREMAP   Mirror screen horizontally (A0)
  sendCommand(0xC8);            //COMSCANDEC Rotate screen vertically (C0)
  sendCommand(0xDA);            //0xDA
  sendCommand(0x12);            //COMSCANDEC
  sendCommand(0x81);            //SETCONTRAST
  sendCommand(0xCF);            //
  sendCommand(0xd9);            //SETPRECHARGE 
  sendCommand(0xF1); 
  sendCommand(0xDB);            //SETVCOMDETECT                
  sendCommand(0x40);
  sendCommand(0xA4);            //DISPLAYALLON_RESUME        
  sendCommand(0xA6);            //NORMALDISPLAY             
  clearDisplay();
  sendCommand(0x2E);            //Stop scroll
  sendCommand(0x20);            //Set Memory Addressing Mode
  sendCommand(0x00);            //Set Memory Addressing Mode ab Horizontal addressing mode
  setFont(font8x8);
}
```

##### `clearDisplay()` Method changes
Adjust the inner loop from `i=16` -> `i=26`. This will clear the while screen. If not changed it will leave pixels lit even when cleared.

```
void ACROBOTIC_SSD1306::clearDisplay()
{
  unsigned char i,j;
  sendCommand(SSD1306_Display_Off_Cmd);     //display off
  for(j=0;j<8;j++)
  {    
    setTextXY(j,0);    
    {
      for(i=0;i<26;i++)  //clear all columns
      {
        putChar(' ');    
      }
    }
  }
  sendCommand(SSD1306_Display_On_Cmd);     //display on
  setTextXY(0,0);    
}
```