# Frente B — tom amarelo/verde: primeira divergência (30/11/2026)

Cena de teste: diálogo no bar (cutscene), build = base + patches 0001–0036, PERF off, ~115 s.
Diagnósticos novos (todos por variável de ambiente, patch 0037): `LUT_REMAP_ALT=a,b,c`,
`FP_SHOW` também para programas de alvo único, `GRADE_BIND_DBG=1` (`[GRADEBIND]`, `[GRADELUT]`).

## Passada final de cor (`fp` termina em ...8882, 17 instruções)
tex1 (cena) × (1 − tex5.a) + tex5·c1 + tex6 → luma → dessatura com c3 → `*c4.x + c4.y` (0,9688 / 0,0156) →
**LUT 32×32 amostrada só com (R,G)**; a saída RGB vem inteira da LUT (unidade 7).
Unidades no draw: u0 `0x00F22000` 320×180, u1 `0x011C0000` 1280×720, u5 `0x00B9E000` 512×288,
u6 `0x00E3C000` 320×180, u7 LUT `0x0CD85000` (memória do guest, não é alvo de render).

## Medições
| Teste | Resultado |
|---|---|
| LUT `0xCCD85000` ao longo de 200 s | 1 única versão (checksum fixo): bytes A,R,G,B = curva, curva, pequeno (≤32), 255 constante |
| `LUT_REMAP_ALT` 0,3,2 / 3,0,2 / 0,3,1 | muda só a matiz (magenta, ciano…); nenhuma permutação dá imagem natural |
| FP_SHOW tex1 (cena `011C0000`) | R ≈ 239, G ≈ 20, B ≈ 16: o canal R já chega saturado **antes** da LUT |
| FP_SHOW tex5 (bloom) | preto |
| FP_SHOW tex6 (`E3C000` 320×180) | amarelo/verde saturado (≈136, 253, 0) |
| FP_SHOW coordenadas pré-LUT | saturadas em G (≈253) |
| `BLIT_READBACK=0`, `DISPLAY_PARTIAL_OFFSCREEN=0` | mesmo tom: o patch 0035 não é a causa |

## Conclusão
- A decodificação da LUT (`0xAA93`) segue a convenção do RPCS3 e a LUT não muda; trocar canais não corrige.
- A divergência está a montante: a acumulação de luz em `0x011C0000` já chega com R saturado, e o buffer
  `E3C000` 320×180 chega saturado em G. A LUT só propaga isso. Referência RPCS3 (`rpcs3_cole_cutscene.png`):
  imagem escura, quente, sem saturação.
- Não aplicado nenhum filtro de cor; pós-processamento original intacto.

## Pendente
Isolar qual passada de luz (draws com blend aditivo sobre `011C0000`) satura R, e por que `E3C000` 320×180
chega amarelo/verde. O erro do endereço do programa (anel de ucode reutiliza o mesmo `fp_addr`) exige
`FP_TEX_FP` igual ao endereço da execução; usar `[GRADEBIND] fp=` para descobri-lo.

## Atualização — primeira divergência encontrada e corrigida (patch 0038)

Captura (`RSX_CAP`) e cortes de ops mostraram a cadeia de bloom: `op231` reduz a cena `011C0000` (escura, correta) a uma
faixa 1280×180; `op232` reduz para `E3C000` 320×180; **`op240` amostra `0x003B0000` como fonte do bloom**. Esse endereço é
o buffer de exibição que o jogo está compondo neste quadro, mas existia também uma superfície offscreen "scratch"
(patch 0035, máscara parcial só em G) com o mesmo endereço, de quadros em que o buffer era o parceiro do exibido.
`off_rt_find_view` achava o scratch (só G) antes da cópia do quadro, então o bloom saía verde (≈6,225,0) e a passada final
saturava G.

Correção: a leitura de um buffer de exibição de tamanho da tela, igual ao último que recebeu escrita completa neste quadro,
usa a cópia do quadro (`DISPLAY_READ_FRAME=0` desliga). Mesma cena, 115 s:

| | média RGB |
|---|---|
| antes | ≈ 138 / 253 / 0 (saturado) |
| depois | ≈ 18 / 18 / 0,1 (escuro, estrutura correta: rostos, cabelo, vela) |

Resta: o B sai ≈0. A LUT (`0xAA93`, saída = bytes 0,1,2 do texel, alfa 255) produz B ≤ 32/255; nenhuma permutação
testada (3,0,2 / 0,3,1 / 3,0,1 / 1,3,2) dá imagem natural, então o B baixo parece vir da própria LUT desse quadro
(grade de duas faixas) ou de outra entrada ainda não comparada com o RPCS3. PARCIAL — não validado contra o RPCS3 na mesma cena.

## Atualização — o azul era um volume 3D (patch 0040)

`TEXDIM_DBG=1` mostrou que a "LUT 32×32" do `t7` (`0x0CD85000`) tem `dim=3`, `depth=32` (CONTROL3 = `0x02000080`):
é um **volume de cor 32×32×32**, não uma imagem. O decompilador emite `Sample(..., r0.xy)` (2D) e o backend lia só a
primeira fatia (azul de entrada = 0), por isso o B de saída era ≈0 e nenhuma permutação de canais ajudava. A LUT de
`0x0A001000` (unidade 2 de outro programa) é igual.

Correção: unidades `dim=3` com `depth ≤ 64` e fatias quadradas sobem como uma imagem 2D alta (`w × (h·depth)`, as fatias
já são contíguas na memória linear) e o HLSL das unidades afetadas passa a chamar `rsx_vol()`, que usa a coordenada
`.xyz` e interpola linearmente entre duas fatias. `RSX_VOLUME_TEX=0` desliga.

Mesma cena do bar, 115 s:

| | média RGB |
|---|---|
| antes (2D, 1ª fatia) | ≈ 18 / 18 / 0,1 (oliva) |
| depois (volume) | ≈ 18 / 18 / 16 (pele neutra/fria, cabelo castanho, vela laranja) |

Estado: CONFIRMADO visualmente em 1 corrida; PARCIAL contra o RPCS3 (não comparado na mesma cena). Dois programas com unidade
de volume (`F2EBB81`, `A4E782`) não amostram essa unidade no padrão reescrito (0 chamadas) e ficaram como estavam.
