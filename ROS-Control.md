# Introducción

- Fue necesario desarrollar un controlador de ROS, similar al `ros_control` incluido con Gazebo,
para poder controlar e interactuar con el robot de la misma manera que con otros entornos de simulación.

- Básicamente, es una adaptación directa del ros_control para generar instrucciones de control de las articulaciones comprensible para V-REP y ROS a la vez.  

# Principio de funcionamiento

- ![Diagrama grasping](img/ros_control.png)
  - En nuestro caso, adaptamos el simulador Gazebo con V-REP

# Cómo...

## Lanzar el nodo

- Los nodos de la manipulación se ejecutan automáticamente al lanzamiento de la demo.

- Si por algunas pruebas, necesita lanzar lo manualmente, en un terminal ejecuta:
  - `roslaunch vrep_ros_control vrep_UR.launch`

## Modificaciones

- Lo mejor es seguir las instrucciones en el *README* del repo en Referencias.

- Los códigos relevantes están en la carpeta `vrep_ros_control`:
  - *Hardware interface*: `src/ControlLoop/MyRobot_vrepHW.cpp` y `src/ControlLoop/MyRobot_vrepHW.h` (definición de los *Joints* y de la cinemática del robot) 
  - *Controller*: `control/mr_controller.yaml` (definición de los *Joints* y de la cinemática de los controllers del robot) 
  - Los otros archivos son genéricos y **no se deben modificarlos**

- Después de cada modificación del codigo `.cpp`:
  - se debe compilar el paquete con `catkin_make`
  - luego copiar el archivo plugin `libv_repExtRosControl.so` en la carpeta `CollaborativeUR3ROSETTA/devel/lib`
  - y poner ese plugin en la carpeta raíz de V-REP: `/V-REP_PRO_EDU_V3_6_2_Ubuntu16_04` por ejemplo

# Referencias

- Repositorio `vrep_ros_control_example` de arennuit : https://github.com/arennuit/vrep_ros_control_example/