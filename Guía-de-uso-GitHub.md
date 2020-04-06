## git init
Inicia un repositorio vacío. La aplicación o archivos que deseamos subir deben estar dentro del directorio junto con el archivo .gitignore, ejemplo:

![Ejemplo de estructura de directorio](https://cgi.melody-milano.com.mx/github/EjemploDirectorio.PNG)
> El archivo .gitignore sirve para indicar todos los archivos que no queremos que se incluyan al repositorio, como por ejemplo los archivos compilados o la carpeta de bin o debug.

## git add -A
Agrega todos los arhivos nuevos al stage. Lo que deben de recordar es que siempre que se agregue una archivo nuevo se debe de ejecutar este comando.

## git config --global user.name "ocervantes"
## git config --global user.email "omar.cervantes.milano@outlook.com"
	git config --global -e // Validar configuraciones globales
	:q
### git add -A // Agregar archivos al stage
### # git s //Verificar archivos añadidos al stage