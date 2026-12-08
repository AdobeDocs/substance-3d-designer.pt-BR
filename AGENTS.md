---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

Esse arquivo é a fonte compartilhada de orientação do repositório para agentes do AI e assistentes de código.

## Documentação do Substance 3D Designer

Este repositório contém a documentação do Substance 3D Designer, escrita em Markdown e publicada no [Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en). Não há etapa de compilação do aplicativo. Pequenos utilitários de autoria Python e seus testes de unidade estão incluídos junto com o conteúdo.

## Estrutura do repositório

* `help/` — páginas de documentação, inclusões reutilizáveis e mídia.
* `help/guide/TOC.md` — o sumário. As entradas de página usam links relativos à raiz do repositório (`/help/...`); as entradas de agrupamento podem ser rótulos simples com âncoras de seção. `TOC.md` também transporta metadados de árvore de páginas (`user-guide-title`, `breadcrumb-title`, `nudge`).
* `help/assets/` — ativos compartilhados, incluindo ícones e modelos, além de imagens legadas. Coloque uma nova mídia específica da página na pasta `.resources` da página de uso, não aqui; preserve ativos compartilhados e suas referências.
* `help/learning-tutorials/essentials/glossary/glossary.md` — o glossário, organizado em ordem alfabética com âncoras de título de letra, como `#a` e `#m`.
* `help/_includes/snippets.md` — snippets reutilizáveis, incluindo exemplos de linhas de catálogo referenciadas com `{{sample-<slug>}}`.
* `metadata.md` — assunto principal no nível do repositório (nuvem/solução/IDs de produto, `git-repo` etc.) herdado por cada `TOC.md`. Edite isso apenas para alterações de metadados em todo o repositório; os metadados específicos da página pertencem ao próprio tema principal da página.
* `redirects.csv`, `linkcheckexclude.json`, `markdownlint_custom.json`, `pipeline.opts` — configuração de publicação de pipeline (redirecionamentos, exceções de verificação de link, substituições de regra de link, opções de pipeline).
* `.agents/skills/` — habilidades de criação de repositório local para páginas de Markdown de Experience League e referência de nó.
* `scripts/generate-sample.py` — Utilitário Python que adiciona ou substitui um trecho de amostra, insere sua referência de catálogo e copia seu download e ilustração na pasta de recursos do catálogo.
* `tests/test_generate_sample.py` — testes de unidade para o gerador de amostra.
* `fix-image-names.py` — utilitário único que renomeia `help/assets` imagens com sufixos entre parênteses (por exemplo, `foo(1).png` → `foo_1.png`) e regrava cada referência de Markdown para corresponder. Não faz parte de nenhum fluxo de trabalho regular; execute manualmente somente quando esses nomes de arquivo reaparecerem.

## Convenção de pasta/sumário

Siga o layout de pasta da seção existente em vez de derivar caminhos de rótulos de sumário. Alguns diretórios existentes usam nomes abreviados ou históricos, e algumas páginas ficam diretamente dentro de uma pasta de seções.

* As novas páginas autônomas normalmente usam `<page-name>/<page-name>.md`, com nomes de caixa alta/baixa do kebab.
* As páginas de referência de nó usam a convenção de pasta por nó mais restrita descrita abaixo.
* Mídias específicas de página (imagens, GIF, vídeos) estão ao lado do arquivo Markdown no `<md-file-name>.resources/`.

Ao adicionar ou mover uma página navegável, atualize `help/guide/TOC.md` e os links internos afetados juntos. Inclusões reutilizáveis não são páginas de navegação. Marque `redirects.csv` ao alterar o caminho de uma página publicada existente.

## Páginas de referência do nó

As árvores de biblioteca de nós (por exemplo, `help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`) são um tipo de página distinto com seu próprio layout consistente: uma tabela de HTML de ícone/descrição, seguida pelas tabelas `## Inputs` / `## Outputs` / `## Parameters` ancoradas (`#inputs`/`#outputs`/`#parameters`) e uma galeria `## Examples`. Eles usam o front matter **mínimo** (somente `title` + `description`), não o bloco de página de conteúdo regular abaixo — modelado em `.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`. A mídia incorporada (ícone, exemplo, imagens/GIF) está em uma pasta irmã `<node-name>.resources/` ao lado da página, mencionada relativamente. Use a habilidade `generate-node-documentation` (se houver) para o modelo de criação completo.

## Assunto frontal da página

Preserve a frente das páginas existentes, a menos que a tarefa exija uma alteração de metadados. Páginas mais novas podem usar somente `title` e `description`; muitas páginas de conteúdo regular retêm este bloco herdado:

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

Mantenha o `description` preciso e conciso. Ele é usado para fragmentos de SEO/pesquisa.

## Regras de criação de conteúdo

* O inglês é a fonte da verdade; todas as outras línguas são traduzidas a partir dele.
* Todos os links para outras páginas de documentação devem ser links **relativos**; todos os links para recursos externos devem ser links **absolutos**.
* O conteúdo é escrito em Markdown com a variante GitHub com extensões personalizadas de Experience League/pegadinhas, documentado [aqui](https://experienceleague.adobe.com/pt-br/docs/contributor/contributor-guide/writing-essentials/markdown). Ler `.agents/skills/write-experience-league-markdown/SKILL.md` antes de editar páginas em `help/`; também ler `.agents/skills/generate-node-documentation/SKILL.md` para alterações de referência de nó.
* Cada alteração enviada passa por verificações de linha automatizadas e validação de link no IC (veja abaixo) — verifique `markdownlint_custom.json` e `linkcheckexclude.json` antes de assumir que uma regra se aplica ou que um link precisa de correção.

## Validação/CI

* `.github/workflows/validate-articles.yml` é executado em PRs direcionadas a `main`, envios por push para `main`, expedição manual e comentários de PR contendo `retest`, chamando o fluxo de trabalho reutilizável compartilhado `Adobe-Enterprise-Docs/workflows` para lint Markdown e validar links. Não há um script equivalente local para a validação de publicação neste repositório — o IC é a fonte confiável para essas verificações.
* Para alterações no gerador de amostra, execute `python3 -m unittest discover -s tests -p 'test_generate_sample.py'` a partir da raiz do repositório. O gerador e seus testes requerem PyYAML (`import yaml`); não há manifesto de dependência. Esses testes são separados do fluxo de trabalho de validação do artigo.
* `.github/workflows/mirror.yml` espelha `main` para o repositório público no push; é infraestrutura, não algo que as alterações de conteúdo precisam tocar.
* O `markdownlint_custom.json` estende o conjunto de regras `markdownlint.json` compartilhado e desabilita várias regras (MD005, MD007, MD018, MD032, MD033, MD034, MD037, MD040) que entram em conflito com as extensões de Markdown personalizadas do Experience League (por exemplo, HTML embutido, ênfase não padrão). Não “corrija” o conteúdo para atender a essas regras desativadas.
* `linkcheckexclude.json` lista branca de padrões de links (atualmente `example.com`/`example-end.com`) que o verificador de links deve ignorar.

## Convenções de trabalho

* Esta é uma documentação pesada de notas de versão — as notas de versão ficam em tempo real em `help/release-notes/`, uma pasta por versão (por exemplo, `version-16-0`), mais as páginas de agregação `all-changes` e `old-versions`. Siga a pasta da versão existente como um modelo ao adicionar uma nova versão.
* Para adicionar uma amostra com o utilitário, execute `python3 scripts/generate-sample.py <sample.yml>`. O YAML requer campos de cadeia de caracteres não vazios `Title`, `File` (`.sbs` ou `.zip`), `Description`, `Illustration` (`.png`, `.jpg` ou `.jpeg`) e `Minimum version` (`<int>.<int>.<int>`). Os caminhos de ativos são resolvidos em relação ao arquivo YAML. O utilitário avisa antes de substituir amostras ou ativos existentes.
* Mantenha definições de amostra em `help/_includes/snippets.md`, referências em `help/learning-tutorials/all-samples/all-samples.md` e ativos em seu diretório `all-samples.resources/` sincronizados. Preservar o marcador de inserção `<!-- sample-item -->`.
