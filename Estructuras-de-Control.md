## Ciclo For
Este ciclo es uno de los mas usados para repetir una secuencia de instrucciones, sobre todo cuando se conoce la cantidad exacta de veces que se quiere que se ejecute una instrucción simple o compuesta.
Su forma general es la siguiente:

`for inicialización; condición; incremento`
`{ `
    `instrucción(es) del cuerpo; `
    `condiciones para terminación del ciclo;`
`}`

## If - else
Este ejecuta una acción (o grupo de acciones) si la expresión es cierta y otra acción (o grupo) si es falsa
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