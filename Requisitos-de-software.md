# Logo Ali
Especificação de requisitos de sofware

### Índice
1. [Objetivo do documento](#ancora_obj_doc)

2. [Caso de uso 1: Pesquisar disponibilidades](#caso_de_uso1)

3. [Caso de uso 2: Realizar uma reserva](#caso_de_uso2)

4. [Caso de uso 3: Cancelar reservas](#caso_de_uso3)

### Objetivo do documento <a name = "ancora_obj_doc"></a>

Esse documento tem como objetivo a especificação dos requisitos para o projeto **Logo Ali**.

**Logo Ali** é um aplicativo que servirá como _marketplace_ voltado ao segmento de hotelaria, no qual viajantes poderão encontrar hotéis onde se hospedar durante suas viagens com diferentes padrões de preço e serviços em cada estabelecimento.

![image](https://github.com/user-attachments/assets/ab5dd8f3-17ca-47c7-9c2a-61226f4f64c8)

### Caso de uso 1: Pesquisar disponibilidades <a name = "caso_de_uso1"></a>

#### Especificação <a name = "especificacao1"></a>
|Especificação| Definição|
|---|---|
|**Identificador**|CSU001|
|**Nome**|Pesquisar disponibilidades|
|**Atores**|Cliente|
|**Sumário**|O cliente pesquisa por hotéis com quartos disponíveis no local e data em que deseja viajar.|
|**Complexidade**|Alta|
|**Regras de negócio**|O cliente não precisa estar logado no aplicativo para fazer a busca, basta acesso à internet para pesquisar pelos hotéis disponíveis. O sistema só poderá realizar uma busca após todos os dados estiverem preenchidos e se não houver hotéis disponíveis, haverá uma mensagem avisando o cliente.|
|**Pré-condições**|Sistema capaz de ser acessado de forma online e capaz de realizar a busca por hotéis disponíveis no banco de dados.|
|**Pós condições**|O cliente deve visualizar uma lista de hotéis disponíveis para reserva no período e local selecionado, ser capaz de visualizar informações detalhadas de cada estabelecimento e de iniciar a jornada de pedido de reserva.|
|**Pontos de Inclusão**|N/A|
|**Pontos de Extensão**|N/A|

#### Fluxo principal <a name = "fluxp1"></a>
|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 5 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_, _"Data de checkout"_, _"Número de hóspedes"_ e _"Número de quartos"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade na barra de busca. | 3. O sistema filtra as cidades da lista com base nos caracteres que o usuário insere na barra de pesquisa.|
|4. O cliente seleciona uma das cidades exibidas. | 4. O sistema retorna para a tela inicial com o campo _"Cidade de Destino"_ preenchido.| 
|5. O cliente clica no campo _"Data de check-in"_. |  5. O sistema abre um calendário do mês atual com o dia atual em evidência e os dias anteriores em cor cinza.|
|6. O cliente seleciona uma data disponível. | 6. O sistema fecha o calendário e preenche o campo _"Data de check-in"_ com a data selecionada.|
|7. O cliente cliente clica no campo _"Data de checkout"_. | 7. O sistema abre um calendário do mês a partir da data de check-in selecionada pelo cliente na ação 6.|
|8. O cliente seleciona uma data de checkout válida. | 8. O sistema fecha o calendário e preenche o campo _"Data de checkout"_ com a data selecionada.|
|9. O cliente clica em _"Número de clientes"_ e seleciona um número de hóspedes válido. | 9. O sistema reconhece o número de hóspedes selecionados.|
|10. O cliente clica em _"Número de quartos"_ e seleciona um número de quartos válido. | 10. O sistema reconhece o número de quartos selecionados. Após isso, busca por hotéis da cidade selecionada e com quartos disponíveis para reserva entre as datas de check-in e checkout selecionadas e os exibe em uma lista onde cada hotel é exibido com os botões _"Detalhes do hotel"_ e _"Fazer reserva"_.|
|11. O cliente clica na opção _"Detalhes do hotel"_ de um dos hotéis disponíveis. | 11. O sistema direciona o cliente para a tela com mais informações do hotel selecionado e com outro atalho _"Fazer reserva"_.|
|12. O cliente clica em _"Fazer reserva"_ dentro da tela de detalhes.| 12. O sistema redireciona o cliente para uma jornada de reserva.|

#### Fluxos alternativos <a name = "fluxal1"></a>
1. Cliente clica em _"Fazer reserva"_ sem passar pela tela de detalhes

|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 5 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_, _"Data de checkout"_, _"Número de hóspedes"_ e _"Número de quartos"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade na barra de busca. | 3. O sistema filtra as cidades da lista com base nos caracteres que o usuário insere na barra de pesquisa.|
|4. O cliente seleciona uma das cidades exibidas. | 4. O sistema retorna para a tela inicial com o campo _"Cidade de Destino"_ preenchido.| 
|5. O cliente clica no campo _"Data de check-in"_. |  5. O sistema abre um calendário do mês atual com o dia atual em evidência e os dias anteriores em cor cinza.|
|6. O cliente seleciona uma data disponível. | 6. O sistema fecha o calendário e preenche o campo _"Data de check-in"_ com a data selecionada.|
|7. O cliente cliente clica no campo _"Data de checkout"_. | 7. O sistema abre um calendário do mês a partir da data de check-in selecionada pelo cliente na ação 6.|
|8. O cliente seleciona uma data de checkout válida. | 8. O sistema fecha o calendário e preenche o campo _"Data de checkout"_ com a data selecionada.|
|9. O cliente clica em _"Número de clientes"_ e seleciona um número de hóspedes válido. | 9. O sistema reconhece o número de hóspedes selecionados.|
|10. O cliente clica em _"Número de quartos"_ e seleciona um número de quartos válido. | 10. O sistema reconhece o número de quartos selecionados. Após isso, busca por hotéis da cidade selecionada e com quartos disponíveis para reserva entre as datas de check-in e checkout selecionadas e os exibe em uma lista onde cada hotel é exibido com os botões _"Detalhes do hotel"_ e _"Fazer reserva"_.|
|12. O cliente clica em _"Fazer reserva"_ em algum hotel que ele escolhe.| 12. O sistema redireciona o cliente para uma jornada de reserva.|

#### Fluxos de exceção <a name = "fluxex1"></a>
1. Cliente tenta buscar por uma cidade que não existe

|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 5 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_, _"Data de checkout"_, _"Número de hóspedes"_ e _"Número de quartos"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade que não existe na barra de busca. | 3. O sistema exibe uma mensagem informando que não existem cidades correspondentes.|

2. Cliente tenta selecionar uma data de check-in que já passou

|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 5 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_, _"Data de checkout"_, _"Número de hóspedes"_ e _"Número de quartos"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade na barra de busca. | 3. O sistema filtra as cidades da lista com base nos caracteres que o usuário insere na barra de pesquisa.|
|4. O cliente seleciona uma das cidades exibidas. | 4. O sistema retorna para a tela inicial com o campo _"Cidade de Destino"_ preenchido.|
|5. O cliente clica no campo _"Data de check-in"_. | 5. O sistema abre um calendário do mês atual com o dia atual em evidência e os dias anteriores em cor cinza.|
|6. O cliente tenta selecionar uma data que já passou. | 6. O sistema não permite interação com a data passada e o calendário continua aberto.|

3. Cliente tenta selecionar uma data de checkout anterior à data de check-in selecionada

|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 5 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_, _"Data de checkout"_, _"Número de hóspedes"_ e _"Número de quartos"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade na barra de busca. | 3. O sistema filtra as cidades da lista com base nos caracteres que o usuário insere na barra de pesquisa.|
|4. O cliente seleciona uma das cidades exibidas. | 4. O sistema retorna para a tela inicial com o campo _"Cidade de Destino"_ preenchido.|
|5. O cliente clica no campo _"Data de check-in"_. | 5. O sistema abre um calendário do mês atual com o dia atual em evidência e os dias anteriores em cor cinza.|
|6. O cliente seleciona uma data disponível. | 6. O sistema fecha o calendário e preenche o campo _"Data de check-in"_ com a data selecionada.|
|7. O cliente cliente clica no campo _"Data de checkout"_. | 7. O sistema abre um calendário do mês a partir da data de check-in selecionada pelo cliente na ação 6.|
|8. O cliente seleciona uma data de checkout anterior à data de check-in. | 8. O sistema não permite interação com a data e o calendário continua aberto.|


4. Cliente busca por hotel mas não há hotéis naquele local ou data.

|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente acessa o aplicativo sem um local ou data pré-selecionados.| 1. O sistema o recebe com uma mensagem de boas vindas e 3 campos interativos vazios: _"Cidade de Destino"_, _"Data de check-in"_ e _"Data de checkout"_.|
|2. O cliente clica no campo _"Cidade de Destino"_.| 2. O sistema exibe uma barra de busca e, abaixo dela, uma lista com todas as cidades disponíveis para pesquisar ordenadas em ordem alfabética.|
|3. O cliente busca por uma cidade na barra de busca. | 3. O sistema filtra as cidades da lista com base nos caracteres que o usuário insere na barra de pesquisa.|
|4. O cliente seleciona uma das cidades exibidas. | 4. O sistema retorna para a tela inicial com o campo _"Cidade de Destino"_ preenchido.|
|5. O cliente clica no campo _"Data de check-in"_. | 5. O sistema abre um calendário do mês atual com o dia atual em evidência e os dias anteriores em cor cinza.|
|6. O cliente seleciona uma data disponível. | 6. O sistema fecha o calendário e preenche o campo _"Data de check-in"_ com a data selecionada.|
|7. O cliente cliente clica no campo _"Data de checkout"_. | 7. O sistema abre um calendário do mês a partir da data de check-in selecionada pelo cliente na ação 6.|
|8. O cliente seleciona uma data de checkout válida. | 8. O sistema fecha o calendário e preenche o campo _"Data de checkout"_ com a data selecionada.|
|9. O cliente clica em _"Número de clientes"_ e seleciona um número de hóspedes válido. | 9. O sistema reconhece o número de hóspedes selecionados.|
|10. O cliente clica em _"Número de quartos"_ e seleciona um número de quartos válido. | 10. O sistema reconhece o número de quartos selecionados. Após isso, busca por hotéis da cidade selecionada e com quartos disponíveis para reserva entre as datas de check-in e checkout selecionadas. Como não há nenhum, o sistema exibe uma mensagem avisando que não há hotéis disponíveis.|

#### Regras de negócio <a name = "rn1"></a>

|Número | Regra de negócio |
|---|---|
|RN01 | O cliente não precisa estar logado para realizar a busca.|
|RN02 | Não se pode buscar por hotéis disponíveis em datas já passadas.|
|RN03 | A data de checkout selecionada deve ser posterior à data de check-in, portanto, o sistema não deve aceitar que o cliente selecione uma data de checkout anterior à de check-in.|
|RN06 | Todos os hotéis demonstrados devem estar localizados na cidade selecionada pelo usuário no campo _"Cidade de Destino"_|
|RN05 | Todo hotel demonstrado deve estar com reserva disponível por todo o período selecionado entre a _"Data de Check-in"_ e a _"Data de Checkout"_. Hotéis disponíveis somente por parte do período selecionado não devem ser demonstrados.|
|RN06 | Todo hotel demonstrado deve estar com quartos disponíveis o suficiente para cobrir o número de quartos que o cliente selecionou no campo _"Número de quartos"_. Se o hotel tem quartos disponíveis, mas menos do que o que o cliente selecionou, não deve ser demonstrado na lista.|
|RN07 | Na lista de hotéis disponíveis, deve-se exibir os botões _"Detalhes do Hotel"_ e _"Fazer reserva"_ junto a: uma foto do hotel, o nome do hotel e o preço da reserva e a nota dos usuários.|
|RN08 | Ao se clicar no botão _"Detalhes do Hotel"_, o usuário será redirecionado para uma tela onde poderá visualizar: fotos do hotel, endereço do hotel, preço da diária e uma bio do hotel.|

### Caso de uso 2: Realizar uma reserva <a name = "caso_de_uso2"></a>

#### Especificação <a name = "especificacao2"></a>

#### Fluxo principal <a name = "fluxp2"></a>

#### Fluxos alternativos <a name = "fluxal2"></a>

#### Fluxos de exceção <a name = "fluxex2"></a>

#### Regras de negócio <a name = "rn2"></a>

### Caso de uso 3: Cancelar reservas <a name = "caso_de_uso3"></a>

#### Especificação <a name = "especificacao3"></a>

#### Fluxo principal <a name = "fluxp3"></a>

#### Fluxos alternativos <a name = "fluxal3"></a>

#### Fluxos de exceção <a name = "fluxex3"></a>

#### Regras de negócio <a name = "rn3"></a>