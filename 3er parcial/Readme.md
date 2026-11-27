## ¿Qué se incluye en esta carpeta?

Listas, Recursividad 💀. Arboles es eso.

2025 tomaron cómo armar un arbol en la teoría, como graficarlo, notación Big O no entró.

## Temas teorico 2026
- Listas
  - [x] Listas simplemente enlazadas
  - [x] Listas doblemente enlazadas
  - [x] Listas circulares
  - [ ] 4 casos de **inserción** ordenada y **eliminación**
      - Lista vacía
      - Antes del primer elemento
      - En el medio, caso normal
      - Después del último elemento
  - [ ] Pilas (LIFO) y colas (FIFO)

- Recursividad
  - [ ] Método de las 3 preguntas
    - **Caso base**: ¿Existe una salida no recursiva? ¿Funciona correctamente para ese caso?
    - **Más pequeño**: ¿Cada llamada recursiva se refiere a un caso más pequeño del problema  original?
    - **Caso general**: Suponiendo que la llamada recursiva funciona, ¿la solución es correcta para los casos no base?
  - [x] **Directa** (A llama a A, Ej.: Factorial, Potencia)  o  **Indirecta**(A llama a B, B llama a A, Ej.: Algoritmo EsPar EsImpar)
  - [x] De Cabeza y De Cola
``` 
        Procedimiento De_Cola(n: entero);
            SI n > 0 ENTONCES
                Escribir(n);
                Cuenta(n - 1);
            FIN_SI;
        Fin_procedimiento;      // Output: 3 2 1

        Procedimiento De_Cabeza(n: entero);
            SI n > 0 ENTONCES
                Cuenta(n - 1);
                Escribir(n);
            FIN_SI;
        Fin_procedimiento;      // Output: 1 2 3
``` 
  
- Arboles
  - [x] **Concepto**: Un árbol es una estructura de datos *homogénea*, *dinámica* y *no lineal*.
  - [x] **Vocabulario**: Raíz, padre, hijo, hermanos, hoja, interior, grado de un nodo, grado del arbol, nivel, altura, camino, rama, longitud de camino x, bosque
  - [x] Tipos de arboles, Según la cantidad máxima de hijos: Binario, ternario, n-ario
  - Recorridos:
    - [x] Pre-Orden - RID
    - [x] En-Orden - IRD
    - [x] Post-Orden - IDR


**18/11/2026**: Se tomó mayormente arboles, había que poder saber cantidad de nodos, nivel, altura según los datos que te daban. [[Ver Modelo]](.\3erParcTeoria.pdf)