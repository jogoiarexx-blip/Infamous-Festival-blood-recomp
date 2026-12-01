# Imagem — 28/11/2026

Estado: a divergência já medida continua. Não houve patch de cor nesta etapa. Nada publicado.

## O que já estava confirmado

Na captura original, a passagem de cor amarra a unidade 8 numa tabela 32x32. No recomp, até o quadro 981, a unidade 8 não recebe retângulo 32x32. A unidade 7 recebe. No instante da passagem, a unidade 8 ainda é a cena inteira. O envio some antes do interpretador de textura. Isso não foi reaberto hoje.

O sincronismo de superfície de vídeo continua no executável. Tirou o verde néon numa corrida anterior. Não é o fim da correção de cor.

## O que esta etapa viu

- `T8_TRACE` desligado. A corrida de base teve zero linhas `[T8R]`, `[T8O]` e `[T8LUT]`. Isso só confirma que o rastreio não rodou.
- O sincronismo imprimiu seis cópias, todas de `0x00734000`. O limite é seis. A corrida anterior tinha copiado `0x003B0000`. Os dois endereços são os buffers de vídeo. Não houve nova leitura de pixels.
- A foto da janela na corrida do analógico saiu preta. Não serve de prova da imagem apresentada.

## Unidade 8 — o leitor não descarta o método

O leitor aceita as 16 unidades. A unidade 8 começa no método 0x1B00. `cellGcmSetTexture` não é uma função substituída. Com o backend D3D12 ligado, o filtro de métodos antigos não corta textura.

Na captura original a tabela 32x32 é um único grupo de oito comandos separados, cada um com contagem 1 (comandos 338953–338960): deslocamento 0x04047700, formato 0x1A539, remap 0xAA93, tamanho 0x00200020. Na captura inteira esse tamanho aparece uma vez. Não é um pacote longo cortado no meio.

O log `[T8R]` até o quadro 981 só viu 128x128 e 1280x720. O jogo recompilado não colocou esses oito comandos na fila que o leitor andou.

## O que a passagem exporta

A palavra de controle no fim desse draw é 0x04008400. O bit 0x40, exportação de 32 bits, está ligado. O programa tem 19 instruções. O último escrito em `r0` é a instrução 12. As instruções 13, 15 e 18 escrevem `h0`. A 16 escreve `h1`. A 13 amostra a unidade 8.

No RPCS3 atual (`FragmentProgramDecompiler::Decompile` e `RegisterDependencyPass`, PR 17837 no master), `h0` e `h1` ocupam os mesmos bytes que `r0`. A saída de cor é uma leitura de `r0` quando o bit 0x40 está ligado. Se esses bytes foram escritos por último como meia precisão, o emulador empacota antes de exportar: `r0.xy` recebe os bits de `h0`, `r0.zw` recebe os bits de `h1`.

O nosso descompilador declara `float4 r[48]` e `float4 h[48]` separados e, com esse bit, devolve `r[0]`. Não faz o empacote. A amostra da unidade 8, no original, entra no pixel exportado por esse caminho. No recomp ela não entra, e a unidade 8 nem recebe a tabela.

Não houve patch. Não se forçou a tabela na unidade 8. O empacote é bit a bit, não uma conversão numérica de cor. Ainda não se mediu se ele, sozinho, explica o laranja escuro.

## Ainda aberto

- Empacote `h0`/`h1` dentro de `r0` no descompilador. Candidato genérico. Sem teste sintético e sem patch.
- Mesma câmera no RPCS3. Não refeita.
- Twisted Metal não comparado.

Classificação: GFX-01 PARCIAL (a divergência agora inclui o empacote dos registradores). GFX-02 PENDENTE.
