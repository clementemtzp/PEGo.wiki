## Compilar en Go
La Estructura de Go es la siguiente
```go
package main
import "fmt"
func main() {
fmt.Println("Hello World")
}
```
El archivo se guarda con la extensión .go
Para compilar y correr un programa desde la terminal es la siguiente:
`go run hola.go`

***
## Tipo de datos
### Números:
Enteros (int)
ejemplo:
```go
package main
import "fmt"
func main() {
fmt.Println("1 + 1 =", 1 + 1)
}
```
Salida `1+1=2`
Flotante (float)
ejemplo
```go
package main
import "fmt"
func main() {
fmt.Println("1.2 + 1.2 =", 1.2 + 1.2)
}
```
Salida `1.2+1.2=2.4`
### Cadenas
ejemplo 
```go
package main
import "fmt"
func main() {
fmt.Println(len("Hola Mundo"))//longitud de cadena
fmt.Println("Hola " + "Mundo")//concatenar cadenas
}
```

## Operadores Aritmeticos
* + =>Suma
* - =>Resta
* * =>Producto
* / =>División
* % =>Modulo
Ejemplo:
```go
package main
import "fmt"
func main() {
fmt.Println("2+5 =",2+5)
fmt.Println("5-2 =",5-2)
fmt.Println("5*2 =",5*2)
fmt.Println("5/2 =",5/2)
fmt.Println("5%2 =",5%2)
}
```
## Variables

