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

## Modelos das marcas

Cada marca tem a sua etiqueta. Na aba **Modelos das marcas**:

- **A partir da logo:** envie a logo da marca (PNG, JPG ou SVG). O site monta a etiqueta no padrão ICV, com a logo na área da esquerda. Ajuste tamanho e posição (dá para arrastar a logo na prévia). As guias mostram a área da logo e as caixas de ano e número.
- **Etiqueta pronta:** envie a etiqueta da marca em PDF, PNG ou JPG (71 × 43 mm, mesmo layout). O que estiver escrito nas caixas de ano e número é apagado.

Modelos criados na página ficam salvos **só no navegador** de quem criou.

### Liberar uma marca para todos

1. Na aba Modelos, clique em **Exportar** no modelo. Sai um arquivo `.json`.
2. Abra `modelos/modelos.json` e acrescente o conteúdo desse arquivo como um novo item da lista.
3. Faça commit. Depois que o GitHub Pages atualizar, a marca aparece para todo mundo.

## Estrutura

```
index.html                     página completa (HTML, CSS e JS)
modelos/modelos.json           marcas disponíveis para todos
assets/modelo.png              etiqueta TraceOX sem ano e número (600 dpi)
assets/base_sem_logo.png       etiqueta padrão ICV sem logo (base dos modelos por logo)
assets/logo_sigmacia.png       logo Sigmacia
assets/logo_traceox.png        logo TraceOX
vendor/jspdf-2.5.1.umd.min.js  biblioteca jsPDF (licença MIT)
vendor/pdfjs-3.11.174/         pdf.js, para ler etiquetas enviadas em PDF (licença Apache 2.0)
```

## Publicar no GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.

A página fica em `https://engenharia03ciatecnologia-svg.github.io/Pagina-web-etiquetas/`.
