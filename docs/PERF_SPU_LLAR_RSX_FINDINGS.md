# GETLLAR bloqueante (29/11/2026)

Perfil por thread na fase de gameplay (tutorial, 8,3 fps): `spu job` 19,9 s de 20 s de CPU, `ppu main` 19,5 s,
`ppu SPU Light Task Kicker` 18,9 s, 4 `spurs pm` ~13 s cada. A thread `spu job` e a imagem SPU 1 (SPURS taskset)
em espera ativa: `[spu-spin] img=1 pc=0x0A29C lr=0x0A670 GETLLAR ea=0x10482B80 x4M` (46 vezes em 10 min),
ou seja, 4 milhoes de GETLLAR seguidos sobre a mesma linha inalterada. Isso ocupava um nucleo inteiro numa maquina ja saturada
(~8,6 de 12 threads logicos / 6 fisicos).

Mudanca (`runtime/spu/spu_channels.c`): depois de 3000 GETLLAR seguidos sobre a mesma linha E o conteudo igual ao da
leitura anterior, a thread espera no watch de coerencia da linha (o mesmo mecanismo do WAIT_SIGNAL; uma escrita de
PPU/SPU na linha acorda na hora) com timeout de 1 ms para o que nao seja escrita na linha (mailbox, sinal). O GETLLAR
termina depois igual ao de antes. `SPU_LLAR_BLOCK=0` desliga; `SPU_LLAR_BLOCK_AFTER=<n>` muda o limite.

Medicao pareada e alternada (3 pares, 130 s, mesma cena do bar, exe unico, so a variavel muda):

| | bloqueio ligado | desligado |
|---|---|---|
| fps medio (ultimos 30 PERF) | 11,9 / 12,0 / 12,4 | 11,1 / 10,5 / 11,3 |
| CPU em 130 s | 640 / 718 / 707 s | 829 / 803 / 839 s |

Ganho ~ +10% de fps e ~ -17% de CPU (cerca de 1 nucleo). Em todos os pares o lado novo foi melhor. Corrida longa ate o tutorial:
797 s, flip 9080, sem travar; fps do tutorial 9,3-9,5 contra 8,3-8,6 antes. Limite: maquina de 6 nucleos fisicos, uma amostra de
cena (bar) e uma de gameplay; nao testado em CPUs de 4 nucleos nem com a GPU mais fraca.

## Caminho critico do quadro no gameplay (timeline PS3_FTRACE, 30/11/2026)

Gravado a 590-610 s (tutorial), 187 quadros, mediana 104,9 ms (9,5 fps). Media por quadro:
- `main`: bloqueada 95,0 ms (usleep@001FFADC 77,5; usleep@003A9CEC 5,6; @003A9D14 5,6; @003AA92C 3,2) -> so ~10 ms de trabalho proprio.
- `SPU Light Task Kicker`: bloqueada 106,6 ms, quase tudo em usleep@0036B54C (104,9 ms): espera as tarefas SPU de luz.
- `Edge Geom Task Kicker`: 94 ms em semaphore_wait (ociosa). RSX: drain 57,6 ms (em paralelo, nao e o gargalo).
- Conclusao: o quadro dura o tempo do trabalho `SpuLight` (workload wid 2); as demais threads esperam por ele.

Teste de paralelismo com dados de luz reais (readback ligado), 3 pares alternados de 130 s, so SPURS_FORCE_MAXCONT muda:
wid 2 = 4: 12,0 / 11,3 / 11,6 fps; wid 2 = 6: 12,3 / 12,1 / 12,0 fps. Diferenca ~ +4%, dentro do ruido; o padrao (4) nao foi
alterado. O trabalho de luz nao escala com mais threads: tem dependencia serial.

Proximo passo com hipotese nova: acelerar o proprio nucleo da luz (funcoes lifted fobdata4/fobdata3, modulo 215) por reescrita
nativa com SIMD e teste diferencial, ou descobrir a dependencia serial da cadeia de tarefas (qual tarefa espera qual).
A espera da PPU em usleep sub-ms ja e um busy-wait com PAUSE (barato); encurtar/alongar o usleep piorou a transicao antes.

## Viabilidade da reescrita nativa do nucleo da luz (30/11/2026)

Analise do assembly de `fobdata4_spu_func_00007320` (datamod_008B7880, clang-cl -O2 -mavx2, sem PGO): 11.320 instrucoes x86;
~3.000 sao movimentos vetoriais de/para memoria (vmovdqa 1.835 + vmovaps 768, incluindo spills em 3 KB de pilha),
~2.700 sao testes de faixa de ponto flutuante (vpcmpeqd 925, vpand 896, vpminud 388, vpcmpgtd 183, ...) que escolhem a via
rapida (HW_RZ do patch 0034) ou a exata para cada fa/fm/fma/fs, e ha 193 chamadas nao inlinadas com 180 vzeroupper.
O corpo e um laco SPU desenrolado e agendado pelo compilador (cflts, rotqby, mpya, shufb, fi, ~95 registradores vivos): o
algoritmo nao esta legivel no codigo lifted. Reescrever com fidelidade exige recuperar o algoritmo a partir da imagem SPU
(Ghidra) ou do proprio laco, escrever uma referencia em C, e um teste diferencial com milhoes de vetores contra a funcao lifted
(registradores, LS e DMA). Nao foi iniciado: seria uma reescrita as cegas.
Teto de ganho (Amdahl): na amostragem de 25/11, fobdata4 ~34,5% + fobdata3 ~19,1% do tempo do wid 2 (~54%); mesmo 2x nessas duas
funcoes da no maximo ~1,37x no SpuLight, e o quadro tambem tem dependencia serial (mais threads nao escalam).

## Dependencia serial: hipotese da latencia de despertar do SPURS (30/11/2026) — refutada

Medicao `SPURS_LT_MEASURE=1` (bar, janelas de 4 s): o workload SpuLight (wid 2) tem ~1020-1034 spans por janela, mas so esta
rodando ~51% do tempo de parede (dwall 2039-2109 ms de 4000); a media de concorrencia dentro dos spans e ~2 (imagem 2:
8011 ms de CPU em 3761 execucoes por janela, ~2,1 ms cada). Ou seja, ~58 ms de cada quadro de 118 ms nao tem tarefa de luz rodando.
Hipotese: `cellSpursReadyCountStore` (HLE, chamado pelos kickers da PPU) grava o byte de prontidao sem acordar o coordenador
(so escritas de SPU acordam, via spurs_line_committed), entao cada entrega esperaria o passe temporizado de 1 ms.
Implementado `spurs_api_kick` (ReadyCountStore e WakeUp acordam o coordenador). 3 pares alternados: com kick 11,7 / 11,9 / 11,8 fps;
sem 11,6 / 11,4 / 11,9 (+1,5%, ruido). Refutada: o padrao ficou DESLIGADO (`SPURS_API_KICK=1` liga). Backup: cellSpurs.c.pre_apikick.
As lacunas de ~58 ms por quadro continuam sem causa: nao e o despertar do coordenador. Proximo: medir o intervalo entre o fim de um
span e o proximo ReadyCountStore / quando o kicker (0x0036B128) faz a proxima entrega, para ver se a lacuna e trabalho da propria PPU.

## Lacunas do SpuLight medidas (SPURS_EVT_TRACE, 30/11/2026)

Novo diagnostico `SPURS_EVT_TRACE=<inicio_s>:<duracao_s>:<arquivo>` (cellSpurs.c): grava R (ReadyCountStore da PPU), S/E
(inicio/fim de cada execucao de modulo de politica numa SPU virtual). Analise: `out/evt/evt_an.py` e `evt_an2.py`.
Bar, 6 s, 172.736 eventos:
- wid 2 (SpuLight): 6046 execucoes, 12,1 s de CPU somada, media 2,01 ms; algo rodando em 51% do tempo; 1781 lacunas somando 2,91 s.
- Lacunas: <0,1 ms 407 (0,01 s); 0,1-0,5 ms 389 (0,11 s); 0,5-1 ms 221 (0,16 s); 1-2 ms 306 (0,45 s); 2-5 ms 356 (0,98 s); >5 ms 102 (1,20 s).
  Ou seja, 2,63 de 2,91 s estao em lacunas >= 1 ms. Mediana 0,63 ms, p90 3,1 ms, p99 14 ms, maximo 57 ms.
- ReadyCountStore(wid 2, valor 5): 3596 em 6 s; ReadyCountStore -> inicio da execucao: mediana 16 us, p90 32 us (o escalonador
  nao atrasa a entrega). So 161 das 1781 lacunas contem um ReadyCountStore; a mediana entre o ultimo ReadyCountStore e o inicio da
  execucao seguinte e 12 ms: a maioria das execucoes comeca sem ele.
- Durante as lacunas do wid 2, outros workloads rodam 90% do tempo (nao e falta de SPU virtual: soma ~3,3 nucleos de 6).
- Teste do back-off ocioso (`SPURS_IDLE_MAX` 4 vs 1, 3 pares alternados): 12,1 / 11,9 / 11,4 fps (CPU ~707 s) contra
  11,3 / 11,4 / 10,9 fps (CPU ~873 s). Sondar a cada passe NAO ajuda e custa ~23% mais CPU. Hipotese do back-off refutada.
Conclusao: as lacunas de >= 1 ms nao vem do despertar do coordenador nem do back-off; sao tempo em que o proprio jogo (PPU kicker,
~30 entregas por quadro, cada uma depois da anterior terminar) nao ofereceu trabalho. Para reduzir, e preciso encurtar o custo de cada
volta da cadeia na PPU/guest ou o custo fixo de cada execucao de modulo (2 ms em media por execucao de politica).

## Custo fixo por execucao e estrutura do SpuLight (SPURS_EVT_TRACE com evento B, 30/11/2026)

Bar, 6 s, 231.780 eventos (`evt_an3.py`, `evt_an4.py`):
- Latencia de despertar (atribuicao -> inicio do modulo): media 4-7 us em todos os workloads (p99 <= 45 us para o wid 2). Desprezivel.
  A preparacao do contexto persistente (memcpy de 128 B + campos do kernel) tambem e desprezivel.
- wid 2 (SpuLight), tempo de execucao por corrida: bimodal. Mediana 36 us (o modulo sonda e sai sem trabalho), mas 296 corridas >= 5 ms
  somam 10,13 s = 81% da CPU do workload (12,46 s); p99 36,6 ms, maximo 41 ms.
- Essas corridas longas vem em RAJADAS DE 4 SIMULTANEAS (slots 0-4), todas comecando juntas e terminando juntas (ex.: 4 x 36,5 ms em t=0,032 s;
  4 x 33,7 ms em t=0,115 s; 4 x 33,0 ms em t=0,192 s; ...), uma rajada por quadro, ~75-83 ms entre rajadas. Concorrencia maxima = 4 (o limite do wid 2).
  Terminarem juntas indica uma barreira entre as 4 SPUs virtuais, entao tempo ocioso dentro delas pode ser espera, nao calculo.
- Modelo do quadro: G-buffer/RSX (drain ~57 ms) -> blits de profundidade/normais -> rajada de luz (~33 ms em 4 threads) -> composicao, serial.
  A luz so comeca depois do G-buffer: nao se sobrepoe ao RSX.
- Efeito colateral medido: o readback dos blits (BLIT_READBACK) nao custa FPS, ele AJUDA. 3 pares alternados, bar, 130 s:
  ligado 11,7 / 10,7 / 11,0 fps (flips 2060 / 1950 / 2040 aos ~122 s); desligado 8,6 / 9,7 / 9,4 fps (flips 1860 / 1510 / 1780).
  Com entradas zeradas o trabalho de luz ficava mais lento (~ +20% de fps com os dados reais).
Proximos candidatos, em ordem: (1) abrir a rajada de 4x33 ms: quanto e calculo e quanto e espera de barreira (spin em GETLLAR/lock-lines dentro das 4 execucoes);
(2) reduzir o drain do RSX (~57 ms/quadro): escrita de SRVs por draw (~12% do quadro no [PERF]) e buscas em off_rt/off_ds por unidade.

## Dentro da rajada de 4 x 33 ms (contadores de GETLLAR por execucao, 30/11/2026)

Novos eventos G/H/K no SPURS_EVT_TRACE: GETLLARs totais, re-leituras de linha inalterada e paradas do GETLLAR bloqueante por execucao
(`evt_an5.py`). Bar, 6 s, 472.426 eventos, wid 2:
- 304 execucoes longas (>= 5 ms) somam 10,27 s, com apenas 252.239 GETLLARs (25 por ms; 79% sao re-leituras da mesma linha);
  as 5456 curtas somam 2,40 s e fazem 59 GETLLARs/ms. Nenhuma parada de 1 ms (SPU_LLAR_BLOCK nunca precisou parar dentro delas).
- Exemplo: uma execucao de 32,2 ms faz 215-1303 GETLLARs. Uma espera em GETLLAR giraria milhoes de vezes: logo as execucoes longas
  NAO sao espera de barreira por GETLLAR; sao calculo (4 threads x ~32 ms = ~128 ms de CPU por quadro), com carga igual entre as 4.
- Teste de colocacao (SPURS_PM_IDEAL=1, processador ideal em nucleos fisicos distintos), 3 pares alternados: 11,4 / 11,7 / 11,8 fps
  contra 11,4 / 11,8 / 11,8 fps. Sem efeito; padrao desligado (opcao mantida, backup cellSpurs.c.pre_ctr / spu_channels.c.pre_ctr).
Conclusao: o gargalo do SpuLight e calculo do codigo lifted (fobdata*, modulo 215) dividido igualmente entre 4 SPUs virtuais. Sobram:
(a) menos instrucoes por operacao nesse codigo (testes de faixa, spills, vzeroupper) ou reescrita nativa com teste diferencial;
(b) mais fatias paralelas so se o jogo dividir o trabalho em mais de 4 (limite do wid 2 = 4; 6 deu +4%, ruido);
(c) reduzir o drain do RSX (~57 ms/quadro), que e serial com a luz.

## Cache de SRVs nulos (SRV_NULL_CACHE) — A/B pareado, out/ab_srv
Tres pares alternados de 130 s (PERF=1), média dos últimos 30 [PERF]:
cache ligado 11,74 / 11,63 / 11,53 (média 11,63) vs desligado 11,81 / 11,51 / 11,54 (média 11,62).
Tempo de SRV por janela: 0,10-0,12 s ligado vs 0,11-0,14 s desligado (~0,01 s de ~1,6 s, <1%).
p50 de quadro 81,9-82,8 ms vs 81,6-82,4 ms. CPU total 696-716 s vs 691-721 s. Sem ganho reproduzível.
Conclusão: o custo de SRV está nas escritas não nulas (recurso real), não nas nulas.
Padrão: DESLIGADO (SRV_NULL_CACHE=1 liga). Nada publicado.

## Patch 0035 (como foi gerado e o que foi verificado)
Base reconstruída: ps3recomp `de4f0903` (v0.19.0, 2026-11-06) com os patches 0001-0034 aplicados em ordem (`git apply --ignore-whitespace`; não existe 0021 e o patch 0026 duplicado foi removido da série). O 0035 foi gerado sobre essa base e passa em `git apply --check`; os quatro arquivos C alterados (`cellGcmSys.c`, `rsx_commands.c`, `rsx_d3d12_backend.c`, `spu_channels.c`) compilam com `clang-cl -fsyntax-only` (AVX2). **Não foi feita uma build completa nem uma corrida de jogo sobre a árvore reconstruída**; as medições abaixo foram feitas na árvore local de desenvolvimento, cujo código nessas áreas é o mesmo.

Conteúdo:
- `spu_channels.c`: espera bloqueante no GETLLAR repetido sobre uma linha inalterada (`SPU_LLAR_BLOCK`, padrão ligado, `SPU_LLAR_BLOCK_AFTER=3000`); medido em pares alternados: +10% de FPS e um núcleo a menos.
- `cellGcmSys.c`: `GCM_PARK_GRACE_MS` 50 -> 3000 (o jogo congelava perto do flip 1280) e a releitura do VRAM para a memória do guest antes de blits 1:1 (`BLIT_READBACK`).
- `rsx_commands.*` e `rsx_d3d12_backend.c`: máscara de cor por alvo MRT (`COLOR_MASK_MRT`, 0x0370), redirecionamento do buffer de exibição escrito com máscara parcial para um alvo fora de tela (`DISPLAY_PARTIAL_OFFSCREEN`), a leitura de volta de profundidade/normais, e diagnósticos desligados por padrão (`DRAW_LIMIT_IF`, `DRAW_LIMIT_SCHED`, `DRAW_SKIP_FPLOW`, `FPK_LOW`).
Fora do patch, de propósito: cache de SRV nulo, contadores de busca, `SPURS_API_KICK`, `SPURS_PM_IDEAL`, `SPURS_EVT_TRACE` e `SPURS_FORCE_MAXCONT` (sem ganho comprovado ou não separáveis da árvore local).
Limites: a cena ainda perde o canal azul na composição final, o tutorial segue escuro e ~12 fps no bar / ~9,5 no tutorial; 30 fps não foi atingido.
