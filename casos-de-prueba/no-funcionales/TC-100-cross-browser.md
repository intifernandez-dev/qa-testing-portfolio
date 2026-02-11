# TC-100: Testing Cross-Browser

## 📋 Información Básica

| Campo | Valor |
|-------|-------|
| **ID** | TC-100 |
| **Título** | Verificar funcionamiento en diferentes navegadores |
| **Categoría** | No Funcional - Compatibilidad |
| **Prioridad** | Alta |
| **Estado** | 🔄 En Ejecución |

## 🎯 Objetivo

Verificar que todas las funciones del sistema de email funcionen correctamente en los principales navegadores web: Chrome, Firefox y Edge.

## ⚙️ Precondiciones

- Tener instalados los navegadores a probar
- Cuenta de email de prueba configurada
- Conexión estable a internet
- Haber ejecutado previamente los casos TC-001 a TC-009 en un navegador

## 📊 Navegadores a Probar

| Navegador | Versión Mínima |
|-----------|----------------|
| Google Chrome | v100+ |
| Mozilla Firefox | v90+ |
| Microsoft Edge | v100+ |

## 🔄 Pasos de Ejecución

**Para cada navegador:**

1. Abrir el navegador especificado
2. Navegar a la aplicación de email
3. Realizar login con usuario de prueba
4. Ejecutar los siguientes casos de prueba:
   - TC-001: Email con CC
   - TC-002: Email con CCO
   - TC-003: Sugerencias de destinatarios
   - TC-004: Límite de caracteres en asunto
   - TC-009: Tabulación entre campos
5. Verificar que no haya errores en la consola del navegador (F12)
6. Verificar que la interfaz se vea correcta
7. Documentar cualquier diferencia encontrada

## ✅ Resultado Esperado

**Comportamiento ideal:**
- ✅ Todas las funciones operan igual en todos los navegadores
- ✅ La apariencia visual es consistente
- ✅ No hay errores en la consola del navegador
- ✅ Los tiempos de carga son similares
- ✅ La experiencia del usuario es uniforme

## ❌ Posibles Problemas

- Funciones que no funcionan en algún navegador
- Diferencias visuales significativas
- Errores JavaScript en consola
- Comportamiento inconsistente de formularios

## 📊 Matriz de Resultados

| Funcionalidad | Chrome | Firefox | Edge | Notas |
|---------------|--------|---------|------|-------|
| Login | ✅ | ✅ | ✅ | - |
| Email CC | ✅ | ✅ | ✅ | - |
| Email CCO | ✅ | ✅ | ⚠️ | Edge: ligero delay |
| Sugerencias | ✅ | ✅ | ✅ | - |
| Tabulación | ✅ | ✅ | ✅ | - |

**Leyenda:**
- ✅ Funciona perfectamente
- ⚠️ Funciona con diferencias menores
- ❌ No funciona / Bug encontrado

## 🛠️ Herramientas Utilizadas

- **Chrome DevTools** - Consola y network
- **Firefox DevTools** - Debugging
- **Edge DevTools** - Inspección

## 📸 Evidencias

Para cada navegador:
- [ ] Screenshot de la página principal
- [ ] Screenshot de formulario de email
- [ ] Screenshot de consola (sin errores)

## 📝 Notas

- Navegadores deben estar actualizados a su última versión
- Internet Explorer 11 NO se soporta (obsoleto)
- Se recomienda probar también en modo incógnito/privado

## 🔗 Casos Relacionados

Todos los casos funcionales (TC-001 a TC-009)

---

**Última Actualización:** Febrero 2026  
**Responsable:** Inti Fernandez  
**Progreso:** 70% completado
