---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# A FAZER


## Geral

### Ferramentas

* [ ] Modelos para páginas de diretório + script para atualizar páginas com base na hierarquia atual
* [ ] Atualizar páginas de nó existentes para um modelo fornecido

### Adições

* [ Legenda do gráfico ]
* [ ] Links de tutorial (loop While, ...)
* [ ] Atalhos: adicionar atalhos de touchpad ao macOS
* [ ] Pontos de entrada para a documentação da API Python no AdobeDocs
* [ ] Exemplos na página “Pop-up de documentação”
* [ ] Problemas técnicos > O aplicativo não é iniciado: instalar manualmente o VC Redist no Windows
* [ Glossário ]:
  * [ ] HDR
  * [ ] Metais/Metálicos
  * [ ] HDR
  * [ ] Specular
  * [ Mapa de altura do ]
  * [ Opacidade do ]
  * [ ] Frustum
  * [ ] Espaço tangente
  * [ ] Semente/Semente aleatória
  * [ FX-Map do ]
  * [ processador de pixels ]
  * [ Predefinição de ]
  * [ Rasterização de ]
* [ ] Atualize AGENTS.md e habilidades para gerenciar:
  * [ ] Imagens: centralizando, aplicando zoom
  * [ ] Tabelas: layout automático/fixo, alinhamento de texto
* [ ] DESIGNER-12465: o parâmetro `Refine level` é inerte quando o mapa de altura está ausente ou simples
* [ ] DESIGNER-12652: Direcionar usuários para o guia de solução de problemas de desempenho para o renderizador OpenGL
* [ ] DESIGNER-11866: Funções de mapeamento de tom
* [ ] DESIGNER-10655: Adicionar exemplos + referências a projetos de amostra para Processador de pixels e FX-Maps

### Alterações

* [ ] Reestruturar [Trabalhando com splines](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md) para priorizar splines
* [ ] Atualize a página `values-in-compositing-graphs` para considerar novos nós de valor constante (e remova a menção do contorno amarelo)
* [X] atualiza os visuais dos conectores do nó em [inheritance-in-substance-compositing-graphs.md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ] Decida se deseja repetir o gif do fixar de navegação nas páginas [navigation-fixar.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md) e [the-graph-view.md](help/interface/the-graph-view/the-graph-view.md) ou exibi-lo em apenas uma delas.
  * [ ] Depois que isso for feito, remova o [gif antigo](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif) da página do Fixar.
* [ ] Atualize a página [3d-scene-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md) (gifs antigos, cenas chamadas de malhas, informações obsoletas sobre o estado UDIM da cena)
* [ ] Atualize a página [working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md) na seção &#39;Entrada &#39;P&#39;, onde o GIF foi alterado e a descrição precisa ser atualizada adequadamente
* [ ] Nas páginas de referência do nó, atualize os visuais do painel (não os nós); eles não são obsoletos mecanicamente, mas parecem muito desatualizados (especialmente Gradiente e Níveis, por exemplo)

### Correções

* [ ] Corrigir o tamanho dos ícones em [overview.md](help/getting-started/overview/overview.md)
* [ ] Corrigir imagem danificada na página `BnW spots 2`
* [ ] Corrigir link para a primeira imagem de exemplo nas páginas do nó (por exemplo, novos ruídos)
* [X] Confirme se a coluna vazia deve estar no final de [manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)

### Investigar

* [ ] Componente Antes/Depois


## Versão 16.1

### Reformulação do gráfico

* [X] Composição de gráficos
  * [X] nós atômicos
  * [ ] páginas relacionadas
* [ ] Gráficos de função:
  * [ ] nós atômicos
  * [ ] Cores de categoria
* [ FX-Maps ]
* Visuais de exibição de gráfico [X]
* [X] itens de gráfico
* [X] Localizador de nós

### Hub de aprendizado (`learning` ramificação)

- [X] Entenda o que bloqueia o download de arquivos SBS (Perguntado [aqui](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379))
- [X] Entenda como podemos testar páginas em tempo real sem sermos públicos ou incluídos em ToC:
  - Página: adicionar `hold: true` ao assunto principal
  - ToC: adicionar marca `{hide-from-toc}` em itens ToC
- [X] Explorar as opções de filtragem para a lista de amostras: microsite? ([Exemplo](https://experienceleague.adobe.com/pt-br/tools/campaign-error-codes))
  - Avalie se há uma biblioteca no aplicativo
- [ ] Automatizar criação de item de amostra
  - [ ] Assimilar metadados de arquivo (JSON, YAML, ...) —> Usar informações de SBS (use atributos de gráfico + metadados, se presentes)
  - [ ] Popular versão mín. da versão SBS
    - [ ] Configuração e referência de consulta para a versão do SBS por versão do Designer
  - [X] Miniatura embutida (clique para ampliar)
  - Marcador [X] `Beginner-friendly`
- [ ] Fornecer aos autores da amostra a ferramenta de validação de SBS
- [X] Mencione arquivos SBS baixáveis de ativos 3D (com assinatura ativa)

#### Adições

* Página de aterrissagem do [X]

Microsite para glossário?

### Importar `.ai` arquivos

* Página de recursos [X] Adicionar `.ai`
* Página de recursos [X] Adicionar `.psd`
* Página [X] Atualizar `bitmap-resource`
* Página [X] Atualizar `vector-graphics`
* Página [X] Atualizar `resources`

### Exportação de MaterialX

* [X] Adicionar página `export-materialx`
* Página [X] Atualizar `exporting-bitmaps`
* Página [X] Atualizar `glossary`
* [X] Detalhe a manipulação de espaços de cores

### Outros

* [X] Atualize a página do nó atômico `bitmap` para incluir novos parâmetros
* [X] Atualize a página `frame` com o novo modificador para ignorar quadros na seleção de letreiro
* [X] Adicionar links a um novo conteúdo na página `version-16-1`
* [X] Nova opção em Preferências para cor de quadro aleatória
* [ ] Atualizar visuais de página `vector-editing-tools` com novas visualizações de interação
* [X] Renomeie &#39;GPU Pathtracer&#39; para &#39;GPU path tracer&#39;
