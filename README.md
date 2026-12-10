# WRC - Análise da distribuição dos títulos entre pilotos, fabricantes e nacionalidades

O projeto utiliza uma base adaptada de um artigo da Wikipédia sobre os campeões do Campeonato Mundial de Rali (WRC). O conjunto reúne 50 registros anuais, de 1977 a 2026, com informações sobre os pilotos campeões, suas nacionalidades e os fabricantes dos carros utilizados.

O objetivo é analisar como a distribuição dos títulos entre pilotos, fabricantes e nacionalidades se modificou ao longo desse período, identificando momentos de maior diversidade de campeões e de concentração das conquistas em poucos pilotos e fabricantes.

## Pergunta Central
Ao longo dos anos, os títulos passaram a se concentrar em menos pilotos e fabricantes?


## Ampliação da base de dados
O escopo inicial da base limitava a profundidade das análises. Para ampliar as possibilidades de exploração, foi realizada uma coleta complementar de dados, permitindo cruzar novas informações com os registros existentes e investigar outras questões.

<p align="center">
  <img src="images/wrc_base_indicadores.svg" alt="Panorama geral da base">
</p>

Os registros de 1977 e 1978 correspondem à FIA Cup for Rally Drivers, competição que antecedeu o Campeonato Mundial de Pilotos.


## Problema analítico

A distribuição dos títulos permite identificar os campeões, mas não mostra, por si só, a diversidade dos pilotos presentes nas primeiras posições.
Assim, o projeto investiga como a diversidade de campeões e a permanência dos pilotos no top 5 evoluíram ao longo do tempo. A análise também considera a representação de fabricantes e nacionalidades entre os campeões e os primeiros colocados.


## Perguntas analíticas


**Pergunta 1 — Pilotos:** Como a diversidade de campeões evoluiu ao longo do tempo e como se comportou a permanência dos pilotos no top 5?

**Pergunta 2 — Fabricantes e nacionalidades:** Como a presença de fabricantes e nacionalidades entre os campeões e os cinco primeiros colocados variou ao longo das temporadas?

As análises que dependem da classificação geral completa consideram as 48 temporadas declaradas completas. Os anos de 1977 e 1978 são tratados separadamente devido à cobertura parcial. Os resultados associados aos fabricantes representam os carros utilizados pelos pilotos, e não os títulos do Campeonato Mundial de Construtores.


## Resposta à pergunta 1 - Concentração de títulos e diversidade nas primeiras posições

### Metodologia
Foram utilizadas duas medidas complementares:

- **Diversidade de campeões:** quantidade de pilotos diferentes que conquistaram títulos nas dez temporadas mais recentes. Cada piloto é contado uma única vez, mesmo que tenha vencido vários títulos.
- **Permanência no top 5:** percentual de pilotos que terminaram entre os cinco primeiros e também estavam nesse grupo na temporada anterior.


#### Visualização 1 — Diversidade de campeões ao longo do tempo

Para cada ano, podemos considerar a temporada indicada e as nove anteriores. Assim, o ponto de 1986 representa 1977–1986; o de 1987 representa 1978–1987, e assim por diante.

<p align="center">
  <img src="images/wrc_concentracao_vencedores.svg" alt="Concentração de títulos">
</p>

Valores menores indicam títulos divididos entre menos pilotos; valores maiores indicam maior diversidade de campeões.


#### Visualização 2 — Permanência dos pilotos no TOP 5

A permanência é calculada por:

$$
P_t = \frac{|Top5_t \cap Top5_{t-1}|}{5} \times 100
$$

Onde:

- **\(P_t\):** percentual de permanência na temporada analisada.
- **\(Top5_t\):** grupo dos cinco primeiros pilotos dessa temporada.
- **\(Top5_{t-1}\):** grupo dos cinco primeiros da temporada anterior.
- **\(\cap\):** identifica os pilotos presentes nos dois grupos.
- **As barras \(|\ |\):** indicam a quantidade desses pilotos.

Por exemplo, se quatro dos cinco pilotos também estavam no top 5 da temporada anterior:

$$
P_t = \frac{4}{5} \times 100 = 80\%
$$

Isso significa que **quatro pilotos permaneceram e um entrou no grupo**. A ordem entre os cinco não altera o cálculo.

<p align="center">
  <img src="images/wrc_permanencia_top5.png" alt="Permanência dos top 5">
</p>

### Interpretação conjunta

A diversidade de campeões caiu de nove pilotos na janela de 1977–1986 para dois na janela de 2003–2012. O indicador permaneceu em dois até a janela encerrada em 2018 e voltou a subir, chegando a cinco em 2017–2026. Mesmo quando apenas dois pilotos dividiam os títulos nas janelas de dez temporadas, a composição do top 5 variava de um ano para outro. Em 2013, por exemplo, apenas dois dos cinco primeiros colocados de 2012 permaneceram no grupo.

## Resposta à pergunta 2 - Fabricantes e nacionalidades entre os campeões e fabricantes no TOP 5

### Metodologia

Para analisar os campeões, é viável manter a janela móvel de dez temporadas utilizada anteriormente. Em cada janela, deve-se contar quantos fabricantes e quantas nacionalidades estiveram associados aos pilotos campeões. Cada fabricante e cada nacionalidade foram contados uma única vez por janela.

Para analisar o top 5, foi considerado os carros utilizados pelos cinco primeiros colocados de cada temporada com classificação completa. Quando um piloto competiu por mais de um fabricante no mesmo ano, foi incluído todas as marcas registradas para ele. Por esse critério, cinco pilotos podem representar mais de cinco fabricantes.

#### Visualização 1 — Fabricantes X Nacionalidade
