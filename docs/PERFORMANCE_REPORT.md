# Desempenho — 28/11/2026

Estado: medido no executável local. Não publicado. Não é um ganho de FPS.

## Condições

- Máquina: Intel Core i5-11400, 6 núcleos, 12 fios, 2,60 GHz. Memória 31,8 GiB. Windows 11 Home 10.0.26300.
- Placa: NVIDIA GeForce RTX 4060, driver 32.0.16.1088. Há também uma Intel UHD 730. Área de trabalho 2560x1080.
- Jogo: 1280x720, lido de `cellVideoOut GetResolution` e do título da janela.
- Save como estava. Sem analógico na corrida de base. `PERF=1`. Sem captura de quadros, sem `GCM_COMPOSITE_RT`, sem `T8_TRACE`, sem `SPU_JOBPROF`.
- Na corrida de base o emulador de Twisted Metal já estava aberto. Durante a cena a placa mostrava 2249 MiB em uso e 26% de ocupação, os dois processos juntos. Depois dessa corrida o emulador não estava mais aberto. A causa não foi verificada. Este processo não o encerrou pelo nome.
- Memória do processo na cena: cerca de 978 MiB.

## Corrida de base

O contador imprime a cada 20 apresentações.

- Logos e espera, 0 vértice: cerca de 60 fps nas primeiras janelas, depois cerca de 30 fps com 60 chamadas de textura e 40 desenhos. Isso não é a cena jogável.
- Cena pesada, filtro reproduzível: janela entre 5 e 8 fps e pelo menos 20 mil chamadas de textura. 10 janelas. Média 6,75 fps. Tempo médio de quadro 148 ms. Mínimo 6,22. Máximo 7,53.
- Nessas janelas o tempo fora do desenho Direct3D 12 ficou entre 91% e 98%, quase sempre 96%. O desenho em si ficou perto de 4%.
- Cerca de 364 desenhos e 2.828 amarrações de textura por quadro. Vértices impressos em milhares: 1 a 2 mil por janela de 20 quadros.
- O tempo de CPU das texturas ficou perto de 1%. Falhas de pipeline na cena estável: quase zero. Na entrada da cena houve falhas (45, 36, 34).
- Última linha de percentis, últimos 200 intervalos, ainda dentro do trecho pesado: p50 74,36 ms, p95 262,44 ms, p99 269,16 ms, 1% baixo 3,41 fps. A mediana é mais rápida que a média porque poucos quadros longos puxam a média.

## Analógico

Segunda corrida, `PAD_STICK=128,0,128,128,55,95`. O mesmo filtro deu 7 janelas, média 6,59 fps, quadro 152 ms. Últimos percentis: p50 104,11 ms, p95 259,86 ms, p99 278,15 ms, 1% baixo 3,52 fps. A diferença para 6,75 fps cabe na variação das janelas. Não é ganho nem perda.

## Perfil de tarefas SPU

Corrida à parte, `SPU_JOBPROF=10`, sem analógico. O cronômetro em volta de cada tarefa altera o custo, então este número não é o FPS. Nas duas amostras de 10 s já com a cena pesada, as tarefas somaram cerca de 3,0 s. Os três slots mais caros foram 8 (cerca de 0,93 s, 0,44 ms cada), 7 (cerca de 0,70 s, 0,90 ms) e 17 (cerca de 0,62 s, 1,6 ms). O contador só tem 64 slots. Nesta amostra os números não colidiram. O nome de cada slot não saiu no log. Os nomes de carga vistos na subida (General, EdgeGeom, SpuLight, Render Main, Reflection, Shadow, Audibility) são outro índice.

## Marco

| Item | Valor |
| --- | --- |
| FPS anterior | não havia corrida limpa |
| FPS atual | 6,75 médio nas 10 janelas pesadas |
| Ganho | não calculado |
| 1% baixo | 3,41 fps nos últimos 200 intervalos |
| Tempo de quadro | média 148 ms; p50 74 ms; p95 262 ms; p99 269 ms |
| CPU | cerca de 96% fora do desenho, 4% no desenho |
| GPU | tempo de quadro não medido; ocupação compartilhada 26% |
| PPU | não separado |
| SPU | tarefas cerca de 3 s a cada 10 s no perfil |
| Gargalos que ficam | tempo do jogo fora do desenho; quadros irregulares; tarefas 8, 7 e 17 |
| Funções decompiladas | nenhuma nesta etapa |
| Código recompilado a mais | nenhum |
| Tempo de jogo medido | cerca de 30 s nas janelas estáveis |
| Correção gráfica | não |
| Defeitos corrigidos | nenhum de imagem. O rastreio de 256 MB saiu do caminho normal |
| Arquivos | `rsx_commands.c`, `rsx_d3d12_backend.c`, `spu_workload.c` no SDK local |
| Testes | três corridas locais, jogo fechado ao fim |
| Regressão | FPS do analógico na mesma faixa. Imagem não recomparada |
| Não confirmado | andar, luta, carga de região, lista das 20 funções, tempo de GPU |
| Próximo | separar PPU, espera e SPU interpretado antes de reescrever |

Classificação: PERF-01 PARCIAL. PERF-02 PARCIAL. PERF-03 a PERF-08 PENDENTES. Meta A (10 fps controláveis) não atingida.
