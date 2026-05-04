MEMORIA DINAMICA Y ESTATICA

La principal diferencia radica en el momento de asignación y la flexibilidad del tamaño: la memoria estática se asigna en tiempo de compilación con un tamaño fijo y permanente, mientras que la memoria dinámica se asigna en tiempo de ejecución (heap) y puede cambiar de tamaño según sea necesario.

Principales diferencias:

    * Asignación: La estática ocurre al compilar el programa; la dinámica durante la ejecución.
    * Tamaño: La estática es fija (ej. un arreglo int arr[10]); la dinámica es flexible y se ajusta con funciones como malloc/new.
    * Ubicación: La estática se almacena en el stack o área de datos; la dinámica se almacena en el heap.
    * Gestión: La estática es automática; la dinámica requiere gestión manual (o del recolector de basura) para liberar la memoria.
    * Velocidad: La memoria estática es más rápida de acceder y gestionar, mientras que la dinámica puede ser más lenta debido a la gestión de memoria durante la ejecución.

¿Cuándo usar cada una?

    - Estática: Ideal para cuando se conoce el tamaño de los datos de antemano y no cambiará, ofreciendo mejor rendimiento.
    - Dinámica: Necesaria cuando el tamaño de los datos depende de la entrada del usuario o se necesita flexibilidad para modificar el uso de memoria en tiempo real.