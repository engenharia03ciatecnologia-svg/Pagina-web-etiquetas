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

Cada marca tem a sua etiqueta, com tamanho e layout próprios. Na aba **Modelos das marcas** → **Novo modelo**:

**Etiqueta pronta (recomendado)**
1. Envie o PDF da etiqueta. Pode ser a folha inteira com as linhas de cota: o site acha a etiqueta, recorta e mede o tamanho real em mm (confira e corrija se precisar).
2. Ajuste o recorte se necessário e clique em **Usar este recorte**. Restos das linhas de cota nas bordas são apagados.
3. O site procura as caixas de ano e número. Se não achar, arraste as caixas **ANO** e **Nº SÉRIE** até o lugar certo (o canto de baixo à direita muda o tamanho).
4. Confira a cor e o tamanho do texto e clique em **Salvar modelo**.

Também aceita PNG/JPG; nesse caso informe a largura real em mm.

**Montar pela logo**: monta a etiqueta no padrão ICV (71 × 43 mm) com a logo da marca.

Na tela de geração, ao escolher a marca, largura e altura já vêm com a medida real da etiqueta e podem ser ajustadas ali mesmo (com ou sem manter a proporção, e atalhos de 70% a 140%). Se a proporção ficar diferente da etiqueta real, o site avisa que ela vai sair esticada.

Se a medida real de uma marca estiver errada, use **Corrigir medida real** (ou Editar na aba Modelos). Em modelos disponíveis para todos, o ajuste fica salvo só no navegador até ser levado para o repositório; **Restaurar original** desfaz.

Modelos criados na página ficam salvos **só no navegador** de quem criou.

### Liberar uma marca para todos

1. Na aba Modelos, clique em **Exportar** no modelo. Sai um arquivo `.json`.
2. Salve a imagem da etiqueta em `assets/` e acrescente um item em `modelos/modelos.json` com `nome`, `src` (caminho da imagem), `wmm`, `hmm`, `campos`, `cor` e `limpar` (veja os exemplos TraceOX e Amós). Também dá para colar o `src` em data URL direto do `.json` exportado.
3. Faça commit. Depois que o GitHub Pages atualizar, a marca aparece para todo mundo.

## Estrutura

```
index.html                     página completa (HTML, CSS e JS)
modelos/modelos.json           marcas disponíveis para todos (TraceOX, Amós)
assets/modelo.png              etiqueta TraceOX sem ano e número (600 dpi)
assets/modelo_amos.jpg         etiqueta Amós (77 × 37 mm)
assets/base_sem_logo.png       etiqueta padrão ICV sem logo (base dos modelos por logo)
assets/logo_sigmacia.png       logo Sigmacia
assets/logo_traceox.png        logo TraceOX
vendor/jspdf-2.5.1.umd.min.js  biblioteca jsPDF (licença MIT)
vendor/pdfjs-3.11.174/         pdf.js, para ler etiquetas enviadas em PDF (licença Apache 2.0)
```

## Publicar no GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.

A página fica em `https://engenharia03ciatecnologia-svg.github.io/Pagina-web-etiquetas/`.
