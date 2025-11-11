## Principios de diseño

* **Simplicidad:** cada pantalla tiene un propósito claro y una acción principal.
* **Elegancia:** interfaz limpia, moderna y enfocada en la experiencia del usuario.
* **Consistencia:** la paleta y tipografía mantienen una armonía visual constante.
* **Claridad:** jerarquía visual definida y elementos intuitivos.

---

## Paleta de colores

| Elemento         | Uso sugerido                               | Código    |
| ---------------- | ------------------------------------------ | --------- |
| **Primario**     | Fondos principales, headers, botones clave | `#013B42` |
| **Secundario**   | Botones secundarios, acentos visuales      | `#038981` |
| **Fondo base**   | Fondos generales, áreas limpias            | `#EEEAEE` |
| **Acento suave** | Tarjetas, chips, hovers                    | `#C8F4F1` |
| **Neutro**       | Texto secundario, bordes, íconos apagados  | `#B7C6C6` |

---

## Tipografía

| Uso                             | Fuente                 | Estilo sugerido                |
| ------------------------------- | ---------------------- | ------------------------------ |
| **Títulos / Marca / IA (AURA)** | *Mea Culpa*            | 42–60pt, elegante y distintiva |
| **Texto general y UI**          | *Libre Caslon Display* | 16–22pt regular o semibold     |

---

## Pantallas principales de **Neura**

1. **Splash / Carga inicial**

   * Fondo `#013B42`, logo “Neura” en *Mea Culpa* color `#C8F4F1`.
   * Slogan: *“Tu campus, organizado por AURA.”*
   * Transición automática → Onboarding.

---

2. **Onboarding (3 pantallas de introducción)**

   * Fondo `#EEEAEE`, ilustraciones minimalistas con acento `#038981`.
   * Textos:

     1. *“Encuentra salones disponibles al instante.”*
     2. *“Organiza tus tareas y tiempos con AURA.”*
     3. *“Reserva, estudia y progresa con Neura.”*
   * Botón primario `#013B42` (texto blanco).
   * Indicadores activos en `#038981`.

**Flujo:** → Pantalla 3 (Login)

---

3. **Login / Registro**

   * Fondo `#EEEAEE`
   * Logo “Neura” arriba.
   * Campos: correo institucional + contraseña.
   * Botón **Ingresar** (`#013B42`, texto `#EEEAEE`).
   * Link “¿Olvidaste tu contraseña?” gris `#B7C6C6`.
   * Opción “Iniciar con Google” (`#C8F4F1`, texto `#013B42`).

**Flujo:** Login exitoso → Dashboard (Pantalla 4)

---

4. **Dashboard / Inicio**

   * Header fondo `#013B42`, texto blanco “Hola, Juan | Miércoles 29 Oct”.
   * Fondo general `#EEEAEE`.
   * Secciones:

     * **Salones disponibles hoy** → preview del mapa interactivo.
     * **Tareas pendientes** → lista corta con progreso.
     * **AURA** → burbuja tipo chat “¿Te ayudo a organizar tu día?”.
   * Nav bar inferior (fondo `#013B42`, íconos blancos):

     * Mapa | Tareas | AURA | Perfil

**Flujo:**
Tap Mapa → Pantalla 5
Tap Tareas → Pantalla 6
Tap AURA → Pantalla 7
Tap Perfil → Pantalla 8

---

5. **Mapa inteligente (FindMyClass)**

   * Fondo mapa (integración Google Maps o estático).
   * Header: barra de búsqueda (“Buscar salón o edificio…”).
   * Marcadores:

     * Verde `#038981` → disponible
     * Dorado `#C8F4F1` → pronto disponible
     * Gris `#B7C6C6` → ocupado
   * Al tocar:

     * Nombre del salón, disponibilidad, botón “Reservar” (`#013B42`).

**Flujo:**
“Reservar” → confirmación (“Salón reservado con éxito”) → Dashboard.

---

6. **Gestor de Tareas**

   * Fondo `#EEEAEE`
   * Header “Mis tareas” (color `#013B42`).
   * Cards:

     * Pendiente → borde `#013B42`
     * En curso → fondo `#C8F4F1`
     * Completada → texto gris `#B7C6C6`
   * Botón flotante + (`#038981`, icono blanco).
   * Modal “Nueva tarea”: título, duración, prioridad, fecha límite.
   * Opción “Deja que AURA te asigne un horario” (`#013B42` fondo, texto blanco).

**Flujo:**
→ Guardar tarea → aparece en lista → IA reorganiza cronograma.

---

7. **Chat con AURA (IA)**

   * Fondo `#EEEAEE`
   * Header con avatar animado (círculo `#013B42`, texto blanco “AURA”).
   * Chat bubbles:

     * AURA → fondo `#013B42`, texto `#EEEAEE`
     * Usuario → fondo `#038981`, texto blanco
   * Chips rápidos (`#C8F4F1`, texto `#013B42`):

     * “Organiza mi semana”
     * “Busca un salón libre”
     * “Muéstrame mis tareas”
   * Input inferior: campo blanco + icono enviar (`#013B42`).

**Flujo:**
AURA responde → puede abrir Mapa, Gestor o Dashboard.

---

8. **Perfil / Ajustes**

   * Fondo `#EEEAEE`
   * Header `#013B42`, texto blanco “Perfil”.
   * Avatar, nombre, carrera.
   * Opciones:

     * Notificaciones [toggle]
     * Sincronizar con Google Calendar [toggle]
     * Modo offline [toggle]
     * Privacidad y seguridad [link]
   * Botón “Cerrar sesión” (`#038981` fondo, texto blanco).

---

9. **Reservas activas (desde Mapa)**

   * Fondo `#EEEAEE`
   * Cards: nombre del salón, hora, estado.

     * Activa → `#038981`
     * Finalizada → `#B7C6C6`
   * Botón “Nueva reserva” (`#013B42` fondo, texto `#EEEAEE`).

---

## User Flow general

```
Splash → Onboarding → Login → Dashboard
         ↓           ↓         ↓
       Mapa ← Gestor ← AURA Chat
         ↓
       Reservas → Perfil
```

---

## Criterios de diseño adicionales

* **Espaciado base:** 16px
* **Bordes:** 12–20px para tarjetas y botones.
* **Sombra:** suave `rgba(1, 59, 66, 0.1)` para dar profundidad.
* **Interacciones:**

  * Botones → cambio a `#038981` en hover.
  * Modales → fondo semitransparente `rgba(1,59,66,0.2)`.

---

## Nota sobre el asistente “AURA”

* Personalidad calmada, confiable y empática.
* Tono de voz: profesional pero cercano.
* Usa frases como:

  * “Ya te organicé la tarde.”
  * “Encontré un salón libre cerca de ti.”
  * “Tienes 30 minutos antes de tu próxima clase, ¿quieres repasar o descansar?”

---

## Link al prototipo

[Ver diseño en Figma](https://www.figma.com/design/5uIBG6KQl2py05fGDlX570/Untitled?node-id=0-1&t=H3exHmYk4uD4GoFi-1) 
