# Etiquetas ICV · Sigmacia

Gerador de etiquetas de número de série do **Indicador de Peso ICV** (Sigmacia / TraceOX).

Funciona direto no navegador: informe o ano de fabricação, a série inicial e a quantidade, escolha a folha e o tamanho da etiqueta e clique em **Gerar PDF**. Os números saem em sequência e cada etiqueta mantém a borda rosa de corte, com espaço entre elas para o recorte.

## Como usar

1. Abra a página (GitHub Pages) ou o arquivo `index.html`.
2. Preencha **Lote**: ano, série inicial e quantidade.
3. Escolha a **Folha** (A4, Carta, Ofício, A5, A3, personalizada ou 1 etiqueta por página) e a orientação.
4. Escolha o **Tamanho da etiqueta** (original 71 × 43 mm, outros tamanhos prontos ou personalizado).
5. Clique em **Gerar PDF**.
6. Imprima em **tamanho real (100%)**, sem "ajustar à página".

O PDF é gerado no próprio navegador. Nenhum dado é enviado para servidor.

O histórico de "Últimos lotes" fica salvo só no navegador de cada computador.

## Estrutura

```
index.html                     página completa (HTML, CSS e JS)
assets/modelo.png              modelo da etiqueta sem ano e número (600 dpi)
assets/logo_sigmacia.png       logo Sigmacia
assets/logo_traceox.png        logo TraceOX
vendor/jspdf-2.5.1.umd.min.js  biblioteca jsPDF (licença MIT)
```

## Publicar no GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.

A página fica em `https://engenharia03ciatecnologia-svg.github.io/Pagina-web-etiquetas/`.

## Trocar o modelo da etiqueta

Substitua `assets/modelo.png` por uma imagem do novo modelo **sem** o ano e o número (mesma proporção 71 × 43 mm). Se as caixas de ano e número mudarem de lugar, ajuste as coordenadas em `CAMPOS` no `index.html` (em pontos PDF, origem no canto superior esquerdo da etiqueta).
