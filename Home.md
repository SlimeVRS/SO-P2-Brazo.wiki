# Proyecto 2: RoboticTEC

Esta es la documentación del proyecto RoboticTEC, desarrollado para el curso de Principios de Sistemas Operativos (I Semestre 2025) en el Instituto Tecnológico de Costa Rica.

## Resumen del Proyecto

Este proyecto integra hardware y software para controlar un brazo robótico. La solución abarca la creación de un driver a nivel kernel dentro de Linux hasta un clúster distribuido para realizar las operaciones de búsqueda. El sistema recibe un archivo de texto, lo procesa en un clúster de nodos para encontrar la palabra más frecuente y utiliza el brazo para escribir la palabra en binario.

### Tabla de Contenidos
* **[1. Introducción y Objetivos]**
    *   *Descripción del problema, metas y teoría fundamental.*
*   **[2. Arquitectura del Sistema]**
    *   *Diagramas de alto nivel y flujo de datos del proyecto.*
*   **[3. Diseño del Hardware]**
    *   *Componentes, diagrama de conexiones y mapeo de pines.*
*   **[4. Diseño del Software]**
    *   *Detalles de la implementación del driver, biblioteca, servidor y cliente.*
*   **[5. Ambiente de Desarrollo y Guía de Uso]**
    *   *Requisitos, guía de compilación y ejecución paso a paso.*