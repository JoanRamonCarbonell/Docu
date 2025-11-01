# 🧠 Qt & QML Integration Cheatsheet

Guía rápida sobre **cómo y cuándo conectar C++ con QML** usando Qt.

---

## 🧩 1️⃣ `Q_PROPERTY` → Exponer datos *reactivos* a QML

```cpp
Q_PROPERTY(QString name READ name WRITE setName NOTIFY nameChanged)
```

### 💡 Qué hace

* Expone una propiedad de C++ como si fuera una propiedad QML (`object.name`).
* Permite **binding automático**: QML se actualiza al emitir la señal `NOTIFY`.
* Ideal para **datos que cambian y deben reflejarse en la UI.**

### ✅ Cuándo usar

* Para *valores observables*: texto, estados, flags, modelos, etc.
* Cuando la UI debe reaccionar a los cambios automáticamente.
* Ejemplo: contador, nombre de usuario, conexión activa, etc.

---

## 🧩 2️⃣ `Q_INVOKABLE` → Exponer métodos llamables desde QML

```cpp
Q_INVOKABLE void resetCounter();
```

### 💡 Qué hace

* Permite llamar funciones de C++ desde QML como si fueran funciones JS:

  ```qml
  Button { onClicked: controller.resetCounter() }
  ```
* No genera binding; simplemente ejecuta una acción.

### ✅ Cuándo usar

* Para **acciones o comandos** (no datos): guardar, enviar, reiniciar, etc.
* Cuando necesitas lógica de negocio en C++ pero llamada desde QML.

---

## 🧩 3️⃣ `setContextProperty()` → Exponer un *objeto global único*

```cpp
QQmlApplicationEngine engine;
Controller controller;
engine.rootContext()->setContextProperty("controller", &controller);
```

### 💡 Qué hace

* Hace visible una instancia C++ existente en **todo el QML** con un nombre.
* No requiere registro ni creación desde QML.
* Es útil para **inyectar controladores o servicios globales**.

### ✅ Cuándo usar

* Cuando tienes un **único objeto compartido** por toda la UI (p.ej. `AppController`).
* Cuando el objeto ya existe (inyectado desde C++) y **no debe crearse desde QML**.

---

## 🧩 4️⃣ `qmlRegisterType<T>()` → Registrar una *clase C++ instanciable desde QML*

```cpp
qmlRegisterType<MyObject>("MyApp", 1, 0, "MyObject");
```

### 💡 Qué hace

* Permite crear instancias de una clase C++ directamente en QML:

  ```qml
  MyObject { id: obj; onValueChanged: console.log(value) }
  ```
* Qt crea y gestiona el ciclo de vida del objeto.

### ✅ Cuándo usar

* Cuando quieres **crear múltiples instancias desde QML**.
* Para componentes reutilizables (modelos, controladores, servicios locales).
* Cuando no necesitas pasar un objeto ya existente desde C++.

---

## 🧩 5️⃣ (Bonus) `qmlRegisterSingletonInstance()` / `qmlRegisterSingletonType()`

```cpp
qmlRegisterSingletonInstance("MyApp", 1, 0, "AppSettings", &settings);
```

### 💡 Qué hace

* Exponer **una sola instancia global** accesible en todo QML:

  ```qml
  Text { text: AppSettings.username }
  ```
* Alternativa moderna a `setContextProperty`.

### ✅ Cuándo usar

* Para **configuración global**, managers únicos o acceso compartido (ej. `ThemeManager`, `Settings`).

---

## 📊 Cuadro resumen

| Caso de uso          | Mecanismo Qt                     | Se usa para...                | Ejemplo QML                 | Comentario                             |
| -------------------- | -------------------------------- | ----------------------------- | --------------------------- | -------------------------------------- |
| Datos reactivos      | `Q_PROPERTY`                     | Exponer valores que cambian   | `text: controller.username` | Actualiza automáticamente con `NOTIFY` |
| Acciones / lógica    | `Q_INVOKABLE`                    | Llamar funciones desde QML    | `controller.saveData()`     | No reactivo, solo ejecución            |
| Instancia global C++ | `setContextProperty()`           | Pasar objetos creados en C++  | `controller.doSomething()`  | Sencillo, ideal para controladores     |
| Tipos instanciables  | `qmlRegisterType()`              | Crear objetos C++ desde QML   | `MyObject {}`               | Reutilizable, modular                  |
| Singleton global     | `qmlRegisterSingletonInstance()` | Compartir una instancia única | `AppSettings.value`         | Moderno y limpio                       |

---

## 🧠 Recomendación general

* 🟢 **Datos ↔ UI** → usa `Q_PROPERTY`
* 🟡 **Acciones / comandos** → usa `Q_INVOKABLE`
* 🔵 **Controlador o servicio global** → usa `setContextProperty()` o `qmlRegisterSingletonInstance()`
* 🟣 **Tipos reutilizables** → usa `qmlRegisterType()`

---

*(Opcional: se puede complementar con un diagrama visual de flujo entre C++ y QML para ilustrar bindings y llamadas.)*
