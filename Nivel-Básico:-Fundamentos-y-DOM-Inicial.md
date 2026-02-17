# Nivel básico - Fundamentos
## Interruptor Web - [Act 1](https://gnivicelaportafolio.rf.gd/Basicas/Act1/Act1.html)

La estructura de JavaScript más sencilla posible. 

```

const btn = document.getElementById("theme-toggle"); //Selección de elementos del DOM
const body = document.querySelector("body");

//Modificación
btn.textContent = "off";

//Evento: Quita y modifica la classe
btn.addEventListener('click',function () { 
    body.classList.toggle("light")
    body.classList.toggle("dark");
    
    if (btn.textContent === "on") {
        btn.textContent = "off"
    } else {
        btn.textContent = "on"
    }
});
```

- Modificación de Contenido
- Actualización de estilos

## Interruptor Web - [Act 2](https://gnivicelaportafolio.rf.gd/Basicas/Act2/Act2.html)
Manejo de un array y su recorrido mediante la función Math.floor + Math.random. y actualización del contenido
Hasta el momento solo uso de funciones anónimas.



