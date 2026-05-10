# 🐾 PetStore API Tests – Jakarta EE + Karate Framework

![Java](https://img.shields.io/badge/Java-11+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Jakarta EE](https://img.shields.io/badge/Jakarta_EE-JAX--RS-FF6C37?style=for-the-badge)
![Karate](https://img.shields.io/badge/Karate-1.4.0-00BCD4?style=for-the-badge)
![JUnit](https://img.shields.io/badge/JUnit-5.9.3-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

> Proyecto de pruebas de integración para la **PetStore API** usando **Karate Framework** con **JUnit 5**, sobre una base de **Jakarta EE (JAX-RS)**. Incluye un endpoint REST propio y el runner de pruebas para usuarios.

---

## 🏗️ Estructura del Proyecto

```
petstore-api-tests/
└── src/
    ├── main/java/org/espe/petstoreapitests/
    │   ├── HelloApplication.java     # Configuración JAX-RS (@ApplicationPath /api)
    │   └── HelloResource.java        # Endpoint GET /api/hello-world
    ├── main/resources/META-INF/
    │   └── beans.xml                 # CDI Jakarta EE
    └── test/java/
        └── UsersRunner.java          # Runner JUnit 5 para pruebas de usuarios
```

---

## 📡 Endpoint REST Propio

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| `GET` | `/api/hello-world` | Verificación del servidor | `Hello, World!` |

```bash
curl http://localhost:8080/api/hello-world
# → Hello, World!
```

---

## 🐕 API Externa Probada – PetStore

Las pruebas Karate apuntan a la API pública de PetStore:

**Base URL:** `https://petstore.swagger.io/v2`

| Recurso | Endpoints principales |
|---|---|
| 🐾 **Pet** | `/pet`, `/pet/{id}`, `/pet/findByStatus` |
| 🛒 **Store** | `/store/order`, `/store/inventory` |
| 👤 **User** | `/user`, `/user/{username}`, `/user/login` |

---

## 🧪 Pruebas con Karate

Karate permite escribir pruebas de API en lenguaje natural tipo BDD sin código Java adicional.

### Ejemplo de prueba `.feature`

```gherkin
Feature: PetStore Users API

  Background:
    * url 'https://petstore.swagger.io/v2'

  Scenario: Crear un nuevo usuario
    Given path '/user'
    And request { id: 1, username: 'roberto', email: 'rt@espe.edu.ec' }
    When method POST
    Then status 200

  Scenario: Obtener usuario por username
    Given path '/user/roberto'
    When method GET
    Then status 200
    And match response.username == 'roberto'

  Scenario: Eliminar usuario
    Given path '/user/roberto'
    When method DELETE
    Then status 200
```

### Runner JUnit 5

```java
@Karate.Test
Karate testUsers() {
    return Karate.run("users").relativeTo(getClass());
}
```

---

## 🛠️ Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Java | 11+ | Lenguaje principal |
| Jakarta EE (JAX-RS) | Latest | API REST propia |
| Karate | 1.4.0 | Framework de pruebas BDD para APIs |
| JUnit | 5.9.3 | Motor de ejecución de pruebas |
| Maven | 3.9.6 | Gestión de dependencias |

---

## 🚀 Compilar y Ejecutar

### Prerrequisitos
- Java 11+
- Maven 3.9+
- Conexión a internet (para consumir la API de PetStore)

```bash
# Clonar el repositorio
git clone https://github.com/roberto1831/petstore-api-tests-karate.git
cd petstore-api-tests-karate

# Compilar
mvn clean compile

# Ejecutar pruebas
mvn test

# Ver reporte de pruebas
# Los reportes Karate se generan en: target/karate-reports/
```

---

## 📊 Reportes

Karate genera automáticamente reportes HTML detallados en:

```
target/karate-reports/
├── karate-summary.html    # Resumen ejecutivo
└── *.html                 # Detalle por feature
```

---

## 👤 Autor

**Ing. Roberto Toapanta**  
📍 Quito, Ecuador  
🔗 [GitHub](https://github.com/roberto1831) · [LinkedIn](https://linkedin.com/in/roberto1831)

---

## 📄 Licencia

Uso académico / demostrativo.
