<p align="center">
  <img src="docs/assets/banner.svg" alt="Best Fit y Worst Fit: simulador de asignación de memoria. El mismo proceso llena un hueco pequeño en una columna de memoria y deja espacio libre en el hueco grande de la otra." width="100%">
</p>

# Simulador de Best Fit y Worst Fit

[![Demo en GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-lightgrey)](https://joako601.github.io/Simulador-HTML-Interactivo/)
[![Licencia MIT](https://img.shields.io/badge/licencia-MIT-lightgrey)](LICENSE)

Este simulador es una página web que reparte los mismos procesos con dos algoritmos de asignación de
memoria, para quien estudia sistemas operativos.

Muestra los dos resultados lado a lado, así que se ve en qué bloque cae cada proceso y cuál se queda sin
lugar. Es un proyecto escolar de la materia de Sistemas Operativos.

**[Abrir el simulador](https://joako601.github.io/Simulador-HTML-Interactivo/)**

<p align="center">
  <img src="docs/assets/simulacion.png" alt="Ejemplo inicial terminado: Best Fit asigna los cuatro procesos y deja 533 KB libres; Worst Fit asigna tres y deja 959 KB libres" width="640">
</p>

## Los algoritmos

- **Best Fit (mejor ajuste)** coloca el proceso en el bloque más pequeño en el que cabe.
- **Worst Fit (peor ajuste)** lo coloca en el bloque con más espacio libre.

En el ejemplo inicial, Worst Fit pone los procesos de 212 y 112 KB en el bloque de 600 KB. Cuando llega el
de 426 KB, ningún bloque tiene espacio suficiente. Best Fit dejó libre ese bloque y sí puede asignarlo.

## Qué hace

- **Acepta tus datos.** Escribes los tamaños de los bloques y de los procesos, en KB y separados por comas.
- **Avanza solo o paso a paso.** Puedes ver la simulación completa o asignar un proceso cada vez.
- **Muestra cada bloque.** Indica qué procesos contiene, cuánto está usado y cuánto queda libre.
- **Compara los resultados.** Cuenta los procesos asignados y la memoria libre, y resalta en verde el
  algoritmo que dejó menos.

## Inicio rápido

Solo necesitas un navegador. Usa la
[versión publicada](https://joako601.github.io/Simulador-HTML-Interactivo/) o descarga el proyecto y abre
`index.html`:

```bash
git clone https://github.com/Joako601/Simulador-HTML-Interactivo.git
cd Simulador-HTML-Interactivo
```

1. Cambia los tamaños o deja los del ejemplo.
2. Pulsa **Inicializar Memoria**.
3. Pulsa **Ejecutar Simulación** o **Paso a Paso**.

Funciona bien si, con el ejemplo inicial, Best Fit termina con 4 procesos asignados y Worst Fit con 3.

Todo el código está en [`index.html`](index.html): HTML, CSS y JavaScript, sin dependencias.

## Limitaciones conocidas

- Lo que la página llama "fragmentación" es toda la memoria libre, incluidos los bloques sin usar. No
  separa fragmentación interna y externa.
- Los procesos no terminan ni liberan memoria.
- Acepta tamaños negativos, que dan resultados sin sentido.
- Pulsar **Ejecutar Simulación** antes de que termine la anterior mezcla las dos.
- Después de **Limpiar** hay que pulsar **Inicializar Memoria** antes de usar **Paso a Paso**.
- No tiene pruebas automáticas.

## Documentación

- [Actividad escolar](docs/actividad.md): contexto, reflexión y referencias.
- [Uso de IA](docs/uso-de-ia.md): la conversación con ChatGPT declarada para la actividad.

## Autor

**Joaquin Uriona**, Backend Developer Jr. Autor del simulador, desarrollado como proyecto escolar.
[GitHub](https://github.com/Joako601) · [LinkedIn](https://www.linkedin.com/in/joaquin-uriona-3b47133ab/)

## Licencia

Publicado con la [licencia MIT](LICENSE): puedes usar, modificar, distribuir y vender el código si
conservas el aviso de copyright.
