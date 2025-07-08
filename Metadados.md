## 🏷️ Customizações dos Metadados

Este tema trás opções dedicadas de layout para cada metadado. Embora [a maiora das configurações de uma página de item](Página-do-item-Tainacan) vai ser feita através do menu "Aparência" -> "Personalizar" -> "Item de -nome da coleção-", os metadados ganharam opções que podem ser configuradas individualmente. Por isso estes ajustes foram deixados para dentro do formulário de configuração dos próprios metadados. 

Assim, acessando o plugin Tainacan -> escolha a coleção -> vá para a página de metadados da coleção -> escolha um metadado e clique no ícone de editar. 

![Captura de tela do modal de edição de um metadado](assets/metadatum_options.png)

As opções extras estão na caixa "Opções do tema "Iphan Blocksy". Aqui temos duas opções.

A primeira opção permite que o usuário esconda ou não o rótulo do metadado. Se o rótulo for escondido, o ícone selecionado adiante também não irá aparecer.

A segunda opção diz respeito à exibição de um ícone logo acima do rótulo do metadado. Este ícone virá da [biblioteca de ícones Phosphor](https://phosphoricons.com/). Logo abaixo do campo, há um link que leva para esta biblioteca e mostra quais os possíveis ícones de se selecionar. Porém, é possível também digitar no campo onde está o ícone o nome do mesmo e ver algumas opções válidas, assim como uma prévia do ícone selecionado. Lembre-se que os nomes estão em inglês.

### Opções específicas dos metadados de Taxonomia e Relacionamento

Os metadados do tipo Relacionamento e Taxonomia tem uma opção extra. Isto que porque seus valores por padrão são exibidos como links, mas o tema permite que ao invés destes links, botões ou tags apareçam na interface, chamando mais atenção.

![Opção extra onde pode ser configurado o estilo do link](assets/metadatum_link_style.png)

O código relacionado à criação destas funcionalidades está em `/inc/class-metadatum-hooks.php` e as configurações são usadas na definição do template que está sendo construído em `/tainacan/iphan-tainacan-single.php`.

![Estilo de tags](assets/style_tags.png)

### Estilo de "cartões" de itens relacionados

Os metadados de relacionamento podem ainda ter uma aparência de cartões. Isto acontece quando a opção "Metadados do item relacionado exibidos" está com algum metadado marcado.

![Opções de metadados do item relacionado exibidos](assets/relationship_options.png)

Se não houver nenhum destes metadados extras marcados, o metadado será apenas um link, provavelmente com o título do item, o que fará com que possa ter o estilo dos botões ou tags descritos anteriormente. Porém, se mais de um deles estiver marcado, a caixa que envolve o metadado passará a ter um formato de cartão. Este cartão foi estilizado para o tema Iphan Blocksy e uma particularidade sua é que os rótulos dos metadaos internos não é exibido.

![Cartões de relacionamento](assets/relationship_cards.png)

