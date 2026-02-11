# 📖 Guía Rápida del Portfolio

## 🗂️ Cómo Está Organizado

```
qa-testing-portfolio/
│
├── casos-de-prueba/
│   ├── funcionales/              # 9 casos de prueba funcionales
│   │   ├── TC-001-email-cc.md          (Copia de Carbón)
│   │   ├── TC-002-email-cco.md         (Copia Oculta)
│   │   └── TC-003-a-TC-009.md          (Otros casos)
│   │
│   ├── no-funcionales/           # 1 caso de compatibilidad
│   │   └── TC-100-cross-browser.md
│   │
│   └── seguridad/                # 1 caso de seguridad
│       └── TC-200-bloqueo-usuarios.md
│
├── automatizacion/
│   └── selenium/                 # Tests automatizados
│       └── prueba-usuario-buggy.side
│
├── screenshots/                  # Evidencias de ejecución
│   ├── tc-auto-001-exito.png
│   ├── tc-auto-002-passwords.png
│   ├── tc-auto-003-username.png
│   └── tc-auto-004-password-debil.png
│
├── plantillas/                   # Templates para reutilizar
│   ├── plantilla-caso-prueba.md
│   └── plantilla-reporte-bug.md
│
├── .gitignore
└── README.md
```

## 📋 Casos de Prueba Incluidos

### Funcionales (Email)
1. **TC-001** - Copia de Carbón (CC): Verifica visibilidad de destinatarios
2. **TC-002** - Copia Oculta (CCO): Verifica privacidad de destinatarios
3. **TC-003** - Sugerencias de destinatarios guardados
4. **TC-004** - Límite de caracteres en asunto
5. **TC-005** - Límite de capacidad en mensaje
6. **TC-006** - Programación de envío
7. **TC-007** - Botón de viñetas
8. **TC-008** - Descartar borrador
9. **TC-009** - Tabulación entre campos

### No Funcionales
10. **TC-100** - Cross-Browser Testing (Chrome, Firefox, Edge)

### Seguridad
11. **TC-200** - Bloqueo de usuarios tras 2 intentos fallidos

## 🤖 Tests Automatizados (Selenium IDE)

Desarrollados sobre [buggy.justtestit.org](https://buggy.justtestit.org). El archivo `.side` contiene los 4 tests agrupados en el proyecto **"Buggy Testing - Portfolio QA"**.

### TC-AUTO-001 - Registro de usuario exitoso (Positivo)
- **Qué verifica:** Que un usuario pueda registrarse con datos válidos
- **Assert:** Texto "Registration is successful" + imagen de perfil presente
- **Selector:** `css=.result` / `css=.img-fluid`

### TC-AUTO-002 - Passwords no coinciden (Negativo)
- **Qué verifica:** Que el sistema muestre error cuando las passwords son diferentes
- **Assert:** Texto "Passwords do not match" en el campo confirmPassword
- **Selector:** `css=#confirmPassword ~ .alert.alert-danger`

### TC-AUTO-003 - Username vacío (Negativo)
- **Qué verifica:** Que el campo username sea requerido
- **Assert:** El campo username tiene la clase `ng-invalid` (validación de Angular)
- **Selector:** `css=#username.ng-invalid`
- **Nota técnica:** Este caso no verifica el mensaje de texto visible sino el estado interno del campo, ya que la app requiere interacción nativa del teclado para mostrar el mensaje. Se optó por verificar directamente la clase de validación de Angular.

### TC-AUTO-004 - Password débil (Negativo)
- **Qué verifica:** Que el sistema rechace passwords que no cumplen la política de seguridad
- **Assert:** Texto "InvalidPasswordException: Password did not conform with policy: Password not long enough"
- **Selector:** `css=.result`

## 🚀 Cómo Usar Este Portfolio

### Para Revisar Casos de Prueba
1. Ve a la carpeta `casos-de-prueba/`
2. Elige la categoría (funcionales, no-funcionales, seguridad)
3. Abre el archivo `.md` que quieras ver

Cada caso tiene:
- Objetivo claro
- Precondiciones
- Pasos detallados
- Resultado esperado

### Para Ver los Tests Automatizados
1. Instala [Selenium IDE](https://microsoftedge.microsoft.com/addons/detail/selenium-ide/ajdpfmkffanmkhejnopjppegokpogffp) en Microsoft Edge (recomendado)
2. Abre Selenium IDE
3. Haz click en "Open an existing project"
4. Selecciona el archivo `automatizacion/selenium/prueba-usuario-buggy.side`
5. Click en "Run all tests" para ejecutar todos los tests

> **⚠️ Nota:** Se recomienda Edge. Firefox 147 introdujo un bug conocido que rompe la funcionalidad de escritura en Selenium IDE.

> **⚠️ Nota sobre TC-AUTO-001:** El test de registro exitoso requiere un username que no exista previamente en el sistema. Si falla con "User already exists", editar el paso 7 y cambiar el valor del username por uno nuevo.

### Para Crear Nuevos Casos
1. Ve a `plantillas/`
2. Copia `plantilla-caso-prueba.md`
3. Completa las secciones
4. Guárdalo en la carpeta correspondiente

## 💡 Consejos

**Al ejecutar casos manualmente:**
- Lee todo el caso antes de empezar
- Ten preparados los datos de prueba
- Documenta cualquier problema encontrado
- Toma capturas de pantalla

**Al reportar bugs:**
- Usa la plantilla de reporte de bugs
- Sé claro y específico
- Incluye pasos para reproducir
- Adjunta evidencias (screenshots, logs)

## 📊 Estado Actual

| Categoría | Total | Ejecutados | Pendientes |
|-----------|-------|------------|------------|
| Funcionales | 9 | 2 | 7 |
| No Funcionales | 1 | 0 | 1 |
| Seguridad | 1 | 0 | 1 |
| Automatizados | 4 | 4 | 0 |
| **TOTAL** | **15** | **6** | **9** |

## 🎯 Próximos Pasos

- [ ] Ejecutar casos TC-003 a TC-009
- [ ] Completar TC-100 (cross-browser)
- [ ] Ejecutar TC-200 (seguridad)
- [ ] Aprender Selenium WebDriver con código
- [ ] Documentar bugs encontrados

---

**Última Actualización:** Febrero 2026  
**Mantenido por:** Inti Fernandez
