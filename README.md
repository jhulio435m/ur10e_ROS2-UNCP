# Digital Twin: UR10e Robotic Arm Integration with ROS2 and Unity

![Badge de Licencia](https://img.shields.io/badge/License-MIT-green.svg) ![Badge de ROS2](https://img.shields.io/badge/ROS2-Jazzy-blue) ![Badge de Unity](https://img.shields.io/badge/Unity-6.3LTS-black) ![Badge de Docker](https://img.shields.io/badge/Docker-Enabled-blue)

## Descripción General

This project implements a high-fidelity robotic simulation environment using **Unity** as a physics and visualization engine, connected via **ROS 2** for inter-node control and communication. The environment is designed for reproducibility on **Ubuntu**, incorporating **Docker** for deployment support.

## Índice

- Descripción General
- Características
- Estructura del Repositorio
- Requisitos Previos
- Instalación y Configuración
- Notas
- Licencia

## Características

- Real-time physics simulation using Unity.
- Bidirectional communication via ROS-TCP-Connector.
- Containerized development environment (Docker).
- Implementation of navigation, vision, and control algorithms within ROS 2 nodes.

## Estructura del Repositorio

- `ur10e/`: Unity Project Directory.
- `README.md`: Comprehensive installation and usage guide.

## Requisitos Previos

Before proceeding, ensure your system meets the following hardware and software requirements.

### Sistema Operativo

- **Ubuntu** 22.04 LTS (recommended) / 20.04 LTS (compatible), native or via WSL2.

### Software Base

- **Git**: Version control system.
- **Docker Engine** and **Docker Compose**: Container orchestration.
  - *Recommended Version:* 20.10+
- **Unity Hub**: Unity editor version management.
  - *Editor Version:* 6.3 LTS
- **ROS 2 Jazzy**: Required for running native nodes outside containers.

## Instalación y Configuración

Follow these steps to set up the development environment.

### 1) Instalación de ROS 2 (Jazzy)

To install the "Jazzy" distribution of ROS 2 on Ubuntu via Debian packages, refer to the official documentation:

* **Link:** [ROS 2 Installation Guide on Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)
* **Instructions:** Ensure UTF-8 locale configuration, add ROS 2 repositories, and execute the installation command.

### 2) Instalación de Xacro (ROS 2 Jazzy)

To facilitate the creation and maintenance of URDF files (robot models), install Xacro:

```bash
sudo apt update
sudo apt install ros-jazzy-xacro
```

### Configuración Automática del Entorno

To automatically load ROS 2 environment variables upon opening a new terminal, add the instruction to your user's configuration file:

* **Purpose:** Eliminates the need to manually `source` the setup file in each new console.
* **Instructions:** Execute the following command to append the line to your `.bashrc` file:

```bash
#cerrar todas las terminales luego de ejecutar esto
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
```

### 3) Instalación de Drivers de Universal Robots

To establish communication and control with robots (real or simulated), install the official drivers for ROS 2 Jazzy:

* **Description:** Installs the `ros-jazzy-ur` meta-package, which includes robot drivers, URDF descriptions, and communication tools.
* **Instructions:** Execute the following command to install the controllers:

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

To install the Docker engine on Ubuntu, refer to the official guide:

* **Link:** [Docker Installation Guide for Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
* **Instructions:** Follow the commands listed on the page step-by-step.

### 5) Configuración de Docker e Inicio de URSim

Once Docker is installed, configure user permissions and start the Universal Robots simulator (E-Series) using the following commands:

* **Configuration:** Allows Docker execution without `sudo` and downloads the necessary image.
* **Instructions:** Copy and paste the following block into your terminal. **Note:** If this is the first time adding your user to the `docker` group, you may need to restart your session.

```bash
# 1. Add the current user to the Docker group. You must log out or restart the computer to proceed to step 2.
sudo usermod -aG docker $USER
```
```bash
# 2. Download the simulator image (E-Series)
docker pull universalrobots/ursim_e-series
```
```bash
# 3. Execute the simulator
# VNC Access: port 5900 | Web Access: port 6080
docker run --rm -it -p 5900:5900 -p 6080:6080 --name ursim universalrobots/ursim_e-series
```

### 6) Instalación de Unity Hub

If using WSL, skip this step and install Unity Hub directly on Windows.
To install Unity Hub on your Linux distribution, follow the detailed steps in the official manual:

* **Link:** [Unity Hub Installation Guide](https://docs.unity3d.com/hub/manual/InstallHub.html#install-hub-linux)
* **Instructions:** You will need to add the official Unity Technologies repository to your system and then install the package using your package manager.

### 7) Instalación de URDF Importer en Unity

To import URDF files into Unity, install the official `URDF-Importer` package from the package manager:

* **Repository:** [Unity-Technologies/URDF-Importer](https://github.com/Unity-Technologies/URDF-Importer)
* **Instructions:** In Unity, navigate to **Window > Package Manager**, click the **+** button (top-left corner), select **"Add package from git URL..."**, and paste the following address:

```text
https://github.com/Unity-Technologies/URDF-Importer.git?path=/com.unity.robotics.urdf-importer#v0.5.2
```

### 8) Clonar el Repositorio

```bash
git clone https://github.com/jhulio435m/ur10e_FIS-UNCP.git
cd ur10e_FIS-UNCP
```

## Notas

- User must log out and log back in for Docker group permissions to take effect after executing `sudo usermod -aG docker $USER`.
- URSim exposes:
  - VNC: `localhost:5900`
  - Web: `http://localhost:6080`

## Licencia

MIT