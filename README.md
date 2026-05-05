# Snake con React sin build tools

Proyecto de laboratorio hecho con React usando CDN y Babel en el navegador. Todo el juego vive en `index.html`, como pide la consigna, y la lógica principal sigue el estilo trabajado en clase: dirección con flechas, serpiente como arreglo de segmentos y movimiento con `setInterval` dentro de `useEffect`.

## Archivos

- `index.html`: contiene la interfaz, estilos, componentes React y la lógica del juego.
- `README.md`: descripción e instrucciones.

## Cómo jugar

1. Abrir `index.html` en un navegador.
2. Presionar una flecha del teclado para iniciar.
3. Comer la comida para crecer y sumar puntos.
4. Evitar chocar con las paredes o con el propio cuerpo.
5. Usar `Pausar` o `Continuar` si hace falta.
6. Usar el botón `Reiniciar` para empezar de nuevo.

## Componentes incluidos

- `App`
- `Game`
- `Board`
- `Snake`
- `Food`
- `Score`
- `Segment`

## Tecnologías

- React por CDN
- ReactDOM por CDN
- Babel Standalone por CDN

## Funcionalidades

- Movimiento con teclado
- Crecimiento al comer comida
- Detección de colisión con pared
- Detección de colisión consigo misma
- Puntaje y mejor puntaje
- Reinicio de partida
- Aumento gradual de dificultad

## Nota

No se usó Vite, CRA, Webpack ni manipulación manual del DOM.
