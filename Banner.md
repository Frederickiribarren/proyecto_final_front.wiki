## Explicación de Banner.jsx

Este archivo define el componente `Banner`, que muestra una imagen de portada y un mensaje destacado en la parte superior de la aplicación.

### Importaciones

```jsx
import { Typography, Box } from "@mui/material";
import portada from "../assets/portada.png";
```
- **Material UI**: Se usan los componentes `Box` y `Typography` para estructurar y dar estilo al banner.
- **portada**: Imagen que se utiliza como fondo del banner.

### Definición del componente `Banner`

```jsx
const Banner = () => {
  return (
    <Box
      sx={{
        backgroundColor: "#f0f0f0",
        alignContent: "center",
        textAlign: "start",
        height: "500px",
        position: "relative",
        overflow: "hidden",
      }}
    >
      <img
        src={portada}
        alt="Portada"
        style={{
          width: "100%",
          height: "100%",
          objectFit: "cover",
          position: "absolute",
          top: 0,
          left: 0,
          zIndex: 0,
          filter: "brightness(0.3)",
        }}
      />
      <Box sx={{ position: "relative", zIndex: 1, p: 4 }}>
        <Typography variant="h4" component="h1" gutterBottom sx={{ color: "#fff", fontWeight: "bold", fontSize: "4rem" }}>
          LICITA SEGUROS
        </Typography>
        <Typography variant="body1" sx={{ color: "#fff", fontSize: "1.5rem" }}>
          Tu acceso claro a licitaciones de seguros.
        </Typography>
      </Box>
    </Box>
  );
};
```

- **Box principal**: Contenedor del banner, con fondo gris claro y altura fija.
- **Imagen de portada**: Se muestra de fondo, cubriendo todo el contenedor y con un filtro de brillo para oscurecerla.
- **Texto superpuesto**: Un título grande y un subtítulo, ambos en color blanco, se colocan sobre la imagen usando un segundo `Box` con mayor `zIndex`.

### Exportación

```jsx
export default Banner;
```
- Exporta el componente para su uso en otros archivos.

---

**Resumen:**  
El componente `Banner` crea una sección visualmente atractiva en la parte superior de la página, mostrando una imagen de fondo oscurecida y un mensaje destacado para captar la atención del usuario. Utiliza componentes de Material UI para el diseño y la tipografía.