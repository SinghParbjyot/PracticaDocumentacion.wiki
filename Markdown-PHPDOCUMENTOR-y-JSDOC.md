# 📘 Documentación del Proyecto – PHPDocumentor & JSDoc

## 📝 Introducción

Este proyecto forma parte de la práctica del módulo **Despliegue de Aplicaciones Web (DAW)**. Su objetivo principal es la implementación de flujos de documentación profesional automática utilizando:

1.  **PHPDocumentor**: Para la documentación del backend (Clase `Racional`).
2.  **JSDoc**: Para la documentación del frontend (Calculadora JS).
3.  **GitHub Wiki**: Para la presentación estructurada del proyecto.

---

## 🧱 Estructura del Repositorio

A continuación se detalla la organización de los archivos, basada en la estructura actual del proyecto:

```text
CalculadoraRacional/
 ├── .phpdoc/          → ⚙️ Configuración y caché
 ├── docs/             → 📂 Documentación HTML generada (PHP)
 ├── vendor/           → 📦 Dependencias (Composer)
 ├── composer.json     → 📄 Configuración de dependencias
 ├── index.php         → 🚀 Punto de entrada
 └── Racional.php      → 🧠 Clase Principal (Lógica de negocio)
## 🧱 Estructura del Repositorio

A continuación se detalla la organización de los archivos, dividida en los dos módulos principales del proyecto:

```text
/ (Raíz del Proyecto)
 │
 ├── CalculadoraRacional/      → 🐘 Módulo Backend (PHP)
 │    ├── .phpdoc/             → ⚙️ Caché y config
 │    ├── docs/                → 📂 Documentación HTML (PHPDocumentor)
 │    ├── vendor/              → 📦 Dependencias
 │    ├── index.php            → 🚀 Script de prueba
 │    └── Racional.php         → 🧠 Clase Lógica de Negocio
 │
 └── CalculadoraJS/            → 🟨 Módulo Frontend (JavaScript)
      ├── docs-js/             → 📂 Documentación HTML (JSDoc)
      └── Calculadora.js       → 🧠 Librería de Funciones
<html>
<body>
<!--StartFragment--><html><head></head><body><h2 data-path-to-node="7" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">📚 Tecnologías Utilizadas</h2>
Herramienta | Tipo | Uso en el Proyecto
-- | -- | --
PHP 8 | Lenguaje | Backend (Clase Racional.php)
PHPDocumentor | Generador | Creación del sitio estático en /docs
JavaScript (ES6) | Lenguaje | Frontend (Lógica de Calculadora.js)
JSDoc | Generador | Creación del manual técnico JS
Markdown | Formato | Redacción de esta Wiki

</body></html><!--EndFragment-->
</body>
</html>
🧩 Ejemplos de Código PHP (Backend)
El archivo Racional.php utiliza DocBlocks para definir tipos de datos y retornos, lo que permite generar una documentación precisa.

PHP

/**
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
    }
}
🧩 Ejemplos de Código JS (Frontend)
El módulo de JavaScript utiliza el estándar JSDoc para describir parámetros y excepciones.

JavaScript

/**
 * Realiza la división de dos números controlando errores.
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
# ⚙️ Guía de Comandos de Generación

Para garantizar la portabilidad del proyecto y evitar la instalación de dependencias en la máquina local, todas las tareas de documentación se ejecutan mediante **contenedores Docker**.

A continuación se detallan los comandos exactos utilizados para cada tecnología.

---

## 🐘 1. Comandos para PHPDocumentor

Para generar la documentación del backend (archivos `.php`), utilizamos la imagen oficial de PHPDocumentor.

### 💻 Comando de Ejecución (Terminal / Bash)

```bash
docker run --rm -v "$(pwd):/data" "phpdoc/phpdoc:3" -d . -t docs
📘 2. Comandos para JSDoc
Para el frontend (JavaScript), utilizamos un contenedor ligero de Node.js (Alpine) que instala JSDoc "al vuelo" y genera la documentación en un solo paso.

💻 Comando de Ejecución (Terminal / Bash)
Bash

docker run --rm -v "$(pwd):/data" node:alpine /bin/sh -c "npm install -g jsdoc && j

🐘 Vista JSDOC
<img width="2298" height="1564" alt="image" src="https://github.com/user-attachments/assets/5a9b50d6-bf18-4fac-93fe-a2d5012f138e" />

🐘 Vista PHPDocumentor
<img width="2282" height="1454" alt="image" src="https://github.com/user-attachments/assets/55bfc435-73af-43e0-83eb-0eaae3f64527" />
🚀 3. Resumen de Flujo de Trabajo
Para actualizar la documentación tras realizar cambios en el código, el ciclo de trabajo es el siguiente:

Modificar el código fuente (.php o .js) y sus comentarios.

Ejecutar el comando Docker correspondiente (PHP o JS).

Verificar abriendo el archivo index.html de la carpeta generada.

Subir los cambios al repositorio:

Bash

git add .
git commit -m "Actualizando documentación automática"
git push

🔗 Enlaces de Referencia
🐘 [Sitio Oficial de PHPDocumentor](https://phpdoc.org/)

📘 [Guía de uso de JSDoc](https://jsdoc.app/)