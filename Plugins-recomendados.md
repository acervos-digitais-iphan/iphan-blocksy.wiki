## 🧰 Plugins Recomendados

O tema contém uma funcionalidade de gestão de plugins recomendados. Isto é feito com ajuda da [classe `TGM_Plugin_Activation`](http://tgmpluginactivation.com/), cuja cópia está está disponível em `/vendor/class-tgm-plugin-activation.php`. A configuração das recomendações está no arquivo `/inc/plugin-dependencies.php`. futuramente novos plugins podem ser listados ali, como forma de reforçar uma consistência das instalações do Iphan, mesmo que não seja uma restritiva.

A recomendação geral é que **só se instale aqueles plugins que serão de fato usados** e que se evite ao máximo instalar plugins que fazem ou ofereçam muitas coisas. Em especial refutamos neste tema a ideia de se instalar page builders como *Elementor* e *Brizy*, além de plugins que instalem pacotes muito carregados de blocos (como *Stakable*, *GetWid*, *Otto* e *Greenshift*). Para se garantir leveza e performance do site, além de evitar bugs, usamos o máximo de funcionalidades padrão do editor de páginas Gutenberg.

Para cada plugin recomendado, uma rotina exibirá um banner no painel administrativo checando se os plugins estão ativados e atualizados.

![Captura de tela do banner de plugins](assets/plugins_notice.png)

Não é obrigatório instalar nenhum deles, mas instalando e ativando todos, o banner deixará de aparecer. Você ver todos os recomendados na tela "Aparência" -> "Instalar Plugins" (está no menu Aparência por ser uma propriedade do tema):

![Captura de tela da página de plugins recomendados](assets/plugins_page.png)

A seguir listamos cada um deles e justificamos sua recomendação:

### Blocksy Companion

- Link: https://br.wordpress.org/plugins/blocksy-companion
- Documentação: https://creativethemes.com/blocksy/companion/

Este plugin estende as funcionalidades do tema Blocksy (e deste tema filho) adicionando opções extras importantes como a funcionalidade de cabeçalho fixo e a possibilidade de se exportar e importar customizações. Com ele ativo também haverão blocos Gutenberg dedicados do tema tal com a barra de busca avançada que possui auto-complete.

![Captura de tela do menu personalizar com a funcionalidade de importar customizações](assets/plugin_blocksy_companion.png)

### Tainacan

- Link: https://br.wordpress.org/plugins/tainacan
- Documentação: https://wiki.tainacan.org/

Plugins para trazer funcionalidades de gestão de acervo digital ao WordPress, introduzindo conceitos como coleções, itens, busca facetada, etc.

Embora não o tema irá funcionar sem o Tainacan, uma parte considerável de suas customizações foram feitas para estilizar elementos do Tainacan.

![Captura de tela da gestão de um item do plugin Tainacan](assets/plugin_tainacan.png)

### Integração do tema blocksy ao Tainacan

- Link: https://br.wordpress.org/plugins/tainacan-blocksy

Com este plugin ativado, o menu personalizar do tema passará a oferecer opções de customização específicas para os templates das coleções e taxonomias do Tainacan.

![Captura de tela do menu personalizar customizando a página de um item do Tainacan](assets/plugin_tainacan_suppor_blocksy.png)

### Visibilidade de Blocos

- Link: https://br.wordpress.org/plugins/block-visibility
- Documentação: https://blockvisibilitywp.com/knowledge-base/

O editor de páginas e posts (Gutenberg) é bem limitado em termos de exibir ou ocultar dinamicamente alguns blocos. Este plugin adiciona, para cada bloco, um painel de opções com diversos critérios para se ocultar o bloco. Dentr os mais relevantes estão:

 - Baseando-se no perfil do usuário (para se criar conteúdo específico para alguns perfis)
 - Baseando-se no tamanho da tela (para se montar versões diferentes de blocos de forma responsiva)
 - Baseando-se na data atual

![Captura de tela das configurações de visibilidade em um bloco](assets/plugin_block_visibility.png)

### Links em grupos

- https://github.com/ndiego/enable-linked-groups/archive/main.zip

Permite que links sejam habilitados em blocos de grupo do editor Gutenberg. Por padrão links só estão disponíveis em blocos de texto como Parágrafo e Botões. Porém para se montar cartões clicáveis, este plugin é necessário.

![Captura de tela de um link sendo configurado em um bloco de grupo](assets/plugin_block_link.png)

### Bloco de Ícone

- Link: https://br.wordpress.org/plugins/icon-block

Permite a inserção de um bloco de ícone no editor Gutenberg. Este bloco funciona de maneira similar ao bloco de imagens porém te mostra uma galeria de ícones SVG que podem ser escalados e coloridos de forma simples. 

Este tema possui consideráveis customizações para este bloco, visto que registra Ícones da biblioteca Phosphor nesta galeria (`/inc/class-phosphor-icons.php` e `/assets/js/register-custom-icons.js`), além de 9 símbolos da identidade visual do Iphan como ícones também.

![Captura de tela do plugin de ícones](assets/plugin_icon_block.png)

### Bloco de Carrossel

- Link: https://br.wordpress.org/plugins/carousel-block

Carrosséis e banners animados são um elemento comumente usado em sites modernos e não há um padrão no editor de blocos. Por isso elegemos este bloco para criação deste tipo de elemento visual em página. As setas de navegação dele já estão estilizadas de acordo com a identidade visual do tema.

![Captura de tela do bloco de carrossel em ação](assets/plugin_carrousel_block.png)

### Animações de Blocos

- Link: https://br.wordpress.org/plugins/blocks-animation

Um plugin simples para se adicionar algumas animações individualmente em blocos quando estes aparecem em tela. 

![Captura de tela do bloco de animações](assets/plugin_block_animation.png)