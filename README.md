# WRC - Análise da distribuição dos títulos entre pilotos, fabricantes e nacionalidades
---
O projeto utiliza uma base adaptada de um artigo da Wikipédia sobre os campeões do Campeonato Mundial de Rali (WRC). O conjunto reúne 50 registros anuais, de 1977 a 2026, com informações sobre os pilotos campeões, suas nacionalidades e os fabricantes dos carros utilizados.

O objetivo é analisar como a distribuição dos títulos entre pilotos, fabricantes e nacionalidades se modificou ao longo desse período, identificando momentos de maior diversidade de campeões e de concentração das conquistas em poucos pilotos e fabricantes.

## Pergunta Central
Ao longo dos anos, os títulos passaram a se concentrar em menos pilotos e fabricantes?

---
## Ampliação da base de dados
O escopo inicial da base limitava a profundidade das análises. Para ampliar as possibilidades de exploração, foi realizada uma coleta complementar de dados, permitindo cruzar novas informações com os registros existentes e investigar outras questões.

<p align="center">
  <img src="images/wrc_base_indicadores.svg" alt="Panorama geral da base">
</p>

Os registros de 1977 e 1978 correspondem à FIA Cup for Rally Drivers, competição que antecedeu o Campeonato Mundial de Pilotos.

--
## Problema analítico

A distribuição dos títulos permite identificar os campeões, mas não mostra, por si só, a diversidade dos pilotos presentes nas primeiras posições.
Assim, o projeto investiga como a diversidade de campeões e a permanência dos pilotos no top 5 evoluíram ao longo do tempo. A análise também considera a representação de fabricantes e nacionalidades entre os campeões e os primeiros colocados.

---
## Perguntas analíticas

**Pergunta 1 — Pilotos:** Como a diversidade de campeões evoluiu ao longo do tempo e como se comportou a permanência dos pilotos no top 5?

**Pergunta 2 — Fabricantes e nacionalidades:** Como a presença de fabricantes e nacionalidades entre os campeões e os cinco primeiros colocados variou ao longo das temporadas?

As análises que dependem da classificação geral completa consideram as 48 temporadas declaradas completas. Os anos de 1977 e 1978 são tratados separadamente devido à cobertura parcial. Os resultados associados aos fabricantes representam os carros utilizados pelos pilotos, e não os títulos do Campeonato Mundial de Construtores.


## Resposta à pergunta 1 - Concentração de títulos e diversidade nas primeiras posições
---
### Metodologia
Utilizei duas medidas complementares:

- **Diversidade de campeões:** quantidade de pilotos diferentes que conquistaram títulos nas dez temporadas mais recentes. Cada piloto é contado uma única vez, mesmo que tenha vencido vários títulos.
- **Permanência no top 5:** percentual de pilotos que terminaram entre os cinco primeiros e também estavam nesse grupo na temporada anterior.

### Visualização 1 — Diversidade de campeões ao longo do tempo
---
Para cada ano, considerei a temporada indicada e as nove anteriores. Assim, o ponto de 1986 representa 1977–1986; o de 1987 representa 1978–1987, e assim por diante.

<p align="center">
  <img src="images/wrc_concentracao_vencedores.svg" alt="Concentração de títulos">
</p>
Valores menores indicam títulos divididos entre menos pilotos; valores maiores indicam maior diversidade de campeões.

### Visualização 2 — Permanência dos pilotos no top 5
---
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
  <img src="images/wrc_concentracao_vencedores.svg" alt="Concentração de títulos">
</p>

### Interpretação conjunta
---
As duas visualizações permitem investigar se a redução da diversidade de campeões coincidiu com maior permanência dos mesmos pilotos nas primeiras posições. Esses comportamentos serão comparados sem assumir que a repetição de campeões, isoladamente, representa menor equilíbrio nas disputas.
