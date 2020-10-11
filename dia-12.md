
Después de ver como porteaba mi información necesito al menos 3 tipos de variables según la definición de decaf. Int char y boolean. De los cuales dos existen. Int en ASM ARM existe como .word y Char es .asciz pero bool no existe asi que en la cabecera de todos los programas corre mis constantes de verdadero y falso basado en ARM.


    /* Constantes    */
    @ The are no TRUE or FALSE constants in ARM Assembly
    .equ FALSE,  0      @ or other value
    .equ TRUE,   1      @ or other value

    mov r0,#0
    //mov r0,#1   @uncomment pour other test
    cmp r0,#TRUE
    bne 1f
