## Explicación de data.json (Noticias de Licitaciones)

Este archivo contiene un arreglo de objetos, donde cada objeto representa una sección de noticias o actualizaciones sobre procesos de licitación. Cada sección incluye un título, una imagen asociada y una lista de ítems con empresas y descripciones.

### Estructura general

```json
[
  {
    "title": "Título de la sección",
    "image": "nombreImagen",
    "items": [
      {
        "company": "Nombre de la empresa",
        "desc": "Descripción del evento o noticia"
      },
      ...
    ]
  },
  ...
]
```

### Secciones incluidas

1. **Procesos de Contratos**
   - Imagen: `news1`
   - Empresas y descripciones:
     - *Empresa Ficticia Alfa S.A.*: Proceso de selección de proveedores para el proyecto X.
     - *Soluciones Beta S.R.L.*: Evaluación de ofertas para el suministro de materiales.
     - *Consultora Gamma Ltda.*: Adjudicación de contrato para servicios de consultoría.
     - *Infraestructura Delta S.A.*: Proceso de licitación para la construcción de infraestructura.

2. **Ofertas de licitación**
   - Imagen: `news2`
   - Empresas y descripciones:
     - *Innovatech Global S.A.*: Oferta para la implementación de sistemas inteligentes de gestión.
     - *Construcciones Horizonte S.R.L.*: Propuesta para la ampliación de infraestructura vial.
     - *EcoSoluciones Integrales Ltda.*: Licitación para servicios de eficiencia energética.
     - *RedLogística Express S.A.C.*: Presentación de oferta para la gestión de transporte y distribución.

3. **Resolución de Problemas**
   - Imagen: `news3`
   - Empresas y descripciones:
     - *Ingeniería Andina Integrada S.P.A.*: Evaluación técnica y financiera en licitación de sistemas eléctricos.
     - *Proyectos Sustentables del Sur Ltda.*: Selección de oferente para servicios medioambientales en zonas rurales.
     - *Nexus Infraestructura y Obras Civiles S.A.*: Adjudicación de contrato para ampliación de redes de agua potable.
     - *Consultora Estratégica Vértice S.R.L.*: Resolución de problemas administrativos para la licitación del Proyecto Y.

4. **Licitaciones Adjudicadas**
   - Imagen: `news4`
   - Empresas y descripciones:
     - *Consorcio TerraNova Ingeniería Ltda.*: Adjudicación del contrato para la implementación de soluciones geotécnicas.
     - *Soluciones Integrales Altus S.P.A.*: Evaluación técnica de propuestas para el mantenimiento de redes viales.
     - *Energía Renovable Solaris Chile S.A.*: Licitación adjudicada para la instalación de paneles solares en escuelas rurales.
     - *Infraestructura y Desarrollo Urbano Andestech S.R.L.*: Resolución favorable en proyecto de pavimentación comunal.

5. **Financiamiento de Licitaciones**
   - Imagen: `news5`
   - Empresas y descripciones:
     - *Capital Estratégico AndesFin S.A.*: Asesoría y financiamiento para oferentes en procesos de licitación pública.
     - *Inversora Cordillera & Asociados Ltda.*: Gestión de recursos financieros para proyectos de infraestructura y energía.
     - *Desarrollo y Fondos Terranova S.P.A.*: Soporte económico a constructoras y consultoras en etapa de licitación.
     - *Grupo Capital Progreso S.R.L.*: Capitalización estratégica y evaluación de riesgo financiero para proyectos públicos.

---

**Resumen:**  
El archivo data.json sirve como fuente de datos para mostrar noticias o actualizaciones sobre licitaciones, agrupadas por temas. Cada sección tiene un título, una imagen y una lista de empresas con una breve descripción de su participación o evento relevante. Este formato facilita la visualización dinámica y estructurada de la información en componentes como el de noticias (`News.jsx`).