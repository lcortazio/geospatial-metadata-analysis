# Relatório de Coleta de Dados e Avaliação de Metadados - IBGE

Este documento descreve os dados coletados do Instituto Brasileiro de Geografia e Estatística (IBGE), os métodos de obtenção e realiza uma avaliação de completude cruzando os metadados encontrados com as diretrizes estabelecidas na matriz de requisitos de metadados do projeto.

---

## 1. Dados Vetoriais: Malha Municipal do Rio de Janeiro (2025)

* **Descrição do dado**: Delimitação cartográfica oficial dos 92 municípios do estado do Rio de Janeiro.
* **Como foi coletado**: Pré-existente na estrutura de arquivos local do projeto, originalmente obtido via portal de Malhas Territoriais do IBGE.
* **Formatos de arquivos**: Shapefile (composto por arquivos `.shp`, `.shx`, `.dbf`, `.prj`, `.cpg`) e um arquivo de metadados do QGIS (`.qmd`).
* **Metadados identificados**:
  * **Espaciais (embutidos)**: O arquivo `.prj` define o Sistema de Referência de Coordenadas (CRS) como SIRGAS 2000 (código EPSG:4674), em coordenadas geográficas (graus decimais).
  * **Estruturais (embutidos)**: O arquivo `.dbf` define a estrutura alfanumérica de 15 colunas, incluindo códigos oficiais de identificação territorial (`CD_MUN`, `CD_RGI`, `CD_UF`), nomes oficiais e a área territorial em quilômetros quadrados (`AREA_KM2`).
  * **Descritivos**: O arquivo `.qmd` contém apenas a definição do CRS gerada pelo software QGIS. Campos de documentação descritiva (como título, resumo, palavras-chave e contatos) estão vazios. O arquivo `LEIA-ME.txt` que acompanha o pacote descreve limitações de uso legal e remete à Nota Metodológica externa.

---

## 2. Dados Raster: Modelo Digital de Elevação - MDE (Projeto RJ-25)

* **Descrição do dado**: Grade matricial contendo dados de altimetria (elevação em metros) da superfície terrestre de uma folha do estado do Rio de Janeiro (Folha MDE_2685A3no_v1).
* **Como foi coletado**: Obtido por meio de requisição HTTP direta ao servidor público GeoFTP do IBGE (diretório `modelos_digitais_de_superficie/modelo_digital_de_elevacao_mde/rj25/tif/`), baixando e descompactando o arquivo `mde_2685a3no_v1.zip`.
* **Formatos de arquivos**: GeoTIFF (`.tif`).
* **Metadados identificados**:
  * **Espaciais (embutidos)**: O cabeçalho do arquivo GeoTIFF possui as tags de georreferenciamento `ModelPixelScaleTag` (definindo o tamanho do pixel de 20x20 metros) e `ModelTiepointTag` (ancoragem espacial). O datum é o SIRGAS 2000.
  * **Descritivos**: Fornecidos externamente em formato PDF (`Metadados_MDE_RJ25.pdf`) no diretório de informações técnicas do mesmo servidor FTP do IBGE. O documento descreve a linhagem do dado (extraído por fotogrametria analítica de voos da empresa Base Aerofotogrametria S.A., escala 1:30.000), o software de processamento (SOCET SET / ATE v4.3) e as limitações de precisão vertical.

---

## 3. Dados Tabulares: Resultados do Censo Demográfico 2022

* **Descrição do dado**: População residente por município nos primeiros resultados divulgados da segunda apuração do Censo Demográfico 2022.
* **Como foi coletado**: O arquivo original XLSX foi baixado diretamente do servidor público FTP do IBGE (diretório `Censos/Censo_Demografico_2022/Populacao_e_domicilios_Primeiros_resultados/Resultados_da_2a_apuracao_20231027/`). Os dados específicos dos 92 municípios do estado do Rio de Janeiro foram extraídos via script Python a partir do documento PDF oficial de divulgação e salvos em formato de planilha simples delimitada.
* **Formatos de arquivos**: CSV (`.csv`) e Excel (`.xlsx`).
* **Metadados identificados**:
  * **Espaciais (embutidos)**: Não existem metadados espaciais ou georreferenciamento nativo nos arquivos. A integração espacial é indireta, dependendo do uso da coluna `CD_MUN` como chave estrangeira para junção lógica (join) com uma malha municipal vetorial.
  * **Descritivos**: Disponibilizados na página web do IBGE (abas de conceitos e métodos) e nas notas técnicas em formato PDF que acompanham a divulgação no FTP do instituto. Os metadados detalham a metodologia de coleta, os processos de imputação de dados em domicílios fechados e a coordenação técnica responsável (Diretoria de Pesquisas - DPE).

---

## 4. Avaliação de Completude contra as Diretrizes de Metadados

Esta seção avalia se as informações obrigatórias e condicionais especificadas no documento de diretrizes do projeto (`metadata_guidelines/diretrizes_completude_metadados.md`) estão presentes embutidas ou disponibilizadas em documentos complementares para cada um dos dados coletados:

| Elemento de Metadado | Requisito MGB | Dado Vetorial (Malha Municipal) | Dado Raster (GeoTIFF) | Dado Tabular (Censo CSV) | Diagnóstico de Conformidade / Gaps |
| :--- | :---: | :--- | :--- | :--- | :--- |
| **Título** | **O** | **Parcial**: Apenas no nome do arquivo físico. Ausente embutido no `.qmd`. | **Parcial**: Apenas no nome do arquivo físico. Ausente embutido no `.tif`. | **Sim**: Presente como cabeçalho visual na planilha original XLSX. | **Não conforme (Gaps descritivos)**: Falta título formal estruturado dentro dos arquivos de vetor e raster. |
| **Resumo (Abstract)** | **O** | **Não**: Totalmente ausente nos arquivos locais. Exige consulta à nota metodológica externa. | **Não**: Ausente embutido no `.tif`. Presente no PDF complementar (`Metadados_MDE_RJ25.pdf`). | **Não**: Ausente no CSV. Conceituado na Nota Técnica da apuração em PDF. | **Não conforme (Gaps descritivos)**: O usuário depende totalmente de arquivos PDF complementares externos para entender o resumo técnico dos dados. |
| **Instituição** | **O** | **Não**: Ausente embutido no `.qmd` do vetor. | **Não**: Ausente embutido no `.tif`. Presente no PDF de metadados. | **Sim**: Identificado na primeira aba e cabeçalho do XLSX do Censo. | **Parcialmente conforme**: Apenas o dado estatístico identifica o órgão produtor diretamente no arquivo físico. |
| **Ponto de Contato** | **O** | **Não**: Campos de contato vazios no `.qmd`. | **Não**: Ausente embutido no `.tif`. Presente no PDF externo. | **Não**: Ausente no arquivo de dados. | **Não conforme (Gaps de contato)**: Não há e-mail ou canal de suporte mapeado diretamente dentro de nenhum dos formatos de download. |
| **Data de Publicação** | **O** | **Parcial**: Ano '2025' indicado no título. Ausente metadado de data exata. | **Não**: Ausente no TIFF. Mencionada data de setembro de 2015 no PDF complementar. | **Sim**: Explicitada data de '22 de dezembro de 2023' na planilha XLSX. | **Parcialmente conforme**: Apenas o dado demográfico possui data formal explícita dentro do arquivo. |
| **Referência Espacial** | **O** | **Sim**: Presente embutido no arquivo `.prj` (SIRGAS 2000, EPSG:4674). | **Sim**: Presente embutido nas GeoKeys do TIFF (SIRGAS 2000 Projetado UTM). | **N/A** | **Conforme**: O IBGE é rigoroso em embutir o CRS correto nos arquivos cartográficos. |
| **Resolução Espacial** | **O** | **Sim**: Escala cartográfica informada no nome do arquivo (1:250.000). | **Sim**: Tag `ModelPixelScaleTag` define o tamanho da célula de 20x20 metros. | **N/A** | **Conforme**: Parâmetros de resolução física estão em conformidade nos formatos vetoriais e matriciais. |
| **Linhagem (Lineage)** | **O** / **C** | **Não**: Ausente nos arquivos locais do Shapefile. | **Não**: Ausente no TIFF. Detalhada de forma excelente no PDF externo (`Metadados_MDE_RJ25.pdf`). | **Não**: Ausente no arquivo CSV. Detalhada na Nota Técnica de divulgação em PDF. | **Não conforme (Gaps de linhagem)**: Histórico de processamento não viaja integrado aos dados, exigindo leitura de manuais à parte. |
| **Dicionário Atributos** | **O** | **Parcial**: O cabeçalho do `.dbf` traz as colunas físicas, mas sem descrição do conceito de cada sigla. | **N/A** | **Parcial**: Nomes de colunas presentes na primeira linha, sem glossário de conceitos ou fórmulas. | **Parcialmente conforme**: Estrutura física das tabelas está correta, mas faltam dicionários de dados semânticos embutidos. |
| **Restrições de Uso** | **O** | **Sim**: Termo de responsabilidade genérico presente no `LEIA-ME.txt`. | **Não**: Ausente embutido no TIFF. | **Não**: Ausente nos arquivos tabulares. | **Não conforme**: Não há menção formal a licenças de dados abertos ou termos de distribuição estruturados nos arquivos de download. |
| **Bounding Box** | **O** | **Não**: Campo de extensão espacial zerado no `.qmd`. | **Sim**: Derivado pelas coordenadas de tiepoint e dimensões da imagem TIFF. | **N/A** | **Parcialmente conforme**: Ausente no vetor mas perfeitamente derivável nas tags do raster. |

---

## 5. Análise de Gaps e Conclusões sobre a Divulgação do IBGE

Cruzando os dados que vieram com as diretrizes do projeto, identificamos os seguintes comportamentos no padrão de divulgação do IBGE:

1. **Conformidade Espacial estrita**: O IBGE segue estritamente os padrões geográficos de georreferenciamento. Tanto o vetor quanto o raster possuem sistemas de referência de coordenadas (CRS) nativos e operacionais (SIRGAS 2000).
2. **Dependência Crítica de PDFs Auxiliares (Gaps de Autossuficiência)**: Nenhum dos arquivos físicos é autoexplicativo ou auto-documentado. Todas as informações descritivas de linhagem, resumos técnicos e contatos do produtor estão externalizadas em arquivos PDF de suporte (como as notas metodológicas ou o arquivo `Metadados_MDE_RJ25.pdf`). Se o usuário perder ou baixar o arquivo geoespacial isolado do seu portal de origem, ele perde todo o contexto metodológico de produção do dado.
3. **Subutilização de Formatos Padronizados de Metadados**: O arquivo `.qmd` do vetor (metadados do QGIS) e as propriedades de tags descritivas do GeoTIFF não foram populados pelo IBGE com informações administrativas básicas, o que representa um desperdício de canais nativos de metadados embutidos.
