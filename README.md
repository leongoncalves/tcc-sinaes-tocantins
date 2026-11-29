# Indicadores de qualidade do SINAES no Tocantins (2017–2023)

Material de reprodução da análise do Trabalho de Conclusão de Curso de Leonardo Gonçalves Pereira, na especialização em Análise de Dados como Método de Apoio às Políticas Públicas da UFRRJ/CEAD. Orientador: Dr. Teófilo Henrique Pereira de Paula.

A pesquisa analisa o CPC, o Conceito Enade e a nota padronizada do IDD dos cursos classificados no Tocantins nas planilhas do Inep. Inclui estatística descritiva, regressões, modelos multinível, análises de sensibilidade e comparações com o restante do Brasil e com os estados do Norte.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/leongoncalves/tcc-sinaes-tocantins/blob/main/analise_sinaes_tocantins_colab.ipynb)

## Arquivos

```text
analise_sinaes_tocantins_colab.ipynb
dados_brutos/
    cpc_2017.xlsx
    cpc_2018.xlsx
    cpc_2019.xlsx
    cpc_2021.xlsx
    cpc_2022.xlsx
    cpc_2023.xlsx
SHA256SUMS.txt
```

As planilhas são os arquivos públicos de resultados de CPC do Inep utilizados na pesquisa. Elas também contêm os indicadores de Enade e IDD empregados na análise. Os arquivos foram preservados sem edição manual; seus hashes SHA-256 constam em `SHA256SUMS.txt`.

Fonte institucional: [Indicadores de Qualidade da Educação Superior — dados abertos do Inep](https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/indicadores-educacionais/indicadores-de-qualidade-da-educacao-superior).

## Como executar

1. Baixe as seis planilhas da pasta `dados_brutos`. Para obter todos os arquivos de uma vez, use **Code → Download ZIP** e extraia o arquivo no computador.
2. Abra o notebook pelo botão **Abrir no Google Colab**. O notebook está configurado para a linguagem R.
3. Execute as **duas células de código da seção 0**, na ordem em que aparecem. Elas preparam as dependências e criam as pastas de trabalho.
4. No painel de arquivos do Colab, envie as seis planilhas para `/content/dados_brutos`, mantendo os nomes e a extensão `.xlsx`. A pasta fica no ambiente temporário do Colab; não é necessário montar o Google Drive.
5. Depois dos uploads, execute as células restantes na ordem, a partir da seção 1. Se preferir, use **Executar tudo** nesse momento. Caso falte algum arquivo, o notebook interrompe a execução e informa seu nome.
6. Ao terminar, baixe `resultados_tcc.zip` pelo painel de arquivos. Ele contém tabelas, figuras, a base harmonizada e o registro das versões efetivamente utilizadas.

A preparação inicial pode demorar, dependendo da conexão e da instalação dos pacotes. Os arquivos criados na máquina temporária do Colab devem ser baixados antes do encerramento da sessão.

## Saídas

- `saidas/resultados_tcc_sinaes_to.xlsx`: tabelas dos resultados e verificações.
- `saidas/base_tocantins_harmonizada.xlsx` e `.rds`: registros harmonizados do Tocantins, incluindo os que não têm CPC calculado.
- `saidas/figuras/`: nove figuras.
- `saidas/sessionInfo.txt`: versões do R e das dependências.
- `resultados_tcc.zip`: cópia compactada das saídas.

## Conferências de reprodução

Com os arquivos fornecidos, a análise principal de CPC reúne **426 registros curso–edição, 248 cursos e 24 IES**. São excluídos nove registros sem CPC calculado. O IDD está disponível em **421** dos 426 registros da análise principal.

O critério do estudo identifica **14 cursos com desempenho consistentemente baixo** e **19 em alerta**. Alerta significa uma única edição com CPC disponível no período e faixa 1 ou 2; não é uma afirmação sobre a situação atual do curso. As diferenças estimadas expressam associações, sem interpretação causal.

Nos modelos multinível, os intervalos de confiança utilizam a distribuição t com os graus de liberdade de Satterthwaite, em coerência com os testes dos coeficientes.

## Ambiente e limites da verificação

A análise do TCC foi executada localmente em **R 4.5.0**. A versão do R e dos pacotes disponíveis no Colab pode mudar; consulte o `sessionInfo.txt` produzido em cada execução.

Antes da publicação, a sequência estatística das células foi conferida por execução local com os mesmos arquivos de entrada. A preparação Linux e a interface de execução no Google Colab precisam ser verificadas no próprio serviço; a execução local não equivale a um teste completo da infraestrutura do Colab.

## Autoria e dados

Autor da pesquisa: **Leonardo Gonçalves Pereira**.

Origem das planilhas: **Instituto Nacional de Estudos e Pesquisas Educacionais Anísio Teixeira (Inep)**. O compartilhamento deste material não atribui ao autor do TCC a autoria dos dados oficiais.
