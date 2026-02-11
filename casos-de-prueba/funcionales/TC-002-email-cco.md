# TC-002: Copia de Carbón Oculta (CCO)

## 📋 Información Básica

| Campo | Valor |
|-------|-------|
| **ID** | TC-002 |
| **Título** | Verificar privacidad en Copia de Carbón Oculta (CCO) |
| **Categoría** | Funcional / Seguridad |
| **Prioridad** | Alta |
| **Estado** | ✅ Aprobado |

## 🎯 Objetivo

Verificar que al enviar un email usando CCO (Copia de Carbón Oculta), los destinatarios NO puedan ver quiénes más están en copia oculta, protegiendo su privacidad.

## ⚙️ Precondiciones

- Usuario debe tener sesión iniciada
- Mínimo 3 destinatarios de prueba disponibles
- Sistema de email operativo

## 📊 Datos de Prueba

| Campo | Valor |
|-------|-------|
| **Para** | destinatario.principal@ejemplo.com |
| **CCO** | oculto1@ejemplo.com, oculto2@ejemplo.com |
| **Asunto** | Prueba CCO - TC-002 |
| **Mensaje** | Mensaje de prueba para verificar CCO |

## 🔄 Pasos de Ejecución

1. Acceder al sistema de email
2. Seleccionar "Redactar"
3. Ingresar destinatario principal en "Para"
4. Hacer clic en "CCO" para mostrar el campo
5. Ingresar emails en CCO: `oculto1@ejemplo.com, oculto2@ejemplo.com`
6. Escribir asunto y mensaje
7. Presionar "Enviar"
8. Verificar emails recibidos por todos los destinatarios

## ✅ Resultado Esperado

**Para el destinatario principal:**
- ✅ Recibe el email
- ✅ Ve su propio email en "Para"
- ✅ **NO ve** ningún campo CCO
- ✅ **NO sabe** quién más recibió el mensaje

**Para los destinatarios en CCO:**
- ✅ Reciben el email
- ✅ Ven el destinatario principal
- ✅ **NO ven** a otros destinatarios en CCO
- ✅ **NO saben** quién más está en CCO

## ❌ Resultado NO Esperado

- El campo CCO es visible en el email recibido
- Algún destinatario puede ver la lista de CCO
- Los destinatarios en CCO no reciben el email
- Se revela información de otros destinatarios ocultos

## 🔐 Importancia

Esta prueba es importante porque:
- Protege la privacidad de los destinatarios
- Evita exposición de emails a terceros
- Previene spam y uso indebido de direcciones de email
- Es una función crítica de seguridad en email

## 📸 Evidencias

- [ ] Email recibido por destinatario principal (sin CCO visible)
- [ ] Email recibido por destinatario CCO (sin otros CCO visibles)

## 📝 Notas

- CCO significa "Copia de Carbón Oculta"
- En inglés: BCC (Blind Carbon Copy)
- Muy usado para newsletters y envíos masivos
- **FALLO EN ESTE TEST = PROBLEMA DE SEGURIDAD**

## 🔗 Casos Relacionados

- TC-001: Copia de Carbón (CC)

---

**Última Actualización:** Febrero 2026  
**Responsable:** Inti Fernandez
