# Etiquetas ICV · Sigmacia

Gerador de etiquetas de número de série do **Indicador de Peso ICV** (Sigmacia / TraceOX).

Funciona direto no navegador: informe o ano de fabricação, a série inicial e a quantidade, escolha a folha e o tamanho da etiqueta e clique em **Gerar PDF**. Os números saem em sequência e cada etiqueta mantém a borda rosa de corte, com espaço entre elas para o recorte.

## Como usar

1. Abra a página (GitHub Pages) ou o arquivo `index.html`.
2. Escolha a **Marca**. A série inicial já vem preenchida com o número seguinte ao último lote impresso dessa marca.
3. Confira o ano e a quantidade.
4. Escolha a **Folha**: **Plotter · 1000 × 1000 mm** (padrão), **Plotter · 1000 × 500 mm** (meia folha, para lotes menores), A4, Carta, Ofício, A5, A3, personalizada ou 1 etiqueta por página. As etiquetas saem em ordem, lado a lado, a partir do canto superior esquerdo.
5. Confira as medidas da etiqueta (vêm com a medida real da marca).
6. Clique em **Gerar PDF** e envie para a plotter em **tamanho real (100%)**.

O PDF é gerado no próprio navegador. Nenhum dado é enviado para servidor.

## Corte na plotter

Com **Linha de corte para a plotter** marcada (padrão), o PDF leva, além da arte, o contorno de cada etiqueta numa **cor especial (spot) chamada `CutContour`**, com linha fina de 0,25 pt e sobreimpressão. É o padrão usado pelos programas de impressão e corte (Roland VersaWorks, Summa, Mimaki e outros): o programa reconhece essa cor como linha de corte, não imprime a linha e adiciona sozinho as marcas de registro.

- Se o programa da plotter usar outro nome para a cor de corte, troque em **Mais opções → Nome da cor de corte**.
- O contorno segue a forma de cada marca: recuo da borda e raio dos cantos (TraceOX: 0,5 mm e 5,4 mm, sobre a borda rosa; Amós: 0 mm e 5,2 mm). Para marcas novas o site calcula sozinho, e dá para ajustar no editor do modelo (a linha rosa tracejada na prévia mostra o corte).

## Histórico de impressões

Cada PDF gerado é registrado (marca, ano, série inicial e final, quantidade, folha e data) no navegador do computador que gera as etiquetas (IndexedDB, com pedido de armazenamento persistente).

- Ao escolher uma marca, a numeração continua do número seguinte ao maior já impresso dessa marca.
- Se o intervalo escolhido repetir números já impressos, o site avisa.
- Um lote registrado por engano pode ser excluído (com opção de desfazer); a numeração volta junto.
- **Exportar planilha (CSV)** abre no Excel/Google Planilhas.
- **Fazer backup** salva um arquivo `.json` com o histórico e os modelos locais; **Restaurar backup** traz de volta (por exemplo, depois de formatar o computador ou trocar de navegador). Faça backup de tempos em tempos.

O histórico fica no navegador: limpar os dados do navegador apaga o histórico. Use sempre o mesmo computador e o mesmo navegador para gerar as etiquetas.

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

**Configurações salvas:** depois de escolher marca, medida da etiqueta, folha, margem, espaço e opções, clique em **Salvar configuração atual** e dê um nome (ex.: "Amós · plotter meia folha · 120%"). Da próxima vez, escolha em **Configuração salva** e clique em Gerar PDF: tudo é preenchido e a numeração continua de onde parou. Dá para atualizar ou excluir uma configuração. Elas ficam salvas no navegador.

Se a medida real de uma marca estiver errada, use **Corrigir medida real** (ou Editar na aba Modelos). Em modelos disponíveis para todos, o ajuste fica salvo só no navegador até ser levado para o repositório; **Restaurar original** desfaz.

Modelos criados na página ficam salvos **só no navegador** de quem criou.

### Liberar uma marca para todos

1. Na aba Modelos, clique em **Exportar** no modelo. Sai um arquivo `.json`.
2. Salve a imagem da etiqueta em `assets/` e acrescente um item em `modelos/modelos.json` com `nome`, `src` (caminho da imagem), `wmm`, `hmm`, `campos`, `cor` e `limpar` (veja os exemplos TraceOX e Amós). Também dá para colar o `src` em data URL direto do `.json` exportado.
3. Faça commit. Depois que o GitHub Pages atualizar, a marca aparece para todo mundo.

### Numeração de cada modelo

Ao cadastrar uma marca, escolha o que vai impresso na etiqueta:

- **Ano + nº de série**: preenche as duas caixas (padrão).
- **Só nº de série**: preenche só a caixa do número; não pede o ano.
- **Sem numeração**: a etiqueta sai como está, várias cópias iguais; na hora de gerar só se escolhe a quantidade. No histórico aparece como "sem numeração".

O site detecta sozinho quantas caixas brancas a etiqueta tem e já sugere a opção.

### Leitura direta do PDF

Quando a etiqueta vem em PDF, o site lê o conteúdo do arquivo, não só a imagem:

- **Números de exemplo**: se o PDF já traz um ano (ex.: 2025) e um nº de série (ex.: 100 ou 0001) escritos, o site identifica cada um, guarda posição, tamanho da fonte, família (Arial/Helvetica, Times ou Courier), negrito e cor, apaga o exemplo e imprime os números novos do mesmo jeito. Zeros à esquerda do exemplo (0001) viram o padrão da marca.
- **Rótulos**: sem números de exemplo, usa textos como "Data Fabricação" e "Nº Série" para saber qual caixa é o ano e qual é a série.
- **Página do tamanho da etiqueta**: se o PDF tem só a etiqueta (página pequena e cheia), a página inteira vira a etiqueta, com a medida exata do arquivo.

Etiquetas com textos convertidos em curvas (sem texto no PDF) continuam sendo lidas pela imagem.

### Marca nova a partir de um PDF só

Em Modelos → Marcas → **Criar marca a partir de um PDF**: dê o nome da marca e envie o PDF de etiquetas dela (uma ou várias, em páginas ou numa folha com linha rosa). O site:

1. cadastra a marca com a logo, os dados da empresa e as cores; se a primeira peça não tiver numeração (ex.: plaquinha só com a logo), a logo e os dados vêm da etiqueta numerada, que é onde eles estão;
2. passa por cada página e peça. Numa folha de produção (várias etiquetas já numeradas, como as que vão para a plotter) lê **uma peça de cada arte**: o número muda, o desenho não; artes diferentes do mesmo tamanho viram tipos diferentes. Páginas só de faca são usadas junto com a arte do mesmo tamanho. Salva como **arte própria** da marca a etiqueta cujo desenho parece com um tipo existente; só o tamanho batendo não basta (desenho diferente vira tipo novo, com o nome que o operador quiser);
3. em tipo novo, acha sozinho a logo (mesmo branca em cima de foto/madeira, larga, ou encostada em texto e caixas — e estica até pegar pontas de fita), os dados da empresa e quais textos são título/rótulo (esses ficam guardados e não são apagados na troca de marca). Plaquinha sem números e sem logo separável vira área de marca inteira, como a Plaquinha de resina, e serve para todas as marcas. O nome sai automático ("Etiqueta Kraieski", "Plaquinha Kraieski") e pode ser trocado no relatório;
4. na troca de marca, apaga só as linhas antigas da empresa continuando o fundo (liso, carbono ou madeira), ajusta as linhas novas para a maior letra possível (junta ou quebra linhas conforme o espaço) e põe a logo sem passar por cima de caixas e títulos;
5. usa a posição da logo e do cabeçalho do tipo reconhecido para recortar a logo e os dados da marca (se as letras estiverem em curva, o cabeçalho é copiado como imagem);
6. mostra um relatório com as medidas e uma miniatura de cada tipo já na marca nova.

No fim, a marca já fica escolhida em Gerar etiquetas e todos os tipos aparecem para ela.

### Arte própria de cada marca

Quando a marca já tem a arte pronta de um tipo (ex.: o policarbonato da Amós), cadastre o PDF em **Novo modelo**. O site reconhece:

- **o tipo**: compara tamanho, linha de corte e numeração com os tipos cadastrados (ex.: Policarbonato ICV Lite);
- **a marca**: pela logo (comparando com as logos cadastradas) ou pelo nome/site/CNPJ escrito;
- **se é só o mesmo arquivo de novo**: arte igual à do tipo não vira variante.

A arte fica salva como "arte da Amós para o Policarbonato ICV Lite". Na hora de gerar, marca + tipo usa a arte própria quando existe ("Arte própria da Amós para este tipo"); se não existe, o site adapta o tipo com a logo, os dados e as cores da marca.

Marca que ainda não está cadastrada: no editor, o link **"Cadastrar a marca com a logo, os dados e as cores desta etiqueta"** já preenche a marca a partir da própria arte.

### Mesmo modelo, outra marca

Primeiro escolha a **Marca** (entre as cadastradas) e depois o **Tipo de etiqueta** (Adesivo ICV, Adesivo ICV carbono, Resinada ICV, Plaquinha de resina…). Todo tipo sai na marca escolhida. O site troca a logo e o cabeçalho (razão social, CNPJ, endereço, telefone) pelos da marca escolhida e **recolore o modelo**: a cor principal do modelo (ex.: o azul da Sigmacia nos títulos, números e caixas) vira a cor principal da marca, e a segunda cor vira a cor de destaque. Dá para desligar em "Trocar também as cores do modelo".

- **Marcas** ficam na aba Modelos: nome, cor principal e de destaque (tiradas da logo sozinhas), logo (PDF, PNG, JPG ou SVG; as margens e o fundo da logo são tirados sozinhos), cor de fundo e as linhas do cabeçalho. As fixas estão em `marcas/marcas.json`.
- **Áreas** são marcadas no editor do modelo (caixas laranjas "LOGO DA MARCA" e "CABEÇALHO DA MARCA"), com a marca original do modelo.
- A numeração e o histórico ficam separados por modelo + marca (ex.: "Resinada ICV · Amós").

### Linha de corte do próprio PDF

Etiquetas que não são retangulares (policarbonato com recortes, furos de botões e janela do visor) ou que já vêm com a linha de corte desenhada:

- **PDF com página só de corte** (ex.: página 1 = arte, página 2 = faca): o site acha a página de corte sozinho, encaixa o recorte no contorno de fora e copia todos os furos.
- **Linha rosa na própria arte** (ex.: folha de resinadas já montada): escolha "Linha rosa de corte desenhada nesta página", clique em "Ver folha inteira" e clique na peça que quer usar. A linha rosa é apagada da arte para não sair impressa.

No PDF gerado, a faca vai em vetor na cor de corte (CutContour), igual ao desenho original.

Tipos fixos: Adesivo ICV, Adesivo ICV carbono, Resinada ICV (com ano e nº de série) e Plaquinha de resina (sem número). O policarbonato saiu do site.

### Arquivos aceitos

PDF (inclusive com várias páginas, girado ou com cotas), PNG, JPG, WEBP e SVG. Use **Girar 90°** se o desenho vier deitado. PDF com senha, PDF corrompido, página em branco e foto HEIC são recusados com uma mensagem explicando o que fazer.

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
vendor/pdf-lib-1.17.1.min.js    pdf-lib, para gravar a linha de corte (licença MIT)
vendor/pdfjs-3.11.174/         pdf.js, para ler etiquetas enviadas em PDF (licença Apache 2.0)
```

## Publicar no GitHub Pages

Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.

A página fica em `https://engenharia03ciatecnologia-svg.github.io/Pagina-web-etiquetas/`.
