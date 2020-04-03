## Archivo Web.Config
***
### Proyectos Web Afectados
* Project.Services
* Project.ServicesSecurityWCF
* Project.POSUpdaterServices
***
Todas las cadenas de conexión incluidas en el archivo **Web.config** de los proyectos que apunten a la bases de datos **PosMilano** deben usar como usuario a la cuenta **_PosMilano_** ya que la contraseña va cifrada y el proceso para cifrar las contraseñas no esta disponible o expuesto para hacer cambios de forma temporal.