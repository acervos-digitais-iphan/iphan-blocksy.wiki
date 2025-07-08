## 📝 Customizando a página do item Tainacan

O template da página de um item em Tainacan pode ser editado através do menu Personalizar. Porém, cada coleção pode ter um estilo diferente de página de itens. Para personalizar a página de uma coleção específica, vá para o menu Personalizar, procure por "Item de - nome da sua coleção -" e lá você terá opções de ajustes do posicionamento de elementos como a galeria de itens, a lista de metadados e o carrossel de itens relacionados à estes.

![Captura de tela da seção de customização de um item de uma coleção no menu personalizar](assets/customizer_single_item.png)

Se você tiver várias configurações em comum entre páginas de itens de coleções diferentes, como por exemplo, uma mesma estrutura de título, uma mesma estrutura de metadados, você pode também configurar, pelo menu Personalizar a seção "Item do Tainacan".

![Captura de tela da seção de customização geral de itens Tainacan](assets/customizer_tainacan_item.png)

Porém ao configurar opções nesta área, somente as coleções que estiverem configuradas para receber estas personalizações as receberão. Vamos explicar em mais detalhes. Indo para a página de configuração da coleção, você terá uma caixa com opções extras do plugin de integração Tainacan Blocksy. Lá você verá uma opção que permitirá que você escolha se o seu item deverá ter as opções herdadas desta seção geral de configurações (Item do  Tainacan), ou se o seu item terá configurações específicas, configurações dedicadas, que é o comportamento padrão. Uma vez escolhido, salve as opções da coleção e volte para o menu Personalizar.

![Captura de tela da área de configuração no formulário da coleção sobre o tema](assets/collection_item_template_option.png)

Uma opção especial que foi criada para o tema em `/inc/customizer.php` foi a de se posicionar a seção de "Itens relacionados a este" abaixo da galeria de itens ao invés de abaixo dos metadados:

![Captura de tela da nova opção de posicionamento da lista de itens relacionados a este](assets/customizer_items_relate_to_this_position.png)

Esta opção está dentro da sub-seção onde se personaliza o layout dos "Itens relacionados a este" em cada coleção. Ela serve para cenários onde os itens relacionados devem ser apresentados como se fossem os Documento principal deste item, algo que acontece em uma coleção do BCR devido ao uso de uma coleção dedicada para Mídias.

-------------------------------------

Nem todos os ajustes de aparência da página do item, porém, são feitos pelo menu Personalizar. Este tema inclui opções extras que foram criadas para cada seção de metadado e para cada tipo de metadado existente. Então, para estas configurações, iremos acessar o painel de metadados da coleção. Mais adiante, listamos em detalhe quais são as opções.

- [Opções extras de cada seção de metadado](Seções-de-Metadados)
- [Opções extras de cada metadado](Metadados)