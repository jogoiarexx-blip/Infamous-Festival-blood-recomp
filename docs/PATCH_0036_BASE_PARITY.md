# Patch 0036 — paridade da base publicada com a árvore de desenvolvimento

Aplica sobre `de4f0903` + patches 0001–0035. Sem ele, uma build feita só com a
série publicada não chega à cena 3D (fica em ~30 FPS estático).

| Arquivo | Mudança | Efeito medido (PERF=1, 130 s, 1 corrida cada, não pareado) |
|---|---|---|
| `spu_drain.c` | executa o epílogo cortado pelo lifter após `stop 0x3FFF` | base+0035: nunca chega à cena 3D → com isto a cena 3D volta (5,7–6,4 FPS) |
| `spu_dma.h`, `ppu_loader.cpp` | DMA de PUT para o segmento de código somente-leitura é descartado | junto com o item acima |
| `spu_workload.c` | cache de fingerprint por (ponteiro, tamanho) | sem diferença mensurável isolada (~6,0 FPS) |
| `spu_helpers.h` | teste de faixa normal de float em um span unsigned | idem |
| `cellSpurs.c` | `SPURS_FORCE_MAXCONT` (padrão `1:3,2:4,3:2,4:2,5:2,7:2`) | 6,0 → 10,4–10,7 FPS, CPU 493 → 715 s |

`SPURS_FORCE_MAXCONT=0:0` restaura os limites originais do jogo. O padrão sobe
só o limite de admissão do escalonador; o byte de contenção visível ao guest
não muda. É uma escolha de desempenho, não fidelidade: se for preferível
manter os limites do jogo por padrão, trocar o padrão para vazio.

Estado: CONFIRMADO em 1 corrida por variante. Pareamento A/B repetido: PENDENTE.
Referência da árvore local (`pre_llarblock`): 10,1–10,2 FPS.
