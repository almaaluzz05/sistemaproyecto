# 🧩 Actividad 5: Modelado de Datos con Estructuras (`struct`) y Punteros en C++

**Materia:** Laboratorio de Programación (LPR)  
**Institución:** Escuela de Educación Secundaria Técnica N.º 1 "Eduardo Ader" — Vicente López  
**Curso:** 5.º 3.ª B  
**Estudiante:** Alma Lazarte  

---

## 📋 Descripción del Proyecto

Este proyecto implementa el uso de **estructuras de datos (`struct`)** y **punteros** en **C++** para organizar, almacenar y modificar información en memoria de forma eficiente. El programa modela una entidad (`EntidadProyecto`), envía su dirección de memoria física a una función externa mediante el operador de dirección (`&`) y carga sus atributos utilizando el operador flecha (`->`).

### Conceptos Técnicos Aplicados:
* **Estructuras (`struct`):** Agrupación de distintos tipos de datos (`int`, `char[]`, `float`) bajo una misma entidad lógica.
* **Paso por Referencia mediante Punteros:** Modificación directa de la estructura original en la memoria RAM utilizando su dirección física (`&miEntidad`).
* **Operador Flecha (`->`):** Acceso y asignación directa a los miembros de la estructura a través de un puntero (`ptr->id`, `ptr->nombre`, `ptr->metrica`).
* **Gestión de Buffer de Entrada:** Limpieza del flujo de entrada con `cin.ignore()` antes de utilizar `cin.getline()` para capturar cadenas de texto con espacios sin errores.

---

## 📂 Estructura del Repositorio

```text
/actividad5-struct-punteros/
├── .gitignore                          # Exclusiones de configuración (.vscode) y ejecutables (.exe)
├── LICENSE                             # Archivo de licencia de uso académico
├── README.md                           # Documentación principal del repositorio
├── docs/
│   └── Manual_Programador_Actividad5.md # Manual técnico detallado del proyecto
└── src/
    └── main.cpp                        # Código fuente principal en C++
```

---

## 🚀 Compilación y Ejecución

### Opción 1: Entorno Local (Windows con VS Code y G++ / MinGW)
Abrí la terminal integrada (`Ctrl + Ñ`) ubicada en la raíz del proyecto y ejecutá:

1. **Compilar el programa:**
   ```powershell
   g++ src/main.cpp -o src/sistemaproyecto.exe
   ```

2. **Ejecutar la aplicación:**
   ```powershell
   .\src\sistemaproyecto.exe
   ```

### Opción 2: Compilador Online (OnlineGDB)
Si no contás con el compilador G++ instalado localmente:
1. Copiá el código fuente de `src/main.cpp`.
2. Pegalo en [OnlineGDB C++ Compiler](https://onlinegdb.com).
3. Presioná **Run** (F9) para compilar y probar la carga de datos en consola.

---

## 🖥️ Ejemplo de Salida en Consola

```text
=====================================================
  MODELADO STRUCT - ESTUDIANTE: Alma Lazarte 
=====================================================

--- INGRESO DE DATOS MEDIANTE OPERADOR FLECHA ---
=> Ingrese el ID de la entidad (entero): 15
=> Ingrese el Nombre o Descripcion: Sensor de humedad
=> Ingrese la Metrica de Operacion (decimal/float): 38.5

=== DATOS VERIFICADOS EN LA MEMORIA RAM ===
ID Registrado:     15
Nombre Registrado: Sensor de humedad
Metrica Guardada:  38.5
Direccion RAM Hexadecimal: 0x61fdf0
=====================================================
```

---

## 🔗 Relación con el Proyecto Integrador Anual (P.I.A.)

La arquitectura implementada en este ejercicio sienta las bases para el manejo de componentes de hardware y sensores dentro del Proyecto Integrador Anual, permitiendo encapsular identificadores, descripciones y lecturas en tiempo real dentro de estructuras optimizadas en memoria.
