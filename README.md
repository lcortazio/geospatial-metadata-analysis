# Geospatial Metadata Analysis

## Objetivo

Este repositório tem como objetivo analisar a qualidade e a completude dos metadados disponibilizados por provedores públicos de dados geoespaciais.

A pesquisa compara diferentes instituições e diferentes tipos de dados geográficos, com foco em:

* Dados vetoriais
* Dados raster
* Dados tabulares georreferenciados

## Metodologia

Para cada dataset coletado são avaliados:

* Metadados presentes no catálogo do provedor
* Metadados embutidos nos arquivos geoespaciais
* Grau de completude da documentação

## Estrutura

Os dados são organizados por instituição e por tipo de dado.

## Critérios de Avaliação

Os seguintes elementos serão avaliados:

* Título
* Descrição
* Instituição responsável
* Data de publicação
* Data de atualização
* Sistema de Referência de Coordenadas (CRS)
* Cobertura espacial
* Cobertura temporal
* Licença
* Palavras-chave
* Dicionário de dados
* Documentação técnica

## Processo de Extração

Os metadados são obtidos por meio de:

1. Documentação disponibilizada pelo provedor.
2. Arquivos auxiliares (README, XML, TXT).
3. Inspeção dos arquivos geoespaciais utilizando ferramentas SIG.
4. Extração automática de propriedades dos formatos geoespaciais.
