# Relatório do código: calculadora termodinâmica (versão 2)

## 1. O que tem dentro do `index.html`

| Bloco | Linguagem | Função |
|---|---|---|
| `<style>` | CSS | Aparência: cores, caixas, tela dividida |
| `<body>` | HTML | Elementos da página: botões, caixas de entrada, área de resultados |
| `<script id="dados">` | JavaScript | Os pontos das tabelas |
| `<script id="agua">` | JavaScript | Classificação e interpolação da água |
| `<script id="ar">` | JavaScript | Tabela A-17 e gás ideal |
| `<script id="analise">` | JavaScript | Trabalho, potência, Δs e frase do rendimento |
| `<script id="conceitos">` | JavaScript | Definições e leitura da magnitude |
| `<script id="tela">` | JavaScript | Ler as caixas e desenhar os resultados |

Caminho de um cálculo: **ler as caixas → converter unidades → `calcular` → `mostrar`**.

## 2. JavaScript para quem vem do Python

| JavaScript | Python |
|---|---|
| `const a = 1;` / `let a = 1;` | `a = 1` (`const` não pode ser reatribuída) |
| `function f(x){ ... }` | `def f(x):` |
| `(a) => a*2` | `lambda a: a*2` |
| `if (x === 0){ ... }` | `if x == 0:` |
| `lista.map(f)` | `[f(i) for i in lista]` |
| `lista.find(f)` | primeiro item que atende à condição |
| `` `x = ${x}` `` | `f"x = {x}"` |
| `throw new Aviso("...")` | `raise Aviso("...")` |

## 3. Os dados

`DADOS` tem quatro tabelas:

- `satT` (A-4) e `satP` (A-5): cada linha é `[T, P, vf, uf, hf, sf, vg, ug, hg, sg]`.
- `sup` (A-6) e `comp` (A-7): para cada pressão em kPa, linhas `[T, v, u, h, s]`.

A contagem de posições começa em 0, como no Python. Em uma linha de saturação, `linha[0]` é T e `linha[1]` é P.

Os valores foram gerados com IAPWS-IF97 (biblioteca `iapws` do Python), com espaçamento semelhante ao do Çengel. Não são uma cópia do livro, então as últimas casas podem diferir.

## 4. Constantes

- `Pc = 22064`: pressão crítica em kPa.
- `Tc = 373.95`: temperatura crítica em °C.
- `TOL = 0.05`: se |T − Tsat| for até 0,05 °C, considera-se saturação. Sem essa folga, seria quase impossível digitar o valor exato.
- `PROPS`: nome, símbolo e unidade das quatro propriedades. O índice `i` vale 0 para v, 1 para u, 2 para h e 3 para s.

## 5. As funções

### `interp(x, x1, x2, y1, y2)`
A base de tudo: `y = y1 + (x − x1)/(x2 − x1) × (y2 − y1)`.

- `x`: valor que você tem (por exemplo, T = 420).
- `x1`, `x2`: valores vizinhos na tabela (400 e 500).
- `y1`, `y2`: propriedade nessas duas linhas.
- `y`: propriedade procurada.

A fração diz **quanto do caminho** entre as duas linhas você andou. De 400 a 500, o valor 420 está a 20% do caminho, então y anda 20% de y1 até y2.

### `interpLinhas(x, x1, x2, a, b)`
Aplica `interp` nas quatro propriedades das linhas `a` e `b`. Devolve `r` (resultados) e `contas` (o texto mostrado no passo a passo).

### `saturacao(tipo, valor, passos)`
Procura na tabela de saturação por T (`tipo = "T"`) ou por P (`tipo = "P"`). Se o valor existe, usa a linha. Se não, interpola entre as duas vizinhas. Devolve `T`, `P`, `f` (líquido) e `g` (vapor).

### `comTitulo(sat, x, passos)`
- x = 0: líquido saturado.
- x = 1: vapor saturado.
- Entre os dois: mistura, com `y = yf + x (yg − yf)`.

### `regiaoUnica(tipo, P, T, passos)`
Cuida das tabelas A-6 (`"sup"`) e A-7 (`"comp"`).

1. Escolhe as pressões vizinhas de P (ou só uma, se P estiver na tabela).
2. Escolhe as temperaturas vizinhas de T: `abaixo` (t1) e `acima` (t2).
3. Interpola na pressão em t1 e depois em t2.
4. Interpola na temperatura.

Se não houver temperatura vizinha do lado da saturação, usa o ponto saturado na mesma pressão: vapor saturado no superaquecido, líquido saturado no comprimido.

### `comPeT(P, T, passos)`: a classificação

| Condição | Fase |
|---|---|
| T < Tsat(P) | Líquido comprimido |
| T ≈ Tsat(P) | Pede o título x |
| T > Tsat(P) | Vapor superaquecido |

Acima do ponto crítico não existe Tsat, e esses casos são tratados à parte.

Para líquido comprimido abaixo de 5 MPa: `v ≈ vf(T)`, `u ≈ uf(T)`, `s ≈ sf(T)` e `h ≈ hf(T) + vf(T) × (P − Psat)`.

### `calcular(modo, P, T, x)`
A função principal. `modo` é `"PT"`, `"Px"` ou `"Tx"`. Ela não mexe na tela, só devolve o resultado, o que facilita testar.

### `eq(titulo, formula, numeros, resposta)`
Desenha cada conta nas três linhas: Equação, Números e Resposta.

### `estadoAr(T, P)`
`T` em kelvin e `P` em kPa (ou `null`, se não for informada). Lê ou interpola a linha da A-17 e devolve `h`, `u`, `s°`, `Pr` e `vr`. Com P, calcula `v = R × T / P`, com `R = 0,287 kJ/(kg·K)`.

### `analisar(tipo, fluido, e1, e2, fluxo)`
`e1` é a entrada, `e2` é a saída e `fluxo` é a vazão ou a potência informada.

- Turbina: `w = h1 − h2`. Compressor: `w = h2 − h1`.
- `Ẇ = ṁ × w` ou `ṁ = Ẇ / w`.
- Água: `Δs = s2 − s1`. Ar: `Δs = s°2 − s°1 − R ln(P2/P1)`.
- Monta os alertas (pressões trocadas, trabalho negativo, Δs negativo).

Hipóteses: regime permanente, sem calor, sem variação de energia cinética e potencial.

### Cartões de conceito (`cartaoH`, `cartaoS`, ...)
Cada um traz a definição e uma leitura do valor. `faixa(v, cortes, textos)` escolhe o texto conforme o intervalo em que `v` cai. Os cortes são ordens de grandeza, não limites oficiais.

### Funções de tela
- `montarEstados`: cria as caixas conforme o equipamento e o fluido.
- `lerP` e `lerT`: convertem para kPa e para °C (água) ou K (ar, K = °C + 273,15).
- `lerEstado`: chama a parte da água ou do ar.
- `mostrar`: monta a página de resultados.

## 6. Limites da calculadora

- **Interpolação linear é uma aproximação.** No vapor superaquecido, v varia quase com 1/P. Entre pressões muito afastadas (10 e 50 kPa, por exemplo), o erro em v pode ser grande. O site mostra um alerta.
- **Perto de Tsat**, quando a própria Tsat foi interpolada, a classificação pode diferir do valor exato.
- **Perto do ponto crítico**, o erro da interpolação cresce bastante.
- **Fora das tabelas** (gelo, supercrítico, limites de P e T), o site explica o motivo em vez de chutar.

## 7. Sobre a tabela A-17

Os valores foram transcritos das fotos do livro. Três deles destoam dos vizinhos e das relações da própria tabela, e parecem erros de impressão. Foram mantidos como no livro:

| T (K) | Coluna | No livro | Esperado, aproximadamente |
|---|---|---|---|
| 550 | h | 555,74 | 554,74 |
| 630 | Pr | 19,84 | 19,5 (o vr, calculado a partir dele, destoa junto) |
| 1040 | vr | 23,29 | 22,4 |
