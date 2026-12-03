# Frente C — Cole e a entrada (02/12/2026)

Build: base + patches 0001–0039. Todas as medições abaixo são uma corrida cada (nada pareado).

## O que bloqueava
O tutorial pede "Use the right stick to look up" e depois "look left". O teclado do runtime só mapeava as setas
(D-pad **e** analógico esquerdo) e deixava o analógico direito em repouso. Quem jogava só de teclado nunca passava
desse aviso. Com controle (XInput) o caminho já existia.

## Evidências
| Teste | Resultado |
|---|---|
| `PAD_STICK` com o analógico direito para cima | aviso muda de "look up" para "look left" (a entrada chega ao jogo) |
| `PAD_SWEEP` (todas as direções) a partir de 650 s | tutorial termina; HUD de gameplay (radar, medidor) aparece |
| Mesma corrida com `GCM_COMPOSITE_RT=0x00AB8000` (albedo) | o Cole aparece nas catacumbas em posições e ângulos de câmera diferentes a cada passo: anda, agacha, a câmera gira |
| Teclado real (teclas sintéticas, patch 0039): I, depois J | "look up" → "look left" → HUD de gameplay |

Nenhuma coordenada do Cole foi tocada, nenhuma flag de gameplay forçada, nenhum controlador externo: a entrada
passa pelo `cellPad` e a lógica original do jogo decide.

## Patch 0039 (`cellPad.c`)
- Teclado: I/K = analógico direito cima/baixo, J/L = esquerda/direita (as setas continuam no D-pad e no analógico esquerdo).
- Opções só de teste: `PAD_AUTOPRESS_UNTIL=<s>` (para de pulsar START depois de gameplay), `PAD_SWEEP_FROM=<s>`.

## Pendente / não testado
- O mundo fica quase preto com a grade de cor (Frente B); `GCM_COMPOSITE_RT=0x00AB8000` mostra o albedo e é a visão útil por enquanto.
- Combate, poderes, escalada, pulo, falas, objetivos, salvar/carregar e sessões longas: NÃO TESTADO.
- Áudio: NÃO TESTADO nesta etapa.
- O START do `PAD_AUTOPRESS` abre o menu de opções durante o gameplay (efeito do script de teste, não do jogo).

Classificação: PLAY-01 (andar e olhar) CONFIRMADO em 1 corrida; PLAY-02 (campanha adiante) PARCIAL.

## Atualização (03/12/2026) — gameplay com a cor corrigida (patches 0038 e 0040)

Mesmo roteiro (`PAD_AUTOPRESS_UNTIL=655`, `PAD_SWEEP=8`, `PAD_SWEEP_FROM=700`), saída normal, 15 min, uma corrida:
o tutorial avança ("look up" → "look left" → HUD), o radar gira com a câmera, mas **o mundo continua quase preto**
(média RGB ≈ 6–9; um quadro isolado chegou a ≈ 28/42/52). A visão do albedo (`GCM_COMPOSITE_RT=0x00AB8000`) mostra as
catacumbas completas, então a geometria e o Cole estão lá; o que falta é luz na passada de iluminação.
Também apareceu uma silhueta azul-clara chapada num quadro (não investigada).

Próxima investigação: o conteúdo de `0x011C0000` em gameplay (`GCM_COMPOSITE_RT=0x011C0000`) e as passadas de luz (SPU de luz
+ readback de profundidade/normais, patch 0035). NÃO resolvido.
