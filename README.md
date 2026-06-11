# Generador de secciones transversales desde KMZ/KML - v8

Aplicación Streamlit para crear secciones transversales de cauce desde un archivo KMZ/KML con eje de cauce y curvas de nivel.

## Cambios v8

- Agrega filtro de secciones aptas para modelación hidráulica.
- Una sección solo queda seleccionada si tiene ambas riberas definidas respecto del eje del cauce.
- Las secciones insuficientes quedan marcadas como `CARGA_MANUAL`.
- El Excel incluye planillas adicionales con solo las secciones aptas para modelación.
- El perfil longitudinal de modelación destaca en rojo los km que no tienen sección válida y deben cargarse manualmente.
- La interfaz agrega ventanas/tabs para:
  - secciones de modelación;
  - perfil longitudinal general;
  - perfil longitudinal con secciones seleccionadas.

## Ejecución local

```bash
pip install -r requirements.txt
streamlit run app_secciones_kmz.py
```

En Windows también puede usarse:

```text
ejecutar_app_windows.bat
```

## Streamlit Cloud

Main file path:

```text
app_secciones_kmz.py
```

## Salidas principales

El Excel consolidado contiene, entre otras hojas:

- `08_Secciones_Modelar`: clasificación de secciones aptas y carga manual.
- `09_Puntos_XS_Modelar`: puntos solo de secciones aptas.
- `10_Long_Modelar`: perfil longitudinal con secciones seleccionadas y km de carga manual.
- `11_HEC_RAS_Modelar`: tabla station-elevation solo para secciones aptas.
- `12_Indice_XS`: índice con acceso a dibujos individuales de cada sección.

## Advertencia técnica

La geometría construida desde curvas de nivel es preliminar. Para diseño hidráulico, socavación o transporte de sedimentos debe complementarse con topografía de terreno, MDE/LiDAR, rugosidad, caudales de diseño y granulometría.
