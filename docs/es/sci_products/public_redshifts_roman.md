# Redshifts públicos para Roman

A petición del Grupo de Trabajo de Redshifts Fotométricos de Roman (Roman PZ Working Group), LIneA ofrece una versión pública del catálogo de redshifts de referencia `REF_Z_CLEAN` en formato HATS. Toda la comunidad científica puede acceder al catálogo mediante LSDB. LIneA actualizará el catálogo a medida que incorpore datos de nuevos levantamientos que se publiquen.

## Metadatos del catálogo

Los totales de la tabla corresponden a la versión publicada el **6 de julio de 2026**.

| Filas | Columnas | Catálogos de origen |
| ---: | ---: | ---: |
| 20.856.682 | 16 | 38 |

La versión pública solo incluye mediciones con un indicador de calidad homogeneizado (`z_flag_homogenized`) de **3** (confianza alta, del 90 % al 99 %) o **4** (confianza muy alta, superior al 99 %). La [documentación del pipeline Combine Redshift Catalogs](https://docs.linea.org.br/es/sci-platforms/pz_server_crc.html) explica cómo se asignan estos indicadores.

El equipo de LIneA detallará la metodología en el artículo de descripción del Photo-z Server, actualmente en preparación.

## Distribución espacial y de redshifts

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/spatial_distribution.png" alt="Mapa celeste del número de objetos en escala logarítmica, con las áreas de cobertura de DES DR2, Rubin DP2 y Rubin superpuestas">
<figcaption>Distribución espacial de los objetos de REF_Z_CLEAN. Imagen del informe interno de control de calidad de LIneA.</figcaption>
</figure>

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/redshift_distribution.png" alt="Histograma de redshifts con la mayoría de los objetos por debajo de z = 2">
<figcaption>Distribución de redshifts de los objetos de REF_Z_CLEAN. Imagen del informe interno de control de calidad de LIneA.</figcaption>
</figure>

## Acceso al catálogo

### Abrir con LSDB

```python
import lsdb

catalogo = lsdb.open_catalog("https://linea.data.lsdb.io/hats/ref_z_clean")
```

### Descargar con wget

Ejecuta el siguiente comando para descargar el catálogo HATS en `ref_z_clean/` y conservar su estructura de directorios.

```bash
wget -e robots=off -r -np -nH --cut-dirs=1 -c -R "index.html*" -l 0 https://linea.data.lsdb.io/hats/ref_z_clean/
```

Una vez finalizada la descarga, abre la copia local con `lsdb.open_catalog("ref_z_clean")`.
