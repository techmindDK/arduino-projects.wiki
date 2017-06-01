Welcome to the arduino-projects wiki!

/*
  This is a offgrid solar power waist dumpload controller, used to heat up electric water heater
    
  This Hack is open source, feel free to share and use unlimited. Be aware the code is protected by GPLV3.
  
  Project home: http://techmind.dk/
  Disclaimer: http://techmind.dk/disclaimer/
  Author: Michael Pedersen
  Start date: 31-05-2017
  Version: dumpLoadvvbStandaloneArduino 0.8beta  
 */

/*
 * Ports:
 *    Analog in, Volt battery bank
 *    Digital in,  from bms-incon pcb, Cell Vlow/Vhigh LED, LOW when one cell outside limit's
 *    *    
 *    Digital out, Turn on relay to 230 volt dumpload to electric heater in hot water tank
 *    Digital out, turn on 230 volt inverter and enable the 'offgrid transfer line'
 *    
 *    
 * extra: 
 *    Digital in, force/manual dump to load switch placed on icmain box
 *    Digital in, or analog in, (LDR in for mppt blink led detect)
 */
