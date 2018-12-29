Welcome to the ECA-library-3 wiki!

Sample code 1

  // Routine 2
  // fade in Noepixel red over 5 minutes with increcements of 1 point
  for (int S2 = 0 ; S2 <= 200; S2 += 1 ) {
    pixels.setPixelColor(0, pixels.Color(S2,0,0)); // Fade in Neopixel red
    pixels.show();                                 // Sed data to Neopixel
    delay(1500);                                   // Wait for x seconds
    }

