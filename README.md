# 🧪 Proyecto QA Testing

Documentación de casos de prueba y prácticas de testing desarrolladas durante mi formación en Quality Assurance.

![Testing](https://img.shields.io/badge/Testing-QA-blue)
![Selenium](https://img.shields.io/badge/Selenium-IDE-green)
![Status](https://img.shields.io/badge/Status-Learning-yellow)

## 💭 Sobre Este Portfolio

Este repositorio documenta mi camino de aprendizaje en QA Testing. Empecé con un curso de Testing/QA en 2024, donde aprendí los fundamentos de diseño de casos de prueba y automatización básica con Selenium IDE.

Después de un tiempo alejado del testing, decidí retomar y profesionalizar mi documentación. Este portfolio representa ese proceso de mejora: tomé mis casos de prueba originales (que eran tablas simples en Excel) y los transformé en documentación más estructurada siguiendo mejores prácticas.

**Mi objetivo:** Demostrar que entiendo los conceptos básicos de QA y que puedo aplicarlos de forma práctica y clara.

## 🎯 ¿Qué encontrarás aquí?

- **Casos de prueba funcionales** - Pruebas básicas de funcionalidad de email
- **Casos de prueba no funcionales** - Testing de compatibilidad cross-browser
- **Caso de seguridad** - Validación de bloqueo de usuarios
- **Tests automatizados** - Scripts de Selenium IDE
- **Plantillas** - Templates que uso para documentar

## 📚 Mi Formación

**Curso:** Udemy - "Introducción al Testing de Software" (Junio 2024)  
**Instructora:** Nadia Cavalleri

**Temas cubiertos:**
- ✅ Fundamentos de testing
- ✅ Diseño de casos de prueba
- ✅ Testing funcional y no funcional
- ✅ Introducción a Selenium IDE
- ✅ Documentación de bugs
- ✅ Conceptos de seguridad básica

## 🗂️ Estructura del Portfolio

```
qa-testing-portfolio/
│
├── casos-de-prueba/
│   ├── funcionales/          # Casos funcionales (9 casos)
│   ├── no-funcionales/       # Casos de compatibilidad (1 caso)
│   └── seguridad/            # Caso de seguridad (1 caso)
│
├── automatizacion/
│   └── selenium/             # Tests automatizados con Selenium IDE
│
├── plantillas/               # Templates para casos y bugs
│
├── screenshots/ 
│  
└── README.md                 # Este archivo
```

## 📋 Casos de Prueba Documentados

### Funcionales (Email)
- **TC-001:** Copia de Carbón (CC)
- **TC-002:** Copia de Carbón Oculta (CCO)
- **TC-003:** Sugerencias de destinatarios
- **TC-004:** Límite de caracteres en asunto
- **TC-005:** Límite de capacidad en mensaje
- **TC-006:** Programación de envío
- **TC-007:** Botón de viñetas
- **TC-008:** Descartar borrador
- **TC-009:** Tabulación

### No Funcionales
- **TC-100:** Cross-Browser Testing (Chrome, Firefox, Edge)

### Seguridad
- **TC-200:** Bloqueo de usuarios tras intentos fallidos

## 🤖 Tests Automatizados (Selenium IDE)

Desarrollados sobre la aplicación [buggy.justtestit.org](https://buggy.justtestit.org)

| ID | Nombre | Tipo | Descripción |
|----|--------|------|-------------|
| **TC-AUTO-001** | prueba_registro_usuario | Positivo | Registro exitoso de usuario con datos válidos |
| **TC-AUTO-002** | prueba_contraseña_incorrecta | Negativo | Registro con passwords que no coinciden |
| **TC-AUTO-003** | prueba_usuario_incompleto | Negativo | Registro sin completar el campo username |
| **TC-AUTO-004** | prueba_password_debil | Negativo | Registro con password que no cumple la política de seguridad |

## 📸 Capturas de Pantalla

### **TC-AUTO-001**
![Prueba_registro_usuario](screenshots/img_prueba_registro_usuario.jpg)

### **TC-AUTO-002**
![Prueba_contraseña_incorrecta](screenshots/img_prueba_contraseña_incorrecta.jpg)

### **TC-AUTO-003**
![Prueba_usuario_incompleto](screenshots/img_prueba_usuario_incompleto.jpg)

### **TC-AUTO-004**
![Prueba_password_debil](screenshots/img_prueba_password_debil.jpg)

## 🛠️ Herramientas que Uso

| Herramienta | Para qué la uso |
|-------------|-----------------|
| **Excel/Google Sheets** | Documentar casos inicialmente |
| **Markdown** | Documentación en GitHub |
| **Selenium IDE** | Automatización básica |
| **Edge DevTools** | Inspección y debugging |

## 📊 Estadísticas

- **Total de casos manuales:** 11
- **Casos funcionales:** 9
- **Casos no funcionales:** 1
- **Casos de seguridad:** 1
- **Tests automatizados:** 4

## 🎓 Lo que Aprendí

Durante el curso y la práctica, aprendí:

1. **Diseño de casos de prueba**
   - Identificar precondiciones
   - Definir pasos claros y reproducibles
   - Establecer resultados esperados

2. **Testing funcional**
   - Pruebas de caja negra
   - Validación de requisitos
   - Casos positivos y negativos

3. **Testing no funcional**
   - Compatibilidad cross-browser
   - Responsive design básico

4. **Automatización básica**
   - Grabación de tests en Selenium IDE
   - Inspección de elementos HTML para construir selectores CSS
   - Uso de asserts para validar resultados
   - Resolución de problemas de compatibilidad entre herramientas y navegadores

5. **Documentación**
   - Reportes de bugs
   - Casos de prueba estructurados
   - Uso de plantillas

## ⚙️ Aclaración sobre Selenium IDE

Originalmente usé Selenium IDE en Chrome durante mi formación, pero Chrome descontinuó el soporte. Durante el desarrollo de este portfolio encontré además que Firefox 147 introdujo un bug conocido que rompe la funcionalidad de escritura en Selenium IDE. Migré a Microsoft Edge, donde funciona correctamente.

> **🚀 Próximo paso:** Estoy en proceso de aprender Selenium WebDriver con código (Python/JavaScript), que es la herramienta profesional estándar en la industria para automatización de pruebas.

## 💡 Próximos Pasos

Estoy trabajando en mejorar mis habilidades en:
- [ ] Automatización con Selenium WebDriver (código)
- [ ] Testing de APIs con Postman
- [ ] Metodologías ágiles (Scrum/Kanban)
- [ ] Herramientas de gestión (Jira, TestRail)
- [ ] Testing de performance

## 🚀 Cómo Revisar Este Portfolio

1. **Para ver los casos de prueba:**
   - Ve a `casos-de-prueba/funcionales/` y abre cualquier archivo `.md`
   - Cada caso tiene: objetivo, precondiciones, pasos y resultado esperado

2. **Para ver los tests automatizados:**
   - Ve a `automatizacion/selenium/`
   - Importa el archivo `.side` en Selenium IDE (recomendado: Microsoft Edge)
   - Ejecuta y observa los resultados

3. **Para usar las plantillas:**
   - Ve a `plantillas/`
   - Copia el formato para tus propios casos

## 📝 Nota Importante

Este portfolio representa mi nivel actual como QA Junior. Los casos que verás son:
- Basados en ejercicios de mi curso
- Mejorados con formato más profesional
- Documentados según mejores prácticas que fui aprendiendo

**No soy un QA Senior**, pero sí puedo:
- Diseñar casos de prueba claros
- Ejecutar testing manual funcional
- Documentar bugs de forma efectiva
- Usar Selenium IDE para automatización básica
- Inspeccionar el DOM para construir selectores CSS
- Resolver problemas de compatibilidad entre herramientas
- Trabajar con metodología y orden

## 👨‍💻 Contacto

**Inti Fernandez**

¿Buscas un QA Junior con ganas de aprender y crecer?

- GitHub: [@intifernandez-dev](https://github.com/intifernandez-dev)
- Email: intifernandez.dev@gmail.com

## 📄 Licencia

Este portfolio fue desarrollado con fines educativos y de aprendizaje.

---

**Desarrollado por:** Inti Fernandez  
**Formación:** Udemy - "Introducción al Testing de Software" - Nadia Cavalleri (Junio 2024)  
**Última actualización:** Febrero 2026

⭐ Si este portfolio te sirve como referencia para aprender, considera darle una estrella!
