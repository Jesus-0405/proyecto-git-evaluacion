# Proyecto Git Repositorio de práctica para aprender Git y GitHub.


Jesús María Gopar Martínez
13/12/2026
Iniciación en GitHub

Cuestionario teórico

¿Qué problema resuelve un sistema de control de versiones?
Permite registrar cambios en los archivos a lo largo del tiempo, recuperar versiones anteriores si algo falla y evitar que se sobrescriba el trabajo entre colaboradores. 

Diferencia entre:Control de versiones local,Centralizado,Distribuido
Local: Guarda el historial en una base de datos dentro de un único equipo.
Centralizado: Un servidor central almacena los archivos y versiones; los clientes dependen de estar conectados a él.
Distribuido: Cada usuario clona el repositorio completo con todo su historial, pudiendo trabajar sin conexión.

¿Por qué Git es considerado un sistema distribuido?
Porque cada copia local contiene el historial completo del repositorio, lo que permite realizar commits, crear ramas y ver registros sin depender de un servidor central. 

¿Qué significa que Git trabaje con instantáneas y no con diferencias de archivos?
En cada commit, Git guarda una fotografía del estado completo de todos los archivos del proyecto en ese momento (reutilizando enlaces a los archivos sin cambios), en lugar de almacenar solo las líneas modificadas por archivo. 

Ventajas principales de Git frente a otros sistemas de control de versiones
Alta velocidad en operaciones locales, ramas muy ligeras, integridad criptográfica de los datos y capacidad de trabajar offline. 
