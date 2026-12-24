# Redshifts públicos para o Roman

A pedido do Grupo de Trabalho de Redshifts Fotométricos do Roman (Roman PZ Working Group), o LIneA disponibiliza uma versão pública do catálogo de redshifts de referência `REF_Z_CLEAN` no formato HATS. O catálogo pode ser acessado via LSDB por toda a comunidade científica. O LIneA atualizará o catálogo à medida que incorporar dados de novos levantamentos disponibilizados publicamente.

## Metadados do catálogo

Os totais abaixo correspondem à versão publicada em **07/06/2026** (MM/DD/YYYY).

| Linhas | Colunas | Catálogos de origem |
| ---: | ---: | ---: |
| 20.856.682 | 16 | 38 |

A versão pública inclui apenas medições com flag de qualidade homogeneizada (`z_flag_homogenized`) **3** (confiança alta, de 90% a 99%) ou **4** (confiança muito alta, acima de 99%). Consulte a [documentação do pipeline Combine Redshift Catalogs](https://docs.linea.org.br/sci-platforms/pz_server_crc.html) para saber como essas flags são atribuídas.

A metodologia será detalhada no artigo de descrição do Photo-z Server, em preparação pela equipe do LIneA.

## Distribuição espacial e de redshifts

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/spatial_distribution.png" alt="Mapa da contagem de objetos por posição no céu em escala logarítmica, com as áreas de cobertura de DES DR2, Rubin DP2 e Rubin sobrepostas">
<figcaption>Distribuição espacial dos objetos do REF_Z_CLEAN. Fonte da imagem — relatório interno de controle de qualidade do LIneA.</figcaption>
</figure>

<figure class="dataset-figure">
<img src="../../images/ref_z_clean/redshift_distribution.png" alt="Histograma de redshifts com maior concentração abaixo de z = 2">
<figcaption>Distribuição de redshifts do REF_Z_CLEAN. Fonte da imagem — relatório interno de controle de qualidade do LIneA.</figcaption>
</figure>

## Acessar o catálogo

### Carregar usando LSDB

```python
import lsdb

catalogo = lsdb.open_catalog("https://linea.data.lsdb.io/hats/ref_z_clean")
```

### Baixar com wget

Execute o comando abaixo para baixar o catálogo HATS na pasta `ref_z_clean/`, preservando a estrutura de diretórios.

```bash
wget -e robots=off -r -np -nH --cut-dirs=1 -c -R "index.html*" -l 0 https://linea.data.lsdb.io/hats/ref_z_clean/
```

Depois do download, abra a cópia local com `lsdb.open_catalog("ref_z_clean")`.
