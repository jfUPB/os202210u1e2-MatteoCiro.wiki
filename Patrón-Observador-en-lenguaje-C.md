## ¿Qué es el patrón observer en C?
Es un patrón de diseño ó mecanismo de suscripción para dar aviso a varios objetos sobre cualquier evento que le suceda al objeto que están observando.

### Elbaoración del problema
Basados en el programa de Ciro S. Costa se ha creado un patrón en dónde una jirafa ( sujeto ), distraida por estar comiendo es atacada por una hiena que en este caso es el observador.
Mientras que la jirafa come da una señal "ÑamÑam" a la hiena para que ésta pueda ir a hacer el ataque.

## Programa

-Primero, vamos a crear una jirafa para ser observada y una hiena para observar a la jirafa.

-Segundo, el observable (subject) incluye "observer.h" y "subject.h". El observador solo incluye "observer.h". 

-Tercero, la jirafa (sujeto), debe implementar al menos una interfaz del sujeto y dos métodos: "registerObserver" y "unregisterObserver".

-Cuarto,  la hiena (observador) implementa la interfaz del observador y el método "notify", que le avisa cuando se activa un evento que está   observando.


# Resultado
En éste programa tenemos dos animales, cada uno de ellos define un método que se activará cuando una jirafa come ('ÑamÑam').
En otras palabras tenemos un sujeto que es a quien los demás quieren oir, y una hiena que implementa un método que se activa al esuchar a la girafa comer ('ÑamÑam').