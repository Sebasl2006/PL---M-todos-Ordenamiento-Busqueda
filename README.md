# Práctica 3 – Búsqueda Binaria (Java – MVC)
**Asignatura:** Estructura de Datos  
**Carrera:** Computación  
**Estudiante:** *[Tu Nombre]*  
**Docente:** Ing. Pablo Torres  

---

## 1. Objetivo de la práctica

- Implementar algoritmos de búsqueda y ordenamiento aplicados a un arreglo de objetos `Person`.
- Reforzar la organización del proyecto usando el patrón MVC.
- Permitir el ingreso, ordenamiento y búsqueda de personas mediante diferentes criterios.
- Aplicar búsqueda binaria validando previamente si el arreglo está ordenado.
- Entregar una aplicación funcional, clara y sencilla para el usuario.

---

## 2. Estructura del proyecto
![alt text](image.png)



---

## 3. Descripción de las clases

### ✔ models.Person
Contiene los datos básicos de una persona:
- `name` (String)
- `age` (int)

Incluye constructor, getters y un método `toString()`.

---

### ✔ views.View
Encargada de la interacción con el usuario:
- Mostrar menú principal.
- Ingresar personas.
- Seleccionar método de ordenamiento.
- Seleccionar criterio de búsqueda.
- Mostrar lista de personas.
- Mostrar resultado de búsqueda.
- Validar entradas básicas.

---

### ✔ controllers.SortingMethods
Implementa métodos de ordenamiento:

- `sortByNameWithBubble()`  
- `sortByNameWithSelectionDes()`  
- `sortByAgeWithInsertion()`  
- `sortByNameWithInsertion()`  

Todos trabajando sobre arreglos de objetos `Person`.

---

### ✔ controllers.SearchMethods
Contiene métodos de búsqueda y validación:

- `binarySearchByAge()`
- `binarySearchByName()`
- `isSortedByAge()`
- `isSortedByName()`

Verifica el orden antes de realizar la búsqueda binaria.

---

### ✔ controllers.Controller
Coordina todo el flujo del programa:
- Solicita ingreso de personas.
- Agrega nuevas personas.
- Llama al método de ordenamiento elegido.
- Valida si la lista está ordenada antes de buscar.
- Solicita el valor a buscar.
- Muestra resultados.

---

### ✔ Main
Inicia la aplicación:
- Instancia la vista, los métodos de ordenamiento y búsqueda.
- Ejecuta `controller.start()`.

---

## 4. Funcionalidades implementadas

- Ingresar varias personas (nombre y edad).
- Agregar personas adicionales en cualquier momento.
- Ordenar por:
  - Nombre (burbuja)
  - Nombre (selección descendente)
  - Edad (inserción)
  - Nombre (inserción)
- Buscar personas por:
  - Edad (búsqueda binaria)
  - Nombre (búsqueda binaria)
- Validación automática del orden antes de buscar.
- Mostrar resultados claros al usuario.
- Manejo básico de errores y opciones incorrectas.

---

## 5. Resultados obtenidos

- El patrón MVC permitió mantener el proyecto ordenado y fácil de entender.
- Los algoritmos de ordenamiento funcionan correctamente.
- La búsqueda binaria devuelve resultados exactos y rápidos.
- Se logró validar el orden de los datos antes de buscar, garantizando exactitud.
- El programa cumple completamente con lo solicitado en la guía de práctica.

---

## 6. Conclusiones

- La práctica permitió comprender cómo aplicar algoritmos de ordenamiento y búsqueda en estructuras de datos basadas en objetos.
- El uso de MVC facilita la escalabilidad y comprensión del proyecto.
- La búsqueda binaria es eficiente, pero requiere un arreglo previamente ordenado.
- Se reforzó la importancia de validar entradas y mantener modularidad en el código.

---

## 7. Recomendaciones

- Mantener el patrón MVC en proyectos más grandes.
- Implementar validaciones más completas en futuras prácticas.
- Explorar estructuras dinámicas como `ArrayList`.
- Documentar cada método para mejorar el mantenimiento del código.

---
![alt text](image-1.png)