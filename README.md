# Patrones de Diseño: Chain of Responsibility y Command

Sistema de procesamiento de pedidos con cadena de validación secuencial y operaciones reversibles.

## Descripción

Implementación de dos patrones de comportamiento en una aplicación Spring Boot 3.2:

- **Chain of Responsibility**: Cadena de validadores para pedidos
- **Command Pattern**: Operaciones reversibles (undo/redo)

## Estructura

```
src/main/java/com/universidad/pedidos/
├── PedidosApp.java                  # Aplicación principal
├── modelo/
│   └── Pedido.java                  # Entidad pedido
├── cor/
│   ├── ValidadorPedido.java         # Handler abstracto
│   ├── ValidadorStock.java
│   ├── ValidadorMonto.java
│   └── ValidadorCredito.java
└── command/
    ├── Comando.java                 # Interfaz Command
    ├── ComandoConfirmar.java
    ├── ComandoAplicarDescuento.java
    └── HistorialComandos.java       # Invoker
```

## Requisitos

- Java 17+
- Maven 3.8+
- Spring Boot 3.2.0

## Instalación y Ejecución

### Compilar
```bash
mvn clean package
```

### Ejecutar aplicación
```bash
mvn spring-boot:run
```

### Ejecutar tests
```bash
mvn test
```

## Patrones Implementados

### Chain of Responsibility
Cadena de validadores que procesan secuencialmente un pedido:
1. **ValidadorStock**: Verifica cantidad disponible (máx 10 unidades)
2. **ValidadorMonto**: Verifica monto mínimo ($5000)
3. **ValidadorCredito**: Verifica crédito del cliente

Cada validador se encadena con `setNext()` (Fluent API) y delega al siguiente si la validación es exitosa.

### Command Pattern
Comandos reversibles sobre pedidos:
- **ComandoConfirmar**: Cambia estado a CONFIRMADO, restaura al undo
- **ComandoAplicarDescuento**: Aplica descuento porcentual, restaura total anterior
- **HistorialComandos**: Almacena comandos en Deque y proporciona `deshacer()`

## Ejemplo de Uso

```java
// Construir cadena
ValidadorPedido cadena = new ValidadorStock();
cadena.setNext(new ValidadorMonto()).setNext(new ValidadorCredito());

// Validar
Pedido p = new Pedido("P-001", "PROD-A", 3, 45000.0, true);
if (cadena.validar(p)) {
    historial.ejecutar(new ComandoConfirmar(p));
    historial.ejecutar(new ComandoAplicarDescuento(p, 10));
    historial.deshacer(); // Revierte descuento
}
```

## Tests Unitarios

5 tests con JUnit 5:
- ✓ Pedido válido pasa toda la cadena
- ✓ Rechazo por stock insuficiente
- ✓ Rechazo por monto mínimo
- ✓ Comando Confirmar con undo
- ✓ Comando Descuento con undo

**Ejecutar**: `mvn test` → **BUILD SUCCESS** (5/5 tests)

## Salida de Ejecución

```
--- Validando pedido P-001 ---
[STOCK] OK: 3 unidades disponibles.
[MONTO] OK: total $45000.0 supera el mínimo.
[CREDITO] OK: crédito del cliente aprobado.
Resultado validación: true
[CMD] Pedido P-001 confirmado.
[CMD] Descuento 10% aplicado: $45000,00 → $40500,00
Estado actual: Pedido{id='P-001', estado='CONFIRMADO', total=40500.0}

--- Deshaciendo última acción ---
[UNDO] Descuento revertido: $45000,00 restaurado
Estado después de undo: Pedido{id='P-001', estado='CONFIRMADO', total=45000.0}

--- Validando pedido P-002 (sin crédito) ---
[STOCK] OK: 2 unidades disponibles.
[MONTO] OK: total $30000.0 supera el mínimo.
[CREDITO] RECHAZADO: el cliente no tiene crédito aprobado.
```

## Diagrama de Arquitectura

![Diagrama de Patrones](src/image.png)

