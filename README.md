# ESI---EXP-06

 # INTERFACING LED AND PWM, WITH LPC1768 ARM PROCESSOR. 
 
 
  # AIM:     
     To write an embedded c program to interface LED and PWM with ARM processor          LPC1768 
 
 
  # COMPONENTS REQUIRED: 
  ##  HARDWARE: 
  ARM LPC1768 
  LED 
  ## SOFTWARE: 
  KEIL MICRO VISION 4.0 IDE 
 
 
  # PROCEDURE: 
 
 
 
 
  ⮚        Open the Keil software and select the New uvision project from Project Menu as shown below. 
  ⮚        Browse to your project folder and provide the project name and click on save. 
 
 
  ⮚        Once the project is saved a new pop up “Select Device for Target” opens, Select the controller (NXP: LPC1768) from NXP (founded by philips) and click on OK. 
  ⮚        Select the controller (NXP: LPC1768) and click on OK. 
 
 
  ⮚        As LPC1768 needs the startup code, click on Yes option to include the LPC17xx Startup file. 
 
 
  ⮚        Create a new file by file → new to write the program. 
 
 
  ⮚        Type the code. 
 
 
  ⮚        After typing the code save the file as main.c eg. (abc.c). 
 
 
  ⮚        Right click target and Add the suitable files to source group1 and header for the project. 
 
 
  ⮚        Add the main.c along with system_LPC17xx.c. 
 
 
  ⮚        Build the project and fix the compiler errors/warnings if any. 
 
 
  ⮚        Code is compiled with no errors. The .bin file is still not generated. 
 
 
  ⮚        Right Click on Target Options to select the option for generating .bin file. 
 
 
  ⮚        Set IROM1 start address as 0x2000. Bootloader will be stored from 0x0000-0x2000 so application should start from 0x2000 
  ⮚        Write        the        command        to        generate        the .bin file        from 
  .axf file 
  Command: fromelf --bin projectname.axf --output filename.bin 
  ⮚        in c/c++ → include paths → desktop (00-libfiles). 
  ⮚        .Bin file is generated after a rebuild. 
  ⮚        Check the project folder for the generated .Bin file. ADD FILES: 
 
 
  # ADD FILES: 
  Target1: 
  Source group1: 
  Startuplpc17xx.s, delay.c , gpio.c , pwm.c , sysytemlpc17xx.c, main.c 
  Header: 
   delay.h, gpio.h, pwm.h, stdulils.h 
 
 
  # PIN DIAGRAM : 
 <img width="619" height="369" alt="518749996-1edfbfc1-a3c4-4bbf-acdb-8f8a5115c04b" src="https://github.com/user-attachments/assets/cb640309-3069-4d19-9e04-9cf90099747a" /> 
 
 
 
 
  # CIRCUIT DIAGRAM: 
 
 
   
  <img width="1071" height="542" alt="518750076-755b6c68-0a13-442f-8f5d-cfbd42db7b9c" src="https://github.com/user-attachments/assets/b487df3f-48e5-461f-adfa-ff33230d2424" /> 
  
  # PROGRAM: 
 
 
 #include <lpc17xx.h> 
 #include "pwm.h" 
 #include "delay.h" 
  
 #define CYCLE_TIME 255 
  
 /* start the main program */ 
 int main()  
 { 
     int dutyCycle; 
     SystemInit();             /* Clock and PLL configuration */  
     PWM_Init(CYCLE_TIME);     /* Initialize the PWM module and the Cycle time(Ton+Toff) is set to 255(similar to arduino)*/ 
     PWM_Start(PWM_2|PWM_3|PWM_4|PWM_5); /* Enable PWM output on PWM_1-PWM_4 (P2_0 - P2_3) */ 
  
     while(1) 
     { 
  
         for(dutyCycle=0;dutyCycle<CYCLE_TIME;dutyCycle++) /* Increase the Brightness of the Leds */ 
         { 
             PWM_SetDutyCycle(PWM_2,dutyCycle);  //P2_1 
             PWM_SetDutyCycle(PWM_3,dutyCycle);  //P2_2 
             PWM_SetDutyCycle(PWM_4,dutyCycle);  //P2_3 
             PWM_SetDutyCycle(PWM_5,dutyCycle);  //P2_4 
             DELAY_ms(1000); 
         } 
  
         for(dutyCycle=CYCLE_TIME;dutyCycle>0;dutyCycle--) /* Decrease the Brightness of the Leds */ 
         { 
             PWM_SetDutyCycle(PWM_1,dutyCycle);  //P2_0 
             PWM_SetDutyCycle(PWM_2,dutyCycle);  //P2_1 
             PWM_SetDutyCycle(PWM_3,dutyCycle);  //P2_2 
             PWM_SetDutyCycle(PWM_4,dutyCycle);  //P2_3 
             DELAY_ms(1000 
                          
                          
                          
                         ); 
         } 
     }                               
 } 
 
 
 
 
  # Output: 
 <img width="756" height="519" alt="518750264-9c819841-f1a9-4b84-a5d1-05d63f32610c" src="https://github.com/user-attachments/assets/5ba8ab48-1003-4e3b-af59-5db7c8bb46f6" /> 
 
 # RESULT: 
 
 Thus, the experiment has been completed successfully.
 
