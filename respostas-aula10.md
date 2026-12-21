# Respostas - Aula 10: caixas e posicionamento

## Etapa 1 - Modelo de caixas

Valores: largura 240px, padding 20px, borda 4px, margem 12px.

| Amostra | Conteúdo | Largura até a borda | Com as margens laterais |
|---|---|---|---|
| `.caixa-conteudo` (content-box) | 240px | 240 + 2×20 + 2×4 = **288px** | 288 + 2×12 = **312px** |
| `.caixa-borda` (border-box) | 240 − 2×20 − 2×4 = **192px** | 240px | 240 + 2×12 = **264px** |

## Etapa 2 - Margens

O intervalo entre os parágrafos é de **40px**, e não 64px (24 + 40). As margens verticais entre irmãos em fluxo de bloco colapsam e prevalece a maior. O `flow-root` cria um contexto de formatação para o contêiner, mas não impede o colapso entre os dois parágrafos.

As margens horizontais da etapa 1 não colapsam: as duas (12px + 12px) entram na extensão total.

## Etapa 3 - em e rem

Raiz considerada: **16px**.

| Fonte das amostras | Padding com `1em` | Padding com `1rem` |
|---|---|---|
| 20px | 20px | 16px |
| 24px (teste) | 24px | 16px |

No `padding`, `em` acompanha a fonte do próprio elemento e `rem` acompanha a fonte da raiz.

## Etapa 4 - Dimensões percentuais

- Pai com 240px × 160px: filho com **120px × 80px**.
- Pai com altura `auto`: o filho continua com 120px de largura, mas `height: 50%` passa a se comportar como `auto`: a altura vira a do próprio texto (uma linha, 24px no teste em Chromium).

A altura percentual precisa de uma altura definida no pai. Se ela dependesse do conteúdo, e o conteúdo dependesse dela, o cálculo seria circular.

Com `max-width: 100%`, quando há menos de 240px disponíveis o pai encolhe até o espaço do contêiner, e o filho passa a medir 50% dessa nova largura.

## Etapa 5 - Conteúdo excedente

| Valor | O que acontece |
|---|---|
| `visible` | O excedente aparece fora da caixa e pode se sobrepor ao que vem depois. |
| `hidden` | O excedente é recortado, sem barra de rolagem. |
| `clip` | O excedente é recortado, sem nenhuma rolagem. |
| `scroll` | O excedente é acessado por rolagem; o mecanismo de rolagem fica sempre ativo (a barra pode ser ocultada pelo sistema). |
| `auto` | A rolagem aparece somente quando há excedente. |

`hidden` ainda é um contêiner de rolagem: permite rolar por programação e cria um contexto de formatação de bloco. `clip` não permite rolagem programática e, sozinho, não cria esse contexto.

## Etapa 6 - Fluxo e posicionamento relativo

| `.fluxo-b` | Reserva espaço? | C muda de posição? | Observação |
|---|---|---|---|
| `static` | Sim | Não | Os offsets são ignorados. |
| `relative` | Sim, no lugar original | Não | B é deslocado só visualmente (12px para baixo, 16px para a direita). |
| `absolute` | Não | Sim, sobe | A referência de B é `.palco-fluxo`, o ancestral posicionado. |

## Etapa 7 - Selos

O `position: relative` faz o cartão ser a referência do selo absoluto. Sem ele, o selo usa outro ancestral posicionado ou, se não houver, o bloco inicial da página. O `padding-top: 4rem` reserva a área do selo, pois o elemento absoluto não ocupa espaço no fluxo, e evita que ele cubra o título.

## Etapa 8 - Indicador fixo

O indicador **não reserva espaço** no fluxo; por isso o documento tem padding à direita e embaixo. Ele fica preso ao viewport do documento embutido: não se move com a rolagem interna e acompanha o quadro quando a página principal rola.

Um elemento `absolute` usa como referência um ancestral posicionado e rola junto com o conteúdo. O `fixed`, neste caso, usa o viewport do documento.

## Etapa 9 - Título aderente

Sem `top: 0`, o título não adere e rola com o conteúdo. Com ele, o título para no topo de `.programacao-rolavel`, mas conserva seu espaço no fluxo.

A referência do título é a área de rolagem da programação (limitada pelo bloco que o contém); a do indicador fixo é o viewport do documento embutido.

## Etapa 10 - float, clear e contenção

- **Linhas de texto:** contornam a figura flutuante, ficando mais curtas ao lado dela.
- **Afastamento do parágrafo:** com `clear: both`, o parágrafo final começa abaixo da figura. Sem `clear`, ele pode ficar ao lado dela.
- **Contenção:** com `flow-root`, o artigo cresce até envolver a figura. Sem ele (e sem `clear`), a figura pode ultrapassar a borda inferior se o texto for mais baixo que ela.

`clear` não desativa o `float`: a figura continua flutuando. A propriedade só faz o elemento que a recebe descer até depois dos floats anteriores.

## Etapa 11 - Camadas

| `z-index` de A | Quem fica acima | Motivo |
|---|---|---|
| 1 | B (2) sobre A e o filho | A cria um contexto de empilhamento; o 99 do filho só vale dentro dele. |
| 1, filho com 999 | B continua acima | O grupo inteiro de A ainda está no nível 1. |
| 3 | A e o filho sobre B | 3 é maior que 2. |
| `auto` | Filho sobre B; B sobre A | A não cria contexto, e o filho (99) disputa diretamente com B (2). |
| 0 | B sobre A e o filho | `0` cria contexto e prende o filho no nível 0. |

## Etapa 12 - Verificação de acessibilidade

**Verificação:** navegar com Tab e Shift + Tab pelos links, pelas regiões roláveis e pelo documento embutido.

**Resultado esperado:** contorno laranja visível no elemento focado e rolagem das regiões pelas setas do teclado.

**Resultado observado:** _(preencher depois do teste no navegador)_

## Respostas finais

**1. Por que `width: 100%` pode ultrapassar o espaço com `content-box`?**
Porque os 100% valem apenas para o conteúdo. Padding e borda são somados a essa largura, e as margens ficam por fora, aumentando o espaço total ocupado. Com `border-box`, padding e borda entram na largura declarada, mas a margem continua fora.

**2. Diferença entre limitar a altura e tratar o excedente.**
`max-height` define até onde a caixa pode crescer; `overflow` define o que fazer com o que não cabe. Em `.avisos`, `max-height: 9rem` limita a caixa e `overflow: auto` permite rolar até o restante.

**3. Quais posicionamentos mantêm espaço no fluxo?**
`static`, `relative` e `sticky` mantêm o espaço. `absolute` e `fixed` não o reservam. O `float` tira o elemento do fluxo de blocos normal, mas ainda afeta o conteúdo ao redor, pois as linhas de texto o contornam.

**4. Por que aumentar o `z-index` do filho de A não o põe acima de B?**
Porque A, posicionado e com `z-index: 1`, forma um contexto de empilhamento. O filho é ordenado dentro dele, e o conjunto entra na pilha externa no nível 1, abaixo de B (2).

**5. Como a ordem visual pode diferir da ordem de leitura e foco?**
`float`, posicionamento, offsets e `z-index` mudam onde o elemento aparece, mas não a ordem no HTML. Leitores de tela e a tecla Tab normalmente seguem o HTML, então algo que aparece primeiro na tela pode ser lido ou focado depois.
