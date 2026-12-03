# HexRush – Especificação do jogo

Este documento corresponde às etapas 6.1.1 a 6.1.3 do enunciado. Nele registramos as dúvidas que surgiram ao ler as regras e como decidimos resolvê-las, a máquina de estados do jogo e a forma como o código foi organizado. O cronograma está em [`cronograma.md`](cronograma.md), e o modelo da máquina de estados em VHDL está em [`hexrush_fsm.vhd`](hexrush_fsm.vhd).

As últimas decisões foram fechadas em 26/11.

---

## 1. Dúvidas e decisões (6.1.1)

### Regras da rodada

O alvo surge em HEX7 e anda um display por período até HEX1, ou seja, passa por 7 posições. Optamos por verificar a resposta apenas no passo seguinte ao HEX1, quando o alvo "chegaria" em HEX0, e não durante todo o percurso. Assim o jogador tem 7 períodos para posicionar as chaves.

Cada partida começa com 3 vidas, mostradas nos LEDG em unário (`00000111`). Cada acerto vale 1 ponto, e o erro tira uma vida sem descontar pontos. Assim que uma rodada termina, o próximo alvo já aparece em HEX7.

### Displays e estados fora da rodada

Ao ligar a placa, o jogo fica parado esperando o KEY1 (estado AGUARDANDO). Nesse estado, HEX7–HEX4 ficam apagados e HEX3–HEX0 mostram `PLAY`, com P = `0x73`, L = `0x38`, A = `0x77` e Y = `0x6E`. Os LEDs ficam apagados, o timer fica parado e a UART imprime uma vez a mensagem `Pressione KEY1 para iniciar`. O KEY2 não tem efeito aqui. Depois de um fim de jogo, o KEY1 já começa uma nova partida, sem voltar a essa tela.

Durante a partida, HEX0 mostra o tempo todo o valor de SW[17:14] em hexadecimal, como pede a regra 3 do enunciado. O valor a ser atingido é o do alvo que está andando pelos outros displays.

O KEY2 pausa o jogo. A pausa congela tudo, inclusive a atualização de HEX0. Se o jogador apertar KEY1 durante a pausa, a partida é reiniciada.

No fim de jogo, os displays mostram `GO  XXXX`, com a pontuação em decimal e zeros à esquerda (por exemplo `GO  0007`). Usamos G = `0x3D` e O = `0x5C`, o "o" minúsculo, para não confundir com o zero. Os LEDs ficam apagados, e só o KEY1 sai dessa tela; o KEY2 é ignorado.

### Velocidade e temporização

O período inicial é de 1 s por passo, ou 50.000.000 ciclos a 50 MHz. A cada acerto o período é reduzido em 6,25% do valor atual, com a conta `p = p − (p >> 4)`. A ideia inicial era reduzir 5% (`p/20`), mas descobrimos que o processador da placa não tem `div` nem `mul` (ver "Logística"), e com um divisor que é potência de 2 a conta vira um simples deslocamento.

Decidimos não colocar um período mínimo. A regra 7 do enunciado pede um limite, então essa escolha será justificada no relatório. Na prática, a redução para sozinha quando p fica abaixo de 16 ciclos (p >> 4 passa a valer 0), mas o jogo já fica impossível bem antes disso: o período cai para cerca de 524 ms depois de 10 acertos, 275 ms depois de 20 e 40 ms depois de 50.

O timer é usado como no lab da aula (`part2.s`): o período programado é o próprio passo do alvo, em modo contínuo, gerando uma interrupção por passo. Sempre que há um acerto, o período é reprogramado.

### Alvos

Os alvos vêm de uma lista fixa de 100 valores. Todos os 16 dígitos aparecem nela, e há 4 casos de valores repetidos em sequência. A lista é circular: depois do 100º alvo, volta ao primeiro (índice mod 100). Toda partida começa do primeiro alvo, então a "Sequencia" da linha final da UART é simplesmente `lista[0..rodada−1]` (com índice mod 100), e não é preciso guardar um histórico.

A lista, na ordem:

```
e f 0 5 4 0 3 b 2 5   3 4 c 8 7 5 f 8 6 7
f e c 0 1 d 5 9 3 0   a e c 0 8 3 d 3 1 1
2 0 4 3 1 a c 0 d 2   b 8 6 3 e 1 0 2 b f
7 0 9 9 1 9 8 9 9 8   2 e b 8 3 4 3 b 3 d
4 c b e 6 8 f d 9 9   a 9 3 7 b 9 d a 1 8
```

### UART

Seguimos o formato do exemplo do enunciado: a linha de acerto mostra os pontos, e a de erro mostra as vidas restantes.

```
Rodada 5 | Alvo: C | Resposta: C | ACERTO | Pontos: 50
Rodada 6 | Alvo: 7 | Resposta: 3 | ERRO   | Vidas: 2
=== FIM DE JOGO === Pontuacao final: 80 | Sequencia: 4A9BC73
```

Rodada, pontos e vidas são impressos em decimal, sem zeros à esquerda, usando a mesma rotina de conversão da tela `GO  XXXX` (em `utils.s`). Os dígitos hexadecimais saem em maiúsculas na UART (`0123456789ABCDEF`). Nos displays, b e d continuam minúsculos.

### Acesso aos periféricos

As rotinas de interrupção (timer e KEY) só ligam flags, e todo o trabalho é feito no laço principal. Com isso a ISR fica curta, como recomenda a seção 6.2, e a escrita na UART, que é lenta, nunca acontece dentro de uma interrupção.

| Periférico | Técnica | Motivo |
|---|---|---|
| Timer | Interrupção | Evita espera ativa (seção 6.2) e separa a temporização da lógica do jogo. O custo é salvar e restaurar registradores na ISR. |
| KEY1 / KEY2 | Interrupção | A resposta é imediata e a pausa vira só um flag. Com polling o edgecapture também guardaria o aperto, mas o laço teria que testá-lo em vários pontos. |
| SW | Polling | É a única opção, porque a porta das chaves não gera interrupção no Basic Computer. As chaves são lidas a cada volta do laço (para HEX0) e na hora de comparar. |
| JTAG UART | Polling do WSPACE | A FIFO tem 64 posições e cada linha tem cerca de 55 caracteres, então a espera é rara. Usar interrupção exigiria um buffer circular só para a saída. |
| LEDR, LEDG, HEX | Escrita direta | São só saídas, não há o que esperar. |

### Logística

- **Grupo:** Gustavo Gomes da Cruz, Gustavo Varjão de Frias, Moisés Nascimento Dearo e Vitor Passagem.
- **Entrega:** 03/12/2026, três semanas a partir de 12/11.
- **Placa:** DE2-115, que tem 128 MB de SDRAM, então a pilha em `0x01000000` é válida. Os testes foram feitos principalmente na placa, e o emulador ficou como alternativa.
- **Processador:** o Nios II do sistema não tem `div` nem `mul` em hardware. Confirmamos isso na placa em 26/11, quando um `divu` gerou exceção. Por isso nenhuma parte do código usa essas instruções: a aceleração é feita com deslocamento e a conversão para decimal com subtrações sucessivas.
- **Posição da RTI:** fizemos como nos labs, com `.org 0x20` no `.text` do `interrupts.s`, que precisa ser o primeiro arquivo da lista do projeto. Tentamos usar a seção `.exceptions`, mas o linker do Monitor Program 11.0 a colocou sobreposta ao `.text` (as duas começando em 0x0/0x20).
- **Reaproveitamento:** sempre que possível seguimos o que foi feito nos labs (estrutura da RTI, configuração do timer, polling da UART e tabela de 7 segmentos).

---

## 2. Máquina de estados (6.1.2)

```mermaid
stateDiagram-v2
    direction LR

    [*] --> AGUARDANDO : T0 - ligar a placa ou KEY0 (reset), de qualquer estado

    AGUARDANDO --> INICIO : T11 - KEY1

    INICIO --> JOGANDO : T1 - sempre

    JOGANDO --> JOGANDO : T2 - tick e pos > 1 / apaga HEX[pos], pos--, escreve HEX[pos]
    JOGANDO --> FIM_RODADA : T3 - tick e pos = 1
    JOGANDO --> PAUSADO : T4 - KEY2 e não KEY1 / STOP timer
    JOGANDO --> INICIO : T6 - KEY1

    PAUSADO --> JOGANDO : T5 - KEY2 / START timer
    PAUSADO --> INICIO : T10 - KEY1

    FIM_RODADA --> JOGANDO : T7 - acerto ou vidas > 0 / novo alvo em HEX7
    FIM_RODADA --> FIM_JOGO : T8 - erro e vidas = 0

    FIM_JOGO --> INICIO : T9 - KEY1

    note left of AGUARDANDO
        HEX3-HEX0 = PLAY, resto apagado
        LEDR e LEDG apagados, timer parado
        UART: Pressione KEY1 para iniciar
        interrupts_init (liga KEY1/KEY2 e IRQs)
        KEY2 ignorado
    end note

    note left of INICIO
        Passagem (sem espera)
        pontos=0, rodada=1, vidas=3
        período=50.000.000 (1 s)
        alvo=lista[0], próximo=lista[1]
        pos=7, limpa flags
        HEX7=alvo, LEDG=111, LEDR=próximo
        programa timer + START
    end note

    note right of JOGANDO
        Prioridade KEY1 > KEY2 > tick
        Todo laço: HEX0 = SW[17:14]
    end note

    note right of PAUSADO
        Tudo congelado (HEX0 incluso)
        Timer guarda o tempo restante
        Tick que já tinha chegado fica em FLAG_TICK
        e é tratado logo após a T5
    end note

    note right of FIM_RODADA
        Passagem (sem espera)
        1. apaga HEX1
        2. lê SW e compara com alvo
        3. acerto: pontos++, p = p - (p >> 4), reprograma timer
           erro: vidas--, atualiza LEDG
        4. UART: linha da rodada
        5. rodada++
        6. alvo=próximo, próximo=lista[i++ mod 100], LEDR, pos=7
    end note

    note right of FIM_JOGO
        STOP timer
        HEX = "GO  dddd" (zeros à esquerda)
        UART: linha FIM DE JOGO
        LEDR e LEDG apagados
        KEY2 ignorado
    end note
```

### Estados

**AGUARDANDO.** É o estado em que a placa começa, e também para onde o sistema volta quando se aperta o KEY0 (reset), em qualquer estado. Ao entrar, o timer fica parado, HEX3–HEX0 mostram `PLAY` (o resto dos displays fica apagado), os LEDs são apagados e a UART imprime `Pressione KEY1 para iniciar`. Também é aqui que se chama `interrupts_init`, que limpa o edgecapture, habilita a interrupção de KEY1 e KEY2, liga IRQ0 e IRQ1 em `ienable` e ativa o PIE. Sem esse passo nenhum botão funcionaria, nem o próprio KEY1 que tira o jogo deste estado. Daí em diante o programa só espera o KEY1; o KEY2 é ignorado. Usa HEX, LEDR, LEDG, UART e os KEYs (por interrupção).

**INICIO.** É um estado de passagem, que prepara uma partida nova e segue direto para JOGANDO. Chega-se nele pelo KEY1, a partir de AGUARDANDO, JOGANDO, PAUSADO ou FIM_JOGO. As ações são, nesta ordem:

1. zerar os pontos, colocar a rodada em 1 e as vidas em 3;
2. voltar o período para 50.000.000 ciclos (1 s);
3. voltar o índice da lista para 0, com alvo = `lista[0]` e próximo = `lista[1]`;
4. colocar o alvo na posição 7;
5. limpar os flags de KEY1, KEY2 e tick, para que um aperto antigo não interfira na partida nova;
6. apagar os 8 displays (`clear_hex`) e escrever o alvo em HEX7; HEX0 volta a mostrar as chaves já na primeira volta do JOGANDO;
7. acender `00000111` nos LEDG e mostrar o próximo alvo em unário nos LEDR;
8. programar o timer com o período e dar START.

Usa Timer, HEX, LEDG e LEDR.

**JOGANDO.** A cada volta do laço principal, lê SW[17:14] e escreve o valor em HEX0. Os eventos são tratados na ordem KEY1, KEY2 e por último o tick, de modo que um reinício sempre tem prioridade sobre uma pausa. Usa SW (polling), HEX, Timer e KEYs (interrupção).

**PAUSADO.** Ao entrar, o timer recebe STOP e o contador guarda o tempo que faltava. Enquanto o jogo está pausado nada muda: HEX0 não é atualizado e o alvo não anda. Ao sair, o timer recebe START e continua de onde parou.

Existe um caso de borda: durante a pausa não chegam ticks novos, mas um tick que tenha chegado um instante antes do KEY2 fica guardado em `FLAG_TICK`, já que o PAUSADO não olha esse flag. Decidimos processar esse tick ao despausar, então ele é tratado logo depois da T5 e o alvo pode andar no mesmo instante em que o jogo volta. Usa Timer e KEYs.

**FIM_RODADA.** Outro estado de passagem, alcançado quando o alvo está em HEX1 e chega o tick. As ações são, nesta ordem:

1. apagar o alvo de HEX1;
2. ler SW[17:14] como resposta;
3. comparar a resposta com o alvo: no acerto, somar um ponto, reduzir o período (`p − (p >> 4)`) e reprogramar o timer; no erro, tirar uma vida e atualizar os LEDG;
4. imprimir a linha da rodada na UART, já com pontos e vidas atualizados;
5. incrementar a rodada;
6. se o jogo continua, avançar para o próximo alvo, buscar o seguinte na lista (`lista[(i++) mod 100]`), atualizar os LEDR, voltar a posição para 7 e escrever o alvo em HEX7.

Usa SW, Timer, LEDG, LEDR, HEX e UART (polling).

**FIM_JOGO.** Ao entrar, o timer recebe STOP, os displays mostram `GO  dddd`, a UART imprime a linha `=== FIM DE JOGO === Pontuacao final: … | Sequencia: …` e os LEDs são apagados. HEX0 deixa de acompanhar as chaves. Usa HEX, Timer, UART, LEDR, LEDG e KEYs.

### Transições

| # | De → Para | Condição | Ação |
|---|---|---|---|
| T0 | ● ou qualquer estado → AGUARDANDO | ligar a placa ou KEY0 (reset do sistema) | — (quem reinicia é o hardware; não passa pelo código do jogo) |
| T11 | AGUARDANDO → INICIO | KEY1 | — |
| T1 | INICIO → JOGANDO | sempre | — |
| T2 | JOGANDO → JOGANDO | tick e pos > 1 | apaga HEX[pos]; pos ← pos − 1; escreve o alvo em HEX[pos] |
| T3 | JOGANDO → FIM_RODADA | tick e pos = 1 | — |
| T4 | JOGANDO → PAUSADO | KEY2 e não KEY1 | STOP no timer |
| T5 | PAUSADO → JOGANDO | KEY2 | START no timer |
| T6 | JOGANDO → INICIO | KEY1 | — |
| T7 | FIM_RODADA → JOGANDO | acerto, ou vidas > 0 depois do erro | novo alvo em HEX7 |
| T8 | FIM_RODADA → FIM_JOGO | erro e vidas = 0 depois do erro | — |
| T9 | FIM_JOGO → INICIO | KEY1 | — |
| T10 | PAUSADO → INICIO | KEY1 | — (o INICIO refaz tudo, inclusive o START do timer) |

Algumas observações sobre a tabela:

- Só se volta ao AGUARDANDO ligando a placa ou apertando KEY0. Dentro do jogo, todo KEY1 leva direto ao INICIO.
- T7 e T8 são complementares, então uma das duas sempre acontece ao sair de FIM_RODADA.
- O alvo passa seis vezes por T2 (da posição 7 até a 1) e depois por T3, o que dá ao jogador os 7 períodos previstos.
- No PAUSADO não chegam ticks novos, porque o timer está parado; um tick que já tinha chegado espera em `FLAG_TICK` e é tratado logo depois da T5. O KEY1 reinicia a partida (T10). No FIM_JOGO o KEY2 é descartado e não há ticks.
- Os eventos funcionam como recados guardados, e não como pulsos. KEY1, KEY2 e tick viram flags na memória que ficam em 1 até algum estado consumi-los. Por isso um botão apertado durante um estado de passagem (o INICIO depois de limpar os flags, ou o FIM_RODADA) não se perde: ele é tratado na volta seguinte do JOGANDO.

---

## 3. Organização do código

### Arquivos

| Arquivo | Conteúdo |
|---|---|
| `constants.s` | Todos os `.equ`: endereços, período inicial, vidas, deslocamento da aceleração (4) e códigos das letras. Os outros arquivos o incluem com `.include`. |
| `main.s` | `_start`, inicialização e laço principal com a máquina de estados. |
| `interrupts.s` | RTI em `.org 0x20`, com a mesma estrutura do lab 5 (`RTI` → `call TIMER_IRQ` / `call KEY_IRQ` → `END_HANDLER: eret`), salvando `ra` e os registradores usados. As ISRs só ligam flags, e qualquer exceção que não seja interrupção acende todos os LEDR e trava. Precisa ser o primeiro arquivo da lista do projeto. |
| `display.s` | Escrita de um dígito em um display (`set_hex_digit`, que começou como um teste isolado), apagar todos os displays e as telas `PLAY` e `GO  XXXX`. |
| `leds.s` | LEDR em unário e LEDG com as vidas. |
| `timer.s` | Iniciar, parar, retomar, reprogramar o período e calcular a aceleração. |
| `uart.s` | Envio de caractere e de string, número em decimal, linha da rodada, linha final e mensagem de espera. |
| `targets.s` | A lista dos 100 alvos e a rotina que devolve `lista[i mod 100]`. |
| `utils.s` | Rotinas usadas por mais de um módulo; por enquanto, a conversão para decimal usada pela tela GO e pela UART. |

### Convenção de chamada

Usamos a convenção do Nios II: argumentos em r4–r7, retorno em r2 (e r3) e r8–r15 livres para a rotina chamada, ou seja, o chamador não pode contar com esses valores depois de um `call`. Já r16–r23 são preservados: quem usar precisa salvá-los na pilha e restaurá-los antes do `ret`. Toda rotina que faz `call` também salva `ra` na pilha.

### Comentários no código

Combinamos três níveis de comentário:

1. cada instrução tem um comentário explicando o que ela faz no contexto do jogo (por exemplo `srli r9, r9, 14  /* traz SW[17:14] para os bits 3:0 */`);
2. cada trecho curto que faz uma coisa só (de 3 a 8 linhas) começa com um comentário de bloco (por exemplo `/* HEX0 mostra SW[17:14] a cada volta */`);
3. cada rotina tem um cabeçalho com entradas, saídas e a justificativa das escolhas que não são óbvias, como pede a seção 5 do enunciado.

### Onde ficam as variáveis do jogo

Os flags ficam na memória e as demais variáveis em registradores fixos. A lista de alvos é constante e está em `targets.s`.

| Registrador | Variável | Observação |
|---|---|---|
| r16 | pontos | |
| r17 | vidas | |
| r18 | rodada | |
| r19 | pos | display onde está o alvo (7 → 1) |
| r20 | indice | posição na lista (0–99, circular) |
| r21 | periodo | período atual do timer, em ciclos |
| r22, r23 | livres | preservados, disponíveis para o laço principal |

Alguns detalhes dessa escolha:

- O alvo atual e o próximo não ficam guardados: são calculados quando necessário, como `lista[indice]` e `lista[indice + 1]`, pela rotina de `targets.s`.
- O estado da máquina também não ocupa registrador. Cada estado é um trecho do laço principal com seu próprio rótulo, e mudar de estado é só desviar para ele.
- Os flags (`FLAG_KEY1`, `FLAG_KEY2` e `FLAG_TICK`) são declarados em `main.s` com `.global`. A ISR liga e o laço principal consome e desliga. Eles ficam na memória porque a ISR pode escrever a qualquer momento e não pode alterar um registrador que o laço principal esteja usando.
- Os outros arquivos não acessam r16–r21 diretamente: recebem o que precisam como argumento (os pontos, por exemplo, chegam em r4 para a rotina da UART). Assim as interfaces ficam explícitas.
- Toda rotina que usa r16–r23 salva e restaura esses registradores, e a ISR só usa `et` e registradores que ela mesma salva e restaura.

### Interfaces das sub-rotinas (6.1.5)

Todas seguem a convenção acima; "—" indica que não há argumento ou retorno.

| Arquivo | Rotina | Entrada | Saída |
|---|---|---|---|
| `display.s` | `set_hex_digit` | r4 = display 0–7, r5 = dígito 0–15 ou `0xFF` (apaga) | — |
| | `set_hex_raw` | r4 = display 0–7, r5 = padrão de 7 segmentos (letras) | — |
| | `clear_hex` | — | — |
| | `show_play` | — | — |
| | `show_game_over` | r4 = pontos | — |
| `leds.s` | `set_ledr_unary` | r4 = n (0–15) | — |
| | `set_ledg_lives` | r4 = vidas | — |
| | `clear_leds` | — | — |
| `timer.s` | `timer_start` | r4 = período em ciclos | — |
| | `timer_stop` | — | — |
| | `timer_resume` | — | — |
| | `next_period` | r4 = período | r2 = período − (período >> 4) |
| `interrupts.s` | `interrupts_init` | — | — (ITO do timer, máscara dos KEYs, `ienable`, PIE) |
| `targets.s` | `get_target` | r4 = índice | r2 = `lista[índice mod 100]` |
| `utils.s` | `to_bcd` | r4 = valor (0–99.999.999) | r2 = valor em BCD compactado (8 dígitos decimais, um por nibble) |
| `uart.s` | `uart_putc` | r4 = caractere | — |
| | `uart_puts` | r4 = endereço da string terminada em 0 | — |
| | `uart_put_dec` | r4 = valor | — (sem zeros à esquerda) |
| | `uart_put_hex_digit` | r4 = 0–15 | — (maiúscula) |
| | `uart_print_wait` | — | — |
| | `uart_print_round` | r4 = rodada, r5 = alvo, r6 = resposta, r7 = pontos (acerto) ou vidas (erro) | — |
| | `uart_print_end` | r4 = pontos, r5 = nº de rodadas jogadas | — |

Sobre algumas dessas rotinas:

- `uart_print_round` decide entre ACERTO e ERRO comparando r5 com r6. Fizemos assim para que todos os argumentos coubessem nos quatro registradores disponíveis.
- `uart_print_end` monta a "Sequencia" chamando `get_target` de 0 até rodadas − 1.
- `to_bcd` não usa divisão, já que o processador não tem `div`. Para cada potência de 10, de 10.000.000 até 1, ela subtrai enquanto for possível e conta quantas vezes subtraiu.
- A mesma `to_bcd` atende os dois usos: `show_game_over` pega os 4 nibbles de baixo, mantendo os zeros (`GO  0007`), e `uart_put_dec` pula os zeros à esquerda.

---

## 4. Cronograma (6.1.3)

Ver [`cronograma.md`](cronograma.md).
