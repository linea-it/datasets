# Redshifts públicos para el LSST

Como parte de la contribución *in-kind* de LIneA, a través del IDAC-BR, al proyecto LSST del Observatorio Vera C. Rubin, el equipo del Photo-z Server recopila y mantiene catálogos públicos de redshifts de referencia. El pipeline Combine Redshift Catalogs (CRC) combina mediciones de distintos levantamientos, en su mayoría espectroscópicas, homogeneiza los indicadores de calidad y permite resolver mediciones duplicadas. El cruce de estas compilaciones con la fotometría del LSST permite construir conjuntos de entrenamiento y prueba para los algoritmos de estimación de redshifts fotométricos (photo-z).

El Photo-z Server aloja varias versiones de la compilación basadas en datos públicos, entre ellas `REF_Z_CLEAN`, `REF_Z_COMPLETE` y `REF_Z_CLEAN_NO_DESI_LSS`. Como la plataforma también aloja datos privados del LSST, el acceso a las compilaciones a través del Photo-z Server está restringido a miembros autorizados de la comunidad LSST con una cuenta válida en la Rubin Science Platform (RSP).

[Consultar las compilaciones en la documentación del Photo-z Server](pzserver.md#combined-redshift-catalogs-crc){ .md-button .md-button--primary }
