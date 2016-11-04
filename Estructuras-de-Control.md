## Ciclo For
Go tiene sólo un operando para definir los bucles, los bucles for.

El bucle for básico es muy parecido al que se utiliza en C o Java, salvo que los ( ) desaparecen (ni siquiera son opcionales) y las llaves { } son obligatorias.

`for inicialización; condición; incremento`
`{ `
    `instrucción(es) del cuerpo; `
    `condiciones para terminación del ciclo;`
`}`

## If - else
La instrucción if es similar a la sentencia en C o Java, salvo que los paréntesis ( ) desaparecen (ni siquiera son opcionales) y las llaves { } son obligatorias.

Las variables declaradas dentro de la instrucción de inicialización de un if son también visibles dentro de los bloques else.
`if condición {`
   `// Ejecutar estas instrucciones si la condición genera verdadero`
 `}`
`else {`
 `// Ejecutar estas instrucciones si la condición genera falso`
`}`
## Switch
Evalúa una expresión que pueda tomar n valores (enteros, caracteres y lógicos pero nunca reales) y ejecuta una acción o grupo de acciones diferente en función del valor tomado por la expresión selectora.

Las expresiones switch-case se utilizan normalmente para sustituir una gran cantidad de expresiones if-else, los valores que pueden usarse son enteros o caracteres, nunca valores en punto flotante.

[Ver Ejemplo](https://github.com/clementemtzp/PEGo/blob/master/econtrol/switch.go)