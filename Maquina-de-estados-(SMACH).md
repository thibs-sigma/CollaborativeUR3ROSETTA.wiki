# Introducción 

- Todas las tareas a realizar y el complejo comportamiento del robot se regulan gracias a una máquina
de estado, que está disponible bajo el framework ROS como el paquete SMACH. Este paquete permite,
igual que para procesos de automatización, lanzar varios códigos, llamados estados, dependiendo de las condiciones y del éxito (o no) de los estados anteriores, sin ningún acción del usuario.

- Para más detalles, por favor consulte la sección [Referencias](./Maquina-de-estados-(SMACH)#Referencias) de este wiki.

# Arquitectura

La figura siguiente muestra la arquitectura de la maquina de estados desarrollada.

![SMACH view](img/smach_021219.jpg)

Las ellipses representan los nodos, o acciónes sucesivas, mientras que la flechas representan las transiciones entre las acciónes.

# Código

- El código se encuentra con el nombre `sm_ur3_simu_menu.py`.
- Se puede lanzarlo manualmente con `rosrun smach_ur3_simu sm_ur3_simu_menu.py`

# References

- SMACH ROS wiki: http://wiki.ros.org/smach