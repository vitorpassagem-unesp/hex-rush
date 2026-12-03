# Relatório – HexRush

Projeto final de Microprocessadores 2026: jogo de conversão binário → hexadecimal na placa **DE2-115** (Nios II, Altera Monitor Program).

**Grupo:** Gustavo Gomes da Cruz, Gustavo Varjão de Frias, Moisés Nascimento Dearo e Vitor Passagem.

Este relatório traz as principais decisões do projeto, com justificativas, e as dificuldades encontradas. O funcionamento de cada arquivo está no [README](README.md), e a especificação completa (todas as decisões, a máquina de estados detalhada e as interfaces das sub-rotinas) está em [`docs/especificacao.md`](docs/especificacao.md).

---

## 1. Visão geral

Um alvo hexadecimal surge em HEX7 e anda um display para a direita a cada período do timer. O jogador monta o mesmo valor em binário em SW[17:14], e HEX0 mostra esse valor em hex. Quando o alvo chega em HEX0, o valor das chaves é comparado com o alvo:

- **acerto:** +1 ponto, e o jogo fica 6,25% mais rápido;
- **erro:** −1 vida.

Com 0 vidas, a partida termina. Os LEDR mostram o próximo alvo em unário, os LEDG mostram as vidas, e o terminal recebe uma linha por rodada. KEY1 inicia e reinicia a partida, KEY2 pausa e continua, e KEY0 é o reset da placa.

---

## 2. Decisões e justificativas

### 2.1 Período inicial: 1 s por display

O alvo anda um display por segundo (50.000.000 ciclos a 50 MHz). Como ele percorre HEX7 → HEX1 e a rodada termina no passo seguinte, o jogador tem **7 s** na primeira rodada para converter o alvo e montar o valor nas chaves. É um tempo confortável para quem ainda está aprendendo a conversão; a dificuldade vem da aceleração. O valor está em `PERIODO_INICIAL`, no `constants.s`.

### 2.2 Aceleração: 6,25% por acerto

O enunciado dá 10% como exemplo, e a primeira decisão do grupo foi 5% (`p − p/20`). Nos testes descobrimos que o processador da placa **não tem as instruções `div` nem `mul`**. Com isso, o divisor da redução precisa ser uma potência de 2, para que a conta vire um deslocamento:

```asm
next_period:
    srli  r2, r4, ACEL_SHIFT        /* r2 = periodo / 16 */
    sub   r2, r4, r2                /* r2 = periodo - periodo / 16 */
```

Com `ACEL_SHIFT = 4`, cada acerto tira 1/16 do período, ou seja, 6,25%:

| Acertos | 0 | 10 | 20 | 30 | 50 |
|---|---|---|---|---|---|
| Período | 1000 ms | ~524 ms | ~275 ms | ~144 ms | ~40 ms |

### 2.3 Sem limite mínimo de período

A regra 7 do enunciado fala em reduzir o período "até um limite mínimo". **O grupo optou por não ter piso**: a cada acerto o jogo fica mais rápido, até se tornar impraticável. Isso funciona como fim natural das partidas longas. Em aritmética inteira, a redução para sozinha quando o período fica abaixo de 16 ciclos (`p >> 4` vira 0), então o período nunca chega a zero.

### 2.4 Técnica de acesso a cada periférico

O modelo geral é: as rotinas de interrupção **só levantam flags** na memória (`FLAG_TICK`, `FLAG_KEY1`, `FLAG_KEY2`), e todo o trabalho fica no laço principal. Assim a RTI é curta, como pede a seção 6.2, e a UART, que pode esperar a fila esvaziar, nunca é chamada dentro de uma interrupção.

| Periférico | Técnica | Justificativa |
|---|---|---|
| Interval Timer | **Interrupção** | É o relógio do jogo; com interrupção não há laço de espera para medir tempo (seção 6.2), e a temporização fica separada da lógica. |
| KEY1, KEY2 | **Interrupção** | Resposta imediata em qualquer estado; pausar e reiniciar viram apenas um flag a consultar. |
| SW[17:14] | **Polling** | A porta das chaves não gera interrupção; o valor é lido a cada volta do laço (para HEX0) e no instante da comparação. |
| JTAG UART | **Polling** do WSPACE | É só saída. A fila tem 64 posições e cada linha tem cerca de 55 caracteres, então a escrita quase nunca espera. Interrupção exigiria um buffer circular só para isso. |
| HEX, LEDR, LEDG | Escrita direta | Só saída; não há evento a esperar. |

Um tick que chega antes de o laço consumir o anterior se perde, em vez de acumular: o flag vale 0 ou 1. Assim o alvo nunca pula displays, mesmo com o período muito curto.

### 2.5 Geração dos alvos: sequência fixa de 100 valores

Em vez de um gerador, o jogo usa **uma sequência fixa de 100 alvos escolhida pelo grupo** (`targets.s`), na qual os 16 dígitos aparecem. A lista é circular: depois do 100º alvo, volta ao primeiro.

Com isso, as partidas são **reproduzíveis**: a mesma sequência de jogadas sempre gera a mesma saída, o que facilita testar e depurar. A escolha também não depende de nenhuma fonte de aleatoriedade em hardware nem de divisão (o processador não tem `div`; o "mod 100" da lista é feito por subtração). Como toda partida começa no primeiro alvo, a "Sequencia" impressa no fim de jogo sai da própria lista, sem precisar de um buffer de histórico.

### 2.6 Regras que o enunciado deixou abertas

| Regra | Decisão | Justificativa |
|---|---|---|
| Vidas iniciais | 3 | Cabem com folga nos LEDG e permitem alguns erros enquanto o jogador se acostuma. |
| Pontuação | 1 ponto por acerto | Pontos = número de acertos, o que deixa o placar fácil de interpretar. |
| Quando o acerto é decidido | No instante em que o alvo chega a HEX0 | É a leitura do grupo para "antes que ele alcance HEX0", compatível com a Figura 1 do enunciado (o acerto em t₆ é marcado com o alvo em HEX1, chegando). O valor das chaves pode mudar durante o percurso; vale o que estiver montado na chegada. |
| Antes de jogar | Tela `PLAY` e mensagem `Pressione KEY1 para iniciar` | O jogador sabe que a placa está pronta e qual botão usar. |
| Pausa | Congela tudo, inclusive HEX0 | A pausa congela o jogo inteiro; HEX0 volta a acompanhar as chaves ao despausar. KEY1 durante a pausa reinicia a partida. |
| Fim de jogo | Tela `GO  dddd` (pontos com zeros à esquerda), LEDs apagados | O placar fica visível na placa, não só no terminal. KEY1 começa outra partida; KEY2 é ignorado. |
| Formato da UART | Igual ao exemplo, mas números sem zeros à esquerda e letras maiúsculas | O enunciado deixa o formato livre; sem zeros, o número da rodada nunca é cortado, mesmo passando de 99. |

---

## 3. Arquitetura

### 3.1 Máquina de estados

Cada estado é um trecho do `main.s` com rótulo próprio, e mudar de estado é desviar para ele. INICIO e FIM_RODADA são estados de passagem: executam e seguem sem esperar evento.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> AGUARDANDO : ligar ou KEY0 (reset)
    AGUARDANDO --> INICIO : KEY1
    INICIO --> JOGANDO : sempre
    JOGANDO --> JOGANDO : tick e alvo antes de HEX1
    JOGANDO --> FIM_RODADA : tick e alvo em HEX1
    JOGANDO --> PAUSADO : KEY2
    JOGANDO --> INICIO : KEY1
    PAUSADO --> JOGANDO : KEY2
    PAUSADO --> INICIO : KEY1
    FIM_RODADA --> JOGANDO : acerto ou ainda há vidas
    FIM_RODADA --> FIM_JOGO : erro e 0 vidas
    FIM_JOGO --> INICIO : KEY1
```

No JOGANDO, os eventos são tratados na ordem **KEY1 → KEY2 → tick**, para que reiniciar vença qualquer outro evento simultâneo.

### 3.2 Organização do código

| Arquivo | Papel |
|---|---|
| `constants.s` | Todas as constantes (endereços, período, aceleração, vidas, letras), incluídas por `.include` (seção 6.2) |
| `interrupts.s` | RTI em `0x20` e ISRs do timer e dos botões |
| `main.s` | `_start`, flags e máquina de estados |
| `display.s`, `leds.s`, `timer.s`, `uart.s` | Um módulo por periférico |
| `targets.s` | Lista de alvos |
| `utils.s` | Conversão para decimal, usada pela tela GO e pela UART |
| `tests/` | Testes isolados de módulos |

As interfaces seguem a convenção do Nios II: argumentos em r4–r7, retorno em r2, e r16–r23 preservados. As variáveis do jogo ficam em registradores preservados (r16 pontos, r17 vidas, r18 rodada, r19 posição do alvo, r20 índice na lista, r21 período), e só os flags ficam na memória, porque a ISR os escreve a qualquer momento. As interfaces foram definidas e registradas na especificação antes de os módulos serem escritos (seção 6.1, item 5).

### 3.3 Comentários

O código tem três níveis de comentário:
1. cada rotina tem um cabeçalho com entradas, saídas e **o porquê** das escolhas;
2. cada trecho pequeno tem um comentário dizendo o que o trecho faz;
3. cada linha diz o que ela faz **no contexto do jogo** (por exemplo, "traz SW[17:14] para os bits 3:0", e não "desloca 14 à direita").

O porquê exigido pela seção 5 fica nos dois primeiros níveis.

---

## 4. Dificuldades encontradas e como foram resolvidas

### 4.1 Processador sem divisão nem multiplicação

Descobrir que o Nios II da placa não tem `div` nem `mul` foi a parte mais difícil do projeto, porque duas funções dependiam dessas instruções: a aceleração (`p − p/20`) e a conversão de números para decimal (tela GO e UART). Foi difícil pensar em soluções que não as usassem.

- **Aceleração:** trocamos 5% por 6,25%, que é um deslocamento (seção 2.2).
- **Conversão decimal:** o `to_bcd` conta quantas vezes cada potência de 10 cabe no número, subtraindo, e guarda cada contagem num nibble (507 → `0x00000507`). São no máximo 9 subtrações por dígito:

```asm
.Lbcd_subtrai:
    bltu  r8, r11, .Lbcd_guarda     /* se valor < potencia, digito pronto */
    sub   r8, r8, r11               /* tira uma potencia do valor */
    addi  r12, r12, 1               /* soma 1 ao digito */
    br    .Lbcd_subtrai             /* tenta tirar de novo */
```

O mesmo raciocínio resolveu o "mod 100" da lista de alvos, feito subtraindo 100.

### 4.2 Posição da RTI no Monitor Program

Tentamos posicionar a RTI com a seção `.exceptions`, que não depende da ordem dos arquivos. O linker do Monitor Program 11.0 recusou o projeto: a seção ficava em `0x20`, e o `.text` começava em `0x0`, sobrepondo as duas.

**Solução:** voltamos ao jeito dos labs, com `.org 0x20` no início do `interrupts.s`. Isso cria uma regra: **o `interrupts.s` precisa ser o primeiro arquivo da lista do projeto**, porque o `.org` conta a partir do início do arquivo. Fora de ordem, o projeto monta sem erro, mas as interrupções vão para o lugar errado. Para conferir, basta ver se o endereço `0x20` do Disassembly contém `rdctl et, ipending`. A regra está no README e no topo do próprio arquivo.

### 4.3 A RTI dos labs corrompia o código interrompido

A RTI que usamos nos labs chamava a ISR com `call` sem salvar o `ra` e usava registradores sem salvá-los. Nos labs, o programa principal era só um laço vazio, então isso não aparecia. No jogo, o laço principal está sempre no meio de alguma conta e teria seus registradores corrompidos.

**Solução:** mantivemos a estrutura do lab 5 (`RTI` → `call` da ISR → `END_HANDLER: eret`), mas a RTI agora salva `ra`, r8, r9 e r10 na pilha antes de chamar as ISRs e os restaura antes do `eret`:

```asm
    subi  sp, sp, 16                /* reserva 4 words na pilha */
    stw   ra, 0(sp)                 /* salva ra (os calls abaixo o alteram) */
    stw   r8, 4(sp)                 /* salva r8 */
    stw   r9, 8(sp)                 /* salva r9 */
    stw   r10, 12(sp)               /* salva r10 */
```

Além disso, as ISRs só levantam flags e nunca tocam nos registradores do jogo (r16–r23).

### 4.4 O jogo parava sem o terminal aberto

A UART é acessada por polling: o `uart_putc` espera haver espaço na fila de saída. Com o terminal do Monitor Program fechado, ninguém esvazia a fila; ela enche na primeira linha de rodada, e o jogo fica parado esperando.

**Solução:** passamos a sempre rodar o jogo com o terminal aberto e registramos isso no README, nas instruções de execução.

### 4.5 Alterações que ficaram fora da `main`

Duas vezes, um pull request foi aceito antes de os últimos commits da branch chegarem ao GitHub. Esses commits ficaram fora da `main` sem que ninguém percebesse, e uma correção que fazia o projeto compilar só apareceu depois.

**Solução:** antes de subir um commit, passamos a conferir se o PR da branch ainda está aberto. Quando já foi aceito, as alterações vão num PR novo.

---

## 5. Testes

Seguindo a seção 6.1 (item 4), cada módulo foi testado na placa antes da integração.

| Teste | O que valida | Resultado |
|---|---|---|
| `tests/test_display.s` | `display.s` e `utils.s`: telas `PLAY`, `GO  0507` e `GO  0000`; alvo andando de HEX7 a HEX1 com HEX0 acompanhando as chaves | Funcionou na placa |
| `tests/test_timer_keys.s` | `interrupts.s`, `timer.s` e `leds.s`: tick a cada 1 s por interrupção, aceleração com KEY1, pausa e retomada com KEY2 sem perder tempo, prioridade de KEY1 sobre KEY2, LEDR em unário e LEDG | Funcionou na placa |
| Jogo completo | Todos os módulos integrados | Funcionou na placa |

Os arquivos de teste têm um tratador próprio em `0x20` (ou usam o do `interrupts.s`) que acende todos os LEDR e trava se ocorrer uma exceção. Assim, um erro desse tipo fica visível na hora, em vez de reiniciar o programa sem aviso.

---

## 6. Organização do trabalho

- **Cronograma:** três semanas, de 12/11 a 03/12, com tarefas, responsáveis e critérios de pronto em [`docs/cronograma.md`](docs/cronograma.md).
- **Especificação antes do código:** dúvidas do enunciado, decisões, máquina de estados e interfaces foram fechadas em [`docs/especificacao.md`](docs/especificacao.md) antes de os módulos serem escritos. A especificação também tem um modelo da máquina de estados em VHDL ([`docs/hexrush_fsm.vhd`](docs/hexrush_fsm.vhd)).
- **GitHub:** cada módulo ou correção entrou por um pull request próprio, com mensagens descritivas.
