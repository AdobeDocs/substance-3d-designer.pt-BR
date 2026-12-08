---
title: Versão 16.1
description: Consulte as notas de versão do Substance 3D Designer versão 16.1 para saber mais sobre novos recursos, aprimoramentos e correções de erros.
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# Versão 16.1

Esta versão 16.1 traz um design de gráfico totalmente novo para melhor legibilidade, uma exportação de MaterialX nativo para usar seus materiais em qualquer pipeline compatível e a importação de arquivos do Illustrator para reutilizar sua arte vetorial diretamente em seus gráficos. Ela também apresenta novas opções de redimensionamento para bitmaps.

*Data de lançamento: 8 de dezembro de 2026*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Banner da versão 16.1 do Substance 3D Designer" style="margin-top: 32px; margin-bottom: 32px">


## Novo design de gráfico

O gráfico está no coração de cada fluxo de trabalho do Designer e acaba de adquirir uma nova aparência.

Os nós, conectores e cores foram reprojetados para tornar os gráficos **mais fáceis de ler**, seja você um usuário experiente navegando em gráficos grandes ou apenas começando a usar o Designer. Materiais de construção nunca foram tão bons assim.

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Design de gráficos no Designer 16.0 e 16.1" />

### Um visual modernizado

* **Os nós** agora apresentam cantos arredondados, bordas mais finas e títulos mais nítidos.
* **Os** conectores foram redesenhados, incluindo conectores recolhidos, agrupados e &#39;adicionar entrada&#39;.
* **Os estados de seleção e hover** foram reformulados para que você sempre saiba com o que está interagindo.
* **Os nós desabilitados, encaixados e vazios** têm uma aparência dedicada para serem identificados rapidamente.
* Uma **paleta de cores atualizada** ajuda você a diferenciar tipos de nó rapidamente, e as cores do estado do item permanecem totalmente visíveis quando reduzidas.

O novo design se aplica a todos os tipos de gráficos: Substance, funções e FX-Map.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="Novo design para gráficos de Substance" /><br><i>gráfico de Substance</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="Novo design para gráficos de função" /><br><i>Gráfico de função</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="Novo design para gráficos FX-Map" /><br><i>Gráfico FX-Map</i>
        </td>
    </tr>
</table>

### Interações mais suaves

A pesquisa também foi reformulada: a [barra de pesquisa](../../interface/the-graph-view/node-finder/node-finder.md) agora está **sempre disponível** no canto superior direito do gráfico, e a pesquisa difusa retorna resultados mais relevantes.
Algumas melhorias na qualidade de vida também agilizam a edição diária de gráficos:

* Os nós adicionados com atalhos agora são criados **no local do cursor**.
* Os itens são realçados ao passar o mouse, e os nós em foco são exibidos sobre os nós sobrepostos.
* O enquadramento com a tecla `F` ignora as conexões selecionadas e focaliza os nós selecionados.
* Novos quadros podem ser criados com uma **cor aleatória**.
* Pressione `Alt` ao desenhar uma caixa de seleção para deixar quadros fora da seleção.
* A opção **Exibir nomes de conectores** agora está disponível em gráficos FX-Map.


## Exportação de MaterialX

O [MaterialX](https://materialx.org/) é um padrão aberto para representar material avançado e conteúdo de desenvolvimento visual, amplamente suportado em DCCs, mecanismos de jogos e renderizadores e portátil por USD.

Após o [suporte ao OpenPBR introduzido no Designer 16.0](../version-16-0/version-16-0.md#openpbr-support), agora você pode **exportar seus gráficos de Substance como materiais MaterialX**. Crie seu material uma vez no Designer e coloque-o em qualquer pipeline do MaterialX com apenas alguns cliques.

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="Materiais exportados do Designer como MaterialX e renderizados em outros aplicativos" />

### Exportação de um gráfico como MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>Clique com o botão direito do mouse em um gráfico de Substance no Explorer e selecione <b>Exportar como MaterialX</b> ou abra a nova guia <a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX</a> na janela “Exportar saídas”.</p>
            <p>O Designer gera um arquivo <code>.mtlx</code> junto com todas as texturas do gráfico:</p>
            <ul>
                <li>Escolha uma <b>pasta dedicada</b> para os mapas de textura.</li>
                <li>As saídas são <b>verificadas em relação ao modelo de material</b> do gráfico para que o material exportado seja válido.</li>
                <li><b>Deslocamento</b> é suportado.</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="Exportar como MaterialX no menu contextual do Explorer" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Para liberar espaço para a nova guia, as guias existentes da janela Exportar saídas foram renomeadas: **Do gráfico** agora é **Textura**, e **Lote** agora é **texturas em lote**.

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="Materiais exportados do Designer como MaterialX e renderizados em outros aplicativos" />
<i>Material de OpenPBR renderizado no Designer, exportado como um arquivo .matx e renderizado no Autodesk Maya com Arnold.</i>


## Importação de arquivos do Illustrator

Aprimore suas ilustrações vetoriais no Designer. Os arquivos do Adobe Illustrator (`.ai`) agora podem ser [usados como recursos de bitmap](../../resources/ai-artboard-resource/ai-artboard-resource.md), assim como os [documentos do Photoshop](../../resources/psd-resource/psd-resource.md).

Logotipos, decalques, etiquetas, padrões... Continue criando no Illustrator e reutilize sua ilustração como ponto de partida para variações de material infinitas.

### Vincular arquivos do Illustrator

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p><a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources">Vincular</a> um arquivo <code>.ai</code> por meio de <b>Vincular &gt; arquivo do Illustrator</b> no Explorer ou simplesmente arrastá-lo e soltá-lo no Explorer ou no gráfico.</p>
            <p>Se o arquivo contiver várias pranchetas, a caixa de diálogo <b>Selecionar imagens</b> permitirá escolher as que você precisa. Cada prancheta se torna um recurso próprio, aninhado em seu arquivo <code>.ai</code> no Explorer, da mesma maneira que as camadas de documentos do Photoshop agora são.</p>
            <p>A opção <b>Mostrar camadas em documentos do Photoshop</b> na seção 'Biblioteca' das <a href="../../interface/preferences-window/project-settings/project-settings.md"> configurações do Projeto</a> agora também se aplica a pranchetas do Illustrator.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="Pranchetas do Illustrator no Explorer" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="Caixa de diálogo Selecionar imagens listando as pranchetas de um arquivo do Illustrator" />

### Usar pranchetas em gráficos

As pranchetas são rasterizadas em nós de Bitmap, que são criados com a **resolução nativa** da prancheta e renderizam-na usando o **formato do nó**. Combinado com as novas [opções de redimensionamento de bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters), seu trabalho artístico é colocado exatamente da maneira desejada.

À medida que o arquivo `.ai` é vinculado, as alterações salvas no Illustrator são **recarregadas automaticamente** no Designer, para que você possa continuar iterando em sua ilustração sem ter que importá-la novamente. O mesmo se aplica a camadas de documentos do Photoshop.

>[!NOTE]
>
>A importação de arquivos do Illustrator está disponível somente no Windows e no macOS.


## Opções de redimensionamento de bitmap

Bitmaps raramente correspondem ao tamanho do gráfico. O nó [Bitmap](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md) agora oferece controle total sobre como um bitmap é ajustado em sua saída, de modo que logotipos, decalques e outras imagens não quadradas mantêm suas proporções.

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="Nó de bitmap: modo de redimensionamento de Ampliação" /><br><i>Esticar</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="Nó de bitmap: manter modo de redimensionamento da taxa de proporção" /><br><i>Manter a taxa de proporção</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="Nó do bitmap: sem modo de redimensionamento" /><br><i>Nenhum redimensionamento</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>Novos parâmetros estão disponíveis no nó Bitmap:</p>
            <ul>
                <li>O <b>modo de redimensionamento</b> controla como o bitmap é dimensionado dentro da saída: <i>Esticar</i> preenche totalmente a saída (comportamento anterior e padrão), <i>Manter a taxa de proporção</i> dimensiona o bitmap para caber, preservando suas proporções, e <i>Não redimensionar</i> mantém o bitmap em seu tamanho original.</li>
                <li><b>Alinhamento</b> posiciona o bitmap no <i>centro</i> ou no canto <i>superior esquerdo</i> da saída quando ele não o preenche.</li>
                <li><b>Cor de preenchimento</b> preenche o espaço vazio ao redor do bitmap.</li>
            </ul>
            <p>O parâmetro <b>Método de redimensionamento</b> ainda permite escolher entre a filtragem <i>Suave</i> e <i>Mais próximo</i>, e é desabilitado quando não ocorre nenhum redimensionamento.</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="Tecidos" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>Os nós de bitmap criados a partir de camadas do Photoshop e pranchetas do Illustrator agora usam a potência de duas resoluções que correspondem à resolução nativa da camada ou prancheta, como já é o caso para outros bitmaps.


## Outras alterações

### Edição de gráficos vetoriais

As [ferramentas de edição de vetor](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md) de recursos de SVG foram aprimoradas com geradores de forma e caminho aprimorados, novos comportamentos da caneta de construção, modificadores de forma e caminho refinados e suporte completo para bloquear a proporção de formas.

### Ícones de gráfico

Os ícones gráficos agora são gerados com nossos novos [renderizadores 3D](../../interface/3d-view/3d-renderers/3d-renderers.md) internos para visualizações mais precisas, e passar o ícone sobre as Propriedades mostra uma visualização maior.


## Notas de versão

### 16.1.0

*(Lançado Em 8 De dezembro De 2026)*

### Adicionado

* [Visualização 3D] Mantenha a cena sob o cursor do mouse ao deslocar a câmera
* [Visualização 3D] Carregar arquivos de cena com materiais de OpenPBR em vez de ASM
* [Visualização 3D] Renomear &#39;GPU Pathtracer&#39; como &#39;GPU path tracer&#39;
* [Bitmap] Adiciona opções de redimensionamento ao nó Bitmap (modo de redimensionamento, alinhamento, cor de preenchimento)
* [Bitmap] Atualizar descrições de parâmetros de nó de Bitmap
* [Engine] Atualização para a versão 9.7.0
* [Exportar] Exportar gráficos de Substance como MaterialX
* [Exportar] Ocultar a caixa de combinação do espaço de cores
* [Exportar] Renomear a guia “Lote” para “textura em lote”
* [Exportar] Renomear a guia “Do gráfico” para “Textura”
* [Gráfico] Modernizar a aparência e as interações dos gráficos
* [Graph] Atualizar aparência do gráfico de Substance
* [Gráfico] Atualizar a aparência do gráfico da função
* [Graph] Atualizar a aparência do gráfico FX-Map
* [Gráfico] Adicionar nós no local do cursor ao usar atalhos
* [Gráfico] Permitir o uso de uma cor aleatória (matiz) ao criar quadros
* [Gráfico] Exibir cor completa do estado do item quando o zoom estiver reduzido
* [Gráfico] Exibir nós em foco sobre os outros
* [Gráfico] Não inclua quadros nas caixas de seleção ao manter a tecla Alt pressionada
* [Gráfico] Realçar itens ao passar o mouse
* [Gráfico] Ignorar conexões selecionadas ao enquadrar objetos com a tecla “F”
* [Gráfico] Barra de pesquisa sempre visível no canto superior direito
* [Gráfico] Ativar a opção de informações do gráfico “Exibir nomes de conectores” para gráficos FX-Map
* [Importar] Importe arquivos .ai do Illustrator e rasterize pranchetas em nós Bitmap
* [Importar] Usar o formato de nó ao renderizar uma prancheta do Illustrator
* [Importar] Tornar os recursos de bitmap de vinculação consistentes na interface do usuário
* [Importar] Estender a configuração “Mostrar camadas em documentos do Photoshop” para pranchetas do Illustrator
* [Importar] Aprimorar o layout do Explorer para recursos pai/filho (camadas do Photoshop, pranchetas do Illustrator)
* [Importar] Recarregar automaticamente os recursos de camadas do Photoshop e da prancheta do Illustrator quando o arquivo de origem é alterado
* [Parâmetros] Permitir botões lado a lado para parâmetros enum
* [Player] Suporte aos recursos do Illustrator
* [Propriedades] Adicionar uma dica de ferramenta ao ícone do gráfico para uma visualização maior
* [Propriedades] Gerar ícones de gráfico com o novo renderizador de Visualização 3D
* [Propriedades] Renomeie o atributo de espaço da cor &#39;NormalXYZ&#39; para &#39;DirectX/OpenGL&#39;
* [Pesquisar] Tornar as ferramentas de pesquisa sempre visíveis no gráfico
* [SVG] Feedback do cursor para o cursor de transformação
* [SVG] Gerador de caminho aprimorado
* [SVG] Gerador de forma aprimorado
* [SVG] Suporte total para bloquear a taxa de proporção das formas
* [ThirdParty] Atualização para o Qt 6.8.9
* [Exportação USD] Use a origem do textura para nomear texturas exportadas em vez de um nome genérico

### Correções

* [Visualização 2D] A opção “Manter zoom” não foi restaurada corretamente
* [Visualização 2D] Falha ao alternar UDIMs para conjunto de bitmaps indisponível
* [Visualização 3D] Os valores 0 e 1 de “Refinar nível” produzem resultados idênticos
* [Visualização 3D] Falha ao fechar o Designer
* [Visualização 3D] As cenas exportadas de GLB/GLTF estão corrompidas
* [Visualização 3D] Os recursos criados a partir de “Criar recurso 3D da cena atual” não são colocados em &#39;&lt;pkg>/Resources&#39;
* [Visualização 3D] O visor é desenhado com lixo de memória durante a inicialização em um caso específico
* [Acessibilidade] Mensagem de status não anunciada automaticamente na caixa de diálogo Exportar saídas (somente Windows)
* [Acessibilidade] O botão de menu ao lado de “Padrão” não tem um rótulo na caixa de diálogo Exportar saídas (somente Windows)
* [Content] Extrusão na Altura: o parâmetro &#39;Normal format&#39; tem um tipo de editor incorreto
* [Falha] Falha na inicialização ao importar módulos internos Python (somente Windows)
* [Engine] Nó de Combinar: a máscara de HDR é fixa nos mecanismos de GPU com área de corte editada
* [Explorer] &#39;New &lt;resource>&#39; cria o recurso em &#39;Resources&#39; independentemente da pasta clicada
* [Exportar] A caixa de diálogo “Exportar saídas” exibe a mensagem “Falha no carregamento” quando aberta
* [Graph] Resultado incorreto no nó Bitmap com potência de dois recursos quando o método de redimensionamento é &#39;Nearest&#39;
* [Gráfico] Desfazer a renomeação pode acionar a caixa de diálogo de caminho de atualização na instância fantasma
* [I/O] Não há miniaturas para arquivos .webp e .surface na caixa de diálogo “Selecionar imagens”
* [Importar] As miniaturas não são centralizadas na caixa de diálogo “Selecionar imagens” (somente no macOS)
* [Library] Falha aleatória quando as miniaturas do gráfico são computadas
* [PSD] Arquivos com extensão .PSD (maiúsculas) não são importados como .psd
* [Recursos] Vincular um pacote como um recurso também vincula seu conteúdo
* [Pesquisar] Corrigir problemas de pesquisa difusa
* [SVG] A visualização do desenho de forma e caminho ignora as cores atuais de preenchimento e traçado
* [UI] A caixa de diálogo “Gerenciador de plug-ins” não tem barra de título e não pode ser movida (somente macOS)
* [UI] As teclas de curva travam ao editar no contexto
