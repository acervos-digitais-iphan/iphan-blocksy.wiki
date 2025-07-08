## 📂 Customizações das Seções de Metadado

Este tema trás opções dedicadas de layout para cada seção de metadado. Embora [a maiora das configurações de uma página de item](Página-do-item-Tainacan) vai ser feita através do menu "Aparência" -> "Personalizar" -> "Item de -nome da coleção-", as seções de metadado ganharam opções que podem ser configuradas individualmente. Por isso estes ajustes foram deixados para dentro do formulário de configuração das próprias seções. 

Assim, acessando o plugin Tainacan -> escolha a coleção -> vá para a página de metadados da coleção -> escolha uma seção e clique no ícone de editar. 

![Captura de tela do modal de edição de uma seção de metadado](assets/metadata_sections.png)

As opções extras estão na caixa "Opções do tema "Iphan Blocksy". Aqui temos três opções.

A primeira, "Área do modelo de página" diz em qual área do design ficará a seção de metadados. Por padrão, a seção de metadados fica no miolo da página, logo após a "galeria de mídias" e antes do "Itens Relacionados a este".  Porém, é possível que os elementos desta seção estejam dispostos ou em uma barra lateral, ou em um conjunto de caixas recolhíveis (colapses), ou em uma área inferior com abas.

A segunda opção diz respeito à exibição de um ícone logo ao lado do rótulo da seção. Este ícone virá da [biblioteca de ícones Phosphor](https://phosphoricons.com/). Logo abaixo do campo, há um link que leva para esta biblioteca e mostra quais os possíveis ícones de se selecionar. Porém, é possível também digitar no campo onde está o ícone o nome do mesmo e ver algumas opções válidas, assim como uma prévia do ícone selecionado. Lembre-se que os nomes estão em inglês.

Por fim, a terceira opção permite que o usuário esconda ou não o rótulo da seção. Se o rótulo for escondido, o ícone selecionado anteriormente também não irá aparecer.

> **Atenção**: Todas as opções descritas acima só estão disponíveis para seções que o usuário criar. A "Seção padrão", que vem criada desde o início na coleção e abriga os metadados iniciais não oferece estas opções. Para criar uma nova seção use o botão "Adicionar nova seção" e com ela criada você poderá arrastar metadados existentes para dentro dela.

O código relacionado à criação destas funcionalidades está em `/inc/class-metadata-section-hooks.php` e as configurações são usadas na definição do template que está sendo construído em `/tainacan/iphan-tainacan-single.php`.