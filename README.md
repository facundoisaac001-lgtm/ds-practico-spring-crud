# Trabajo Practico: API REST CRUD con Spring Boot y Kotlin

## Objetivo

Construir una API REST completa para gestionar un **Inventario de Instrumentos Musicales** utilizando Spring Boot y Kotlin, siguiendo un enfoque guiado por tests (TDD).

Al finalizar este TP, el estudiante sera capaz de:

- Comprender el uso de **anotaciones** en Kotlin para Spring
- Implementar el patron **Null Safety** con tipos nullable (`?`)
- Crear endpoints RESTful para operaciones CRUD
- Utilizar MockMvc para testing de controladores

---

## Dominio: Inventario de Instrumentos Musicales

Se gestionara una unica entidad: **Instrumento** con los siguientes campos:

- `id`: Int (obligatorio)
- `nombre`: String (obligatorio)
- `descripcion`: String? (opcional)

---

## Seccion 0: Capsule Teorica

### 0.1 Anotaciones en Kotlin y Spring

Las **anotaciones** son metadatos que se agregan al codigo para proporcionar informacion adicional al compilador o al framework. En Spring, las anotaciones le dicen al framework como gestionar las clases.

**Sintaxis:**

```kotlin
@NombreDeAnotacion
class MiClase
```

**Anotaciones fundamentales de Spring:**

| Anotacion                | Proposito                                                |
| ------------------------ | -------------------------------------------------------- |
| `@SpringBootApplication` | Marca la clase principal de la aplicacion                |
| `@RestController`        | Marca una clase como controlador REST                    |
| `@GetMapping`            | Mapea solicitudes GET a un metodo                        |
| `@PostMapping`           | Mapea solicitudes POST a un metodo                       |
| `@PutMapping`            | Mapea solicitudes PUT a un metodo                        |
| `@DeleteMapping`         | Mapea solicitudes DELETE a un metodo                     |
| `@RequestBody`           | Indica que el parametro viene del cuerpo de la solicitud |
| `@PathVariable`          | Indica que el parametro viene de la URL                  |
| `@Service`               | Marca una clase como servicio de negocio                 |

**Ejemplo de uso:**

```kotlin
@RestController
@RequestMapping("/api/instrumentos")
class InstrumentoControlador(
    @Autowired private val servicio: InstrumentoServicio
) {
    @GetMapping("/{id}")
    fun buscarPorId(@PathVariable id: Int): ResponseEntity<Instrumento> {
        return ResponseEntity.ok(Instrumento(1, "Guitarra", null))
    }
}
```

---

### 0.2 Null Safety en Kotlin

Kotlin tiene un sistema de **Null Safety** integrado en el tipo de datos. Por defecto, ninguna variable puede ser `null`. Para permitir valores nulos, se usa el simbolo `?`.

**Tipos nullable:**

```kotlin
// Esta variable puede contener un String o null
var descripcion: String? = null

// Esta variable SIEMPRE tendra un String (nunca null)
var nombre: String = "Guitarra"
```

**Acceso seguro con `?`:**

```kotlin
val descripcion: String? = null

// Acceso seguro: retorna null en lugar de lanzar excepcion
val longitud = descripcion?.length

// Operador Elvis: valor por defecto si es null
val longitud = descripcion?.length ?: 0
```

**En funciones:**

```kotlin
// Esta funcion puede retornar null
fun buscarPorId(id: Int): Instrumento? {
    return instrumentos.find { it.id == id }
}
```

---

## Seccion 1: El Modelo

### Requerimiento

Crear la clase de dominio `Instrumento` que represente un instrumento musical.

**Reglas:**

- `id`: tipo `Int`, obligatorio
- `nombre`: tipo `String`, obligatorio
- `descripcion`: tipo `String?` (nullable), opcional

### Implementacion

```kotlin
package etec.crud.model

data class Instrumento(val id: Int, var nombre: String, var descripcion: String?)
```

---

## Seccion 2: El Servicio (Logica de Negocio)

### Requerimiento

Crear la clase `InstrumentoServicio` que gestione una lista en memoria (`MutableList`) con las operaciones CRUD.

**Operaciones requeridas:**

- `guardar(instrumento: Instrumento): Instrumento` - Agrega un instrumento
- `listarTodos(): List<Instrumento>` - Lista todos los instrumentos
- `buscarPorId(id: Int): Instrumento?` - Busca por ID (nullable!)
- `actualizar(id: Int, instrumento: Instrumento): Instrumento?` - Actualiza (nullable!)
- `eliminar(id: Int): Boolean` - Elimina (retorna true/false)

### Implementacion

```kotlin
package etec.crud.service

import etec.crud.model.Instrumento
import org.springframework.stereotype.Service

@Service
class InstrumentoServicio {
    private val instrumentos = mutableListOf<Instrumento>()

    fun guardar(instrumento: Instrumento): Instrumento {
        instrumentos.add(instrumento)
        return instrumento
    }

    fun listarTodos(): List<Instrumento> = instrumentos.toList()

    fun buscarPorId(id: Int): Instrumento? {
        return instrumentos.find { it.id == id }
    }

    fun actualizar(id: Int, instrumento: Instrumento): Instrumento? {
        val indice = instrumentos.indexOfFirst { it.id == id }
        if (indice == -1) return null
        instrumentos[indice] = instrumento
        return instrumento
    }

    fun eliminar(id: Int): Boolean {
        return instrumentos.removeIf { it.id == id }
    }
}
```

---

## Seccion 3: El Controlador (API REST)

### Requerimiento

Crear el controlador REST `InstrumentoControlador` con los siguientes endpoints:

| Metodo | Endpoint                 | Descripcion                  | Estado de exito                |
| ------ | ------------------------ | ---------------------------- | ------------------------------ |
| GET    | `/api/instrumentos`      | Lista todos los instrumentos | 200 OK                         |
| GET    | `/api/instrumentos/{id}` | Obtiene uno por ID           | 200 OK / 404 Not Found         |
| POST   | `/api/instrumentos`      | Crea un nuevo instrumento    | 201 Created / 400 Bad Request  |
| PUT    | `/api/instrumentos/{id}` | Actualiza un instrumento     | 200 OK / 400 Bad Request / 404 Not Found |
| DELETE | `/api/instrumentos/{id}` | Elimina un instrumento       | 204 No Content / 404 Not Found |

**Validacion:** El campo `nombre` no puede estar vacio en POST y PUT.

### Implementacion

```kotlin
package etec.crud.controller

import etec.crud.model.Instrumento
import etec.crud.service.InstrumentoServicio
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.DeleteMapping
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.PostMapping
import org.springframework.web.bind.annotation.PutMapping
import org.springframework.web.bind.annotation.RequestBody
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/api/instrumentos")
class InstrumentoControlador(
    @Autowired private val servicio: InstrumentoServicio
) {

    @GetMapping
    fun listarTodos(): List<Instrumento> {
        return servicio.listarTodos()
    }

    @GetMapping("/{id}")
    fun buscarPorId(@PathVariable id: Int): ResponseEntity<Instrumento> {
        val instrumento = servicio.buscarPorId(id)
        return if (instrumento == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(instrumento)
        }
    }

    @PostMapping
    fun crear(@RequestBody instrumento: Instrumento): ResponseEntity<Instrumento> {
        if (instrumento.nombre.isBlank()) {
            return ResponseEntity.badRequest().build()
        }
        val guardado = servicio.guardar(instrumento)
        return ResponseEntity.status(201).body(guardado)
    }

    @PutMapping("/{id}")
    fun actualizar(@PathVariable id: Int, @RequestBody instrumento: Instrumento): ResponseEntity<Instrumento> {
        if (instrumento.nombre.isBlank()) {
            return ResponseEntity.badRequest().build()
        }
        val actualizado = servicio.actualizar(id, instrumento)
        return if (actualizado == null) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.ok(actualizado)
        }
    }

    @DeleteMapping("/{id}")
    fun eliminar(@PathVariable id: Int): ResponseEntity<Void> {
        val eliminado = servicio.eliminar(id)
        return if (!eliminado) {
            ResponseEntity.notFound().build()
        } else {
            ResponseEntity.noContent().build()
        }
    }
}
```

---

## Comandos para Ejecutar los Tests

Desde la raiz del proyecto:

```bash
# Ejecutar todos los tests
./mvnw test

# Ejecutar solo los tests de una seccion especifica
./mvnw test -Dtest=InstrumentoTests
./mvnw test -Dtest=InstrumentoServicioTests
./mvnw test -Dtest=InstrumentoControladorTests
```

---

## Criterios de Aprobacion

Para aprobar este TP, debes:

1. **Seccion 1:** Los tests de `InstrumentoTests` pasan (verde)
2. **Seccion 2:** Los tests de `InstrumentoServicioTests` pasan (verde)
3. **Seccion 3:** Los tests de `InstrumentoControladorTests` pasan (verde)

Todos los tests deben estar en verde para considerar el TP como aprobado.

---

## Estructura de Archivos

```
crud/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── kotlin/etec/crud/
│   │   │   ├── CrudApplication.kt
│   │   │   ├── model/
│   │   │   │   └── Instrumento.kt
│   │   │   ├── service/
│   │   │   │   └── InstrumentoServicio.kt
│   │   │   └── controller/
│   │   │       └── InstrumentoControlador.kt
│   │   └── resources/
│   │       └── application.yaml
│   └── test/
│       └── kotlin/etec/crud/
│           ├── CrudApplicationTests.kt
│           ├── model/
│           │   └── InstrumentoTests.kt
│           ├── service/
│           │   └── InstrumentoServicioTests.kt
│           └── controller/
│               └── InstrumentoControladorTests.kt
└── README.md
```

---

## Recursos Adicionales

- [Kotlin Null Safety](https://kotlinlang.org/docs/null-safety.html)
- [Spring Boot Annotations](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#boot-features-annotations)
- [MockMvc Testing](https://spring.io/guides/gs/testing-web/)



---

# RESPUESTAS DE LOS DESAFIOS

Todo lo nuevo va **al final de la clase, antes de la ultima `}`** del archivo, salvo:

- El Desafio 3, que **reemplaza** metodos que ya existen en `InstrumentoControlador.kt`.
- El Desafio 4, que va **arriba de cada funcion** de `InstrumentoServicio.kt`.

Los tests se corren con `./mvnw test` (en Windows: `.\mvnw.cmd test`).

---

## DESAFIO 1: Busqueda por nombre

**Archivo: `InstrumentoControlador.kt`**, arriba de todo, junto a los otros imports:

```kotlin
import org.springframework.web.bind.annotation.RequestParam
```

**Archivo: `InstrumentoServicio.kt`**, al final de la clase:

```kotlin
    fun buscarPorNombre(nombre: String): List<Instrumento> {
        return instrumentos.filter {
            it.nombre.contains(nombre, ignoreCase = true)
        }
    }
```

**Archivo: `InstrumentoControlador.kt`**, al final de la clase:

```kotlin
    @GetMapping("/buscar")
    fun buscarPorNombre(@RequestParam nombre: String): List<Instrumento> {
        return servicio.buscarPorNombre(nombre)
    }
```

### Test unitario Desafio 1

**Archivo: `InstrumentoSevicioTests.kt`**, al final de la clase:

```kotlin
    @Test
    fun `buscar por nombre debe devolver cuantos instrumentos hay con ese nombre`() {
        servicio.guardar(Instrumento(id = 1, nombre = "Guitarra", descripcion = null))
        servicio.guardar(Instrumento(id = 2, nombre = "Piano", descripcion = null))
        servicio.guardar(Instrumento(id = 3, nombre = "guitarra Electrica", descripcion = null))

        val resultado = servicio.buscarPorNombre("guitarra")
        assertEquals(2, resultado.size)
    }
```

### Test de integracion Desafio 1

**Archivo: `InstrumentoControladorTests.kt`**, al final de la clase:

```kotlin
    @Test
    fun `GET buscar por nombre debe retornar lista vacia cuando no hay resultados`() {
        every {
            instrumentoServicio.buscarPorNombre("Inexistente")
        } returns emptyList()

        api
            .get("/api/instrumentos/buscar?nombre=Inexistente")
            .andExpect {
                status { isOk() }
                jsonPath("$") { isArray() }
                jsonPath("$") { isEmpty() }
            }

        verify(exactly = 1) {
            instrumentoServicio.buscarPorNombre("Inexistente")
        }
    }
```

---

## DESAFIO 2: Conteo

**Archivo: `InstrumentoServicio.kt`**, al final de la clase:

```kotlin
    fun contarInstrumentos(): Int {
        return instrumentos.size
    }
```

**Archivo: `InstrumentoControlador.kt`**, al final de la clase (devuelve `{"total": N}`):

```kotlin
    @GetMapping("/contar")
    fun contarInstrumentos(): ResponseEntity<Map<String, Int>> {
        return ResponseEntity.ok(mapOf("total" to servicio.contarInstrumentos()))
    }
```

### Test unitario Desafio 2

**Archivo: `InstrumentoSevicioTests.kt`**, al final de la clase:

```kotlin
    @Test
    fun `contar instrumentos debe devolver la cantidad total de instrumentos`() {
        servicio.guardar(Instrumento(id = 1, nombre = "Guitarra", descripcion = null))
        servicio.guardar(Instrumento(id = 2, nombre = "Piano", descripcion = null))

        val resultado = servicio.contarInstrumentos()
        assertEquals(2, resultado)
    }
```

### Test de integracion Desafio 2

**Archivo: `InstrumentoControladorTests.kt`**, al final de la clase:

```kotlin
    @Test
    fun `GET contar debe retornar el total de instrumentos`() {
        every {
            instrumentoServicio.contarInstrumentos()
        } returns 2

        api
            .get("/api/instrumentos/contar")
            .andExpect {
                status { isOk() }
                jsonPath("$.total") { value(2) }
            }

        verify(exactly = 1) {
            instrumentoServicio.contarInstrumentos()
        }
    }
```

---

## DESAFIO 3: Validacion de ID positivo

**Archivo: `InstrumentoControlador.kt`**. Reemplazar estos tres metodos completos donde estan. Cada uno cambia el tipo de retorno a `ResponseEntity<Any>` y suma el `if (id <= 0)` al principio.

`buscarPorId`:

```kotlin
    @GetMapping("/{id}")
    fun buscarPorId(@PathVariable id: Int): ResponseEntity<Any>{
        if (id <= 0) return ResponseEntity.badRequest().body(mapOf("error" to "ID debe ser un número positivo"))
        val instrumento = servicio.buscarPorId(id)
        if (instrumento == null) return ResponseEntity.notFound().build()
        return ResponseEntity.ok(instrumento)
    }
```

`eliminar`:

```kotlin
    @DeleteMapping("/{id}")
    fun eliminar(@PathVariable id: Int): ResponseEntity<Any>{
        if (id <= 0) return ResponseEntity.badRequest().body(mapOf("error" to "ID debe ser un número positivo"))
        val eliminado = servicio.eliminar(id)
        if (eliminado == false) return ResponseEntity.notFound().build()
        return ResponseEntity.noContent().build()
    }
```

`poner`:

```kotlin
    @PutMapping("/{id}")
    fun poner(@PathVariable id: Int, @RequestBody instrumento: Instrumento): ResponseEntity<Any>{
        if (id <= 0) return ResponseEntity.badRequest().body(mapOf("error" to "ID debe ser un número positivo"))
        if (instrumento.nombre.isBlank()) return ResponseEntity.badRequest().build()
        val put = servicio.actualizar(id, instrumento)
        if (put == null) return ResponseEntity.notFound().build()
        return ResponseEntity.ok(put)
    }
```

### Tests de integracion Desafio 3

**Archivo: `InstrumentoControladorTests.kt`**, al final de la clase.

Cuando el id es 0:

```kotlin
    @Test
    fun `GET buscar por id debe retornar 400 cuando el id es cero`() {
        api
            .get("/api/instrumentos/0")
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }

    @Test
    fun `PUT actualizar debe retornar 400 cuando el id es cero`() {
        api
            .put("/api/instrumentos/0") {
                contentType = MediaType.APPLICATION_JSON
                content = """{"id": 0, "nombre": "Guitarra", "descripcion": null}"""
            }
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }

    @Test
    fun `DELETE eliminar debe retornar 400 cuando el id es cero`() {
        api
            .delete("/api/instrumentos/0")
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }
```

Cuando el id es negativo:

```kotlin
    @Test
    fun `GET buscar por id debe retornar 400 cuando el id es negativo`() {
        api
            .get("/api/instrumentos/-1")
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }

    @Test
    fun `PUT actualizar debe retornar 400 cuando el id es negativo`() {
        api
            .put("/api/instrumentos/-1") {
                contentType = MediaType.APPLICATION_JSON
                content = """{"id": -1, "nombre": "Guitarra", "descripcion": null}"""
            }
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }

    @Test
    fun `DELETE eliminar debe retornar 400 cuando el id es negativo`() {
        api
            .delete("/api/instrumentos/-1")
            .andExpect {
                status { isBadRequest() }
                jsonPath("$.error") {
                    value("ID debe ser un número positivo")
                }
            }
    }
```

---

## DESAFIO 4: Documentacion con comments (Puntos Extra)

**Archivo: `InstrumentoServicio.kt`**. Cada bloque va **justo arriba** de su funcion, sin lineas en blanco en el medio.

Arriba de `fun guardar`:

```kotlin
    /**
     * Agrega un instrumento al inventario en memoria.
     *
     * @param instrumento el instrumento a guardar.
     * @return el mismo instrumento que se guardó.
     *
     * Ejemplo:
     * ```
     * val servicio = InstrumentoServicio()
     * servicio.guardar(Instrumento(1, "Guitarra", "Acustica"))
     * servicio.listarTodos().size   // 1
     * ```
     */
```

Arriba de `fun listarTodos`:

```kotlin
    /**
     * Lista todos los instrumentos del inventario.
     *
     * @return la lista de instrumentos; vacía si no hay ninguno.
     *
     * Ejemplo:
     * ```
     * val servicio = InstrumentoServicio()
     * servicio.listarTodos()   // []
     * servicio.guardar(Instrumento(1, "Piano", null))
     * servicio.listarTodos()   // [Instrumento(id=1, nombre=Piano, descripcion=null)]
     * ```
     */
```

Arriba de `fun buscarPorId`:

```kotlin
    /**
     * Busca un instrumento por su ID.
     *
     * @param id identificador del instrumento.
     * @return el instrumento encontrado, o `null` si no existe.
     *
     * Ejemplo:
     * ```
     * servicio.guardar(Instrumento(1, "Guitarra", null))
     * servicio.buscarPorId(1)     // Instrumento(id=1, nombre=Guitarra, descripcion=null)
     * servicio.buscarPorId(999)   // null
     * ```
     */
```

Arriba de `fun actualizar`:

```kotlin
    /**
     * Reemplaza un instrumento existente por uno nuevo.
     *
     * @param id identificador del instrumento a actualizar.
     * @param instrumento los nuevos datos.
     * @return el instrumento actualizado, o `null` si el ID no existe.
     *
     * Ejemplo:
     * ```
     * servicio.guardar(Instrumento(1, "Guitarra", null))
     * servicio.actualizar(1, Instrumento(1, "Guitarra Acustica", "Fender"))
     * servicio.actualizar(999, Instrumento(999, "Test", null))   // null
     * ```
     */
```

Arriba de `fun eliminar`:

```kotlin
    /**
     * Elimina un instrumento por su ID.
     *
     * @param id identificador del instrumento a eliminar.
     * @return `true` si se eliminó, `false` si no existía.
     *
     * Ejemplo:
     * ```
     * servicio.guardar(Instrumento(1, "Guitarra", null))
     * servicio.eliminar(1)     // true
     * servicio.eliminar(1)     // false
     * ```
     */
```
