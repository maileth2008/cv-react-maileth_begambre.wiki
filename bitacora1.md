Welcome to the proyecto.maileth_read-vite wiki!

Actividad: GA1-220501096-03-AA1-EV03

Nombre: maileth begambre movilla

Programa: Análisis y Desarrollo de Software

Ficha: 3223873

Instructor: luis fernando

Fecha: 16/11/2025


## # 1. INTRODUCCIÓN

Esta bitácora describe el proceso de aprendizaje relacionado con el manejo práctico del gestor de dependencias npm en los entornos Node.js y JavaScript.
El objetivo principal es instalar, configurar y utilizar npm para gestionar paquetes, dependencias, scripts y mantenimiento de un proyecto.

A partir de las guías, se desarrollaron paso a paso las actividades indicadas en el Taller práctico de npm, donde se creó una aplicación CLI llamada TODO-CLI como escenario de práctica.

desarrollo
### 2.1. Inicialización del proyecto con npm

Se creó la carpeta del proyecto:

mkdir todo-cli
cd todo-cli


Se inicializó npm con los valores por defecto:

npm init -y


 Esto generó el archivo package.json, donde se registran dependencias y configuración del proyecto.

### 2.2. Instalación de dependencias
 Dependencias locales:

Se instalaron paquetes necesarios para la aplicación:

npm install inquirer chalk


 Estas dependen de la ejecución del proyecto.

 Dependencias de desarrollo:

Se instalaron herramientas para pruebas y validación de código:

npm install --save-dev jest eslint


 Solo se usan durante el desarrollo.

 Dependencias globales:

Se instaló nodemon globalmente:

npm install -g nodemon


Disponible en cualquier proyecto del sistema.

### 2.3 Gestión y visualización de paquetes

Para ver dependencias locales instaladas:

npm list --depth=0


Para ver dependencias globales:

npm list -g --depth=0


Para instalar una versión específica:

npm install chalk@4.1.0

### 2.4 Scripts y actualizaciones

Se creó la estructura:

todo-cli/
 ├─ src/
 │   └─ index.js
 ├─ package.json
 └─ package-lock.json


En package.json se agregó:

"scripts": {
  "start": "node src/index.js",
  "dev": "nodemon src/index.js"
}


Para correr la app:

npm start


### Para usar nodemon:

npm run dev

### Actualizaciones:

Ver dependencias desactualizadas:

npm outdated


### Actualizar:

npm update


Actualizar una específica:

npm update chalk


Instalar la última versión:

npm install chalk@latest

### 2.5 Limpieza y mantenimiento

Desinstalar un paquete:

npm uninstall chalk


Borrar node_modules:

rm -rf node_modules
npm install


 Esto resuelve problemas de dependencias corruptas.

## 3. RESULTADO DEL EJERCICIO PRÁCTICO TODO-CLI

Se creó un archivo src/index.js con una funcionalidad simple:

 Pedir al usuario ingresar una tarea
 Guardarla en memoria
 Mostrar tareas agregadas

### Ejemplo:

import inquirer from "inquirer";

let tasks = [];

async function main() {
  const answer = await inquirer.prompt([
    {
      type: "input",
      name: "task",
      message: "Ingresa una nueva tarea:"
    }
  ]);

  tasks.push(answer.task);
  console.log("\nTareas actuales:");
  console.log(tasks);
}

main();

## 4. CONCLUSIONES

npm es una herramienta fundamental en el ecosistema JavaScript.

Permite instalar, actualizar y eliminar dependencias de manera simple.

El archivo package.json actúa como el corazón del proyecto.

Los scripts npm permiten automatizar tareas comunes.

Con nodemon se agiliza el desarrollo al recargar el código automáticamente.

Es importante diferenciar entre dependencias locales, de desarrollo y globales.

Dominar npm permite trabajar con frameworks modernos como React, Vite o Next.js.