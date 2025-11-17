---
marp: true
theme: default
paginate: true
backgroundColor: #f9fbff
---

# Clase 6  
## ✍️ User Stories: Escritura Efectiva y Criterios de Aceptación

Curso: Fundamentos de Metodologías Ágiles y Scrum  
Instructor: Berny Cardona

---

<!-- _backgroundColor: #e6ffe6 -->
## Objetivos de la clase

- Comprender qué es una **User Story**.  
- Conocer las **3 C’s** y el criterio **INVEST**.  
- Aprender a definir **Criterios de Aceptación**.  
- Revisar el uso de **Gherkin** como lenguaje claro.  
- Escribir una **historia de usuario real** para el sistema de Biblioteca Online.  

---

<!-- _backgroundColor: #fff5e6 -->
## ¿Qué es una User Story?

- Una descripción simple y concisa de una funcionalidad.  
- Escrita desde la perspectiva del usuario final.  
- Su objetivo no es documentar, sino **facilitar la conversación** sobre el valor.  

Formato clásico:  
**Como [rol de usuario], quiero [acción/funcionalidad], para [beneficio/valor].**

---

<!-- _backgroundColor: #e6f7ff -->
## Las 3 C’s de Ron Jeffries

1. **Card**: La historia en una tarjeta breve.  
2. **Conversation**: El diálogo entre equipo y PO.  
3. **Confirmation**: Validación con criterios de aceptación.  

---

<!-- _backgroundColor: #f0e6ff -->
## ✅ INVEST: Una buena historia debe ser...

- **I**ndependiente  
- **N**egociable  
- **V**aliosa  
- **E**stimable  
- **S**mall (pequeña)  
- **T**esteable  

---

<!-- _backgroundColor: #e6ffe6 -->
## 🔑 Criterios de Aceptación

- Definen cuándo la historia está **Done**.  
- Escritos por el **PO**, revisados con el equipo.  
- Evitan ambigüedad y malentendidos.  

Formato clásico:  
- El sistema hace **X** cuando ocurre **Y**.  
- Se valida que el resultado sea **Z**.  

---

<!-- _backgroundColor: #fff5e6 -->
## 📝 Ejemplo de User Story

**User Story:**  
Como **usuario registrado**,  
quiero poder **renovar mis libros prestados en línea**,  
para **evitar tener que ir a la biblioteca físicamente y ahorrar tiempo**.  

**Criterios de Aceptación:**  
- El usuario debe poder seleccionar un libro activo en su cuenta y renovarlo con un clic.  
- El sistema debe impedir la renovación si el libro ya fue reservado por otro usuario.  
- Tras renovar, el sistema muestra la nueva fecha de devolución.  

---

<!-- _backgroundColor: #e6f7ff -->
## ⚡ Ejemplo en Gherkin (opcional)

* Dado (Given): contexto inicial
* Cuando (When): la acción
* Entonces (Then): Resultado esperado

```gherkin
Dado que un usuario tiene un libro prestado  
Cuando solicita la renovación desde su cuenta en línea  
Entonces el sistema actualiza la fecha de devolución del libro  
Y muestra un mensaje de confirmación  
```

* Ventaja: Legible por negocio y equipo técnico.  
* No obligatorio, pero útil para QA y automatización de pruebas. 

---

<!-- _backgroundColor: #f0e6ff -->
## 🛠️ Introducción al Taller

- Redactar **una User Story** para el caso de Laura.  
- Incluir al menos **3 Criterios de Aceptación**.  
- Opcional: usar formato **Gherkin**.  
- Adjuntar un PDF y adjuntarlo al GES.  

🎯 Objetivo: practicar la escritura efectiva y enfocarse en el **valor al usuario**.  
