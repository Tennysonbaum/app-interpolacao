# Verificador de interpolação polinomial

Aplicativo web (um único arquivo `index.html`, sem instalação nem dependências) que resolve problemas de interpolação polinomial passo a passo, para conferir contas feitas à mão.

## O que ele faz

- **Lagrange:** cada fator de `L_k(x*)`, os produtos, `y_k·L_k(x*)` e a soma; também os polinômios base `L_k(x)` expandidos.
- **Newton (diferenças divididas):** tabela completa, cada conta da tabela, a forma de Newton e a avaliação encaixada (Horner).
- **Gregory–Newton:** tabela de diferenças finitas e as fórmulas progressiva (Δ) e regressiva (∇). Se o espaçamento não for uniforme, avisa e não aplica.
- **Polinômio na forma monomial** e verificação de que todos os métodos dão o mesmo valor e o mesmo polinômio, e de que `P(x_i) = y_i`.
- **Erro:** `ω(x*)`, `(n+1)!`, a cota `M·|ω(x*)|/(n+1)!` (se você informar `M = max|f^(n+1)|`) e o erro real (se você informar `f(x)`). Sem `M`, faz uma estimativa numérica aproximada a partir de `f`.
- **Gráfico** dos nós, do polinômio, de `f` (opcional) e do ponto `x*`.

Entradas com vírgula decimal (`1,5`), frações (`1/3`) ou expressões (`pi/4`). Com decimais e frações a aritmética é **exata** (frações com BigInt); pode-se trocar para ponto flutuante.

Funções aceitas em `f(x)`: `sin`/`sen`, `cos`, `tan`/`tg`, `exp`, `ln`, `log` (base 10), `sqrt`/`raiz`, `abs`, `asin`, `acos`, `atan`/`arctg`, `sinh`, `cosh`, `tanh`, constantes `pi` e `e`, potência com `^`.

## Como usar

Abra `index.html` em qualquer navegador (duplo clique). Não precisa de internet, exceto para carregar as fontes.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo `verificador-interpolacao`).
2. Envie `index.html`, `README.md` e `LICENSE` (botão **Add file → Upload files**, ou `git push`).
3. Em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em um ou dois minutos o app fica em `https://SEU-USUARIO.github.io/verificador-interpolacao/`.

## Exemplo de teste

Nós `0; 1; 2`, valores `1; 2; 0`, `x* = 1,5` → `P₂(1,5) = 1,375` e `P₂(x) = 1 + 2,5x − 1,5x²` (as três formulações coincidem).

## Referências

- BURDEN, R. L.; FAIRES, J. D. *Numerical Analysis*. Cap. 3, Seções 3.1 e 3.3.
- RUGGIERO, M. A. G.; LOPES, V. L. R. *Cálculo numérico: aspectos teóricos e computacionais*.
