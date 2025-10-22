## Requisitos funcionales

| ID | Descripción |
|----|--------------|
| RF01 | El sistema debe permitir el registro y login mediante correo institucional. |
| RF02 | Los usuarios deben poder publicar rides con origen, destino, hora y cupos. |
| RF03 | Los pasajeros deben poder buscar y solicitar rides publicados. |
| RF04 | Debe existir comunicación básica (chat interno). |
| RF05 | El sistema debe enviar notificaciones locales o push. |
| RF06 | Se debe incluir un asistente virtual básico tipo “Jarvis”. |

---

## Requisitos no funcionales

| ID | Descripción |
|----|--------------|
| RNF01 | La app debe mantener una interfaz intuitiva y visualmente coherente. |
| RNF02 | El sistema debe ser accesible desde dispositivos Android e iOS. |
| RNF03 | Los datos deben sincronizarse en tiempo real mediante Firebase. |
| RNF04 | Debe garantizar seguridad en la autenticación y manejo de datos. |

---

## Restricciones
- Solo usuarios con correos `@unisabana.edu.co` pueden registrarse.
- No se permite compartir enlaces o contenido externo en el chat.
- El MVP no incluye geolocalización ni pagos.

---

## Integraciones externas
- **Firebase Authentication:** registro y login institucional.
- **Cloud Firestore:** base de datos en tiempo real.
- **Firebase Cloud Messaging:** notificaciones push.
- **Expo:** entorno de desarrollo y testing multiplataforma.
