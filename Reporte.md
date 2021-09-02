Contador con velocidad variable
 
Descripción
El  estudiante  implementará  un  sistema  basado  en  microcontrolador.  Dicho  sistema  irá  incrementado  un contador  cada  cierto  tiempo.   Dicho  tiempo  podrá  ser  modificado  por  el  usuario  mediante  el  uso  de  2 push-buttons,  uno  para  aumentar  la  velocidad  y  otro  para  disminuirla.  El  contador  deberá  ser  mostrado en un display de 7 segmentos e indicar mediante 5 leds la velocidad seleccionada.
Objetivo
Familiarizarse con el uso y programación de ‘delays” para generar retrasos en la ejecución de algún sistema.
Material
       Protoboard
       PIC18F4550
       2 push buttom
       Display de 7 segmentos
       Resistencia de 1KΩ
       5 leds

Desarrollo
La primera parte que desarrollamos fue el contador de 9-0, donde nuestro numero esta guardado en la variable TEMP. En cuyo caso que nuestro numero ya sea 0, este se ira a la subrutina TURN_NINE donde tomara el valor de 10; teniendo TEMP un valor diferente a 0 este se restara para que sea decodificado y una vez decodificado ser mandara a nuestro display los números del 9 al 0.

BASE:
			MOVF	TEMP,W			;
			BZ	TURN_NINE 		;
			DECF	TEMP			;
			CALL	DECODE			;

DECODE:
			MOVLW	0x00			;
			SUBWF	TEMP,0			;
			BZ	D_ZERO			;
			MOVLW	0x01			;
			SUBWF	TEMP,0			;
			BZ	D_ONE			;
			MOVLW	0x02			;
			SUBWF	TEMP,0		;
			BZ	D_TWO			;
			MOVLW	0x03			;
			SUBWF	TEMP,0			;
			BZ	D_THREE			;
			MOVLW	0x04			;
			SUBWF	TEMP,0			;
			BZ	D_FOUR			;
			MOVLW	0x05			;
			SUBWF	TEMP,0			;
			BZ	D_FIVE			;
			MOVLW	0x06			;
			SUBWF	TEMP,0			;
			BZ	D_SIX			;
			MOVLW	0x07			;
			SUBWF	TEMP,0			;
			BZ	D_SEVEN			;
			MOVLW	0x08			;
			SUBWF	TEMP,0			;
			BZ	D_EIGHT			;.
			MOVLW	0x09			;
			SUBWF	TEMP,0			;
			BZ	D_NINE			;	
			RETURN;
			
D_ZERO:
			MOVLW	b'01111110'		;//0
			MOVWF	PORTD			;
			RETURN;
D_ONE:
			MOVLW	b'00110000'		;//1
			MOVWF	PORTD			;
			RETURN			;
D_TWO:
			MOVLW	b'01101101'		;//2
			MOVWF	PORTD			;
			RETURN		;
D_THREE:
			MOVLW	b'01111001'		;//3
			MOVWF	PORTD			;
			RETURN			;
D_FOUR:
			MOVLW	b'00110011'		;//4
			MOVWF	PORTD			;
			RETURN			;
D_FIVE:
			MOVLW	b'01011011'		;//5
			MOVWF	PORTD			;
			RETURN;
D_SIX:
			MOVLW	b'01011111'		;//6
			MOVWF	PORTD			;
			RETURN			;
D_SEVEN:
			MOVLW	b'01110000'		;//7
			MOVWF	PORTD			;
			RETURN			;
D_EIGHT:
			MOVLW	b'01111111'		;//8
			MOVWF	PORTD			;
			RETURN;
D_NINE:
			MOVLW	b'01111011'		;//9
			MOVWF	PORTD			;
			RETURN		;
			
TURN_NINE:
			MOVLW	d'10'			;
			MOVWF	TEMP			;
			GOTO	BASE			;

Para los delays usamos una lógica de un ciclo usando la instrucción DECFSZ y llamadas a partes del código con GOTO, el ciclo tiene la lógica n*(3*x)*x, ya que cada instrucción dura un microsegundo, ocupamos que se hagan 1000000 de instrucciones para  que dure un segundo por lo que n tendrá el valor de 6 y x el valor de 236; donde se haría 1002528 instrucciones acercándose al segundo. Para visualizar en que velocidad estamos pusimos 5 leds en el puerto C y mandamos un 1 a su respectivo led.

DELAY_1S:
			MOVLW	b'00100000'
			MOVWF	PORTC			
    			MOVLW	d'6'			;
			MOVWF	TM1			;
			MOVLW	D'236'			;
		T3:	MOVWF	TM2			;
		T2:	MOVWF	TM3			;
		T1:	DECFSZ	TM3			;
			GOTO	T1		        ;
			DECFSZ	TM2			;
			GOTO	T2			;
			DECFSZ	TM1			;
			GOTO	T3			;
			RETURN				;

