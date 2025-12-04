Proyecto JS: Calculadora Estándar
Este módulo consiste en el desarrollo de la clase Calculadora.js. El objetivo es manejar operaciones matemáticas en el lado del cliente (o servidor con Node.js), aplicando los estándares de documentación de JSDoc.

Funcionalidades de la Clase
La clase Calculadora permite realizar las siguientes gestiones:

Cálculo aritmético básico (suma, resta, multiplicación, división).

Gestión de memoria para almacenar el último resultado.

Validación de tipos de datos en los parámetros.

Estructura del Código Documentado
Para cumplir con los estándares, hemos utilizado bloques de comentarios JSDoc en cada método. A continuación se muestra un ejemplo real del código fuente:

JavaScript

/**
 * Realiza la división de dos números.
 *
 * @param {number} a - El dividendo.
 * @param {number} b - El divisor.
 * @returns {number} El resultado de la división.
 * @throws {Error} Si el divisor es igual a 0.
 */
dividir(a, b) {
    if (b === 0) throw new Error("División por cero");
    return a / b;
}