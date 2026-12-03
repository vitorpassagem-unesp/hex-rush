# Relatório – HexRush

Projeto final de Microprocessadores 2026: jogo de conversão binário → hexadecimal na placa **DE2-115** (Nios II, Altera Monitor Program).

**Grupo:** Gustavo Gomes da Cruz, Gustavo Varjão de Frias, Moisés Nascimento Dearo e Vitor Passagem.

O funcionamento de cada arquivo está no [README](README.md). Todas as decisões, a máquina de estados detalhada e as interfaces das sub-rotinas estão em [`docs/especificacao.md`](docs/especificacao.md).

---

## 1. Decisões e justificativas

### Período inicial: 1 s por display

O alvo anda um display por segundo (50.000.000 ciclos a 50 MHz). Do HEX7 até a chegada, isso dá **7 s** na primeira rodada para o jogador converter e montar o valor nas chaves; a dificuldade vem da aceleração.

### Aceleração: 6,25% por acerto

A primeira escolha foi 5% (`p − p/20`), mas o processador da placa **não tem `div` nem `mul`**. Para a conta virar um deslocamento, o divisor precisa ser uma potência de 2, então cada acerto tira 1/16 do período:

```asm
next_period:
    srli  r2, r4, ACEL_SHIFT        /* r2 = periodo / 16 */
    sub   r2, r4, r2                /* r2 = periodo - periodo / 16 */
```

Na prática, o período cai para ~524 ms após 10 acertos, ~275 ms após 20 e ~40 ms após 50.

### Sem limite mínimo de período

O enunciado fala em reduzir o período "até um limite mínimo". Por sugestão do monitor André, optamos por **não ter piso**, como nos jogos de arcade antigos: o jogo acelera até ficar impossível, e a partida termina por isso. Em aritmética inteira, a redução para sozinha abaixo de 16 ciclos, então o período nunca chega a zero.

### Técnica de acesso a cada periférico

As rotinas de interrupção **só levantam flags** na memória, e todo o trabalho fica no laço principal. Assim a RTI é curta e a UART nunca roda dentro de uma interrupção.

| Periférico | Técnica | Justificativa |
|---|---|---|
| Timer | Interrupção | É o relógio do jogo; evita laços de espera para medir tempo. |
| KEY1, KEY2 | Interrupção | Resposta imediata em qualquer estado; pausar e reiniciar viram só um flag. |
| SW[17:14] | Polling | A porta das chaves não gera interrupção; o valor é lido a cada volta do laço. |
| JTAG UART | Polling | Só saída; a fila de 64 caracteres comporta uma linha inteira, então quase nunca espera. |

### Geração dos alvos: lista fixa

Em vez de um gerador de números aleatórios, usamos **uma lista fixa de 100 alvos** (`targets.s`), por simplicidade e por sugestão do professor. A lista contém os 16 dígitos e é circular. Toda partida começa no primeiro alvo, então a "Sequencia" impressa no fim de jogo sai da própria lista.

### Regras que o enunciado deixou abertas

- **3 vidas:** nem tantas que o jogo fique fácil, nem tão poucas que não dê para jogar e aprender a conversão.
- **1 ponto por acerto:** como nenhuma situação do jogo vale mais pontos que outra, a pontuação é simplesmente o número de acertos.
- **O acerto é decidido quando o alvo chega a HEX0**: vale o valor montado nas chaves naquele instante, o que é compatível com a Figura 1 do enunciado.
- **Antes de jogar**, a placa mostra `PLAY` e o terminal pede o KEY1. **No fim**, mostra `GO  dddd` com os pontos.
- **A pausa congela tudo**, inclusive HEX0. KEY1 durante a pausa reinicia a partida.
- **Na UART**, o formato é o do exemplo do enunciado, com números sem zeros à esquerda e letras maiúsculas.

---

## 2. Organização do código

O código está dividido por periférico: `display.s`, `leds.s`, `timer.s` e `uart.s`, mais `interrupts.s` (RTI e ISRs), `main.s` (máquina de estados), `targets.s` (lista de alvos), `utils.s` (conversão decimal) e `constants.s` (todas as constantes). As interfaces seguem a convenção do Nios II e foram definidas antes de os módulos serem escritos. As variáveis do jogo ficam em r16–r21, registradores preservados; só os flags ficam na memória, porque a ISR os escreve a qualquer momento.

Cada rotina tem um cabeçalho com o porquê das escolhas, cada trecho pequeno tem um comentário dizendo o que faz, e cada linha diz o que faz no contexto do jogo.

---

## 3. Dificuldades e soluções

**Processador sem divisão nem multiplicação.** Foi a parte mais difícil: a aceleração e a conversão para decimal (tela GO e UART) dependiam dessas instruções, e foi difícil pensar em soluções sem elas. A aceleração passou a usar deslocamento. A conversão (`to_bcd`) conta quantas vezes cada potência de 10 cabe no número, subtraindo:

```asm
.Lbcd_subtrai:
    bltu  r8, r11, .Lbcd_guarda     /* se valor < potencia, digito pronto */
    sub   r8, r8, r11               /* tira uma potencia do valor */
    addi  r12, r12, 1               /* soma 1 ao digito */
    br    .Lbcd_subtrai             /* tenta tirar de novo */
```

**Posição da RTI.** A seção `.exceptions` fez o linker do Monitor Program 11.0 sobrepor a RTI ao código. Voltamos ao `.org 0x20` dos labs, e por isso o `interrupts.s` precisa ser o **primeiro arquivo do projeto**. Para conferir, o endereço `0x20` deve conter `rdctl et, ipending`.

**A RTI dos labs corrompia o programa.** Ela chamava a ISR com `call` sem salvar o `ra` e usava registradores sem salvá-los, o que estragaria o laço principal do jogo. A RTI nova mantém a estrutura do lab 5, mas salva `ra`, r8, r9 e r10 na pilha.

**Jogo parado sem o terminal.** Como a UART é acessada por polling, com o terminal do Monitor Program fechado a fila enche e o jogo para. Passamos a rodar sempre com o terminal aberto, e isso está no README.

**Alterações fora da `main`.** Duas vezes um pull request foi aceito antes de os últimos commits chegarem, e esses commits ficaram de fora. Passamos a conferir se o PR ainda está aberto antes de subir alterações.

---

## 4. Testes

Cada módulo foi testado na placa antes da integração:
- `tests/test_display.s` validou os displays e a conversão decimal;
- `tests/test_timer_keys.s` validou as interrupções, o timer, a pausa, a aceleração e os LEDs.

Depois disso, o jogo completo foi testado na placa.

---

## 5. Organização do trabalho

Seguimos o planejamento original: especificação e máquina de estados antes do código ([`docs/especificacao.md`](docs/especificacao.md)) e o cronograma com tarefas e responsáveis ([`docs/cronograma.md`](docs/cronograma.md)). A maior parte do trabalho foi feita em grupo, em sala de aula, no computador do Vitor; por isso os commits do repositório saem da conta dele. Cada módulo ou correção entrou no GitHub por um pull request próprio.
