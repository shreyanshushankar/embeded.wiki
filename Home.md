Welcome to the embeded wiki!
# dc motor
include<LPC17xx.h>

unsigned int LED1=4,LED2=5,MD,i,del1=5000,del2=10000; /* To Toggle the LEDs connected to P2.4& P2.5 */

void EINT0_IRQHandler(void)
{

LPC_SC->EXTINT=0X00000001; /* Clear Interrupt Flag(EXTINT0) */

LPC_GPIO0->FIOPIN ^=(1<<LED1); /* Toggle the LED1 everytime EINTR0 is generated */

MD=0x10000000;

}

void EINT1_IRQHandler(void)

{

LPC_SC->EXTINT=0X00000002; /* Clear Interrupt Flag(EXTINT1) */

LPC_GPIO0->FIOPIN ^=(1<<LED2); /* Toggle the LED2 everytime EINTR1 is generated */

MD=0x20000000;

}

int main()

{

LPC_SC->EXTINT=0X00000003; /* Clear Pending interrupts */

LPC_PINCON->PINSEL4=0X00500000; /* Configure P2_10,P2_11 as EINT0/1 */

LPC_SC->EXTMODE = 0X00000003; /* Configure EINT0/1 as Edge Triggered*/

 LPC_SC->EXTPOLAR = 0X00000003; /* Configure EINT0/1 as Rising Edge */

LPC_GPIO0->FIODIR=0X00000030;

LPC_GPIO0->FIOPIN =0x00000000; /* Configure LED pins(P2.4,P2.5) as OUTPUT */

NVIC_EnableIRQ(EINT0_IRQn); /* Enable the EINT0,EINT1 interrupts */

NVIC_EnableIRQ(EINT1_IRQn);

LPC_GPIO4->FIODIR =0x30000000;// stepper motor port P4.28 to P4.29 as output

 LPC_GPIO2->FIODIR =0x00000100;// stepper motor port P4.28 to P4.29 as output

MD=0x30000000;

while(1)

{

// no op

LPC_GPIO4->FIOPIN = MD; // motor start in aclk dir P4.28=1 and P4.29=0

LPC_GPIO2->FIOSET|= 0x00000100; // switch on motor enable set P2.8=1

}

}

# Led toggle

#include<LPC17xx.h>

unsigned int LED1=4,LED2=5; /* To Toggle the LEDs connected to P2.4& P2.5 */

void EINT0_IRQHandler(void)

{
LPC_SC->EXTINT=0X00000001; /* Clear Interrupt Flag(EXTINT0) */

LPC_GPIO0->FIOPIN ^=(1<<LED1);/* Toggle the LED1 everytime EINTR0 is generated */

}

void EINT1_IRQHandler(void)

{

LPC_SC->EXTINT=0X00000002; /* Clear Interrupt Flag(EXTINT1) */

LPC_GPIO0->FIOPIN ^=(1<<LED2);/* Toggle the LED2 everytime EINTR1 is generated */

}

int main()

{

LPC_SC->EXTINT=0X00000003; /* Clear Pending interrupts */

LPC_PINCON->PINSEL4=0X00500000; /* Configure P2_10,P2_11 as EINT0/1 */

LPC_SC->EXTMODE = 0X00000003; /* Configure EINT0/1 as Edge Triggered*/

 LPC_SC->EXTPOLAR = 0X00000003; /* Configure EINT0/1 as Rising Edge */

LPC_GPIO0->FIODIR=0X00000030;

LPC_GPIO0->FIOPIN =0x00000000; /* Configure LED pins(P2.4,P2.5) as OUTPUT */

NVIC_EnableIRQ(EINT0_IRQn); /* Enable the EINT0,EINT1 interrupts */

NVIC_EnableIRQ(EINT1_IRQn);

while(1)

{

// no op

}

}

# 7-segment

#include <LPC17xx.H> /* NXP LPC17xx definitions */

//digits are created using bit patterns corresponding to the segments

unsigned char data7[] =

{0x88,0xeb,0x4c,0x49,0x2b,0x19,0x18,0xcb,0x8,0x9,0xa,0x38,0x9C,0x68,0x1c,0x1e};

/* Main Program*/

int main (void)

{

unsigned int i,j;

 unsigned int count=0;

LPC_GPIO2->FIODIR = 0x000000FF; /* Seven seg on PORT2 are output */

LPC_GPIO2->FIOPIN = 0x000000FF; /* Display blank */

LPC_GPIO1->FIODIR = 0x3C000000; /* Dig control on PORT1 are output */

LPC_GPIO1->FIOPIN = ~(0x3C000000); /* Display blank */

while(1)

{

++count;

if (count > 0xF) count = 0;

for (i=0; i < 10000; i++) //change to inc/dec speed of count

{

LPC_GPIO2->FIOPIN = data7[count];

LPC_GPIO1->FIOSET = 0x04000000; //digit1 enable

for (j=0;j<500;j++);//change to inc/dec brightness of display

LPC_GPIO1->FIOCLR =0x04000000; // digit1 enable

}

 }

}

# Buzzer

# include <LPC17xx.H>

unsigned int count=0;

int main(void)

{

unsigned int i;

SystemInit();

SystemCoreClockUpdate();

LPC_PINCON->PINSEL7 &= 0xFFF0FFFF; //P3.25 GPIO

LPC_GPIO3->FIODIR |= 0x03000000; //P3.25 output

while(1)

 {

if(!(LPC_GPIO1->FIOPIN & 0x00004000)) // switch connected to P1.14

{

for(i=0;i<10;i++)

{

LPC_GPIO3->FIOSET = 0x03000000; //buzzer on

 for(i=0;i<10000;i++);

}

 }

else

{

 LPC_GPIO3->FIOCLR = 0x03000000; //buzzer off

 for(i=0;i<100000;i++);

}

}

}
