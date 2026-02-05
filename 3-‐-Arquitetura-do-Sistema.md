# Diagrama da Arquitetura

```mermaid
flowchart LR
    %% =========================
    %% CLIENTE
    %% =========================
    Client["Browser<br/>(Client)"]

    %% =========================
    %% CAMADA WEB
    %% =========================
    subgraph WEB["Web Layer"]
        Controller["Spring MVC<br/>Controllers"]
        View["Thymeleaf<br/>Templates"]
    end

    %% =========================
    %% CAMADA FACADE
    %% =========================
    subgraph FACADE["Facade Layer"]
        Facade["Facades"]
        Mapper["MapStruct<br/>Mappers"]
        DTO["DTOs"]
    end

    %% =========================
    %% CAMADA CORE
    %% =========================
    subgraph CORE["Core / Domain Layer"]
        Service["Domain Services"]
        Entity["Entities<br/>(JPA)"]
    end

    %% =========================
    %% CAMADA PERSISTÊNCIA
    %% =========================
    subgraph PERSISTENCE["Persistence Layer"]
        Repository["Spring Data JPA<br/>Repositories"]
        Hibernate["Hibernate"]
    end

    %% =========================
    %% INFRA
    %% =========================
    subgraph INFRA["Infrastructure"]
        Flyway["Flyway<br/>Migrations"]
        Database["H2 / PostgreSQL<br/>Database"]
    end

    %% =========================
    %% RELACIONAMENTOS
    %% =========================
    Client --> Controller
    Controller --> View
    Controller --> Facade
    Facade --> Mapper
    Mapper --> DTO
    Facade --> Service
    Service --> Entity
    Service --> Repository
    Repository --> Hibernate
    Hibernate --> Database
    Flyway --> Database


```

# Diagrama de Classe

```mermaid
classDiagram
    %% =========================
    %% ENUMS
    %% =========================
    class OrderStatus {
        <<enumeration>>
        OPEN
        IN_PREPARATION
        COMPLETED
        CANCELED
    }

    class ProductType {
        <<enumeration>>
        STARTER
        MAIN_DISH
        BEVERAGE
    }

    %% =========================
    %% ENTITIES
    %% =========================
    class Order {
        <<entity>>
        Long id
        LocalDateTime orderDateTime
        OrderStatus status
        String notes
    }

    class OrderItem {
        <<entity>>
        Long id
        Integer quantity
        BigDecimal unitPrice
        String notes
    }

    class Product {
        <<entity>>
        Long id
        String name
        String description
        Boolean active
        ProductType productType
    }

    class Category {
        <<entity>>
        Long id
        String name
        ProductType productType
        Integer displayOrder
    }

    class Price {
        <<entity>>
        Long id
        BigDecimal price
        LocalDate startDate
        LocalDate endDate
    }

    class Stock {
        <<entity>>
        Long id
        Integer currentQuantity
        Integer minimumQuantity
    }

    class Tab {
        <<entity>>
        Long id
        Integer number
        String status
    }

    class Customer {
        <<entity>>
        Long id
        String name
    }

    %% =========================
    %% RELATIONSHIPS
    %% =========================
    Tab "1" --> "0..*" Order : has
    Order "1" --> "1..*" OrderItem : contains
    OrderItem "N" --> "1" Product : refers_to
    Product "N" --> "1" Category : belongs_to
    Product "1" --> "0..*" Price : has
    Product "1" --> "1" Stock : controls
    Customer "0..1" --> "0..*" Order : places

```