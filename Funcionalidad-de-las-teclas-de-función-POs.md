# Funcionalidad de las teclas de función

En el siguiente archivo se encuentran todas las teclas de función definidas de forma hardcode.
* src\app\Models\General\ConfiguracionBoton.ts

> Si desea integrar un nuevo botón, a parte de la base de datos se debe de agregar a este archivo. 

El formato del archivo para la configuración de los botones es en arreglo tipo json y maneja subdocumentos, en estos subdocumentos las teclas función "F" se reinician nuevamente dentro del subdocumento "configuracionSubBotones: []"

Las viewchild o controladores hijos actualizan el estatus de la botonera con lo siguiente:

  `this.botonesSub = this._dataTransfer.$coordinadorFuncionesBotoneraPagos.subscribe(tipo => {`
      `this.selectOperation(tipo);`
    `});`