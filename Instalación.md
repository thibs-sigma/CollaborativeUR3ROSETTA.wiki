## Dependencias (a instalar por separado, antes de compilar el proyecto)

- Ubuntu 16.04 LTS + ROS Kinetic
- MoveIt! (`sudo apt install ros-kinetic-moveit*`)
- Python (probado con Python 3.5.2 + 2.7.12, funcionando con Python 2.7.12)
- OpenCV (probado con `OpenCV 3.3.1-dev`)
- V-REP PRO EDU 3.6.2 (instrucciones y descargado http://www.coppeliarobotics.com/downloads.html)

# Creación del ROS Workspace

- `git clone` ese repo en tu carpeta personal (`home`)
- Compila con `catkin_make`
- Añade `source /home/YOUR_USERNAME/CollaborativeUR3ROSETTA/devel/setup.bash` a tu archivo `.bashrc`
