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

### Interpretação

A diversidade de campeões caiu de nove pilotos na janela de 1977–1986 para dois na janela de 2003–2012. O indicador permaneceu em dois até a janela encerrada em 2018 e voltou a subir, chegando a cinco em 2017–2026. Mesmo quando apenas dois pilotos dividiam os títulos nas janelas de dez temporadas, a composição do top 5 variava de um ano para outro. Em 2013, por exemplo, apenas dois dos cinco primeiros colocados de 2012 permaneceram no grupo.

## Resposta à pergunta 2 - Fabricantes X Nacionalidades entre o TOP 5

### Metodologia

Entre os campeões, a análise conta quantas marcas de carros e quantas nacionalidades aparecem a cada dez temporadas. A contagem avança um ano por vez. Assim, o ponto de 1986 representa as temporadas de 1977 a 1986, e o de 1987 representa as de 1978 a 1987. Cada marca e cada nacionalidade contam apenas uma vez por intervalo, mesmo que apareçam em vários títulos.

Para o top 5, a comparação é anual e considera as 48 temporadas com classificação completa. Em cada temporada, a análise conta as marcas dos carros utilizados pelos cinco primeiros colocados. Se dois pilotos correram pela mesma marca, ela conta uma vez. Se um piloto utilizou carros de duas marcas ao longo do ano, ambas entram na contagem. Por isso, o total pode passar de cinco marcas.

### Visualização 1 — Quantas marcas e nacionalidades aparecem entre os campeões?

<p align="center">
  <img src="images/wrc_diversidade_fabricantes_nacionalidades.svg" alt="Marcas dos carros e nacionalidades dos pilotos campeões">
</p>

A linha contínua mostra o número de marcas. A linha tracejada mostra o número de nacionalidades. A tabela destaca três pontos do gráfico.

| Temporadas | Marcas dos carros dos campeões | Nacionalidades dos campeões |
|---|---:|---:|
| 1977–1986 | 6 | 4 |
| 2007–2016 | 2 | 1 |
| 2017–2026 | 3 | 5 |

Entre 2007 e 2016, todos os títulos ficaram com dois pilotos franceses, Sébastien Loeb e Sébastien Ogier. Por isso, aparece apenas uma nacionalidade, embora os campeões tenham utilizado carros de duas marcas: Citroën e Volkswagen.

Entre 2017 e 2026, cinco nacionalidades voltaram a aparecer entre os campeões. Nesse mesmo intervalo, os carros dos vencedores representaram três marcas, e pilotos da Toyota conquistaram sete dos dez títulos.


### Visualização 2 — Quantas marcas aparecem entre os cinco primeiros?

<p align="center">
  <img src="images/wrc_fabricantes_top5.svg" alt="Fabricantes representados pelos TOP 5">
</p>

Cada coluna representa uma temporada. Em 1981 e 1982, os pilotos que terminaram entre os cinco primeiros utilizaram carros de sete marcas diferentes em cada ano. Foi a maior variedade registrada na base.

Em 2026, o top 5 reuniu duas marcas: quatro pilotos competiram pela Toyota e um pela Hyundai.

### Interpretação

A diversidade de marcas e a de nacionalidades seguiram caminhos diferentes. Da primeira para a última janela de dez temporadas, o número de marcas entre os campeões caiu de seis para três, enquanto o de nacionalidades passou de quatro para cinco. Assim, no intervalo mais recente, pilotos de mais países conquistaram títulos com carros de menos fabricantes.

A classificação de 2026 mostra como essa concentração também apareceu entre os primeiros colocados: além de estar associada a sete dos dez títulos mais recentes, a Toyota esteve presente em quatro das cinco primeiras posições naquela temporada.


## Conclusão do projeto

A diversidade de pilotos voltou a crescer nas temporadas mais recentes, mas os títulos continuaram concentrados em poucas marcas.

Na comparação entre o início e o fim da série, os títulos ficaram distribuídos entre menos pilotos e fabricantes. Essa mudança ocorreu em fases. Entre 1977 e 1986, nove pilotos venceram com carros de seis marcas. Entre 2007 e 2016, apenas dois pilotos e duas marcas dividiram os dez títulos. Na última janela, de 2017 a 2026, a diversidade voltou a crescer, chegando a cinco pilotos e três marcas.

A Toyota se destacou com diferentes pilotos. Entre 2019 e 2026, quatro pilotos conquistaram títulos com carros da marca: Ott Tänak, Sébastien Ogier, Kalle Rovanperä e Elfyn Evans. Isso mostra que o sucesso da Toyota se repetiu com diferentes campeões na atualidade.

| Ott Tänak | Sébastien Ogier | Kalle Rovanperä | Elfyn Evans |
|:---:|:---:|:---:|:---:|
| <img src="images/ott-tanak.jpg" alt="Ott Tänak" width="160"> | <img src="images/sebastien-ogier.jpg" alt="Sébastien Ogier" width="160"> | <img src="images/kalle-rovanpera.jpg" alt="Kalle Rovanperä" width="160"> | <img src="images/elfyn-evans.jpg" alt="Elfyn Evans" width="160"> |
| 2019 | 2020, 2021 e 2025 | 2022 e 2023 | 2026 |

Quanto às nacionalidades, a França se destacou com 19 dos 50 títulos registrados na base. Loeb e Ogier conquistaram 18 deles, com nove títulos cada. Assim, grande parte desse resultado está ligada à trajetória de apenas dois pilotos. Esses números, por si só, são insuficientes para afirmar que um piloto francês tem maior chance de ser campeão.

Outrossim, os resultados permitem identificar concentração e renovação ao longo do tempo. Para avaliar quanto o carro ou a nacionalidade influenciaram a chance de conquistar um título, seriam necessárias comparações que considerassem também a experiência dos pilotos, as equipes e as condições de participação.

## Ferramentas Utilizadas

Excel para a base de dados; Python para análises e exportação dos gráficos estáticos apresentados neste README; GitHub para documentação e disponibilização do projeto e Linkedin para divulgação.

## Conclusões individuais

Uma das primeiras dificuldades que encontrei foi perceber os limites da base inicial. Os registros dos campeões permitiam analisar a distribuição dos títulos, mas vi a oportunidade de aprofundar a exploração com informações sobre os demais pilotos. Por isso, ampliei a coleta com as classificações gerais das temporadas. Essa etapa também exigiu conferir duplicatas, valores ausentes e diferenças de cobertura entre os anos.

Outra dificuldade foi escolher gráficos que respondessem às perguntas de forma clara. Procurei aplicar os princípios apresentados nas aulas e construir visualizações simples, que pudessem ser compreendidas por pessoas com diferentes níveis de familiaridade com gráficos. Uma escolha importante foi a janela móvel de dez temporadas, que permitiu acompanhar as mudanças na diversidade de campeões sem dividir a história em períodos fixos.

Durante a elaboração das visualizações, precisei rever títulos, cores, fontes e explicações dos eixos. A ajuda da IA tornou esses ajustes menos trabalhosos e facilitou a comparação entre alternativas. Algumas escolhas faziam sentido durante a análise, mas exigiam explicações demais para quem estava vendo o gráfico pela primeira vez. Esse processo me ajudou a compreender que a apresentação também faz parte do trabalho analítico.

Também aprendi a ter mais cuidado com as conclusões. A presença frequente de uma marca ou nacionalidade entre os campeões despertou novas perguntas, mas afirmar que esses fatores aumentam a chance de vitória exigiria considerar outras condições. Foi necessário distinguir o que a base mostrava daquilo que ainda precisaria ser investigado.

O projeto contribuiu para meu desenvolvimento na pós-graduação do Mackenzie ao aproximar a exploração dos dados da preocupação com a comunicação dos resultados. Agradeço ao professor Marcelo pela orientação e pelas aulas, que me ajudaram a avaliar as visualizações com mais critério e a pensar na compreensão de quem vai lê-las.


## Créditos e agradecimentos

**Instituição:** Universidade Presbiteriana Mackenzie  
**Orientador:** [Marcelo V. Marcondes](https://github.com/mvm-sp) 

Agradeço firmemente ao professor Marcelo pelos conhecimentos compartilhados e pela orientação do projeto ao longo das aulas.
