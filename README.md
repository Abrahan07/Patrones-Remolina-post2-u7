# Módulo de Productos — Arquitectura Hexagonal (Ports & Adapters)

**Unidad 7 · Post-Contenido 2 · Patrones de Diseño de Software**  
Universidad de Santander (UDES) · Ingeniería de Sistemas · 2026

---

## ¿Qué es la Arquitectura Hexagonal?

La arquitectura hexagonal (también llamada **Ports & Adapters**) fue propuesta por Alistair Cockburn. Su objetivo principal es **aislar el dominio de negocio** de cualquier detalle técnico externo (frameworks, bases de datos, protocolos HTTP, etc.), de modo que el núcleo de la aplicación pueda probarse y evolucionar de forma independiente.

---

## Diagrama de Capas y Puertos

```
┌─────────────────────────────────────────────────────────┐
│                    ADAPTADORES (Driving)                 │
│                                                          │
│   [HTTP Request]  ──►  ProductoController.java           │
│                         (adapter/in/web)                 │
└─────────────────────┬───────────────────────────────────┘
                      │  Llama a puertos de ENTRADA
                      ▼
┌─────────────────────────────────────────────────────────┐
│                    DOMINIO (Núcleo puro)                 │
│                                                          │
│   Puertos de entrada (interfaces):                       │
│     ├── CrearProductoUseCase                             │
│     ├── ListarProductosUseCase                           │
│     └── ActualizarStockUseCase                           │
│                                                          │
│   Servicio de dominio:                                   │
│     └── ProductoDomainService  (implementa los puertos)  │
│                                                          │
│   Modelo:                                                │
│     └── Producto.java  (POJO sin anotaciones externas)   │
│                                                          │
│   Puerto de salida (interfaz):                           │
│     └── ProductoRepositoryPort                           │
└─────────────────────┬───────────────────────────────────┘
                      │  Implementado por adaptador de SALIDA
                      ▼
┌─────────────────────────────────────────────────────────┐
│                  ADAPTADORES (Driven)                    │
│                                                          │
│   ProductoRepositoryAdapter.java  (adapter/out/persistence)│
│     ├── ProductoJpaEntity.java    (entidad JPA)          │
│     └── ProductoJpaRepository     (Spring Data)          │
│                                                          │
│                    [Base de datos H2]                    │
└─────────────────────────────────────────────────────────┘
```

### Regla de dependencias

> El dominio **no conoce** a los adaptadores. Los adaptadores **sí conocen** al dominio.  
> Esto garantiza que el núcleo de negocio sea completamente independiente del framework.

---

## Estructura de Paquetes

```
com.example.hexagonal/
├── domain/
│   ├── model/
│   │   └── Producto.java                  ← Entidad de dominio (sin anotaciones JPA)
│   ├── port/
│   │   ├── in/
│   │   │   ├── CrearProductoUseCase.java
│   │   │   ├── ListarProductosUseCase.java
│   │   │   └── ActualizarStockUseCase.java
│   │   └── out/
│   │       └── ProductoRepositoryPort.java
│   └── service/
│       └── ProductoDomainService.java     ← Implementa puertos de entrada
├── adapter/
│   ├── in/
│   │   └── web/
│   │       └── ProductoController.java    ← Adaptador REST (driving)
│   └── out/
│       └── persistence/
│           ├── ProductoJpaEntity.java     ← Entidad JPA (solo aquí)
│           ├── ProductoJpaRepository.java
│           └── ProductoRepositoryAdapter.java
├── config/
│   └── BeanConfiguration.java            ← Wiring de Spring
└── HexagonalApplication.java
```

---

## Prerrequisitos

| Herramienta | Versión |
|-------------|---------|
| Java JDK | 17 o superior |
| Spring Boot | 3.x |
| Maven | 3.8+ |
| Base de datos | H2 (embebida, sin configuración adicional) |

---

## Instrucciones de Ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/Abrahan07/Patrones-Remolina-post2-u7.git
cd Patrones-Remolina-post2-u7
```

### 2. Compilar el proyecto

```bash
mvn clean package
```

### 3. Ejecutar la aplicación

```bash
mvn spring-boot:run
```

La aplicación quedará disponible en `http://localhost:8080`.

---

## Endpoints Disponibles

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| GET | `/api/productos` | Lista todos los productos |
| GET | `/api/productos/{id}` | Busca un producto por ID |
| POST | `/api/productos` | Crea un nuevo producto |
| PATCH | `/api/productos/{id}/stock?cantidad=N` | Reduce el stock de un producto |

---

## Pruebas con curl

### Listar productos
```bash
curl -i http://localhost:8080/api/productos
```

### Crear un producto
```bash
curl -i -X POST http://localhost:8080/api/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Laptop","descripcion":"Laptop gaming","precio":2500000,"stock":10}'
```

### Reducir stock
```bash
curl -i -X PATCH "http://localhost:8080/api/productos/1/stock?cantidad=3"
```

### Reducir stock con cantidad mayor al disponible (error controlado)
```bash
curl -i -X PATCH "http://localhost:8080/api/productos/2/stock?cantidad=999"
```

---

## Capturas de Evidencia

### 1. GET /api/productos — 200 OK

![GET lista de productos](docs/listar-produc.png)

Retorna la lista de productos almacenados en la base de datos H2 embebida.

### 2. POST /api/productos — 201 Created

![POST crear producto](docs/Crear-produc.png)

Crea un nuevo producto. El dominio valida que el precio sea mayor a cero antes de persistir.

### 3. PATCH /api/productos/{id}/stock — Error de stock insuficiente

![PATCH stock insuficiente](docs/Error-stock.png)

Cuando la cantidad solicitada supera el stock disponible, el dominio lanza `StockInsuficienteException`. La lógica de validación vive en `Producto.java`, no en el adaptador.

---
