Ces frameworks proposent des fonctions prêtes à l’emploi ou une interface de programmation d’applications  Application Programming Interface (API) regroupant des algorithmes couramment utilisés,
qui peuvent être intégrés à notre programme afin de nous aider à développer rapidement nos applications.
ROS est un framework open source conçu pour développer des applications logicielles pour robots.
Il fournit un ensemble de bibliothèques spécifiques à la robotique, d’outils logiciels ainsi que des implémentations des capacités de haut niveau du robot.
Il existe deux versions principales de ROS : ROS 1 et ROS 2. ROS 1 est une version héritée ,
tandis que ROS 2 est la version la plus récente.
ROS 1 est entièrement pris en charge sur les systèmes d’exploitation basés sur Linux, 
alors que ROS 2 est compatible avec Windows, Linux et macOS.

Infrastructure de communication inter-processus (IPC) Inter-Process Communication (IPC) Infrastructure : Programmer des robots signifie simplement créer différentes applications sur l’ordinateur du robot afin d’accomplir diverses tâches. 
Cet ordinateur peut disposer d’un système d’exploitation tel qu’Ubuntu/Linux. Les capteurs et actionneurs du robot sont connectés à cet ordinateur via USB ou d’autres interfaces. 
Il peut être nécessaire d’écrire plusieurs programmes ROS, appelés également nœuds ROS, dans le système d’exploitation pour acquérir et traiter les données des capteurs, puis envoyer des commandes de contrôle aux actionneurs.
Développer un seul programme qui gère toutes les tâches du robot n’est pas une bonne approche, car cela augmente la complexité du programme et rend le débogage difficile. C’est là que ROS intervient.
Les bibliothèques ROS fournissent différentes API permettant la communication entre ces programmes exécutés sur le système d’exploitation. 
Ainsi, nous pouvons exécuter plusieurs nœuds ROS dans le système, qui communiquent entre eux afin d’assurer l’ensemble des opérations du robot.
Cette infrastructure IPC est la caractéristique la plus importante de ROS 1 et ROS 2. Toutefois, l’infrastructure IPC de ROS 2 diffère de celle de ROS 1. ROS 2 utilise des composants logiciels de communication plus récents et plus fiables, ce qui améliore les performances globales du robot.

Réutilisabilité et modularité : Les logiciels développés par d’autres peuvent être facilement réutilisés dans nos applications. 
C’est l’une des fonctionnalités les plus utiles de ROS, car elle évite de réinventer la roue et permet de gagner du temps de développement. 
Les packages ROS sont conçus de manière modulaire, et il en existe plus de 10 000, développés par Open Robotics et la communauté ROS. Chaque package remplit une ou plusieurs fonctions.
Nous pouvons réutiliser n’importe lequel de ces packages dans la pile logicielle de notre robot et réduire considérablement le temps de développement.
Par exemple, si nous devons fusionner une liste de scans laser provenant du robot, nous pouvons utiliser le package laser_scan_merger [3] et l’intégrer à notre application robotique.


https://www.ros.org/ 
https://www.openrobotics.org/
https://roscon.ros.org/
https://github.com/ros2/rviz
https://github.com/ros-visualization/rqt
https://nav2.org/
https://moveit.picknik.ai/
https://opencv.org/
https://pointclouds.org/
https://www.open3d.org/
https://www.ros.org/blog/community/
https://discourse.ros.org/
https://robotics.stackexchange.com/
https://www.ros.org/blog/discord/
https://www.linkedin.com/company/willow-garage/
https://wiki.ros.org/Distributions
https://docs.ros.org/en/jazzy/Releases.html
https://docs.ros.org/en/jazzy/Installation/DDS-Implementations.html
https://www.dds-foundation.org/
https://www.omg.org/
https://www.cloudflare.com/en-gb/learning/network-layer/internet-protocol/
https://www.researchgate.net/
https://www.rti.com/en/
https://www.rti.com/products
https://www.adlinktech.com/en/data-distribution-service
https://www.adlinktech.com/en/vortex-opensplice-data-distribution-service
https://www.eclipse.org/
https://projects.eclipse.org/projects/iot.cyclonedds
https://www.twinoakscomputing.com/
https://www.twinoakscomputing.com/coredx
https://www.eprosima.com/
https://fast-dds.docs.eprosima.com/en/stable/
https://objectcomputing.com/
https://objectcomputing.com/platforms/opendds
https://www.zettascale.tech/
https://cyclonedds.io/
https://zenoh.io/
https://zenoh.io/blog/2023-03-21-zenoh-vs-mqtt-kafka-dds/
https://github.com/ros2/rcl/
https://docs.ros.org/en/jazzy/Concepts/Basic/About-Client-Libraries.html
https://newsroom.eclipse.org/eclipse-newsletter/2023/october/eclipse-zenoh-selected-alternate-ros-2-middleware
https://github.com/christophebedard/rmw_email
https://www.behaviortree.dev/

<img width="974" height="178" alt="image" src="https://github.com/user-attachments/assets/4b4a3400-ca18-456b-b18f-41974e212e39" />


