# P0 — tela amarela/verde: achados em 29/11/2026

Não resolvido. Evidências coletadas (todas locais, nada publicado):

1. G-buffer do quadro de geometria (RT0 `0x00AB8000`, MRT1 `0x00E3C000`, MRT2 `0x00734000`): o albedo está correto.
   A acumulação de luz `0x011C0000` também parece plausível quando lida isoladamente (cabelo alaranjado, pele cinza).
2. `0x00E3C000` (1280x720, RGBA8) no passe de geometria mostra só três níveis por canal (0 / 0,5 / 1), em cores
   roxo, cinza, lima, azul-petróleo e salmão. O RPCS3 mostra rosa e roxo. Divergência a explicar.
3. O programa de fragmento do passe (`fp=0x00A49282`, HLSL em `fp_hit.hlsl`) escreve MRT1 como
   `(tc0 + h6)/2 + c[3].x`, com `h6` vindo de um mapa de normais (`rsx_tex[1]`, DXT1, `v*2-1`) combinado com
   os interpolantes tc1/tc2. Valores saturados em 3 níveis indicam `h6` ou `tc0` fora de faixa.
4. O draw final no backbuffer (`fp=0x00AC8482`, HLSL em `out/rtcap/fp_00AC8482.hlsl`) amostra só `0x00F22000`
   (320x180), recém-limpo com (0,502; 0,502; 0; 0), soma uma constante, multiplica por 2 e satura.
5. Máscaras de cor do passe de geometria (guest): RT0 = RGB, MRT1 = RGBA, MRT2 = GBA (sem R). O backend D3D12
   aplicava a máscara do RT0 a todos os alvos; agora respeita `COLOR_MASK_MRT` (0x370). Não mudou a imagem.
6. A paridade dos quadros (G-buffer = 224 draws, pós-processamento = 69 draws) muda de uma execução para outra;
   `DRAW_LIMIT_SCHED=<frame0>:<passo>[:<maxdraws>]` foi adicionado como diagnóstico e só trunca quadros curtos.

Próximo passo necessário: uma captura do RPCS3 da MESMA cena (o jogo na sala do piano) com os color buffers
gravados em disco, para achar a primeira divergência (E3C000 do passe de geometria, em seguida as entradas
`tex[1]` e `tc0`).

## Adendo — campanha e E3C000 (29/11/2026)

- Teste de 9 min, entrada automática (CROSS a cada 15 s), PrintWindow a cada minuto:
  * Com `GCM_COMPOSITE_RT=0x00AB8000` (launch_game.bat): piano -> diálogo no bar -> TV do bar PRETA (`bar_tv.bik`)
    -> logo vermelho "Festival of Blood" -> tela preta permanente (flip 4380-4630, ~20 mil draws por janela de 2 s).
  * SEM `GCM_COMPOSITE_RT` (launch_game_real.bat): mesmo início, mas depois do logo aparece a cena de sangue e
    o tutorial "Use the right stick to look up" (controle do Cole), com o mundo quase preto (média RGB ~1,6) e
    partículas visíveis. Ou seja, o atalho do launcher esconde o gameplay; o que bloqueia a visibilidade é a iluminação.
- `0x00E3C000` no passe de geometria (cena do piano): cada pixel tem no máximo UM canal fora de 127:
  (0,127,127) 115k px, (127,0,127) 111k, (127,255,127) 45k, (255,127,127) 35k, (127,127,0) 7k, (127,127,127) 12k.
  Ou seja, vetores alinhados a eixo (±X, ±Y, ±Z) ou nulos, e nunca com 2 componentes. Se isso é fiel ao jogo
  (paredes/piano alinhados ao eixo) ou resultado de saturação só se decide comparando com o RPCS3.
- Texturas de entrada do passe: formatos 0x86 (DXT1), 0xA5, 0xB4, 0x85, 0x88, 0xB0, 0xA1 — todos suportados;
  não há formato não suportado nas capturas.

## Config do RPCS3 criado (29/11/2026)

Arquivo NOVO: `E:\01 jogos\Emulador ps3\config\custom_configs\config_NPUA80657.yml` (cópia do `config.yml`
global com `Resolution: 1280x720` e `Resolution Scale: 100`, para os render targets terem o tamanho do recomp).
O `config.yml` global não foi alterado. Para desfazer, apague esse arquivo.
O RPCS3 do E: já tem 2 capturas RRC do NPUA80657 (28/11 12:11 e 12:56) em `E:\01 jogos\Emulador ps3\captures\`
(entrada de comandos; os render targets só aparecem no depurador de frames do RPCS3).

## Correcao aplicada: buffer de exibicao como rascunho (29/11/2026)

Causa: no quadro do G-buffer ha draws para um buffer de exibicao (0x734000 / 0x3B0000) com mascara de cor so
do canal G (cmask=12222, mascara 0x00000100). Na hardware esse buffer e o "outro" da dupla de exibicao, usado como
rascunho (mascara de sombra/AO); as passadas de luz o leem como textura (t2/t3 = 0x003B0000). O backend mandava
todo draw para um buffer de exibicao ao swapchain: poluia o G do quadro apresentado e deixava o RT offscreen
0x003B0000 (que as luzes amostram) vazio -> ambiente sem luz.
Correcao (`current_rt_off` em rsx_d3d12_backend.c): draw para buffer de exibicao com mascara RGB parcial vai
para um RT offscreen com a chave do endereco. `DISPLAY_PARTIAL_OFFSCREEN=0` restaura o comportamento antigo.
Resultado (bar, GCM_COMPOSITE_RT=0x011C0000): paredes, balcao, prateleiras e fundo iluminados; brilho medio
de ~1-10 para 17-47. Backup do exe anterior: out/build/MyGameRecomp_pre_dispscratch.exe.

Pendente: o canal azul do quadro apresentado ainda e ~0 pelo caminho padrao (o buffer 011C0000 tem azul;
o backbuffer nao: R,G correlacionam 0,998 com o RT de cena e B nao). Pular os draws 0x7882 ou 0x8482 nao
restaura o azul. Com GCM_COMPOSITE_RT=0x011C0000 as cutscenes ficam com cor correta, mas o jogo fica preto
depois do logo. O tutorial ("Use the right stick to look up") continua muito escuro (media RGB ~1,9); nao
sei se isso e fiel ao jogo (RPCS3 nao foi capturado nessa cena).
Diagnosticos novos: DRAW_LIMIT_SCHED, DRAW_SKIP_FPLOW, FPK_LOW, zs= no manifesto do rsxcap.

## Azul perdido: localizado na LUT final (29/11/2026, tarde)

- Controlado (mesma cena, 293 ops): corte em 240 ops (so op239) -> backbuffer PRETO; corte em 265 (inclui op264) -> imagem
  apresentada com B~0. Quem produz a imagem apresentada e o op264 (shader final, 336 bytes, endereco 0x..8482 reutilizado
  no anel; o programa de 96 bytes no mesmo endereco e outro).
- Esse shader (22 instrucoes) calcula uma cor, forma coordenadas `cor*0.9688+0.0156` e termina com
  `h0.xyz = rsx_tex[7].Sample(rsx_samp[7], r0.xy)`: a cor final VEM de uma LUT 32x32 (t7 = 0xCCD85000, fmt 0xA5,
  remap 0xAA93, o unico remap nao-padrao). Constantes: c2=(0.2126,0.7153,0.0722) (luma), c3.x=0, c4=(0.9688,0.0156,0.5,0.25).
- A LUT (estatica, 1 versao) tem so 2 canais variando (curva 0..254 em x, rampa em y), um canal pequeno (0..32) e um
  constante 255. Com a decodificacao de remap atual (R<-A, G<-R, B<-G, A<-B, a mesma que o RPCS3 usa pelas fontes lidas),
  o B final = canal pequeno ~ 0. Nenhuma atribuicao de canais da LUT dessa forma da 3 canais variando, entao a LUT sozinha
  nao explica uma imagem natural: ou as coordenadas/entradas do shader sao outras, ou ha outro estagio (mascara/blend).
- Nao resolvido. Proximo teste util: capturar essa LUT no RPCS3 ou comparar a saida do op264 dele.

## NOVO candidato: leitura de profundidade/normais pelo SPU de luz (29/11/2026)

- NV3089_GATE mostra, em ~100 s, 573 blits de cada: VRAM 0x10000 (profundidade, 1280x720, 2 fatias 1024+256) e
  VRAM 0xE3C000 (normais) -> memoria principal (dst 0x183C1780 / 0x1803D780...). O comentario do proprio codigo
  (cellGcmSys.c, nv3089_blit) diz que o inFAMOUS copia superficies 1280x720 para a memoria principal todo quadro
  "para a iluminacao em SPU".
- O backend D3D12 renderiza em RTs na GPU; o conteudo nunca volta para a memoria do guest (nao ha readback para
  fontes de blit). Se a fonte esta vazia no guest, o SPU de luz recebe profundidade/normais zerados.
- Nao verificado: a contagem `srcnz` (palavras nao-zero da fonte) foi adicionada ao log, mas as execucoes seguintes em
  outro diretorio carregaram o save e nao chegaram a esses blits. Repetir a medicao a partir de um save limpo.

## Readback de profundidade/normais para o SPU de luz (29/11/2026, noite)

- Confirmado: as 4 fontes dos blits NV3089 (VRAM 0x10000/0x11000 = profundidade, 0xE3C000/0xE3D000 = normais) tinham 0 de
  2880/720 amostras nao-zero na memoria do guest (a GPU desenhou, o guest nunca viu).
- Implementado `rsx_d3d12_sync_blit_source` (rsx_d3d12_backend.c) chamado de `nv3089_blit` (cellGcmSys.c) para blits 1:1 fmt 3 de
  memoria local: le o RT (ou a copia colorida da profundidade, via ds_convert) e grava na memoria do guest como A8R8G8B8
  (bytes A,R,G,B; profundidade = palavra Z24S8) antes da copia para a memoria principal. `BLIT_READBACK=0` desliga.
- Executar o lote gravado ANTES do readback (render_frame no meio do quadro, `BLIT_FLUSH=1`) trava a GPU de forma
  reproduzivel (DXGI_ERROR_DEVICE_HUNG, CopyResource do 1o draw de um lote de 2144 ops) ~470 s depois, apos o logo. Sem o flush
  (padrao) o readback devolve o conteudo do ultimo lote executado (defasagem de 1 quadro) e rodou 832 s sem travar.
- Efeito medido: tutorial ("Use the right stick to look up") passou de media RGB ~1,9 (quase nada visivel) para ~4,1, com paredes, entulho e a
  mochila do Cole visiveis; ainda escuro e amarelado. Bar: sem mudanca visivel.
