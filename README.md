# Tarjeta de Cumpleaños - Proyecto HTML/CSS/JavaScript

Este proyecto recrea el diseño de una tarjeta de cumpleaños con una galería de imágenes animada.

## Características

- **Diseño fiel a la imagen original**: Panel izquierdo oscuro (cinta de película) y panel derecho beige con texto decorativo
- **Animación de galería infinita**: Las imágenes se desplazan verticalmente de abajo hacia arriba en bucle continuo
- **Modal interactivo**: Cada imagen es clickeable y abre un modal con un mensaje personalizado
- **Diseño responsive**: Se adapta a diferentes tamaños de pantalla

## Estructura del Proyecto

```
tarjeta-cumpleanos/
├── index.html      # Estructura HTML
├── styles.css      # Estilos y animaciones
├── script.js       # Funcionalidad del modal
└── README.md       # Este archivo
```

## Cómo Usar

1. **Abrir el proyecto**: Simplemente abre `index.html` en tu navegador

2. **Reemplazar las imágenes placeholder**:
   - En `index.html`, busca las etiquetas `<img>` dentro de `.image-slide`
   - Reemplaza el atributo `src` con la ruta a tus imágenes
   - Actualiza el atributo `data-message` con el mensaje personalizado para cada imagen

   Ejemplo:
   ```html
   <img src="ruta/a/tu/imagen1.jpg" 
        alt="Foto 1" 
        class="gallery-image" 
        data-message="Tu mensaje personalizado para la imagen 1">
   ```

3. **Personalizar mensajes**:
   - Cada imagen tiene un atributo `data-message` que contiene el texto que se mostrará en el modal
   - Puedes editar estos mensajes directamente en el HTML

## Personalización

### Cambiar la velocidad de la animación
En `styles.css`, busca la línea:
```css
animation: scrollUp 20s linear infinite;
```
Cambia `20s` por el tiempo deseado (menor = más rápido, mayor = más lento)

### Cambiar el número de imágenes
- Agrega o elimina elementos `.image-slide` en `index.html`
- Asegúrate de duplicar el conjunto de imágenes para la animación infinita
- Ajusta el porcentaje en `@keyframes scrollUp` si cambias el número de imágenes

### Modificar colores y estilos
Todos los estilos están en `styles.css` y están bien organizados con comentarios.

## Notas Técnicas

- La animación infinita funciona duplicando el conjunto de imágenes
- El modal se puede cerrar haciendo click fuera de él, en la X, o presionando ESC
- Las imágenes deben tener una relación de aspecto 3:4 para verse mejor

