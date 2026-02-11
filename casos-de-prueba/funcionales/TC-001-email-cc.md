# TC-001: Copia de Carbón (CC)

## 📋 Información Básica

| Campo | Valor |
|-------|-------|
| **ID** | TC-001 |
| **Título** | Verificar funcionalidad de Copia de Carbón (CC) |
| **Categoría** | Funcional |
| **Prioridad** | Alta |
| **Estado** | ✅ Aprobado |

## 🎯 Objetivo

Verificar que al enviar un email usando el campo CC (Copia de Carbón), todos los destinatarios puedan ver quiénes más recibieron el mensaje.

## ⚙️ Precondiciones

- Usuario debe tener sesión iniciada en el sistema de email
- Deben existir al menos 2 destinatarios válidos para la prueba
- Sistema de email debe estar funcionando correctamente

## 📊 Datos de Prueba

| Campo | Valor de Ejemplo |
|-------|------------------|
| **Para** | usuario1@ejemplo.com |
| **CC** | usuario2@ejemplo.com, usuario3@ejemplo.com |
| **Asunto** | Prueba de CC - TC-001 |
| **Mensaje** | Este es un mensaje de prueba |

## 🔄 Pasos de Ejecución

1. Acceder al sistema de email
2. Seleccionar botón "Redactar" o "Nuevo Mensaje"
3. En el campo "Para", escribir: `usuario1@ejemplo.com`
4. Hacer clic en "CC" para mostrar el campo
5. En el campo "CC", escribir: `usuario2@ejemplo.com, usuario3@ejemplo.com`
6. Escribir asunto: "Prueba de CC - TC-001"
7. Escribir mensaje: "Este es un mensaje de prueba"
8. Presionar botón "Enviar"

## ✅ Resultado Esperado

**Comportamiento esperado del sistema:**

1. El email se envía correctamente a todos los destinatarios
2. El destinatario principal (usuario1) recibe el email y puede ver:
   - Su email en el campo "Para"
   - Los emails usuario2 y usuario3 en el campo "CC"
3. Los destinatarios en CC (usuario2 y usuario3) reciben el email y pueden ver:
   - El destinatario principal en "Para"
   - A ellos mismos y al otro destinatario en "CC"
4. Todos los destinatarios ven la misma información sobre quién recibió el mensaje

**Mensaje de confirmación:**
- "Mensaje enviado correctamente" (o similar)

## ❌ Resultado NO Esperado

- Algún destinatario no recibe el email
- El campo CC no es visible en el email recibido
- Los destinatarios no pueden ver quién más recibió copia
- Errores al enviar el mensaje

## 📸 Evidencias

_(Adjuntar capturas de pantalla de:)_
- [ ] Ventana de redacción con campos completados
- [ ] Email enviado (confirmación)
- [ ] Email recibido mostrando destinatarios visibles

## 📝 Notas

- Esta funcionalidad es estándar en sistemas de email
- CC significa "Carbon Copy" (Copia de Carbón)
- A diferencia de CCO, en CC todos ven quién recibió el mensaje

## 🔗 Casos Relacionados

- TC-002: Copia de Carbón Oculta (CCO)
- TC-003: Múltiples destinatarios

---

**Última Actualización:** Febrero 2026  
**Responsable:** Inti Fernandez
