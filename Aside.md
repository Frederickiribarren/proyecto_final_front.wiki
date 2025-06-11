## Explicación de Aside.jsx

Este archivo define un componente funcional de React llamado `aside`, que muestra información sobre la plataforma LicitaSeguro. Utiliza componentes de Material UI para el diseño y la presentación.

### Importaciones

```jsx
import { Box, Typography } from "@mui/material";
import { red } from "@mui/material/colors";
```
- **Box**: Componente contenedor flexible de Material UI, útil para layouts.
- **Typography**: Componente para mostrar texto con estilos tipográficos.
- **red**: Paleta de colores de Material UI, se usa para dar color al título.

### Definición del componente

```jsx
const aside = () => {   
    return (
        <Box sx={{
            display: "flex",
            flexDirection: "column",
            padding: 2,
            backgroundColor: "#f5f5f5",
            borderRadius: 1,
            alignItems: "center",
            gap: 2,
            marginTop: 5
        }}>
            <Typography sx={{color: red[600]}}>
                <h1>¿ Qué es LicitaSeguro ?</h1>
            </Typography>
            <Typography sx={{
                textAlign: "justify",
                width: "70%",
                fontSize: "1.2rem"
            }}>
               LicitaSeguro es una plataforma especializada en la publicación y gestión de licitaciones relacionadas con seguros. Su objetivo es facilitar el acceso a oportunidades de contratación en el sector asegurador, conectando empresas y entidades con proveedores adecuados.
            </Typography>
            <Typography sx={{
                textAlign: "justify",
                width: "70%",
                fontSize: "1.2rem"
            }}>
                <strong>Misión:</strong> Brindar transparencia y eficiencia en los procesos de licitación de seguros, asegurando que las empresas y entidades encuentren las mejores opciones disponibles de manera rápida y confiable   
            </Typography>
            <Typography sx={{
                textAlign: "justify",
                width: "70%",
                fontSize: "1.2rem"
            }}>
                <strong>Visión:</strong> Convertirse en la plataforma líder en licitaciones de seguros, promoviendo la competitividad y la innovación en el sector, y garantizando procesos accesibles y equitativos para todos los participantes. 
            </Typography>
        </Box>
    );
}
```

#### Detalles del diseño

- **Box principal**:  
  - Disposición en columna (`flexDirection: "column"`).
  - Espaciado interno (`padding: 2`).
  - Fondo gris claro (`backgroundColor: "#f5f5f5"`).
  - Bordes redondeados (`borderRadius: 1`).
  - Centra los elementos (`alignItems: "center"`).
  - Espacio entre elementos (`gap: 2`).
  - Margen superior (`marginTop: 5`).

- **Título**:  
  - Usa `Typography` con color rojo (`red[600]`).
  - Dentro del componente, se coloca un `<h1>` con el texto principal.

- **Descripción, Misión y Visión**:  
  - Cada bloque de texto usa `Typography` para mantener la coherencia visual.
  - El texto está justificado, con un ancho del 70% del contenedor y tamaño de fuente de 1.2rem.
  - Se destacan las palabras "Misión" y "Visión" en negrita.

### Exportación

```jsx
export default aside;
```
- Exporta el componente para que pueda ser usado en otros archivos.

---

**Resumen:**  
El componente `aside` muestra una sección informativa sobre la plataforma LicitaSeguro, incluyendo una breve descripción, misión y visión. Utiliza Material UI para un diseño limpio, centrado y responsivo, con énfasis visual en el título y los conceptos clave.