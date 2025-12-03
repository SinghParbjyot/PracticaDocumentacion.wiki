# Proyecto PHP: Calculadora Racional

Este módulo consiste en el desarrollo de la clase `CalculadoraRacional.php`. [cite_start]El objetivo es manejar operaciones matemáticas complejas con números fraccionarios, aplicando los estándares de documentación de **PHPDocumentor**[cite: 2, 3].

## Funcionalidades de la Clase
La clase `Racional` permite realizar las siguientes operaciones aritméticas:
* **Suma** y Resta de fracciones.
* **Multiplicación** y División.
* Simplificación automática de resultados.

## Estructura del Código Documentado
Para cumplir con los estándares, hemos utilizado *DocBlocks* en cada método. A continuación se muestra un ejemplo real del código fuente:

```php
/**
 * Realiza la suma de dos números racionales.
 *
 * @param Racional $otro El número racional a sumar.
 * @return Racional Devuelve un nuevo objeto con el resultado simplificado.
 */
public function sumar(Racional $otro) {
    // Lógica de la suma
}
