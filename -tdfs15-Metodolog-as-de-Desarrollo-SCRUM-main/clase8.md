---
marp: true
theme: default
paginate: true
backgroundColor: #f9fbff
---

# Clase 8  
## 🕒📝 Eventos del Sprint — Daily y Sprint Review

Curso: Fundamentos de Metodologías Ágiles y Scrum  
Instructor: Ing. Berny Cardona

---

<!-- _backgroundColor: #e6ffe6 -->
## 📍 Objetivos de la Clase

- Comprender el propósito de la **Daily Scrum** y evitar anti-patrones frecuentes.
- Conducir una **Sprint Review** efectiva, enfocada en la inspección del Incremento.
- Entender cómo estos eventos impulsan la **inspección y adaptación** continua.

---
## Scrum Framework

![Sprint](https://scrumorg-website-prod.s3.amazonaws.com/drupal/inline-images/2023-10/the-sprint-2.png)


---

<!-- _backgroundColor: #fff0f0 -->
## 🔄 Recordemos: Eventos de Scrum

Los eventos de Scrum crean **regularidad** y minimizan reuniones innecesarias:

1. **Sprint Planning** ✅ (visto)
2. **Daily Scrum** 👈 (hoy)
3. **Sprint Review** 👈 (hoy)
4. **Sprint Retrospective** (próxima clase)

---

<!-- _backgroundColor: #f0ffff -->
## 🕒 Daily Scrum: Sincronización diaria

**Propósito principal:**
- Inspeccionar el progreso hacia el **Sprint Goal**
- Adaptar el **Sprint Backlog** según sea necesario

**Características clave:**
- ⏱ **Time-box:** 15 minutos máximo
- 👥 **Participantes principales:** Desarrolladores
- 📅 **Frecuencia:** Todos los días laborales del Sprint

---

<!-- _backgroundColor: #f0ffff -->
## 🎯 Las 3 Preguntas Clásicas

Cada desarrollador responde brevemente:

1. **¿Qué hice ayer** para alcanzar el Sprint Goal?
2. **¿Qué haré hoy** para alcanzar el Sprint Goal?
3. **¿Hay algún impedimento** que me bloquee?

**Clave:** Todo se enfoca en el **Sprint Goal**, no en reportar al SM.

---

<!-- _backgroundColor: #ffe6e6 -->
## ⚠️ Anti-Patrones de la Daily (1/2)

**1. Informe de Estado**
- ❌ Hablar al Scrum Master como "jefe"
- ✅ Comunicarse entre desarrolladores

**2. Resolución de Problemas**
- ❌ Resolver issues técnicos en la Daily
- ✅ Identificar y resolver después (parking lot)

---

<!-- _backgroundColor: #ffe6e6 -->
## ⚠️ Anti-Patrones de la Daily (2/2)

**3. Amnesia del Sprint Goal**
- ❌ "Ayer trabajé en la tarea X, hoy en la Y..."
- ✅ "Ayer completé la validación de formularios **para lograr el registro de usuarios**, hoy..."

**4. Daily Interminable**
- ❌ Exceder los 15 minutos
- ✅ Usar técnicas como "standing meeting" o timekeeper

---

<!-- _backgroundColor: #f0fff0 -->
## 💡 Ejemplo Daily: Sistema Biblioteca

**Sprint Goal:** "Permitir que usuarios busquen y reserven libros"

**Developer 1:** "Ayer terminé la API de búsqueda por título **para que los usuarios puedan encontrar libros**. Hoy implementaré búsqueda por autor. Sin impedimentos."

**Developer 2:** "Ayer avancé en el frontend de reservas, pero **me bloquea** la integración con la API. Necesito 10 min con Developer 1 después de la Daily."

---

<!-- _backgroundColor: #fff5f5 -->
## 📝 Sprint Review: Feedback y adaptación

**Propósito:**
- **Inspeccionar** el Incremento del Sprint
- **Adaptar** el Product Backlog basado en feedback

**Participantes:**
- Equipo Scrum completo
- **Stakeholders** (clientes, usuarios, gerentes)

**Time-box:** Hasta 4h para Sprint de 1 mes

---

<!-- _backgroundColor: #fff5f5 -->
## 🎯 Actividades Clave de la Review

1. **Demostración del Incremento "Done"**
   - Solo mostrar trabajo completado según DoD
   - No demos de trabajo en progreso

2. **Discusión del Progreso**
   - ¿Qué se logró vs. lo planeado?
   - ¿Cuáles fueron los desafíos?

3. **Recolección de Feedback**
   - Escuchar activamente a stakeholders

4. **Adaptación del Product Backlog**
   - Ajustar prioridades según aprendizajes

---

<!-- _backgroundColor: #ffe6f0 -->
## ⚠️ Anti-Patrones de la Review

**1. Demo-Only Review**
- ❌ Solo mostrar + "¿alguna pregunta?"
- ✅ Generar conversación y feedback genuino

**2. Presentación de "Undone"**
- ❌ "Esto casi está listo..." o "Solo falta..."
- ✅ Solo demostrar incrementos que cumplan DoD

**3. Audience Pasivo**
- ❌ Stakeholders como espectadores silenciosos
- ✅ Involucrarlos activamente con preguntas específicas

---

<!-- _backgroundColor: #f5f5ff -->
## 💡 Ejemplo Review: Sistema Biblioteca

**PO presenta:** "Este Sprint completamos búsqueda y reserva de libros"

**Demo:** 
- Usuario busca "García Márquez" → encuentra 3 libros
- Selecciona "Cien años..." → botón "Reservar"
- Confirma reserva → email automático enviado

**Feedback de Stakeholder (Bibliotecario):**
"Excelente, pero ¿podrían agregar filtro por disponibilidad? Muchos usuarios se frustran reservando libros ya prestados."

**Adaptación:** PO agrega al backlog "Filtro de disponibilidad en búsqueda"

---

<!-- _backgroundColor: #e6ffe6 -->
## 📌 Conexión con Inspección & Adaptación

| Evento           | Enfocado en...              | Resultado esperado |
|-------------------|-------------------------------|----------------------|
| 🕒 Daily Scrum   | Progreso diario              | Adaptación rápida del plan |
| 📝 Review        | Producto entregado & feedback| Ajustes al Product Backlog |
| 🔄 Retrospective | Mejora de procesos           | Acciones de mejora |

👉 Estos eventos son el **motor de mejora continua** en Scrum 🚀

---

<!-- _backgroundColor: #e6f7ff -->
## 💡 Tips para Scrum Masters

**En Daily:**
- Facilita, no dirijas
- Ayuda a mantener el foco en Sprint Goal
- Captura impedimentos para resolver después

**En Review:**
- Prepara stakeholders con contexto previo
- Facilita discusión, no solo demo
- Asegura que feedback sea específico y accionable

---

<!-- _backgroundColor: #f0f8ff -->
## 📚 Conclusión

**Daily Scrum:**
- Sincronización diaria enfocada en Sprint Goal
- Evitar convertirla en reporte de estatus

**Sprint Review:**
- Inspección del producto + adaptación del backlog
- Involucrar activamente a stakeholders

Ambos eventos apoyan el **empirismo**: inspección → adaptación → mejora continua

---

<!-- _backgroundColor: #fff0f0 -->
## 📌 Próxima Clase

**Clase 9: Sprint Retrospective y Mejora Continua**

Completaremos el ciclo con el evento dedicado a **mejorar el proceso** del equipo.

💡 **Reflexión:** La agilidad no es velocidad, es **capacidad de adaptación**.
