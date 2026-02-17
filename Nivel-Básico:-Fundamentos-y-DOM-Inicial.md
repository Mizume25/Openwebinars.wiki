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
*Implementación de funciones convencionales + actualización a tiempo real de variables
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

````



