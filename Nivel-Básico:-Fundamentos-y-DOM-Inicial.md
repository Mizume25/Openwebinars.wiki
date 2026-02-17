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

## Generador de Frases Web - [Act 2](https://gnivicelaportafolio.rf.gd/Basicas/Act2/Act2.html)
Manejo de un array y su recorrido mediante la función Math.floor + Math.random. y actualización del contenido
Hasta el momento solo uso de funciones anónimas.

## Operaciones varias - [Act 3](https://gnivicelaportafolio.rf.gd/Basicas/Act3/Act3.html)
*Modificación completa de varias inputs HTML: buttons, inputs, selects/options
*Implementación de funciones convencionales + actualización a tiempo real de variables`
* Conversiones de tipado, estructuras de control, método de alert
* Métodos de temporización

````
// Evento click del botón calcular
calculateBtn.addEventListener("click", function() {
    // 1. Obtener valores de los inputs como strings
    const firstValueStr = firstNumberInput.value;
    const secondValueStr = secondNumberInput.value;
    
    // 2. Convertir strings a números (float para decimales)
    const num1 = parseFloat(firstValueStr);
    const num2 = parseFloat(secondValueStr);
    
    // 3. Obtener la operación seleccionada
    const operation = operationSelect.value;
    
    // 4. Validar que los números sean válidos
    if (isNaN(num1) || isNaN(num2)) {
        alert("Por favor, ingresa números válidos en ambos campos");
        return; // Detener ejecución si hay error
    }
    
    // 5. Realizar cálculo
    const result = calculateOperation(num1, num2, operation);
    
    // 6. Mostrar resultado
    showResult(result);
});
-------------------
starTimeOutbtn.addEventListener("click", function () {
    
    // 1. OBTENER el tiempo del input (esto te faltaba)
    let time = Number(timeingImput.value);
    
    // 2. Validar
    if (time <= 0) {
        alert("Ingresa un tiempo válido");
        return;
    }
    
    // 3. Guardar el intervalo en una variable GLOBAL para poder pararlo
    if (window.miIntervalo) {
        clearInterval(window.miIntervalo); // Parar cualquier temporizador previo
    }
    
    // 4. Iniciar el temporizador
    window.miIntervalo = setInterval(function() {
        // Calcular minutos y segundos actuales
        let minutos = Math.floor(time / 60);
        let segundos = time % 60;
        
        // Mostrar
        DisplayTime.textContent = `${minutos}:${segundos.toString().padStart(2, '0')}`;
        
        // Reducir tiempo
        time--;
        
        // Detener cuando llegue a 0
        if (time < 0) {
            clearInterval(window.miIntervalo);
            DisplayTime.textContent = "00:00";
            DisplayTime.style.color = "red";
            alert("¡TIEMPO!");
        }
    }, 100);

});
````
## Deserialización de JSON - [Act 4](https://gnivicelaportafolio.rf.gd/Basicas/Act4/Act4.html)
* Implementación de throw new Error
* Implementación de fetch()
* Renderizado web dinámico y pequeño 
````
fetch("Act4.json")
.then(answer => {
    if (!answer.ok) throw new Error('Error al cargar JSON') 
    return answer.json();
})
.then(data => {
    list = data;
    let html = ``;
    data.forEach(item => {
        html += `<li data-id="${item.id}">${item.id}. ${item.tarea}</li>`;
    });

    displayTask.innerHTML = html;

}).catch(err => {
    console.log("ERROR",err);
});
````
## Cards - [Act 5](https://gnivicelaportafolio.rf.gd/Basicas/Act5/Act5.html)
* Construcción de cards estáticos 
* Manipulación de Select 

## San Valentin- [Extra](https://gnivicelaportafolio.rf.gd/Basicas/Extra/Invitacion.html)
* Implementación de onmouseenter
* Array recorrido modular 
* Implementación de función autoinvocada.

