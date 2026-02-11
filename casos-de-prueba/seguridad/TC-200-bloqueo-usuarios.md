# TC-200: Bloqueo de Usuario por Intentos Fallidos

## 📋 Información Básica

| Campo | Valor |
|-------|-------|
| **ID** | TC-200 |
| **Título** | Bloqueo automático después de 2 intentos fallidos de login |
| **Categoría** | Seguridad |
| **Prioridad** | Crítica |
| **Estado** | ⏳ Pendiente |

## 🎯 Objetivo

Verificar que el sistema bloquee automáticamente una cuenta de usuario después de 2 intentos fallidos de inicio de sesión y envíe una alerta al administrador.

## ⚙️ Precondiciones

- Usuario de prueba `jperez` debe estar creado y activo
- Password correcta conocida: `JperezCorrecto123`
- Sistema de alertas debe estar configurado
- Contador de intentos fallidos debe estar en 0
- Usuario NO debe estar bloqueado previamente

## 📊 Datos de Prueba

| Campo | Valor | Tipo |
|-------|-------|------|
| **Usuario** | jperez | Correcto |
| **Password Correcta** | JperezCorrecto123 | Correcto |
| **Password Incorrecta 1** | JperezMal | Incorrecto |
| **Password Incorrecta 2** | JperezError | Incorrecto |
| **Email Admin** | admin@sistema.com | - |

## 🔄 Pasos de Ejecución

### Intento Fallido #1
1. Acceder a la página de login
2. Ingresar usuario: `jperez`
3. Ingresar password incorrecta: `JperezMal`
4. Presionar "Aceptar"
5. **Verificar:** Sistema muestra mensaje de error pero NO bloquea usuario

### Intento Fallido #2
6. Ingresar usuario: `jperez`
7. Ingresar password incorrecta: `JperezError`
8. Presionar "Aceptar"
9. **Verificar:** Sistema BLOQUEA el usuario

### Verificación
10. Revisar email del administrador
11. Intentar login con password correcta: `JperezCorrecto123`
12. **Verificar:** Sistema NO permite login (usuario bloqueado)

## ✅ Resultado Esperado

**Después del 1er intento fallido:**
- ❌ Login rechazado
- ⚠️ Mensaje: "Usuario o contraseña incorrectos. Intento 1 de 2"
- Usuario aún NO bloqueado

**Después del 2do intento fallido:**
- ❌ Login rechazado
- 🔒 Mensaje: "Usuario bloqueado por seguridad. Contacte al administrador"
- Usuario bloqueado en el sistema
- ✅ Email de alerta enviado al administrador con:
  - Nombre de usuario bloqueado
  - Fecha y hora del bloqueo
  - Número de intentos fallidos

**Al intentar con password correcta:**
- 🔒 Login DENEGADO (usuario bloqueado)
- Mensaje: "Su cuenta ha sido bloqueada"

## ❌ Resultado NO Esperado

- Usuario no se bloquea después de 2 intentos
- Usuario se bloquea con menos de 2 intentos
- Administrador no recibe alerta
- Usuario bloqueado puede hacer login
- Sistema no cuenta correctamente los intentos

## 🔐 Importancia de Esta Prueba

Este test valida una funcionalidad crítica de seguridad que:
- Protege contra ataques de fuerza bruta
- Previene accesos no autorizados
- Alerta al administrador de intentos sospechosos

**⚠️ CUALQUIER FALLO = PROBLEMA DE SEGURIDAD CRÍTICO**

## 📸 Evidencias Requeridas

- [ ] Captura del 1er intento fallido (con mensaje de advertencia)
- [ ] Captura del 2do intento fallido (con mensaje de bloqueo)
- [ ] Email de alerta recibido por administrador
- [ ] Intento con password correcta rechazado

## 📝 Notas

- No usar usuarios de producción para esta prueba
- Debe existir un proceso documentado para desbloquear usuarios
- Esta prueba debe coordinarse con el equipo de seguridad
- Después de la prueba, desbloquear el usuario de prueba

## 🔗 Casos Relacionados

- TC-201: Desbloqueo de usuario por administrador (pendiente)

---

**Última Actualización:** Febrero 2026  
**Responsable:** Inti Fernandez
