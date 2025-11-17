---
marp: true
theme: default
paginate: true
backgroundColor: #f9fbff
transition: fade
class: lead
---

# Sprint 0 — Historias & Tareas  
## Simulación / Instrucciones para equipos  
**Solicitante / Product Owner:** Ing. Berny Cardona

---

<!-- _backgroundColor: #e6ffe6 -->
## 🎯 Objetivo de Sprint 0
Alinear al equipo en qué es una **API REST**, preparar el repositorio y tablero, redactar el **Product Backlog inicial** y entregar evidencias básicas (Postman, screenshots).  
**Plazo sugerido:** 1 semana.  
**Nota:** sean autónomos: investiguen y documenten.

---

<!-- _backgroundColor: #fff5e6 -->
## Cómo usar estas slides
- Cada historia / tarea abajo es un **issue** candidato.  
- Copien el contenido en GitHub Issues (usar la plantilla provista).  
- Marquen como **Done** solo cuando cumplan los criterios de aceptación.  
- Suban evidencias en `/evidence` o `tools/` según corresponda.

---

<!-- _backgroundColor: #fffaf0 -->
## US-00 — Investigar: ¿Qué es una API REST? (User Story)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo busque y resuma en 1 párrafo qué es una **API REST**  
**Para** demostrar que comprenden requests/responses y recursos básicos.

**Criterios de aceptación**
- Issue `US-00` con **párrafo (3–5 líneas)** explicando API REST.  
- Incluye un **ejemplo** simple de request/response (texto).  
- Cita la(s) fuente(s) consultada(s) (enlace breve).

**Prioridad:** Alta 

---

<!-- _backgroundColor: #fffaf0 -->
## US-01 — Practicar con Postman/Insomnia (GET y POST)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo ejecute una petición **GET** y una **POST** en Postman/Insomnia y suba evidencias  
**Para** comprobar que saben enviar requests y recibir responses.

**Criterios de aceptación**
- `/evidence/postman-get.png` y `/evidence/postman-post.png` **O** `tools/postman_collection.json` con 2 requests.  
- Issue con 2–3 líneas describiendo status code y body observado.
- [Link de api](https://thesimpsonsapi.com/#docs)
**Prioridad:** Alta 

---

<!-- _backgroundColor: #e6ffe6 -->
## TAREA-01 — Crear repo en GitHub y README mínimo (Tarea técnica)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo cree un repo privado y un `README.md` básico  
**Para** centralizar el trabajo y entregar evidencias.

**Criterios de aceptación**
- Repo creado y PO con acceso.  
- `README.md` con título y visión corta.  
- Link al repo en el issue.

**Prioridad:** Alta 

---

<!-- _backgroundColor: #e6ffe6 -->
## TAREA-02 — Configurar tablero Kanban (Tarea técnica)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo configure un tablero Kanban (GitHub Projects / Trello)  
**Para** gestionar el flujo: Backlog, To Do, Doing, Done.

**Criterios de aceptación**
- Enlace al tablero en el repo.  
- ≥5 items en *Backlog*.  
- Acceso para todos los miembros.

**Prioridad:** Alta

---

<!-- _backgroundColor: #fffbe6 -->
## US-02 — Redactar Product Backlog inicial (≥12 historias)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo redacte y priorice ≥12 user stories  
**Para** tener una lista clara de trabajo para refinar y planear.

**Criterios de aceptación**
- `PRODUCT_BACKLOG.md` con ≥12 historias en formato: *Como [rol], quiero [acción], para [beneficio]*.  
- Cada historia con prioridad (Alta/Media/Baja).  
- Incluye registro/login, CRUD de gastos y filtros por periodo.

**Prioridad:** Alta

---

<!-- _backgroundColor: #e6f7ff -->
## TAREA-04 — Preparar colección Postman/Insomnia (esqueleto)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo cree y suba una colección con carpetas `Auth` y `Expenses`  
**Para** tener un punto de pruebas y documentación futura.

**Criterios de aceptación**
- `tools/postman_collection.json` con carpetas `Auth`, `Expenses`.  
- Puede contener requests ficticios documentados.

**Prioridad:** Alta

---

<!-- _backgroundColor: #e6f7ff -->
## TAREA-05 — Planificar Sprint Planning (agenda y fecha)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo agende la primera sesión de Sprint Planning y publique la agenda  
**Para** definir el Sprint Backlog y el Sprint Goal.

**Criterios de aceptación**
- `SPRINT_PLANNING_AGENDA.md` con fecha/hora, duración estimada y puntos a tratar.  
- Evidencia de evento calendarizado (captura o enlace).

**Prioridad:** Baja

---

<!-- _backgroundColor: #fff0f5 -->
## US-03 — Evidencia y resumen del Sprint 0 (`sprint-0-summary`)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo entregue un `sprint-0-summary` con evidencias y un párrafo sobre lo aprendido  
**Para** validar comprensión y  para Sprint 1.

**Criterios de aceptación**
- Issue `sprint-0-summary` con párrafo (3–5 líneas), enlaces a `PRODUCT_BACKLOG.md`, `TEAM.md`, tablero y colección Postman.  
- Links a screenshots en `/evidence`.

**Prioridad:** Alta

---

<!-- _backgroundColor: #fff0f5 -->
## US-04 — Registro de dailies (3 entradas mínimas)

**Como** Product Owner (Ing. Berny Cardona)  
**Quiero que** el equipo registre ≥3 dailies durante Sprint 0 (formato 1 línea)  
**Para** comprobar la cadencia y disciplina de trabajo.

**Criterios de aceptación**
- Issue `daily-log` con ≥3 entradas (fechas distintas) formato: `YYYY-MM-DD — Hoy: X; Mañana: Y; Bloqueo: Z`.  
- Cada entrada firmada por el autor.

**Prioridad:** Media

---

<!-- _backgroundColor: #f0e6ff -->
## Daily
> Los horarios establecidos para las reuniones diarias, son:
- Martes 20:30 horas
- Jueves 20:30 horas
- Sábado 11:00 horas


---

<!-- _backgroundColor: #f0e6ff -->
## 📣 Mensaje final del PO 
> Equipo: sean autónomos y colaborativos. Busquen fuentes breves y confiables, prueben con Postman y documenten todo en el repo. Suban sus evidencias antes de la fecha de cierre. Revisaré y daré feedback para que planifiquen su Sprint 1. ¡Manos a la obra! 
