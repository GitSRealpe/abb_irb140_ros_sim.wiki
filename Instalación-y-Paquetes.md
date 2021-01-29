paquetes a instalar y para que sirve cada uno

clonar el repo
***

## ROS
Se tiene versión tanto como para `ros-kinetic` en Ubuntu 16.04 asi como para `ros-noetic` en Ubuntu 20.04. Las diferencias son mínimas, ya que la mayoria del código está escrito en C++ el cual es indiferente de la version de ROS asi como la de Ubuntu.

Los paquetes necesarios simplemente deben llevar el nombre de la distro sobre la cual se trabaje; como ejemplo se tiene la base del proyecto: ROS, el cual se instala según es indicado aquí:\
_Nota: Se recomienda instalar la version full `ros-desktop-full`_\
[Kinetic](http://wiki.ros.org/kinetic/Installation/Ubuntu)\
[Noetic](http://wiki.ros.org/noetic/Installation/Ubuntu)

## MoveIt
ros-kinetic-moveit
ros-kinetic-moveit-visual-tools

## ROS-Industrial y driver ABB
Este proyecto es creado entorno a el robot industrial de 6 ejes [IRB-140](https://new.abb.com/products/robotics/es/robots-industriales/irb-140), producto de ABB Robotics. Para su _control_ es necesario tener los paquetes que implmentan la comunicación con el controlador del robot, estos son `abb driver` y el paquete de `ros-industrial`.

### ABB Driver

Para `Kinetic`, instalar según la [página](http://wiki.ros.org/abb_driver), con el comando `apt-get install ros-kinetic-abb`.
Para Noetic
Links
https://github.com/ros-industrial/abb_driver
http://wiki.ros.org/abb_driver
