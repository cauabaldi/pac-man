# pac-man

Versão simplificada do Pac-Man em **Linguagem C**, rodando no terminal, feita
como trabalho acadêmico.

O jogador percorre um labirinto coletando pontos enquanto os fantasmas se movem
atrás dele. O labirinto não é fixo: é carregado de um arquivo de texto, e a cada
partida o programa sorteia um dos mapas disponíveis.

## Como compilar e rodar

```bash
gcc main.c -o pacman
pacman
```

> ⚠️ O jogo usa `conio.h` e `windows.h` (leitura de tecla sem Enter, limpeza de
> tela e cores no console), então **roda no Windows**. O arquivo `mapas.txt`
> precisa estar na mesma pasta do executável.

**Controles:** `W` cima · `S` baixo · `A` esquerda · `D` direita.

## Como os fantasmas se movem

Essa foi a parte mais interessante do trabalho. O enunciado permitia que os
fantasmas andassem de forma aleatória **ou** na direção do jogador — eu
implementei os dois e transformei a escolha em um **parâmetro de dificuldade**.

A cada turno, para cada fantasma:

1. **Monta a lista de casas possíveis.** São as quatro vizinhas (sem diagonal),
   descartando paredes, posições fora do mapa e casas já ocupadas por outro
   fantasma. Se não sobrar nenhuma, o fantasma fica parado.
2. **Sorteia o comportamento.** A constante `CHANCE_PERSEGUIR` (hoje em `75`)
   define a porcentagem de turnos em que ele persegue:
   - **abaixo do valor → persegue;**
   - **acima → anda para uma casa aleatória da lista.**
3. **Perseguindo**, calcula a **distância de Manhattan** de cada casa possível
   até o jogador, separa todas as de menor distância e **sorteia entre os
   empates** — assim o movimento não fica previsível quando há mais de um
   caminho igualmente bom.

Aumentar `CHANCE_PERSEGUIR` deixa o jogo mais difícil; diminuir deixa os
fantasmas mais erráticos.

**Limitação conhecida:** a perseguição é *gulosa* — decide um passo por vez,
olhando só as casas vizinhas, sem calcular o caminho inteiro. Em labirintos com
becos, o fantasma pode ficar preso atrás de uma parede, porque a casa que mais
reduz a distância está bloqueada e ele não enxerga o contorno. Resolver isso
exigiria uma busca de caminho (BFS ou A\*), que está fora do escopo do trabalho.

## Ordem dos turnos

O jogador se move primeiro. Se o movimento dele bater em parede, os fantasmas
**não** se movem — a tentativa inválida não consome turno. Depois, cada fantasma
se move em sequência, e a colisão com o jogador é verificada **após cada
movimento**, não só no fim da rodada.

A cada movimento o jogo mostra quantos pontos já foram coletados e quantos ainda
restam.

## O arquivo `mapas.txt`

Em vez de deixar o labirinto fixo no código, os mapas ficam num arquivo de texto
e o programa **sorteia um deles** no início de cada partida.

Formato:

```
<quantidade de mapas>
<linhas> <colunas>
<linha 1 do labirinto>
<linha 2 do labirinto>
...
```

Símbolos:

| Símbolo | Significado |
|---|---|
| `#` | parede |
| `.` | ponto a coletar |
| `P` | posição inicial do jogador (obrigatório) |
| `G` | fantasma |
| espaço | caminho livre |

**Validações na leitura:** o mapa precisa ter entre 3 e 30 linhas e entre 3 e 60
colunas; linhas mais curtas que o declarado são completadas com espaço e linhas
mais longas são cortadas; o programa trata arquivo inexistente, quantidade
inválida, mapa mal formatado e mapa sem `P`. O limite é de 10 fantasmas — um `G`
a mais é ignorado.

## Estrutura do código

Arquivo único (`main.c`, ~350 linhas), organizado em funções por
responsabilidade:

- **Carregamento:** `lerLinha`, `lerMapa`, `extrairPersonagens`, `carregarMapa`
- **Consultas:** `ehParede`, `fantasmaEm`, `colidiu`, `distancia`
- **Movimento:** `moverJogador`, `moverFantasma`
- **Interface:** `desenhar`, `mudarCor`, `limparTela`, `telaFinal`
- **Loop principal:** `jogar`, `main`

Duas structs guardam o estado: `Posicao` (linha e coluna) e `Jogo`, que reúne a
matriz do labirinto, as dimensões, o jogador, o vetor de fantasmas e os
contadores de pontos coletados, pontos restantes e movimentos.

## Enunciado original

> O objetivo do trabalho consiste em implementar um programa em Linguagem C que
> simule uma versão simplificada do jogo Pac-Man. O programa deve cumprir com os
> seguintes requisitos mínimos: 1 – o jogador deve se movimentar no labirinto
> usando as teclas W (cima), S (baixo), A (esquerda) e D (direita); 2 – a cada
> movimento do jogador devem ser exibidas as quantidades de pontos coletados e
> de pontos que ainda restam; 3 – a cada movimento do jogador, os fantasmas
> também devem se mover, um após o outro; 4 – os fantasmas devem se mover
> segundo algum critério que pode ser, por exemplo, aleatório ou para uma
> posição que reduza a sua distância em relação ao jogador; 5 – a configuração
> inicial do jogo (labirinto e posição inicial do jogador e dos fantasmas) deve
> ser carregada a partir de um arquivo texto, em que haja algumas configurações
> pré-definidas, e a escolha da configuração deve ser aleatória.

## Licença

MIT.
