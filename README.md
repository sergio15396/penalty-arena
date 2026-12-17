# ⚽ Penalty Arena

Juego de penaltis multijugador en tiempo real. Dos jugadores se enfrentan: cada uno elige cómo chutar y cómo parar, y el servidor resuelve la ronda.

**Demo:** https://penalty-arena.onrender.com

> La demo corre en el plan gratuito de Render: si lleva un rato sin visitas, la primera carga puede tardar unos 30-50 segundos mientras el servidor arranca. Para probarla solo, abre la demo en dos pestañas.

## Cómo se juega

1. Escribe tu nombre y pulsa **Buscar partida**. El servidor te empareja con el siguiente jugador que esté esperando.
2. En cada ronda eliges:
   - **Tiro:** altura (baja / media / alta) y dirección (izquierda / centro / derecha).
   - **Parada:** altura y dirección donde te tiras.
3. Puntuación de cada parada:
   - **0 puntos** si el portero no acierta ni la altura ni la dirección.
   - **1 punto** si acierta solo una de las dos.
   - **2 puntos** si acierta las dos.
4. Gana quien suma más. En caso de empate, los dos jugadores pueden pedir desempate.

## Tecnologías

- **Backend:** Node.js, Express y Socket.io (WebSockets)
- **Frontend:** HTML, CSS y JavaScript sin frameworks
- Matchmaking automático, gestión de desconexiones y navegación completa por teclado

## Ejecutar en local

Requiere Node.js 18 o superior.

```bash
npm install
npm start          # o npm run dev para recargar con nodemon
```

Abre http://localhost:3000 en dos pestañas para jugar contra ti mismo.

## Despliegue

El repo incluye `render.yaml`: en Render, **New → Blueprint** y selecciona este repositorio. El servidor usa la variable `PORT` que asigna Render y expone `/healthz` para el health check.

## Estructura

```
├── server.js        # Servidor: partidas, matchmaking y puntuación
├── public/
│   ├── index.html   # Interfaz
│   ├── styles.css
│   └── app.js       # Cliente Socket.io
└── render.yaml      # Configuración de despliegue
```

## Autores

Juan Martín y Sergio Reyes · [Portfolio de Sergio](https://sergio15396.github.io/portfolio/) · [GitHub](https://github.com/sergio15396)
