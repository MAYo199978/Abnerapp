# 📱 AbnerApp - Desarrollo Móvil Integral (Actividad Global)

[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Language-Kotlin-purple.svg)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue.svg)](https://developer.android.com/jetpack/compose)
[![Material3](https://img.shields.io/badge/Design-Material%203-red.svg)](https://m3.material.io/)

Aplicación móvil desarrollada en **Kotlin** y **Jetpack Compose** para la materia de **Desarrollo Móvil Integral**. La aplicación demuestra visual e interactivamente los roles principales, ceremonias y planeación de un modelo de proceso de desarrollo de software ágil (**Scrum**).

---

## 📌 Datos de la Asignatura y Proyecto

* **Universidad**: Universidad Tecnológica de la Selva (UT Selva)
* **Carrera**: Ingeniería en Desarrollo y Gestión de Software
* **Asignatura**: Desarrollo Móvil Integral (DMI)
* **Docente**: Armando Méndez Morales
* **Evidencia**: Actividad Global / Representación de Aplicación y Modelo de Proceso

---

## 🚀 Características de la Aplicación

1. **Título e Identidad de Proyecto**: Presentación institucional con diseño moderno en `TopAppBar` y tarjeta principal de bienvenida.
2. **Recurso Visual**: Tarjeta ilustrativa vectorial (`ic_dev_process.xml`) representativa del proceso colaborativo de desarrollo de software.
3. **Interacción con Mensaje (Requerimiento de Evaluación)**:
   - Botón interactivo **"🚀 Mostrar Roles y Actividades"**.
   - Notificación flotante (**Toast**) informativa al ser presionado.
   - Alternancia de visibilidad animada (`AnimatedVisibility`) con el desglose del proceso.
4. **Desglose de Roles de Proceso (Scrum)**:
   - **Product Owner (PO)**: Definición del Product Backlog y visión del producto.
   - **Scrum Master (SM)**: Facilitación de ceremonias y eliminación de bloqueos.
   - **Equipo de Desarrollo (Dev Team)**: Arquitectura, código fuente y pruebas de la app.
5. **Actividades y Ceremonias del Proceso**:
   - **Sprint Planning**: Planeación y estimación de tareas.
   - **Daily Standup**: Reunión diaria de sincronización.
   - **Sprint Review & Retrospectiva**: Demostración del incremento y mejora continua.
6. **Badges del Stack Tecnológico**:
   - ⚡ Metodología: Scrum Ágil
   - 🏗️ Arquitectura: MVVM (Model-View-ViewModel)
   - 📦 Versionamiento: Git & GitHub

---

## 🛠️ Tecnologías Utilizadas

- **Lenguaje**: [Kotlin](https://kotlinlang.org/)
- **UI Framework**: [Jetpack Compose](https://developer.android.com/jetpack/compose)
- **Diseño**: Material Design 3
- **Build System**: Gradle (Kotlin DSL)
- **Compile SDK**: Android 37
- **Min SDK**: Android 24 (Android 7.0 Nougat)

---

## 📂 Estructura del Proyecto

```text
Abnerapp/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/vera/abnerapp/
│   │   │   │   └── MainActivity.kt       # Pantalla principal en Jetpack Compose
│   │   │   └── res/
│   │   │       ├── drawable/
│   │   │       │   └── ic_dev_process.xml # Vector gráfico de proceso de software
│   │   │       └── values/
│   │   │           └── strings.xml        # Cadenas de texto institucional
│   └── build.gradle.kts                   # Configuración del módulo app
├── build.gradle.kts
└── README.md
```

---

## 🔗 Repositorio

- **GitHub Repository**: [https://github.com/MAYo199978/Abnerapp](https://github.com/MAYo199978/Abnerapp)
