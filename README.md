[README (1).md](https://github.com/user-attachments/files/36624089/README.1.md)
# Royalties do Petróleo nos Municípios Brasileiros (2018 a 2025)

Análise exploratória e descritiva da distribuição dos royalties do petróleo pagos aos municípios brasileiros entre 2018 e 2025, a partir dos dados públicos da Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP).

**Autora:** Gina Alejandra Huerfano Aguilar
**Disciplina:** Análise de Dados e Boas Práticas
**Tipo de trabalho:** MVP (Produto Mínimo Viável)

## Objetivo

Descrever como os royalties do petróleo foram distribuídos aos municípios brasileiros ao longo da série histórica de 2018 a 2025, organizando os valores por regime de exploração (concessão e partilha) e pelas categorias de distribuição (até 5% e excedente de 5%).

Objetivos específicos:

- Identificar padrões na distribuição dos royalties.
- Compreender a dinâmica da distribuição das receitas entre os entes beneficiários na série histórica.
- Observar diferenças na concentração territorial dessas receitas entre os municípios.

## Perguntas de investigação

- **H1:** a participação do regime de partilha no total de royalties distribuídos aos municípios aumentou entre 2018 e 2025?
- **H2:** poucos municípios concentram a maior parte dos royalties anuais, e essa concentração mudou entre 2018 e 2025?
- **H3:** o total mensal de royalties caiu em 2020 em relação a 2019 e se recuperou nos anos seguintes?

A análise é descritiva. Os resultados descrevem padrões observados nos dados e não estabelecem relações causais.

## Fonte dos dados

- **Origem:** Agência Nacional do Petróleo, Gás Natural e Biocombustíveis (ANP), Superintendência de Participações Governamentais.
- **Link:** https://www.gov.br/anp/pt-br/assuntos/royalties-e-outras-participacoes/royalties
- **Período:** janeiro de 2018 a dezembro de 2025.
- **Natureza:** dados públicos, em conformidade com a política de dados abertos do governo federal (Decreto nº 8.777/2016). Não contêm dados pessoais, sigilosos ou credenciais.
- **Preparação:** as oito planilhas anuais em formato xlsx foram compiladas em um único arquivo CSV (`royalties_municipios_2018_2025.csv`), convertendo os dados para o formato longo (uma linha por município e mês) e aplicando correções de padronização de nomes de municípios.

Marco legal de referência: Lei nº 7.990/1989, Lei nº 9.478/1997 e Lei nº 12.351/2010.

## Estrutura do notebook

1. Problema e perguntas
2. Fonte e significado dos dados (proveniência e dicionário de variáveis)
3. Ambiente e carregamento
4. Análise exploratória (dimensões, qualidade, estatísticas descritivas e figuras)
5. Pré-processamento e decisões (D1, D2 e D3, com comparação de alternativas)
6. Respostas e conclusão
7. Checklist de entrega

## Tecnologias utilizadas

- Python 3
- pandas (carregamento, manipulação e análise)
- numpy (operações numéricas)
- matplotlib (visualizações)
- seaborn (visualizações estatísticas)
- Google Colab (ambiente de execução)
- gdown (download automático do dataset a partir do Google Drive)

## Como executar

O notebook foi desenvolvido para rodar no Google Colab e **baixa o dataset automaticamente**, sem necessidade de upload manual.

1. Abrir o notebook no Google Colab.
2. No menu, selecionar **Ambiente de execução** e depois **Reiniciar sessão e executar tudo**.
3. O próprio código baixa o arquivo CSV do Google Drive (via gdown) e executa as verificações de integridade antes da análise.

Requisito de acesso: o arquivo CSV no Google Drive precisa estar compartilhado como "Qualquer pessoa com o link" para que o download automático funcione em qualquer conta.

## Observações sobre os dados

- Os valores estão em reais nominais, sem correção pela inflação.
- A tabela de origem é preservada intacta ao longo de todo o notebook; as versões transformadas recebem nomes próprios.
- Zeros representam meses sem recebimento e são valores reais, não ausências.

## Reprodutibilidade

O notebook inclui verificações de integridade (número de linhas, conjunto de colunas e soma de controle dos valores) executadas no carregamento, garantindo que os dados analisados correspondem exatamente aos dados de origem.
