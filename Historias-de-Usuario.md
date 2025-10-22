A continuación se presentan las principales **historias de usuario** que describen las funcionalidades clave del MVP.

---

### HU-01 – Registro institucional
**Como** estudiante de La Sabana  
**Quiero** registrarme con mi correo institucional (@unisabana.edu.co)  
**Para** acceder de forma segura a la app.

**Criterios de aceptación:**
- Solo se aceptan correos con dominio institucional.
- Se envía correo de verificación.
- No permite continuar si el dominio no es válido.

---

### HU-02 – Publicar ride
**Como** conductor  
**Quiero** publicar un viaje con origen, destino y hora  
**Para** ofrecer cupos a otros estudiantes.

**Criterios de aceptación:**
- El formulario debe incluir campos obligatorios.
- Se guarda la publicación en la base de datos.
- Aparece visible para otros usuarios.

---

### HU-03 – Buscar ride
**Como** pasajero  
**Quiero** ver una lista de viajes disponibles  
**Para** encontrar una opción compatible con mi ruta y horario.

**Criterios de aceptación:**
- Debe mostrar lista filtrada por fecha o destino.
- Permite enviar solicitud al conductor.

---

### HU-04 – Comunicación entre usuarios
**Como** pasajero  
**Quiero** contactar al conductor directamente dentro de la app  
**Para** coordinar detalles del viaje.

**Criterios de aceptación:**
- Se habilita chat privado básico (solo texto).
- Notifica al receptor al recibir un mensaje.

---

### HU-05 – Notificaciones
**Como** usuario  
**Quiero** recibir notificaciones cuando se publique o acepte un ride  
**Para** mantenerme informado sin revisar la app constantemente.

---

### 🤖 HU-06 – Asistente “Jarvis”
**Como** usuario nuevo  
**Quiero** que un asistente virtual me guíe  
**Para** entender cómo usar la app fácilmente.

**Criterios de aceptación:**
- Ofrece opciones predefinidas (Ofrecer ride / Buscar ride).
- Puede mostrar ayuda o tips contextuales.

---

### HU-07 – Perfil de usuario
**Como** usuario  
**Quiero** editar mi perfil con nombre, carrera y foto  
**Para** mostrar información básica y generar confianza.

---

### HU-08 – Cierre de sesión
**Como** usuario  
**Quiero** poder cerrar sesión fácilmente  
**Para** mantener mi cuenta segura.
