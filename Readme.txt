# API Testing Project - DummyJSON 🧪

Este proyecto presenta las pruebas funcionales realizadas sobre la API de **DummyJSON**, enfocándose en la validación de endpoints del módulo de productos mediante operaciones CRUD.

## 🎯 Objetivos
* Verificar el comportamiento de los endpoints bajo métodos GET, POST, PUT y DELETE.
* Validar códigos de estado (200 OK, 201 Created, 400 Bad Request, etc.).
* Evaluar la estructura y consistencia de las respuestas JSON.

## 🛠️ Herramientas
* **Herramienta de Testing:** Postman
* **API:** [DummyJSON](https://dummyjson.com)
* **Documentación:** PDF Report

## 📋 Casos de Prueba Ejecutados
* **Escenarios Positivos:** Recuperación de lista de productos, búsqueda por ID y creación exitosa.
* **Escenarios Negativos:** Intento de creación con tipos de datos inválidos (ej. precio no numérico) para evaluar la robustez del backend.

## 🐞 Hallazgos Relevantes
* **Defecto de Validación:** Se detectó que el sistema permite la creación de productos con valores no numéricos en el campo `price`, aceptando strings en lugar de arrojar un error de validación.