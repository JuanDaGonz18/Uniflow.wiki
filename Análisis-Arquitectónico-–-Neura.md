## Descripción general

**Neura** es una aplicación móvil creada para estudiantes universitarios que buscan organizar su vida académica, emocional y personal de una forma más inteligente.
El proyecto nace de una necesidad real identificada en una encuesta aplicada a estudiantes de la **Universidad de La Sabana**, donde se evidenció que:

* **+70%** de los estudiantes vive a más de 15 minutos del campus.
* **+80%** considera difícil organizar clases, tareas y recordatorios.
* **+90%** quiere que una app le indique a qué hora debe salir de casa para llegar puntual.
* **+85%** siente estrés académico frecuente y valora la idea de recibir recordatorios para pausas o ejercicios de relajación.
* **+75%** muestra interés por una guía de alimentación rápida y económica.
* **+80%** considera útil tener un mapa interactivo del campus.
* **+60%** usaría una mini red social universitaria para conectar, compartir o estudiar en grupo.

En palabras simples: los estudiantes quieren una app que piense por ellos cuando se trata de organizar, cuidar y conectar su vida universitaria.

**Neura** actúa como un asistente universitario con inteligencia contextual, que analiza tus horarios, ubicación y hábitos para darte recomendaciones en tiempo real: cuándo salir, dónde comer, cuándo descansar y con quién estudiar. Su inteligencia principal, **Aris**, aprende de tus rutinas y preferencias para ofrecer una experiencia personalizada.

---

## Estructura general

La app está diseñada bajo el modelo **cliente-servidor**, lo que permite mantener un rendimiento fluido en el dispositivo y centralizar la lógica compleja en la nube.

### Cliente (Frontend móvil)

Desarrollado en **React Native + Expo** para soportar Android e iOS.

**Módulos principales:**

* Chat con el asistente **Aris** (interacción central).
* Mapa del campus y puntos de interés.
* Módulo de bienestar (**MindZone**).
* Mini red social universitaria (**StudyLoop**).
* Sección de recomendaciones de comida o descanso (**ChillSpot**).

Utiliza **AsyncStorage** para guardar datos básicos y permitir modo offline.

---

### Servidor (Backend)

Basado en **Supabase**, que ofrece una arquitectura moderna, escalable y de código abierto con **PostgreSQL** como núcleo.

**Componentes principales:**

* **Supabase Auth:** autenticación segura con correo institucional (`@unisabana.edu.co`) y soporte para OAuth o Magic Links.
* **PostgreSQL Database:** base de datos relacional en tiempo real para manejar usuarios, publicaciones, ubicaciones y horarios.
* **Supabase Storage:** para guardar fotos, perfiles y archivos multimedia.
* **Edge Functions:** para lógica personalizada (notificaciones, recordatorios o validaciones).
* **Realtime API:** sincronización instantánea de datos entre los usuarios y la app.

### Servicios externos

* **API de Google Maps:** para rutas, ubicación y estimar tiempos de salida.
* **API de OpenAI/Dialogflow (futuro):** para potenciar la IA conversacional **Aris**.
* **API de clima o tránsito (futuro):** para ajustar recomendaciones según condiciones reales.

---

## Objetivo técnico

Diseñar una arquitectura modular, escalable y simple de mantener, donde cada módulo cumpla una función clara:

| Módulo               | Función                                               |
| -------------------- | ----------------------------------------------------- |
| **Aris (IA central)** | Coordina datos, recordatorios y notificaciones.       |
| **Mapas y localización** | Gestión visual del campus.                            |
| **MindZone**             | Bienestar mental y pausas activas.                    |
| **StudyLoop**            | Conexión y comunicación entre estudiantes.            |
| **ChillSpot**            | Descubrimiento de lugares y alimentación inteligente. |

---

## Criterios de éxito

| Objetivo                       | Criterio de éxito                                                                                         |
| ------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Organización académica         | El asistente genera recordatorios y horarios automáticos funcionales para el 90% de los usuarios.         |
| Recomendaciones personalizadas | Las sugerencias (salida, comida o descanso) se ajustan correctamente al perfil y horario del usuario.     |
| Mapas del campus               | El mapa carga los puntos principales en menos de 2 segundos en el 95% de los dispositivos.                |
| Bienestar                      | El módulo de relajación se activa correctamente cuando el usuario lo solicita o tras alertas automáticas. |
| Comunidad                      | Los usuarios pueden publicar o interactuar sin fallos de conexión o duplicación de datos.                 |

---

## Historias de usuario (basadas en la encuesta)

| ID   | Historia                                                                                                                          |
| ---- | --------------------------------------------------------------------------------------------------------------------------------- |
| US01 | Como estudiante que vive lejos del campus, quiero que Neura me indique salones vacíos cuando las salas de estudio estén llenas.   |
| US02 | Como usuario, quiero que la app me organice el cronograma semanal, incluyendo actividades extracurriculares y personales.         |
| US03 | Como estudiante, quiero que la app tenga un diseño atractivo y me permita sincronizar horarios con amigos o clubes de interés.    |
| US04 | Como estudiante nuevo, quiero hacer comunidad en la universidad para conocer personas.                                            |
| US05 | Como usuario, quiero que me informe cuánto tiempo tengo para salir de casa y llegar puntual a la universidad.                     |
| US06 | Como estudiante, quiero que Neura sea fácil de usar.                                                                              |
| US07 | Como usuario frecuente, quiero que me ayude a organizar mis tiempos de forma eficiente.                                           |

---

## Requisitos

### Funcionales

* Autenticación con correo institucional (`@unisabana.edu.co`).
* Chat principal con respuestas guiadas o simuladas de **Aris**.
* Módulo de horario y recordatorios automáticos.
* Mapa interactivo del campus con búsqueda de lugares.
* Módulo de bienestar con ejercicios y notificaciones.
* Sistema de publicaciones y comentarios entre usuarios.
* Recomendaciones de comida y lugares cercanos según tiempo libre.

### No funcionales

* App funcional en Android e iOS.
* Carga inicial inferior a 3 segundos.
* Notificaciones push personalizadas según ubicación o hora.
* Diseño intuitivo, limpio y adaptado a estudiantes.
* Protección de datos mediante políticas seguras en Supabase.

---

## Riesgos identificados

| Riesgo                                     | Impacto | Mitigación                                                  |
| ------------------------------------------ | ------- | ----------------------------------------------------------- |
| Baja adopción del chat IA en MVP           | Medio   | Incluir mensajes guiados simples para demostrar utilidad.   |
| Problemas de conexión o señal en el campus | Medio   | Implementar almacenamiento local y sincronización diferida. |
| Lentitud de Supabase con muchos usuarios   | Bajo    | Uso de índices, filtros y paginación.                       |
| Falta de engagement en la red social       | Medio   | Añadir gamificación y publicaciones destacadas.             |
| Datos sensibles del usuario                | Alto    | Autenticación segura y reglas estrictas en Supabase.        |

---

## Limitaciones

| Tipo       | Descripción                                                            |
| ---------- | ---------------------------------------------------------------------- |
| Tiempo     | El MVP debe entregarse en menos de un mes.                             |
| Equipo     | Proyecto individual con recursos limitados.                            |
| Alcance    | Solo usuarios de la Universidad de La Sabana (fase inicial).           |
| Tecnología | React Native con Expo y Supabase obligatorio.                          |
| IA         | En el MVP, la inteligencia será simulada mediante flujos predefinidos. |

---

## 🧭 Diagrama conceptual

```
 ┌──────────────────────────────────┐
 │           Neura App              │
 │  (React Native + Expo)           │
 │──────────────────────────────────│
 │ - Chat con asistente (Aris)      │
 │ - Mapa del campus (FindMyClass)  │
 │ - Bienestar (MindZone)           │
 │ - Comunidad (StudyLoop)          │
 │ - Comidas/Lugares (ChillSpot)    │
 │ - Datos locales (AsyncStorage)   │
 │ - Notificaciones push            │
 └───────────────┬──────────────────┘
                 │
         Comunicación HTTPS
                 │
 ┌──────────────────────────────────┐
 │            Supabase              │
 │──────────────────────────────────│
 │ Auth → Login institucional       │
 │ Database → datos, horarios, posts│
 │ Storage → archivos y fotos       │
 │ Edge Functions → lógica backend  │
 │ Realtime API → sincronización    │
 └───────────────┬──────────────────┘
                 │
                 ▼
      (Futuro) APIs externas:
      - OpenAI (IA real - Aris)
      - Google Maps / Weather
```

---

## Conclusión del análisis

La arquitectura de **Neura** está diseñada en torno a las necesidades reales de los estudiantes universitarios.
La encuesta confirmó que los usuarios quieren una app práctica, predictiva y útil, más que un simple organizador.

Por eso, **Neura** se estructura como una plataforma inteligente con:

* IA contextual (**Aris Core**) como centro de todo.
* **Supabase** como infraestructura rápida, segura y escalable.
* Interfaz minimalista y flexible, adaptada a distintos estilos de vida.

El sistema se apoya en una arquitectura modular y conectada, que permite crecer de un MVP funcional hacia una aplicación universitaria integral.

---
