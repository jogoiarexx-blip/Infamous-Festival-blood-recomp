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
