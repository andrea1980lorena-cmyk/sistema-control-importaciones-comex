# Sistema Integrado de Control de Importaciones y Despachos Aduaneros 🚢💼

## Descripción del Proyecto
Este proyecto es una aplicación interactiva desarrollada en JavaScript puro utilizando estándares modernos (ES6+), diseñada específicamente para la gestión y control de procesos críticos en el área de **Comercio Exterior y Logística Internacional**. El sistema modela el flujo operacional real de una importación aduanera en Chile, resolviendo cálculos de impuestos de internación, auditorías de costos de transporte internacional y el monitoreo asíncrono en tiempo real del arribo de naves y liberación de contenedores.

---

## Características Técnicas y Cumplimiento de la Rúbrica ABP3 📋

El código ha sido meticulosamente estructurado para dar cumplimiento integral a cada indicador de evaluación:

1. **Planteamiento de la Solución (15 pts):** Resolución práctica y enfocada de un caso logístico disciplinar moderno.
2. **Sentencias Condicionales (10 pts):** Estructuras `if / else if` que dirigen el flujo completo del menú aduanero.
3. **Estructuras Cíclicas (10 pts):** Implementación de bucles `while` (para el menú interactivo y consistencia de datos) y bucles `for` (para la auditoría física de arreglos).
4. **Actualización ES6 (10 pts):** Uso estricto de variables de bloque `let` y `const`, prescindiendo completamente del antiguo operador `var`.
5. **Uso de Objetos (10 pts):** Creación e instanciación de la clase constructora `ControlContenedorImportacion` para encapsular la documentación marítima.
6. **Arreglos y Funciones (15 pts):** Modularización de fórmulas matemáticas con funciones flecha (`=>`) aplicadas al cálculo del Valor CIF, IVA y Aranceles.
7. **Validaciones de Entrada (10 pts):** Protección del sistema mediante filtros preventivos `isNaN()` y control de procesos asíncronos mediante bloques `try...catch`.
8. **Organización y Legibilidad (10 pts):** Código ordenado, tabulado (identado) y con una semántica limpia en español.
9. **Cumplimiento de Entregables (10 pts):** Inclusión de códigos, documentación estructurada y este archivo guía.

---

## Estructura del Directorio 📂
```text
proyecto-comercio-exterior/
│
├── index.html      # Página puente que conecta y levanta el sistema.
├── app.js          # Archivo lógico con toda la codificación y algoritmos de JavaScript.
└── README.md       # Documentación técnica explicativa (Este archivo).