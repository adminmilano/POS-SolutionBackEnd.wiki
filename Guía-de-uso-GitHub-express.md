## Orden para integración de nuevo proyecto
* **git init** Crear repositorio nuevo
* **git add -A** Agregar archivos nuevos al stage
* **git config --global user.name "ocervantes"** Asignar usuario al repositorio
* **git config --global user.email "omar.cervantes.milano@outlook.com"** Asignar correo del usuario
* **git config --global -e** / Carga y muestra los archivos de configuraciones globales
	* **:q** Salir de la revisión
* **git add -A** Agregar archivos nuevos al stage
* **git s** Verificar archivos añadidos al stage
* **git c "comentario"** Hace un commit
* **git lg** muestra los commits realizados
* **git remote add origin https://github.com/adminmilano/POS-SolutionBackEnd.git** conectarse al repositorio en GitHub
* **git remote -v** Verificar que se este conectando de forma correcta
* **git push -u origin master** Sube el proyecto (archivos) al repositorio  

    > POSIBLE ERROR!!  
    > To https://github.com/adminmilano/POS-SolutionBackEnd.git  
    > ! [rejected]        master -> master (non-fast-forward)  
    > error: failed to push some refs to 'https://github.com/adminmilano/POS-SolutionBackEnd.git'  
    > hint: Updates were rejected because the tip of your current branch is behind  
    > hint: its remote counterpart. Integrate the remote changes (e.g. hint: 'git pull ...') before pushing again.  
    > hint: See the 'Note about fast-forwards' in 'git push --help' for details.

* **git pull origin master --allow-unrelated-histories** Resuelve el error anterior
* **git push -u origin master** Volver a ejecutar



## Notas
> El comando **git s** es un alias de **git status -sb**

> **git c** es un alías de **git commit -am "comentario"**

> **git lg** muestras los últimos commits realizados