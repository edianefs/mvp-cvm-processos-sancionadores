# MVP — Monitoramento e Qualidade de Dados dos Processos Administrativos Sancionadores (PAS) da CVM

## 1. Apresentação

Este projeto foi desenvolvido como Minimum Viable Product (MVP) da disciplina de Análise de Dados e Boas Práticas, do curso de pós-graduação em Ciência de Dados e Analytics da PUC-Rio.

O trabalho tem como finalidade analisar a estrutura, a cobertura temporal, a qualidade dos dados e as situações processuais registradas na base pública de Processos Administrativos Sancionadores da Comissão de Valores Mobiliários (CVM).

A proposta está relacionada à aplicação de Ciência de Dados nas atividades de compliance, controles internos, risco e monitoramento regulatório.


**Versão atual:** 1.3 — Dezembro de 2026.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edianefs/mvp-cvm-processos-sancionadores/blob/main/notebooks/MVP_PAS_CVM_Revisao.ipynb)


## 2. Objetivos

- Conhecer a estrutura e a cobertura temporal da base de processos sancionadores da CVM.
- Identificar problemas de qualidade, completude, duplicidade e consistência dos dados.
- Analisar a distribuição dos processos por fase, local e componente organizacional.
- Compreender o relacionamento entre processos e registros de acusados.
- Avaliar alternativas de pré-processamento e integração das tabelas.
- Garantir a rastreabilidade e a reprodutibilidade das análises.

## 3. Perguntas de pesquisa

**H1 — Estrutura, cobertura temporal e qualidade dos dados**

Como se caracteriza a base de processos sancionadores da CVM em relação à cobertura temporal, distribuição das fases processuais, locais, componentes organizacionais e qualidade das informações?

**H2 — Relacionamento processo–acusado e situação processual**

Como se estrutura o relacionamento entre processos e registros de acusados, qual é a distribuição das situações processuais registradas e quais cuidados metodológicos são necessários para analisar essas informações?

## 4. Fonte e proveniência dos dados

- Fonte: Comissão de Valores Mobiliários (CVM).
- Conjunto de dados: Processos Administrativos Sancionadores.
- Data de extração: 25/11/2026.
- Licença: Open Data Commons Open Database License (ODbL) 1.0.
- Fonte oficial: https://dados.cvm.gov.br/dataset/processo-sancionador

Os arquivos originais utilizados no projeto foram preservados na pasta `data`, permitindo a reprodução das análises sem depender de atualizações posteriores da fonte oficial.

A documentação complementar sobre a origem e a licença dos dados está disponível no [README da pasta data](data/README.md).

## 5. Metodologia

O desenvolvimento do MVP contemplou as seguintes etapas:

1. Identificação da fonte e análise do dicionário oficial de dados.
2. Carregamento e validação da integridade dos arquivos.
3. Diagnóstico inicial da estrutura e da qualidade das tabelas.
4. Análise exploratória e estatística descritiva.
5. Construção de visualizações.
6. Avaliação de alternativas de pré-processamento.
7. Integração das tabelas e validação dos resultados.
8. Elaboração das respostas às perguntas de pesquisa e conclusões.

Foram adotadas três decisões metodológicas principais:

- **D1:** preservação dos processos com informações descritivas ausentes.
- **D2:** conversão dos campos temporais, preservando os dados brutos.
- **D3:** agregação dos registros de acusados por NUP antes da integração das tabelas, preservando a granularidade por processo.

## 6. Principais resultados

| Indicador | Resultado |
|---|---:|
| Processos analisados | 594 |
| Registros de acusados | 2.115 |
| Nomes distintos de acusados | 1.640 |
| Situações processuais distintas | 33 |
| Ementas ausentes | 212 (35,69%) |
| Objetos ausentes | 1 (0,17%) |
| Duplicatas exatas | 0 |
| Datas inválidas | 0 |
| Registros com última movimentação anterior à data de abertura | 0 |
| NUPs sem correspondência entre tabelas | 0 |
| Mediana de registros de acusados por processo | 2 |
| Máximo de registros por processo | 52 |
| Processos com apenas um registro de acusado | 197 |

Os resultados evidenciam a importância do tratamento adequado dos dados ausentes, da preservação da granularidade das tabelas e da interpretação contextualizada das situações processuais.

## 7. Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

As versões das bibliotecas utilizadas estão documentadas no arquivo [requirements.txt](requirements.txt).

## 8. Estrutura do repositório

    mvp-cvm-processos-sancionadores/
    ├── data/
    │   ├── README.md
    │   ├── meta_processo_sancionador.zip
    │   └── processo_sancionador.zip
    ├── notebooks/
    │   └── MVP_PAS_CVM_Revisao.ipynb
    ├── .gitignore
    ├── README.md
    └── requirements.txt

O arquivo `MVP_PAS_CVM_Revisao.ipynb` corresponde à versão 1.3 do MVP, destinada à avaliação acadêmica, e contempla todas as etapas de carregamento, análise exploratória, pré-processamento, validação dos dados e conclusões.

O histórico de desenvolvimento do projeto é preservado por meio do controle de versões do GitHub.

## 9. Como executar o projeto

[Abrir a versão 1.3 no Google Colab](https://colab.research.google.com/github/edianefs/mvp-cvm-processos-sancionadores/blob/main/notebooks/MVP_PAS_CVM_Revisao.ipynb)

1. Acesse o notebook pelo link acima.
2. No Google Colab, selecione Ambiente de execução.
3. Clique em Executar tudo.
4. Aguarde a conclusão de todas as células.

Os arquivos originais da CVM são carregados automaticamente a partir deste repositório. Não é necessário realizar download manual, upload de arquivos ou acessar diretórios particulares.

A integridade dos arquivos é verificada por meio de hashes SHA-256.

O notebook foi testado em ambiente limpo do Google Colab, com execução integral e sem erros nas sessões de validação realizadas.

## 10. Limitações

A base contempla processos sancionadores que alcançaram a fase de citação e envio de defesas, não representando necessariamente a totalidade das investigações ou apurações da CVM.

As situações processuais registradas não devem ser interpretadas automaticamente como decisões definitivas, condenações ou comprovação de culpabilidade.

A quantidade de registros de acusados não corresponde necessariamente à quantidade de pessoas distintas.

Os resultados estão vinculados à extração realizada em 25/11/2026.

## 11. Considerações finais

O MVP apresenta uma abordagem estruturada e reprodutível para análise exploratória, monitoramento e avaliação da qualidade dos dados públicos de processos sancionadores da CVM.

A preservação dos arquivos originais, a validação de integridade, o controle de versões e a documentação das decisões metodológicas contribuem para a rastreabilidade e a confiabilidade das análises.

Como continuidade, propõe-se o acompanhamento periódico das atualizações da base oficial, possibilitando análises comparativas e o desenvolvimento de indicadores aplicáveis ao monitoramento regulatório.

## 12. Referências

COMISSÃO DE VALORES MOBILIÁRIOS (CVM). Portal de Dados Abertos — Processos Sancionadores. Disponível em: https://dados.cvm.gov.br/dataset/processo-sancionador. Acesso e extração dos dados em: 25 nov. 2026.

Open Data Commons Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/
