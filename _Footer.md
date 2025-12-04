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


🔗 Enlaces de Referencia
🐘 [Sitio Oficial de PHPDocumentor](https://phpdoc.org/)

📘 [Guía de uso de JSDoc](https://jsdoc.app/)