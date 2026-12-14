# Visão Computacional Aplicada ao Arremesso de Basquete — Banco de Dados (`bd_arremessos.csv`)

Repositório contendo o banco de dados de **100 tentativas de arremesso tipo *jump*** no basquetebol, extraído com **MediaPipe Pose** e **OpenCV** no plano sagital, desenvolvido no âmbito da pesquisa **"Visão Computacional Aplicada ao Arremesso de Basquete"**.

## Autores e afiliação

* **Arthur Siqueira Prado Laureano** — Universidade Federal do Ceará (UFC) — `arthursiqueira@alu.ufc.br`
* **Márcio André Baima Amora** — Universidade Federal do Ceará (UFC) — `marcio@sobral.ufc.br`

## Conteúdo do repositório

* `bd_arremessos.csv`: arquivo tabular com 100 registros e 7 colunas (sem valores ausentes).

## Dicionário de dados (`bd_arremessos.csv`)

| Coluna | Tipo | Descrição | Valores / Intervalo |
| :--- | :---: | :--- | :--- |
| `id_arremesso` | `int64` | Identificador sequencial da tentativa | `1` a `100` |
| `arremesso` | `object` | Link para o arquivo de vídeo correspondente no Google Drive | 100 URLs únicas |
| `angulo_ombro` | `float64` | Ângulo articular do ombro no quadro crítico da fase de lançamento (°) | `105,70°` a `123,70°` (média `112,98° ± 3,98°`) |
| `angulo_cotovelo` | `float64` | Ângulo articular do cotovelo no quadro crítico da fase de lançamento (°) | `121,80°` a `168,60°` (média `149,57° ± 9,50°`) |
| `resultado` | `object` | Classificação técnica baseada nos limiares angulares (`angulo_ombro >= 110°` e `angulo_cotovelo >= 150°`) | `Adequado` (`48`) ou `Inadequado` (`52`) |
| `feedback` | `object` | Mensagem de orientação corretiva associada à execução | 4 categorias (`Arremesso correto`, `Aumentar o ângulo do cotovelo`, `Aumentar o ângulo do ombro e cotovelo`, `Aumentar o ângulo do ombro`) |
| `pontuou` | `int64` | Indicador de conversão do arremesso na cesta | `0` = não converteu (`59`), `1` = converteu (`41`) |

## Resumo do conjunto de dados

* **Total de arremessos:** 100 tentativas de um único atleta em plano sagital (câmera a 4 m do atleta, distância atleta–cesta de 4,6 m, altura da câmera de 1,20 m, cesta a 3,05 m).
* **Classificação técnica:** 48 arremessos *Adequado* (`angulo_ombro` médio de `115,83° ± 3,17°`; `angulo_cotovelo` médio de `157,22° ± 4,64°`; conversão de `66,67%`, 32/48) e 52 *Inadequado* (`angulo_ombro` médio de `110,35° ± 2,60°`; `angulo_cotovelo` médio de `142,51° ± 7,02°`; conversão de `17,31%`, 9/52).
* **Conversão geral:** 41 convertidos (`41%`) e 59 não convertidos (`59%`).

## Citação

Se este banco de dados for útil na sua pesquisa, por favor cite os autores:

> Laureano, A. S. P., & Amora, M. A. B. (2026). *Visão Computacional Aplicada ao Arremesso de Basquete — Banco de Dados (`bd_arremessos.csv`)*. Universidade Federal do Ceará (UFC).

## Licença

Este banco de dados está licenciado sob a licença **[Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt-br)** — consulte o arquivo `LICENSE` para mais detalhes.
