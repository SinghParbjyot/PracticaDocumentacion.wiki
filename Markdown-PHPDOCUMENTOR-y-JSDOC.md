# 📘 Documentación del Proyecto – PHPDocumentor & JSDoc

## 📝 Introducción

Este proyecto forma parte de la práctica del módulo **Despliegue de Aplicaciones Web (DAW)**. Su objetivo principal es la implementación de flujos de documentación profesional automática, garantizando la mantenibilidad y comprensión del código mediante estándares de la industria.

El proyecto integra las siguientes tecnologías de documentación:

* **PHPDocumentor:** Para la estandarización de comentarios en el backend (PHP).
* **JSDoc:** Para la generación de manuales técnicos en el frontend (JavaScript).
* **GitHub Wiki:** Para la presentación centralizada y estructurada del proyecto.

---

## 🧱 Estructura del Repositorio

A continuación se detalla la arquitectura de carpetas del repositorio, dividida por módulos tecnológicos:

```text
/ (Raíz del Proyecto)
 │
 ├── CalculadoraRacional/      → 🐘 Módulo Backend (PHP)
 │    ├── .phpdoc/             → ⚙️ Caché y configuración interna
 │    ├── docs/                → 📂 Documentación HTML generada (PHPDocumentor)
 │    ├── vendor/              → 📦 Dependencias (Composer)
 │    ├── index.php            → 🚀 Punto de entrada / Script de prueba
 │    └── Racional.php         → 🧠 Clase Principal (Lógica de Negocio)
 │
 └── CalculadoraJS/            → 🟨 Módulo Frontend (JavaScript)
      ├── docs-js/             → 📂 Documentación HTML generada (JSDoc)
      └── Calculadora.js       → 🧠 Librería de Funciones Matemáticas
Nota: Las carpetas docs y docs-js contienen los sitios web estáticos generados automáticamente, listos para su despliegue o consulta local.📚 Tecnologías UtilizadasHerramientaTipoUso en el ProyectoPHP 8LenguajeLógica de backend (Clase Racional.php)PHPDocumentorGeneradorCreación del sitio estático en /docsJavaScript (ES6)LenguajeLógica de frontend (Calculadora.js)JSDocGeneradorCreación del manual técnico en /docs-jsDockerInfraestructuraEjecución de herramientas sin instalación localMarkdownFormatoRedacción y maquetación de esta Wiki🧩 Ejemplos de Código Fuente🐘 1. Backend: PHP con DocBlocksEl archivo Racional.php utiliza anotaciones estándar (DocBlocks) para definir tipos estrictos y retornos de objetos.PHP/**
 * Clase que representa un número Racional.
 * Maneja operaciones de fracciones simplificadas.
 *
 * @package    CalculadoraRacional
 * @author     Tu Nombre
 */
class Racional {

    /**
     * @var int $numerador Parte superior de la fracción.
     */
    private $numerador;

    /**
     * Realiza la suma de dos números racionales.
     *
     * @param Racional $otro El número racional a sumar.
     * @return Racional Un nuevo objeto con el resultado.
     */
    public function sumar(Racional $otro) {
        // Lógica de suma...
        return new Racional($nuevoNum, $nuevoDen);
    }
}
🟨 2. Frontend: JavaScript con JSDocEl módulo Calculadora.js implementa el estándar JSDoc para describir parámetros, retornos y excepciones.JavaScript/**
 * Realiza la división de dos números controlando errores matemáticos.
 *
 * @param {number} a - El dividendo.
 * @param {number} b - El divisor.
 * @returns {number} El resultado de la división.
 * @throws {Error} Si el divisor es igual a 0.
 */
function dividir(a, b) {
    if (b === 0) {
        throw new Error("División por cero");
    }
    return a / b;
}
⚙️ Guía de Comandos de GeneraciónPara garantizar la portabilidad y limpieza del entorno de desarrollo, todas las tareas de documentación se ejecutan mediante contenedores Docker.🐘 Generación para PHPDocumentorBashdocker run --rm -v "$(pwd):/data" "phpdoc/phpdoc:3" -d . -t docs
📘 Generación para JSDocBashdocker run --rm -v "$(pwd):/data" node:alpine /bin/sh -c "npm install -g jsdoc && jsdoc /data/CalculadoraJS/Calculadora.js -d /data/CalculadoraJS/docs-js"
🖼️ Capturas de DocumentaciónA continuación se muestra el resultado visual de los sitios web generados automáticamente.Vista PHPDocumentor (Backend)Vista JSDoc (Frontend)🚀 Resumen de Flujo de Trabajo (Git)El ciclo de vida para actualizar la documentación es el siguiente:Modificar el código fuente y sus comentarios.Ejecutar los comandos Docker de generación.Verificar el HTML resultante.Desplegar cambios al repositorio:Bashgit add .
git commit -m "Actualizando documentación automática y Wiki"
git push origin main
🔗 Enlaces de Referencia🐘 Sitio Oficial de PHPDocumentor📘 Guía de uso de JSDoc