# Digital Twin: Brazo Robótico UR10e con ROS2 y Unity

![Badge de Licencia](https://img.shields.io/badge/License-MIT-green.svg) ![Badge de ROS2](https://img.shields.io/badge/ROS2-Jazzy-blue) ![Badge de Unity](https://img.shields.io/badge/Unity-6.3LTS-black) ![Badge de Docker](https://img.shields.io/badge/Docker-Enabled-blue)

## 📖 Descripción General

Este proyecto implementa una simulación robótica de alta fidelidad utilizando **Unity** como motor de física y visualización, conectado mediante **ROS 2** para control y comunicación entre nodos. El entorno está pensado para ser reproducible en **Ubuntu**, incluyendo soporte de despliegue con **Docker**.

## 📌 Índice

- Descripción General
- Características
- Estructura del Repositorio
- Requisitos Previos
- Instalación y Configuración
- Notas
- Licencia

## ✨ Características

- Simulación física en tiempo real con Unity.
- Comunicación bidireccional mediante ROS-TCP-Connector.
- Entorno de desarrollo contenerizado (Docker).
- Algoritmos de navegación/visión/control en nodos ROS 2.

## 🗂️ Estructura del Repositorio

- `My project/`: proyecto de Unity.
- `README.md`: guía de instalación y uso.

## 🛠️ Requisitos Previos

Antes de comenzar, asegúrate de que tu sistema cumpla con los siguientes requisitos de hardware y software.

### Sistema Operativo

- **Ubuntu** 22.04 LTS (recomendado) / 20.04 LTS (compatible), nativo o vía WSL2.

### Software Base

- **Git**: control de versiones.
- **Docker Engine** y **Docker Compose**: orquestación de contenedores.
  - *Versión recomendada:* 20.10+
- **Unity Hub**: gestión de versiones del editor.
  - *Versión del Editor:* 6.3 LTS
- **ROS 2 Jazzy**: necesario para correr nodos nativos fuera de contenedores.

## 🚀 Instalación y Configuración

Sigue estos pasos para levantar el entorno de desarrollo.

### 1) Instalación de ROS 2 (Jazzy)

Para instalar la distribución "Jazzy" de ROS 2 en Ubuntu mediante paquetes Debian, es necesario seguir la documentación oficial:

* **Enlace:** [Guía de instalación de ROS 2 en Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
* **Instrucciones:** Asegúrate de configurar la localización UTF-8, agregar los repositorios de ROS 2 y ejecutar el comando de instalación.

### 2) Instalación de Xacro (ROS 2 Jazzy)

Para facilitar la creación y mantenimiento de archivos URDF (modelos de robots), instala Xacro:

```bash
sudo apt update
sudo apt install ros-jazzy-xacro
```

### Configuración Automática del Entorno

Para cargar las variables de entorno de ROS 2 automáticamente cada vez que abras una nueva terminal, agrega la instrucción al archivo de configuración de tu usuario:

* **Propósito:** Evita tener que escribir `source` manualmente al abrir una nueva consola.
* **Instrucciones:** Ejecuta el siguiente comando para añadir la línea al final de tu archivo `.bashrc`:

```bash
#cerrar todas las terminales luego de ejecutar esto
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

### 3) Instalación de Drivers de Universal Robots

Para establecer la comunicación y control con los robots (reales o simulados), es necesario instalar los drivers oficiales para ROS 2 Jazzy:

* **Descripción:** Instala el meta-paquete `ros-jazzy-ur` que contiene los drivers del robot, descripciones (URDF) y herramientas de comunicación.
* **Instrucciones:** Ejecuta el siguiente comando para instalar los controladores:

```bash
sudo apt-get install ros-jazzy-ur
sudo apt install python3-colcon-common-extensions python3-vcstool
```
```bash
export COLCON_WS=~/workspace/ros_ur_driver
mkdir -p $COLCON_WS/src
cd $COLCON_WS
git clone -b jazzy https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver.git src/Universal_Robots_ROS2_Driver
rosdep init
rosdep update
vcs import src --skip-existing --input src/Universal_Robots_ROS2_Driver/Universal_Robots_ROS2_Driver.jazzy.repos
rosdep update
rosdep install --ignore-src --from-paths src -y
colcon build --cmake-args -DCMAKE_BUILD_TYPE=Release
source install/setup.bash
```

### 4) Instalación de Docker

Para instalar el motor de Docker en Ubuntu, es necesario seguir la guía oficial:

* **Enlace:** [Guía de instalación de Docker para Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
* **Instrucciones:** Sigue paso a paso los comandos listados en la página.

### 5) Configuración de Docker e Inicio de URSim

Una vez instalado Docker, es necesario configurar los permisos de usuario e iniciar el simulador de Universal Robots (E-Series) con los siguientes comandos:

* **Configuración:** Permite ejecutar Docker sin `sudo` y descarga la imagen necesaria.
* **Instrucciones:** Copia y pega el siguiente bloque en tu terminal. **Nota:** Si es la primera vez que añades tu usuario al grupo `docker`, es posible que debas reiniciar tu sesión.

```bash
# 1. Añadir el usuario actual al grupo de Docker, debes de cerrar sesiòn o reinicar el equipo para pasar al paso 2
sudo usermod -aG docker $USER
```
```bash
# 2. Descargar la imagen del simulador (E-Series)
docker pull universalrobots/ursim_e-series
```
```bash
# 3. Ejecutar el simulador
# Acceso VNC: puerto 5900 | Acceso Web: puerto 6080
docker run --rm -it -p 5900:5900 -p 6080:6080 --name ursim universalrobots/ursim_e-series
```

### 6) Instalación de Unity Hub

Si usas WSL omite este paso e instala Unity Hub directamente en Windows
Para instalar Unity Hub en tu distribución de Linux, es necesario seguir los pasos detallados en el manual oficial:

* **Enlace:** [Guía de instalación de Unity Hub](https://docs.unity3d.com/hub/manual/InstallHub.html#install-hub-linux)
* **Instrucciones:** Deberás agregar el repositorio oficial de Unity Technologies a tu sistema y luego instalar el paquete mediante tu gestor de paquetes.

### 7) Instalación de URDF Importer en Unity

Para importar archivos URDF en Unity, instala el paquete oficial `URDF-Importer` desde el administrador de paquetes:

* **Repositorio:** [Unity-Technologies/URDF-Importer](https://github.com/Unity-Technologies/URDF-Importer)
* **Instrucciones:** En Unity, ve a **Window > Package Manager**, haz clic en el botón **+** (esquina superior izquierda), selecciona **"Add package from git URL..."** y pega la siguiente dirección:

```text
https://github.com/Unity-Technologies/URDF-Importer.git?path=/com.unity.robotics.urdf-importer#v0.5.2
```

### 8) Clonar el Repositorio

```bash
git clone https://github.com/jhulio435m/ur10e_FIS-UNCP.git
cd ur10e_FIS-UNCP
```

## 📝 Notas

- Si ejecutas `sudo usermod -aG docker $USER`, cierra sesión y vuelve a entrar para que los permisos tomen efecto.
- URSim expone:
  - VNC: `localhost:5900`
  - Web: `http://localhost:6080`

## 📄 Licencia

MIT