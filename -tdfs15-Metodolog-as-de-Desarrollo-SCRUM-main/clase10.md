---
marp: true
theme: default
paginate: true
backgroundColor: #ffffff
transition: fade
class: lead
---

# Clase 10
## Fundamentos de Kanban y Complementación con Scrum  
Curso: Fundamentos de Metodologías Ágiles y Scrum  
Instructor: Ing. Berny Cardona  

---

<!-- _backgroundColor: #e6f7ff -->
## 🎯 Objetivos de la Clase

- Definir la metodología **Kanban** y sus principios.  
- Comprender cómo los tableros Kanban visualizan el flujo de trabajo.  
- Conocer los límites **WIP (Work In Progress)** y su importancia.  
- Identificar las diferencias clave entre **Scrum y Kanban**.  
- Entender cómo ambos marcos pueden complementarse (**Scrumban**).  

---

<!-- _backgroundColor: #fffbe6 -->
## 🧭 ¿Qué es Kanban?

- Metodología ágil basada en la **visualización del flujo de trabajo** y la **entrega continua**.  
- Palabra japonesa que significa **“tarjeta visual” o “señal”**.  
- Nació en Toyota bajo el sistema **Justo a Tiempo (JIT)**.  
- En desarrollo de software:  
  - Visualiza tareas.  
  - Mejora el flujo.  
  - Evita cuellos de botella.  

---

![50%](https://user-images.githubusercontent.com/47911791/173188545-ada3666e-b1c5-4842-8a1f-825c586130bb.png)

---

<!-- _backgroundColor: #e6ffe6 -->
## 🧩 Los 4 Principios Fundamentales de Kanban

1. **Empezar con lo que haces ahora**  
   Se aplica sobre los procesos actuales, sin reestructurar todo.

2. **Cambiar de forma incremental y evolutiva**  
   Mejoras pequeñas, sostenibles y constantes.

3. **Respetar roles y responsabilidades existentes**  
   No redefine estructuras como Scrum.

4. **Fomentar liderazgo en todos los niveles**  
   Todos pueden proponer y ejecutar mejoras.

---

<!-- _backgroundColor: #f0faff -->
## 🧱 El Tablero Kanban

- Representa **el flujo de trabajo del equipo**.  
- Cada columna muestra una **etapa** del proceso.  
- Cada tarjeta es un **ítem o tarea**.

Ejemplo típico:

| Backlog | En Progreso | En Revisión | Terminado |
|----------|--------------|-------------|------------|
| 🟡 Crear API base | 🟢 Endpoint Login | 🔵 Validar errores | ✅ Subir al repo |

💡 Permite ver **cuellos de botella** y el estado real del flujo.

---

<!-- _backgroundColor: #fff5f5 -->
## ⚖️ Límite WIP (Work In Progress)

El **límite WIP** controla cuántas tareas pueden estar activas a la vez.  

🧠 **Sin límite WIP:**  
- El equipo acumula tareas.  
- Se dispersa el enfoque.  
- Aumenta el tiempo total.

✅ **Con límite WIP:**  
- El equipo termina lo que empezó antes de tomar más.  
- Se mantiene el flujo.  
- Mejora la calidad.

Ejemplo visual:
> "Solo 2 tareas en progreso máximo por persona"

![bg right:40%](https://miro.medium.com/v2/resize:fit:700/1*7Wy9-wqZVhTEXRHZ6E1Iag.png)

---

<!-- _backgroundColor: #e6ffe6 -->
## 🔍 Diferencias Clave entre Scrum y Kanban

| Característica | Scrum | Kanban |
|----------------|--------|--------|
| **Tiempo** | Iteraciones fijas (Sprints) | Flujo continuo |
| **Cambios** | No se permiten durante el Sprint | Pueden agregarse en cualquier momento |
| **Roles** | PO, SM, Devs definidos | No define roles |
| **Métricas** | Velocidad (por Sprint) | Tiempo de ciclo (Cycle Time) |
| **Planificación** | Sprint Planning | Flujo continuo |

---

<!-- _backgroundColor: #fffbe6 -->
## 🧠 Complemento: Scrumban

- **Scrumban = Scrum + Kanban**  
- Combina lo mejor de ambos mundos:

| Scrum aporta | Kanban aporta |
|---------------|----------------|
| Roles y estructura (PO, SM, Devs) | Visualización del flujo |
| Sprints con objetivos | Límite WIP |
| Cadencia fija y eventos | Mejora continua |
| Revisión y retrospectiva | Métricas de flujo (Cycle Time) |

🎯 Ideal para equipos que desean **estructura + flexibilidad**.

---

<!-- _backgroundColor: #f0faff -->
## ⚙️ Aplicación práctica en el curso

Durante este proyecto:
- Cada equipo debe **usar un tablero Kanban** (GitHub Projects o Trello).  
- Crear columnas mínimas:  
  - **Backlog**, **To Do**, **Doing**, **Review**, **Done**.  
- Agregar tarjetas para historias del Product Backlog.  
- Aplicar **límites WIP** (por ejemplo, 3 tareas en progreso máximo).  

💬 Scrum Master: observar bloqueos.  
📊 Product Owner: priorizar continuamente.

---

<!-- _backgroundColor: #e6f7ff -->
## 🌐 Introducción a las APIs

Una **API (Application Programming Interface)** permite que dos sistemas se comuniquen.

💡 En una API REST:
- Cada recurso tiene una **URL** (endpoint).  
- Se usan métodos HTTP para operar sobre esos recursos.  
- Se devuelven **status codes** para indicar resultados.


---

<!-- _backgroundColor: #fff5e6 -->
## 🔤 Métodos HTTP más comunes

| Método | Acción | Ejemplo | Equivalente |
|--------|---------|----------|-------------|
| **GET** | Obtener información | `/api/users` | Leer |
| **POST** | Crear un nuevo recurso | `/api/users` | Crear |
| **PUT** | Reemplazar un recurso completo | `/api/users/1` | Actualizar |
| **PATCH** | Modificar parcialmente un recurso | `/api/users/1` | Editar |
| **DELETE** | Eliminar un recurso | `/api/users/1` | Borrar |

Fuente: [MDN HTTP Methods Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference)

---

<!-- _backgroundColor: #f0faff -->
## 🔢 Códigos Comunes de Estado HTTP

📗 **2xx Éxito**
- `200 OK`: solicitud exitosa.  
- `201 Created`: recurso creado.  

📙 **4xx Error del cliente**
- `400 Bad Request`: error en los datos.  
- `401 Unauthorized`: requiere autenticación.  
- `404 Not Found`: recurso no existe.

📕 **5xx Error del servidor**
- `500 Internal Server Error`: falla del servidor.

Fuente: [MDN HTTP Status Reference](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)

---

<!-- _backgroundColor: #e6ffe6 -->
## 🧠 Conclusión

- **Kanban** mejora la eficiencia visualizando y limitando el trabajo.  
- **Scrum** estructura el proceso y promueve la colaboración.  
- **Scrumban** es la combinación perfecta para equipos universitarios:  
  estructura + flexibilidad + visualización.  

💡 “La agilidad no es velocidad, es capacidad de adaptación.”  

---

<!-- _backgroundColor: #fffaf0 -->
## 🙌 Cierre de la Clase

📘 **Resumen:**
- Kanban: flujo, visualización, WIP.  
- Scrum: estructura, roles, sprints.  
- Scrumban: combinación práctica para sus proyectos.  
- APIs: comunicación entre sistemas, métodos HTTP y status codes.

🎯 Próxima clase: *Planificación y Ejecución del Sprint 1.*



