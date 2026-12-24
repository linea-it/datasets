# Public Redshifts for Roman

Following a request from the Roman PZ Working Group, LIneA makes a public version of the `REF_Z_CLEAN` reference redshift catalog available in HATS format. Anyone in the scientific community can access the catalog via LSDB. LIneA will update the catalog as it incorporates data from newly released public surveys.

## Catalog Metadata

The totals below are for the version released on **July 6, 2026**.

| Rows | Columns | Source catalogs |
| ---: | ---: | ---: |
| 20,856,682 | 16 | 38 |

The public version includes only measurements with a homogenized quality flag (`z_flag_homogenized`) of **3** (high confidence, 90% to 99%) or **4** (very high confidence, above 99%). The [Combine Redshift Catalogs pipeline documentation](https://docs.linea.org.br/en/sci-platforms/pz_server_crc.html) explains how the pipeline assigns these flags.

The LIneA team will describe the methodology in detail in its forthcoming paper on the Photo-z Server.

## Spatial and Redshift Distributions

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/spatial_distribution.png" alt="Sky map of object counts on a logarithmic scale, with the DES DR2, Rubin DP2, and Rubin footprints overlaid">
<figcaption>Spatial distribution of REF_Z_CLEAN objects. Image from LIneA's internal quality assurance report.</figcaption>
</figure>

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/redshift_distribution.png" alt="Redshift histogram with most objects below z = 2">
<figcaption>Redshift distribution of REF_Z_CLEAN objects. Image from LIneA's internal quality assurance report.</figcaption>
</figure>

## Access the Catalog

### Open with LSDB

```python
import lsdb

catalog = lsdb.open_catalog("https://linea.data.lsdb.io/hats/ref_z_clean")
```

### Download with wget

Run the following command to download the HATS catalog to `ref_z_clean/` and preserve its directory structure.

```bash
wget -e robots=off -r -np -nH --cut-dirs=1 -c -R "index.html*" -l 0 https://linea.data.lsdb.io/hats/ref_z_clean/
```

After downloading, open the local copy with `lsdb.open_catalog("ref_z_clean")`.
