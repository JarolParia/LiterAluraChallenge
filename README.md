# 📖 LiterAlura - Catálogo de Libros

**LiterAlura** es una aplicación de consola desarrollada en **Java con Spring Boot** que permite explorar información sobre libros utilizando la API pública **Gutendex**, basada en el catálogo de **Project Gutenberg**.

El sistema permite realizar búsquedas y consultas de libros desde un menú interactivo en la terminal.

---

## 📌 Descripción

La aplicación se conecta a una API externa para obtener datos de libros en formato **JSON**, los cuales son procesados y convertidos a objetos Java para mostrar la información al usuario de forma clara en la consola.

Este proyecto fue diseñado para practicar conceptos importantes del desarrollo backend en Java como:

- Consumo de APIs REST
- Manejo de respuestas JSON
- Uso de HttpClient
- Programación orientada a objetos
- Uso de Streams en Java

---

## ⚙️ Funcionalidades del sistema

El usuario puede interactuar con el sistema a través de un menú con las siguientes opciones:

| Opción | Función |
|------|------|
| 1 | Buscar un libro por su título |
| 2 | Mostrar los libros más descargados |
| 3 | Buscar libros por idioma |
| 4 | Buscar libros por autor |

Cada resultado muestra información relevante del libro.

---

## 📊 Información mostrada

Para cada libro encontrado se presentan los siguientes datos:

- **Título**
- **Autor**
- **Idioma**
- **Número de descargas**

---

## 🛠 Tecnologías utilizadas

Las herramientas y tecnologías usadas en este proyecto son:

- **Java**
- **Spring Boot**
- **Maven**
- **HttpClient**
- **Jackson Databind**
- **API Gutendex**

---

## 🔗 API utilizada

El proyecto utiliza la API pública:

https://gutendex.com/

Esta API ofrece acceso a miles de libros gratuitos disponibles en **Project Gutenberg**.
