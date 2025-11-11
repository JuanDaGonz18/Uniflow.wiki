## Descripción general

**Neura** es una aplicación móvil desarrollada para estudiantes universitarios que buscan **gestionar su tiempo y espacio académico de forma inteligente y sin estrés**.  
Su propósito principal es permitir a los usuarios **encontrar y reservar salones disponibles**, **organizar tareas automáticamente** y **aprovechar al máximo sus momentos libres** dentro del campus.

El proyecto nace al identificar una necesidad real en la comunidad estudiantil de la **Universidad de La Sabana**, donde muchos estudiantes reportan dificultades para coordinar horarios, ubicar espacios libres y mantener una organización efectiva entre clases, estudios y actividades personales.

En palabras simples: **Neura** ayuda a los estudiantes a **planificar mejor su jornada universitaria** mediante un sistema que **piensa y organiza por ellos**.

Su asistente inteligente, denominado **AURA**, actúa como un planificador contextual que analiza los horarios, ubicación y carga académica del estudiante para recomendar **dónde estudiar, cuándo hacerlo y cómo distribuir sus tareas**.

---

## Estructura general

La aplicación está diseñada bajo un modelo **cliente-servidor**, optimizando el rendimiento local mientras centraliza la lógica y sincronización de datos en la nube.

### Cliente (Frontend móvil)

Desarrollado en **React Native + Expo**, compatible con Android e iOS.

**Módulos principales:**

* **SmartMap:** mapa inteligente del campus que muestra disponibilidad de salones y permite reservas en tiempo real.  
* **TaskFlow:** gestor de tareas que distribuye automáticamente los pendientes según los huecos libres del horario.  
* **AURA (asistente IA):** coordina recordatorios, tareas y reservas según hábitos y ubicación.  
* **ProfileTrack:** perfil de usuario con historial de reservas, progreso y estadísticas de productividad.

El cliente utiliza **AsyncStorage** para permitir un **modo offline básico**, conservando datos recientes cuando no hay conexión.

---

### Servidor (Backend)

El backend está implementado sobre **Supabase**, aprovechando su arquitectura moderna, escalable y basada en **PostgreSQL**.

**Componentes principales:**

* **Supabase Auth:** autenticación segura con correo institucional (`@unisabana.edu.co`) y soporte para OAuth o Magic Links.  
* **PostgreSQL Database:** base de datos relacional en tiempo real que gestiona usuarios, reservas, tareas y disponibilidad de salones.  
* **Supabase Storage:** manejo de planos, fotos y archivos complementarios.  
* **Edge Functions:** para la lógica de negocio (notificaciones, validaciones de reserva, recordatorios automáticos).  
* **Realtime API:** sincronización instantánea de estado entre el cliente y la base de datos.


---

## Objetivo técnico

Diseñar una arquitectura **modular, escalable y mantenible**, que permita la interacción fluida entre módulos y garantice la sincronización en tiempo real.

| Módulo                | Función principal                                                |
| --------------------- | ---------------------------------------------------------------- |
| **AURA (IA central)** | Coordina recordatorios, tareas y reservas inteligentes.          |
| **SmartMap**          | Visualiza, busca y reserva espacios disponibles.                 |
| **TaskFlow**          | Organiza pendientes según tiempo libre y prioridades.            |
| **ProfileTrack**      | Registra historial de uso y progreso académico.                  |

---

## Criterios de éxito

| Objetivo                        | Criterio de éxito                                                                                   |
| ------------------------------- | --------------------------------------------------------------------------------------------------- |
| **Gestión de espacios**         | Reservas confirmadas en menos de 2 segundos en el 95% de los dispositivos.                          |
| **Organización automatizada**   | Distribución de tareas precisa en al menos el 85% de los casos.                                     |
| **Sugerencias inteligentes**    | AURA ofrece recomendaciones útiles basadas en contexto horario y ubicación.                         |
| **Sincronización**              | Cambios reflejados en tiempo real entre usuarios y base de datos.                                   |
| **Usabilidad y rendimiento**    | Carga inicial < 3 segundos, navegación fluida y diseño intuitivo.                                   |

---

## Historias de usuario (basadas en la investigación)

| ID   | Historia                                                                                                               |
| ---- | ---------------------------------------------------------------------------------------------------------------------- |
| US01 | Como estudiante, quiero ver qué salones están disponibles para estudiar o reunirme con mi grupo.                      |
| US02 | Como usuario, quiero reservar un espacio con un solo clic y recibir confirmación inmediata.                            |
| US03 | Como estudiante, quiero que el sistema me ayude a organizar mis tareas según mis huecos libres de horario.             |
| US04 | Como usuario, quiero que **AURA** me recomiende momentos y lugares óptimos para estudiar o descansar.                  |
| US05 | Como estudiante, quiero revisar mi historial de reservas y saber cuánto tiempo aprovecho para estudiar.                |
| US06 | Como usuario, quiero recibir notificaciones automáticas sobre mis próximas reservas o entregas de tareas.              |
| US07 | Como estudiante, quiero que el mapa sea rápido, claro e interactivo para ubicar salones fácilmente.                    |

---

## Requisitos

### Funcionales

* Autenticación institucional con **Supabase Auth**.  
* Mapa interactivo con disponibilidad en tiempo real.  
* Sistema de reserva, modificación y cancelación de salones.  
* Asistente inteligente (**AURA**) con flujos predefinidos (MVP).  
* Integración de gestor de tareas con alertas y recordatorios.  
* Perfil de usuario con historial de uso.  
* Notificaciones push automáticas y programadas.  

### No funcionales

* Compatibilidad con Android e iOS.  
* Carga inicial inferior a 3 segundos.  
* Interfaz limpia, moderna y coherente con la identidad visual.  
* Protección de datos mediante políticas seguras en Supabase.  
* Soporte offline básico mediante caché local.  

---

## Riesgos identificados

| Riesgo                                    | Impacto | Mitigación                                                  |
| ----------------------------------------- | ------- | ----------------------------------------------------------- |
| Baja adopción del sistema de reservas     | Medio   | Incluir onboarding y beneficios por su uso frecuente.       |
| Saturación de peticiones en tiempo real   | Medio   | Implementar caché local y optimización de consultas.        |
| Limitaciones del mapa en MVP inicial      | Medio   | Iniciar con plano estático antes del mapa dinámico.         |
| Baja precisión de IA en primera versión   | Bajo    | Simular flujos lógicos predefinidos mientras se entrena IA. |
| Conectividad inestable en campus          | Medio   | Sincronización diferida mediante almacenamiento local.      |

---

## Limitaciones

| Tipo       | Descripción                                                      |
| ---------- | ---------------------------------------------------------------- |
| **Tiempo** | El MVP debe entregarse en menos de un mes.                       |
| **Equipo** | Proyecto individual con recursos técnicos limitados.             |
| **Alcance**| Fase inicial solo para la Universidad de La Sabana.              |
| **Tecnología** | React Native + Expo + Supabase obligatorios.                 |
| **IA**     | Inteligencia simulada mediante flujos preconfigurados.           |

---

## Paleta de color

| Rol                | Color   | Uso sugerido                                  |
| ------------------ | ------- | --------------------------------------------- |
| **Primario**       | #013B42 | Header, botones principales, mapa principal   |
| **Fondo claro**    | #EEEAEE | Fondos generales, pantallas limpias           |
| **Acento / Info**  | #C8F4F1 | Resaltados suaves, secciones informativas     |
| **Acción / OK**    | #038981 | Botones de acción o confirmación              |
| **Neutro / Línea** | #B7C6C6 | Bordes, separadores, texto secundario         |

> Esta paleta comunica tecnología, enfoque y calma, alineada con el propósito de productividad y organización espacial.

---

## Diagrama conceptual

```
 ┌────────────────────────────────────┐
 │              Neura App             │
 │        (React Native + Expo)       │
 │────────────────────────────────────│
 │ - AURA (asistente IA)              │
 │ - SmartMap (mapa y reservas)       │
 │ - TaskFlow (gestor de tareas)      │
 │ - ProfileTrack (perfil e historial)│
 │ - AsyncStorage (modo offline)      │
 │ - Notificaciones inteligentes      │
 └───────────────┬────────────────────┘
                 │
         Comunicación HTTPS
                 │
 ┌────────────────────────────────────┐
 │             Supabase               │
 │────────────────────────────────────│
 │ Auth → Login institucional         │
 │ Database → reservas, tareas, perfil│
 │ Storage → planos y archivos        │
 │ Edge Functions → lógica backend    │
 │ Realtime API → sincronización      │
 └───────────────┬────────────────────┘
                 │
                 ▼
      (Futuro) APIs externas:
      - OpenAI (IA real - AURA)
      - Google Maps / Weather
```

---

## Conclusión del análisis

La arquitectura de **Neura** se orienta hacia la **optimización del espacio y tiempo académico**, convirtiéndose en un **sistema inteligente de planificación universitaria**.  
Su diseño modular garantiza escalabilidad, mantenimiento ágil y expansión futura hacia una IA real basada en datos contextuales.

El proyecto se sostiene sobre tres pilares tecnológicos:

1. **Supabase** como backend escalable y seguro.  
2. **React Native + Expo** como interfaz multiplataforma fluida.  
3. **AURA**, la IA central que integrará aprendizaje contextual en versiones futuras.

**Neura** combina productividad, diseño limpio y tecnología inteligente para evolucionar de un MVP funcional hacia una solución completa de gestión académica universitaria.

---

