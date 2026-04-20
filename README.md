# Arquitectura Hexagonal con Spring Boot

## 1. Descripción
Módulo de gestión de productos implementado con **Arquitectura Hexagonal (Ports & Adapters)** usando Java 17, Spring Boot 3.x y H2. El dominio es completamente independiente de Spring y JPA.

---

## 2. Tecnologías

| Tecnología | Versión |
|------------|---------|
| Java | 17 |
| Spring Boot | 3.x |
| Spring Data JPA | 3.x |
| H2 Database | en memoria |
| Maven | 3.8+ |

---

## 3. Cómo ejecutar

```bash
# Clonar el repositorio
git clone https://github.com/Johan09CD/Carre-o-post2-u7-Patrones.git

# Compilar
mvn clean package

# Ejecutar
mvn spring-boot:run
```

La aplicación queda disponible en `http://localhost:8080`

---

## 6. Endpoints

| Método | URL | Descripción | Respuesta |
|--------|-----|-------------|-----------|
| GET | `/api/productos` | Listar todos | 200 OK |
| GET | `/api/productos/{id}` | Buscar por ID | 200 / 404 |
| POST | `/api/productos` | Crear producto | 201 Created |
| PATCH | `/api/productos/{id}/stock?cantidad=N` | Reducir stock | 200 / 400 |

---

## 7. Pruebas con curl

```bash
# Listar productos
curl http://localhost:8080/api/productos

# Crear producto
curl -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","descripcion":"Laptop gamer","precio":2500000,"stock":10}'

# Buscar por ID
curl http://localhost:8080/api/productos/1

# Reducir stock
curl -X PATCH "http://localhost:8080/api/productos/1/stock?cantidad=3"

# Error: stock insuficiente (400)
curl -X PATCH "http://localhost:8080/api/productos/1/stock?cantidad=999"
```

---

## 8. Capturas de Pruebas

---
### Proyecto compilado con éxito
![ ](img/Compilación.png)

---
### GET
![ ](img/Get.png)

---
### POST
![ ](img/Post.png)

---
### PATCH
![ ](img/Patch.png)

---

## 9. Principios Aplicados

- El dominio **no importa** ninguna clase de `org.springframework` ni `jakarta.persistence`
- `ProductoDomainService` se puede instanciar en JUnit sin `@SpringBootTest`
- `BeanConfiguration` es el único punto donde Spring conecta el dominio con los adaptadores
- Los adaptadores traducen entre el mundo externo y el dominio mediante mapeo explícito