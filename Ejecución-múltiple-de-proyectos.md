## Configuración para la solución **SolutionBackEnd**
***
La solución contiene 3 proyectos web y, para poder **depurar el FrontEnd desde Angular**, deben estar c**orriendo los 3 de forma simultanea** ya se comunican entre estos y el FrontEnd utiliza en diferente momentos para realizar sus procesos.

El **componente de login**, utiliza los 3 desde antes de iniciar sesión.

## Instrucciones para establecer varios proyectos de inicio

1. En el Explorador de soluciones, seleccione la solución (el nodo superior).
1. Pulse el menú de contexto del nodo de solución (clic con el botón derecho) y, después, pulse Propiedades. Aparecerá el cuadro de diálogo Páginas de propiedades de la solución.
1. Expanda el nodo Propiedades comunes y pulse Proyecto de inicio.
1. Seleccione la opción Proyectos de inicio múltiples y establezca las acciones en iniciar.
1. Se debe de dar un orden de inicio a los proyectos por la dependencia que tienen entre ellos. En la siguiente imagen se muestra el orden correcto y aprobado.
![Orden de ejecución de Proyectos](https://cgi.melody-milano.com.mx/github/OrdenEjecucionProyectos.PNG)




[Referencia bibliográfica](https://docs.microsoft.com/es-es/visualstudio/ide/how-to-set-multiple-startup-projects?view=vs-2019)