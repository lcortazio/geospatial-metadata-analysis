# Diretrizes para Avaliação de Completude de Metadados Geoespaciais Públicos

Este documento estabelece as diretrizes normativas e técnicas para avaliar o grau de completude de metadados em conjuntos de dados geoespaciais públicos disponibilizados no Brasil. Ele serve como referencial teórico e prático para auditar dados do tipo vetor, raster e tabela.

---

## 1. Contexto Normativo no Brasil

A publicação de dados e metadados geoespaciais por órgãos públicos federais, estaduais e municipais é regida por instrumentos legais e manuais de especificação técnica:

1. **Decreto nº 6.666/2008**: Institui a Infraestrutura Nacional de Dados Espaciais (INDE), tornando obrigatória a disponibilização de dados espaciais e seus metadados de forma padronizada.
2. **Plano de Ação para Implantação da INDE (CONCAR)**: Define que os metadados gerados pelas instituições brasileiras devem ser indexados de forma centralizada e interoperável no portal da INDE.
3. **Perfil de Metadados Geoespaciais do Brasil (Perfil MGB 2.0)**: Especificação nacional que adapta as normas internacionais **ISO 19115-1:2014** (informação geográfica) e **ISO 19139** (codificação XML) para o contexto nacional brasileiro. Ele determina quais elementos de informação são **obrigatórios (O)**, **condicionais (C)** ou **opcionais (OP)**.

---

## 2. Matriz de Requisitos de Metadados por Tipo de Dado

A tabela abaixo define os elementos essenciais de informação que **não podem faltar** em cada tipo de dado geoespacial de acordo com o Perfil MGB (ISO 19115-1) e normas estatísticas (SDMX/Dublin Core):

| Elemento de Metadado | Descrição do Campo | Vetorial | Raster | Tabular | Norma de Referência |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Título** | Nome claro que define o conteúdo do arquivo. | **O** | **O** | **O** | ISO 19115 / Dublin Core |
| **Resumo (Abstract)** | Descrição sucinta do dado, escopo e limitações. | **O** | **O** | **O** | ISO 19115 / Dublin Core |
| **Instituição Responsável** | Órgão que produziu e distribui o dado. | **O** | **O** | **O** | ISO 19115 / Dublin Core |
| **Ponto de Contato** | E-mail ou canal para suporte ou dúvidas técnicas. | **O** | **O** | **O** | ISO 19115 / Perfil MGB |
| **Data de Publicação** | Data de criação e liberação do dado. | **O** | **O** | **O** | ISO 19115 / Dublin Core |
| **Data de Atualização** | Frequência de atualização ou última modificação. | **O** | **O** | **O** | ISO 19115 / Dublin Core |
| **Referência Espacial (CRS)**| Código EPSG e definição do Datum de projeção. | **O** | **O** | **N/A** | ISO 19111 (Referenciamento) |
| **Resolução Espacial** | Menor unidade física visível (escala ou tamanho pixel).| **O** | **O** | **N/A** | ISO 19115-2 (Matricial) |
| **Linhagem (Lineage)** | Histórico de origem, etapas e insumos de produção. | **O** | **O** | **C** | ISO 19115 / Perfil MGB |
| **Dicionário de Atributos** | Definição conceitual e técnica de cada coluna. | **O** | **N/A** | **O** | ISO 19110 (Catálogo Feições) |
| **Restrições de Uso (Licença)**| Termos legais, gratuidade ou limites de uso. | **O** | **O** | **O** | ISO 19115 / Perfil MGB |
| **Bounding Box (Extensão)** | Coordenadas limites da área de abrangência. | **O** | **O** | **N/A** | ISO 19115 (Metadados Gerais)|

*Legenda de Obrigatoriedade: **O** = Obrigatório; **C** = Condicional (obrigatório sob certas condições); **N/A** = Não Aplicável à natureza do formato.*

---

## 3. Diretrizes Técnicas de Auditoria de Completude

Para avaliar se um arquivo de dados geográficos público está em conformidade com as diretrizes e padrões nacionais, a auditoria deve checar três camadas de metadados:

### Camada 1: Metadados Embutidos no Arquivo Físico
*   **Vetor**: O arquivo Shapefile deve obrigatoriamente vir acompanhado do arquivo `.prj` (CRS legível por softwares SIG) e as colunas do `.dbf` devem ter nomes padronizados sem caracteres especiais.
*   **Raster**: O arquivo GeoTIFF deve conter as tags internas de georreferenciamento (`ModelPixelScaleTag`, `ModelTiepointTag` e `GeoKeyDirectoryTag` definindo o datum SIRGAS 2000).
*   **Tabular**: O arquivo CSV ou XLSX deve conter na primeira linha (cabeçalho) colunas explícitas de códigos territoriais oficiais do IBGE (como código de município de 7 dígitos) ou colunas numéricas de coordenadas (longitude e latitude em colunas separadas).

### Camada 2: Arquivos de Documentação Complementares (Pacote de Download)
*   **Nota Técnica/Metodológica**: Arquivos de apoio em PDF, TXT ou ODT que acompanham o download. Devem conter as informações de **Linhagem** (como o dado foi produzido) e **Dicionário de Atributos** (significado de cada coluna da tabela).

### Camada 3: Catálogos Públicos de Metadados (Geoportais)
*   **Acessibilidade**: O produtor do dado deve publicar a ficha completa de metadados estruturada em formato XML (ISO 19139/Perfil MGB) em um servidor público (como o GeoNetwork do próprio órgão ou o portal nacional da INDE).
*   **Interoperabilidade de Catálogos**: O servidor deve estar integrado ao protocolo internacional OGC CSW (Catalog Service for the Web) para permitir buscas federadas automáticas.

---

## 4. Estrutura do Relatório de Não-Conformidade (Gaps)

Ao realizar a auditoria de um conjunto de dados do IBGE (ou de outro produtor público), o relatório final deve apontar as seguintes categorias de omissão de metadados (Gaps):

1. **Gaps Críticos de Interoperabilidade**: Dados que não trazem o CRS embutido ou que trazem tabelas estatísticas sem chaves de ligação de codificação do IBGE. Impedem o uso do dado de imediato.
2. **Gaps Descritivos de Linhagem**: Dados que não informam o ano de aquisição das imagens originais ou o processo de interpolação e tratamento estatístico. Comprometem a confiabilidade e reprodutibilidade científica.
3. **Gaps de Gestão e Contato**: Arquivos que não informam a frequência de atualização do dado, licenças de uso ou pontos de contato/suporte do órgão produtor.
