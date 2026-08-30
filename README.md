# Sistema de Gestión de Restaurante

**Estudiante:** Antony Jordano Defaz Diaz  
**Materia:** Programación Orientada a Objetos  
**Semestre:** Segundo Semestre - UEA Tecnologías de la Información  

---

## 🚀 Novedades y Actualizaciones del Proyecto

* **Encapsulamiento y Validaciones:** Métodos getters y setters integrados en todos los modelos (`Producto`, `Usuario`, `Venta`).
* **Sincronización de Persistencia JSON:** Métodos `a_diccionario()` e `instanciadores` unificados en la capa de servicios.
* **Control de Stock Dinámico:** Descuento automático de stock al efectuar ventas y validación de disponibilidad en tiempo real.
* **Estructura Modular:** Organización limpia en arquitectura por capas (`modelos/`, `servicios/` y punto de entrada `main.py`).

## 1. Descripción del Sistema
El **Sistema de Gestión de Restaurante** es una aplicación de consola desarrollada en Python orientada a objetos (POO). Permite administrar los productos del menú (registro, búsqueda, actualización, eliminación y listado), así como la gestión de usuarios y la consulta de categorías únicas de platillos.

---

## 2. Estructura del Proyecto

## 📁 Estructura del Proyecto

```text
SEMANA11/
└── restaurante_app/
    ├── datos/
    │   ├── productos.json
    │   ├── usuarios.json
    │   └── ventas.json
    ├── modelos/
    │   ├── __init__.py
    │   ├── producto.py
    │   ├── usuario.py
    │   └── venta.py
    ├── servicios/
    │   ├── __init__.py
    │   ├── archivo_servicio.py
    │   └── restaurante.py
    ├── main.py
    └── README.md

📌 Funcionalidades Principales
Gestión de Productos: Registro, consulta, actualización de precios/stock e inventario.

Gestión de Usuarios: Registro de clientes con ID único y consulta de historial.

Gestión de Ventas: Realización de ventas con cálculo de total, verificación de usuario, descuento de stock e historial por cliente.

Persistencia Automatizada: Carga e inserción transparente en archivos JSON locales dentro de restaurante_app/datos/.


