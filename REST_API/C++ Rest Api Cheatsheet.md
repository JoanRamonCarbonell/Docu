# 🧠 REST API en C++ — Cheatsheet Completo

---

## 🌐 ¿Qué es una REST API?

**REST (Representational State Transfer)** es un estilo de arquitectura para diseñar **servicios web** que permiten la **comunicación entre sistemas** usando el protocolo **HTTP**.

Una **REST API** (o **API RESTful**) es una interfaz que permite a distintas aplicaciones **enviar, recibir o modificar datos** a través de **peticiones HTTP estándar** como `GET`, `POST`, `PUT` y `DELETE`.

---

## 🎯 ¿Para qué sirve?

Una REST API sirve para **intercambiar información entre clientes y servidores** de manera sencilla y escalable.
Algunos ejemplos comunes:

* Una aplicación móvil que obtiene datos desde un servidor.
* Un programa en C++ que envía mediciones de sensores a una base de datos remota.
* Un sistema web que consulta información (por ejemplo, clima o precios) desde otra API externa.

---

## 🧩 ¿Cuándo usar una REST API?

Usa una **REST API** cuando:

* Necesitas **comunicar tu aplicación con un servicio web** o con otro sistema remoto.
* Quieres **integrar componentes escritos en distintos lenguajes**.
* Deseas **acceder o modificar recursos remotos** mediante URLs y JSON.
* Buscas un diseño **simple, rápido y sin estado**, donde cada petición es independiente.

---

## 🔧 Librerías comunes

| Librería           | Descripción                                      | Soporte |
| ------------------ | ------------------------------------------------ | ------- |
| libcurl            | Estándar de facto, muy estable, bajo nivel       | C/C++   |
| cpp-httplib        | Header-only, ligera y moderna                    | C++11+  |
| Boost.Beast        | Parte de Boost, clientes y servidores HTTP/HTTPS | C++11+  |
| RestClient-cpp     | Simple, centrada en cliente REST                 | C++11+  |
| cpr (C++ Requests) | Inspirada en Python requests, moderna y fácil    | C++11+  |

---

## 🧩 Ejemplo 1 — libcurl

```cpp
#include <curl/curl.h>
#include <iostream>
#include <string>

size_t WriteCallback(void* contents, size_t size, size_t nmemb, std::string* output) {
    output->append((char*)contents, size * nmemb);
    return size * nmemb;
}

int main() {
    CURL* curl = curl_easy_init();
    std::string response;

    if (curl) {
        curl_easy_setopt(curl, CURLOPT_URL, "https://jsonplaceholder.typicode.com/posts/1");
        curl_easy_setopt(curl, CURLOPT_WRITEFUNCTION, WriteCallback);
        curl_easy_setopt(curl, CURLOPT_WRITEDATA, &response);

        CURLcode res = curl_easy_perform(curl);
        if (res == CURLE_OK)
            std::cout << response << std::endl;
        else
            std::cerr << "Error: " << curl_easy_strerror(res) << std::endl;

        curl_easy_cleanup(curl);
    }
    return 0;
}
```

**Notas:**

* CURLOPT_URL: define la URL del endpoint.
* CURLOPT_WRITEFUNCTION y CURLOPT_WRITEDATA: capturan la respuesta del servidor.
* CURLOPT_POSTFIELDS: permite enviar datos (para POST o PUT).

---

## 🧩 Ejemplo 2 — cpr

### GET

```cpp
#include <cpr/cpr.h>
#include <iostream>

int main() {
    auto response = cpr::Get(cpr::Url{"https://jsonplaceholder.typicode.com/posts/1"});
    std::cout << response.status_code << std::endl;
    std::cout << response.text << std::endl;
}
```

### POST

```cpp
#include <cpr/cpr.h>
#include <iostream>

int main() {
    auto response = cpr::Post(
        cpr::Url{"https://jsonplaceholder.typicode.com/posts"},
        cpr::Header{{"Content-Type", "application/json"}},
        cpr::Body{"{\"title\":\"foo\", \"body\":\"bar\", \"userId\":1}"}
    );
    std::cout << response.status_code << "\n" << response.text << std::endl;
}
```

### PUT

```cpp
#include <cpr/cpr.h>
#include <iostream>

int main() {
    auto response = cpr::Put(
        cpr::Url{"https://jsonplaceholder.typicode.com/posts/1"},
        cpr::Header{{"Content-Type", "application/json"}},
        cpr::Body{"{\"id\":1, \"title\":\"updated title\", \"body\":\"new content\", \"userId\":1}"}
    );
    std::cout << response.status_code << "\n" << response.text << std::endl;
}
```

### DELETE

```cpp
#include <cpr/cpr.h>
#include <iostream>

int main() {
    auto response = cpr::Delete(cpr::Url{"https://jsonplaceholder.typicode.com/posts/1"});
    std::cout << response.status_code << "\n" << response.text << std::endl;
}
```

---

## 🔐 Autenticación

### Bearer Token

```cpp
auto response = cpr::Get(
    cpr::Url{"https://api.example.com/data"},
    cpr::Header{{"Authorization", "Bearer YOUR_TOKEN_HERE"}}
);
```

### Basic Auth

```cpp
auto response = cpr::Get(
    cpr::Url{"https://api.example.com/secure"},
    cpr::Authentication{"user", "password"}
);
```

---

## 🧱 Métodos REST comunes

| Método | Acción                       | Ejemplo  |
| ------ | ---------------------------- | -------- |
| GET    | Obtener datos                | /users/1 |
| POST   | Crear nuevo recurso          | /users   |
| PUT    | Reemplazar recurso existente | /users/1 |
| PATCH  | Actualizar parcialmente      | /users/1 |
| DELETE | Eliminar recurso             | /users/1 |

---

## 🧰 Manejo de JSON con nlohmann/json

```cpp
#include <nlohmann/json.hpp>
#include <iostream>

using json = nlohmann::json;

int main() {
    json j = {{"name", "Alice"}, {"age", 25}};
    std::cout << j.dump(4) << std::endl;

    std::string data = R"({"id":1,"title":"Hello"})";
    auto parsed = json::parse(data);
    std::cout << parsed["title"] << std::endl;
}
```

---

## ⚙️ Buenas prácticas

* Usa HTTPS siempre que sea posible.
* Controla códigos de estado.
* Implementa timeouts.
* No guardes credenciales en texto plano.
* Usa JSON para enviar/recibir datos estructurados.
* Maneja errores de conexión o timeout.

---

## 🧩 Ejemplo completo (GET con token + parseo JSON)

```cpp
#include <cpr/cpr.h>
#include <nlohmann/json.hpp>
#include <iostream>

using json = nlohmann::json;

int main() {
    auto response = cpr::Get(
        cpr::Url{"https://jsonplaceholder.typicode.com/posts/1"},
        cpr::Header{{"Authorization", "Bearer MY_API_TOKEN"}}
    );

    if (response.status_code == 200) {
        json data = json::parse(response.text);
        std::cout << "Title: " << data["title"] << std::endl;
    } else {
        std::cerr << "Error HTTP: " << response.status_code << std::endl;
    }
}
```

---

## 🧭 Recursos recomendados

* [libcurl documentation](https://curl.se/libcurl/c/)
* [cpr GitHub repo](https://github.com/libcpr/cpr)
* [nlohmann/json GitHub](https://github.com/nlohmann/json)
* [cpp-httplib](https://github.com/yhirose/cpp-httplib)

**Tip:** Para consumir APIs modernas, `cpr` + `nlohmann/json` es la combinación más simple y efectiva.
