# Índice
1. [Objetivo do documento](#ancora_obj_doc)

2. [Caso de uso 1: Cadastrar acomodações - Thomaz](#caso_de_uso1)

3. [Caso de uso 2: Realizar uma reserva - Vinicius](#caso_de_uso2)

4. [Caso de uso 3: Cancelar uma reserva - Gustavo](#caso_de_uso3)

# Objetivo do documento <a name = "ancora_obj_doc"></a>

Esse documento tem como objetivo a especificação dos requisitos para o projeto **Logo Ali**.

**Logo Ali** é um aplicativo voltado ao segmento de hotelaria, no qual viajantes poderão encontrar hotéis onde se hospedar durante suas viagens com diferentes padrões de preço e serviços em cada estabelecimento.

**Diagrama UML:**

![image](https://github.com/user-attachments/assets/ae9f2da6-b10b-4dbb-bd25-aa37ac90fd3e)

**Atores:**
* **Cliente:** Representa alguém que esteja planejando uma viagem e busca uma hospedagem. 
* **Anfitrião:** Representa uma instituição do ramo de hotelaria (hotel ou pousada) que anuncia seus serviços no app **Logo Ali** e está em busca de novos clientes.
* **Banco:** Representa uma instituição financeira que intermediará os pagamentos entre clientes e hotéis.

**Casos de uso:** Cada uma das próximas seções dessa página detalha um caso de uso do diagrama acima.

# Caso de uso 1: Cadastrar acomodações <a name = "caso_de_uso1"></a>

## Especificação <a name = "especificacao1"></a>
|Especificação| Definição|
|---|---|
|**Identificador**|CSU001|
|**Nome**|Cadastrar acomodações|
|**Atores**|Anfitrião|
|**Sumário**|O anfitrião cadastra suas acomodações no sistema, fornecendo informações detalhadas sobre os tipos de quartos, preços e disponibilidade.|
|**Complexidade**|Alta|
|**Regras de negócio**| Todas as informações obrigatórias devem ser preenchidas. As fotos das acomodações devem estar em formato e tamanho específicos. Os preços devem ser atualizados regularmente.|
|**Pré-condições**| O anfitrião deve estar registrado e autenticado no sistema.|
|**Pós condições**| As acomodações são cadastradas no sistema e ficam disponíveis para busca pelos clientes.|
|**Pontos de Inclusão**|N/A|
|**Pontos de Extensão**|Atualizar disponibilidade|

## Fluxo principal <a name = "fluxp1"></a>
|Ações do anfitrião| Ações do sistema|
|----------------|-----------------|
|1. Inicia o processo de cadastro de acomodação.| 1. Apresenta o formulário de cadastro.|
|2. Preenche as informações da acomodação.| 2. Valida os dados inseridos.|
|3. Faz upload das fotos da acomodação.| 3. Processa e verifica as imagens.|
|4. Define a disponibilidade inicial.| 4. Registra a disponibilidade.|
|5. Revisa e confirma as informações.| 5. Salva o cadastro e torna a acomodação visível para busca.|

## Fluxos alternativos <a name = "fluxal1"></a>

|Ações do anfitrião| Ações do sistema|
|----------------|-----------------|
|2a. Fornece informações incompletas.| 2a. Identifica campos faltantes e solicita complementação.|
|3a. Envia arquivos em formato inválido.| 3a. Rejeita os arquivos e informa os formatos aceitos.|

## Fluxos de exceção <a name = "fluxex1"></a>

|Ações do anfitrião| Ações do sistema|
|----------------|-----------------|
|1e. Tenta acessar sem autenticação.| 1e. Redireciona para autenticação.|
|5e. N/A| 5e. Falha ao processar a solicitação e notifica o anfitrião.|

## Regras de negócio <a name = "rn1"></a>

|Número | Regra de negócio |
|---|---|
|RN01 | Autenticação obrigatória para cadastro de acomodações.|
|RN02 | Preenchimento completo de informações essenciais.|
|RN03 | Conformidade com padrões de formato e tamanho para mídias.|
|RN04 | Atualização periódica de informações críticas.|
|RN05 | Definição de disponibilidade futura mínima.|

# Caso de uso 2: Realizar uma reserva <a name = "caso_de_uso2"></a>

## Especificação <a name = "especificacao2"></a>
|Especificação| Definição|
|---|---|
|**Identificador**|CSU002|
|**Nome**|Realizar Reserva|
|**Atores**|Cliente, Empresas de Hospedagem, Banco|
|**Sumário**|O cliente escolhe uma acomodação disponível e realiza a reserva selecionando datas de estadia e finalizando o pagamento.|
|**Complexidade**|Alta|
|**Regras de negócio**|A reserva só é confirmada com a validação de dados e pagamento completo.|
|**Pré-condições**|Acomodação disponível para o período solicitado; cliente autenticado no sistema.|
|**Pós condições**|Verificar a confirmação do pagamento e efetuar a realização da reserva.|
|**Pontos de Inclusão**|Validar Afiliação|
|**Pontos de Extensão**|Realizar Estorno|

## Fluxo principal <a name = "fluxp2"></a>
|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1. O cliente busca e seleciona uma acomodação desejada.| 1. O sistema exibe as opções de acomodações disponíveis.|
|2. O cliente escolhe as datas de estadia e clica em "Reservar".| 2. O sistema verifica se o cliente está logado (tem sessão válida).|
|3. Se não estiver logado, o cliente fornece suas credenciais ou realiza a afiliação.| 3. O sistema autentica o cliente ou processa o novo cadastro.|
|4. O cliente revisa os detalhes da reserva e confirma.| 4. O sistema valida a disponibilidade para as datas solicitadas e calcula o custo total.|
|5. O cliente seleciona o método de pagamento e confirma a transação.| 5. O sistema processa o pagamento com o provedor financeiro.|
|6. O cliente aguarda a confirmação da reserva.| 6. O sistema recebe a confirmação do pagamento, efetiva a reserva e envia confirmação ao cliente.|

## Fluxos alternativos <a name = "fluxal2"></a>
| Ações do Cliente | Ações do Sistema |
|------------------|------------------|
|4a. O pagamento não é autorizado pelo banco.|4a. O sistema notifica o cliente sobre a falha no pagamento e orienta para tentar outra forma de pagamento.|

## Fluxos de exceção <a name = "fluxex2"></a>
| Ações do Cliente | Ações do Sistema |
|------------------|------------------|
|1e. Cliente tenta reservar sem estar autenticado.|1e. O sistema exibe o formulário de login.|
|3e. A acomodação é reservada por outro cliente enquanto o cliente finaliza os detalhes.|3e. O sistema informa sobre a indisponibilidade e sugere novas datas.|

## Regras de negócio <a name = "rn2"></a>
| Número | Regra de negócio |
|--------|------------------|
| RN01 |A efetivação da reserva só é realizada com autenticação e pagamento do cliente.|
| RN02 |O sistema verifica a disponibilidade das datas antes de prosseguir com o pagamento.|
| RN03 |Reservas para datas de estadia passadas ou incompletas não são permitidas.|

# Caso de uso 3: (Hóspede) Cancelar reserva <a name = "caso_de_uso3"></a>

## Especificação <a name = "especificacao3"></a> 
|Especificação| Definição|
|---|---|
|**Identificador**|CSU003|
|**Nome**|Cancelar Reserva|
|**Atores**|Cliente, Anfitrião|
|**Sumário**|O cliente cancela uma reserva previamente realizada. O sistema processa o cancelamento e atualiza a disponibilidade das acomodações.|
|**Complexidade**|Média|
|**Regras de negócio**|RN01 RN02 RN03 RN04 RN05 RN06|
|**Pré-condições**|O cliente deve estar logado e ter uma reserva ativa.|
|**Pós-condições**|A reserva será cancelada, a disponibilidade do anfitrião será atualizada, e o cliente será informado sobre a situação do cancelamento e possíveis implicações financeiras.|
|**Pontos de Inclusão**|N/A|
|**Pontos de Extensão**|Atualização de disponibilidade|

## Fluxo principal <a name = "fluxp3"></a>
|Ações do cliente| Ações do sistema|Protótipo|
|----------------|-----------------|--------|
|1. O cliente acessa a aba "Minhas Reservas".|1. O sistema exibe uma lista das reservas ativas do cliente.|[Reserva](minhas-reservas.png)|
|2. O cliente seleciona a reserva que deseja cancelar.|2. O sistema exibe os detalhes da reserva e a opção "Cancelar Reserva".|[Detalhes](detalhes-reserva.png)|
|3. O cliente clica na opção "Cancelar Reserva".|3. O sistema verifica a elegibilidade do cancelamento, de acordo com as políticas do anfitrião.||
|4. O cliente visualiza informações sobre eventuais taxas de cancelamento.|4. O sistema exibe informações detalhadas sobre possíveis taxas de cancelamento e solicita confirmação do cliente para proceder.|[Confirmar Cancelamento](confirmar-cancelamento.png)|
|5. O cliente confirma o cancelamento após revisar as informações sobre taxas.|5. O sistema processa o cancelamento e atualiza a disponibilidade do anfitrião.|
|6. O cliente recebe uma confirmação de que a reserva foi cancelada.|6. O sistema atualiza a situação da reserva para "Cancelada" e envia uma notificação ao cliente confirmando o cancelamento.|[Confirmação](reserva-cancelada.png)|

## Fluxos alternativos <a name = "fluxal3"></a>
|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|2a. O cliente não possui reservas ativas.|2a. O sistema exibe uma mensagem informando que não há reservas para cancelar.|
|4a. O cliente decide não confirmar o cancelamento.|4a. O sistema cancela o processo de cancelamento e mantém a reserva ativa.|

## Fluxos de exceção <a name = "fluxex3"></a>
|Ações do cliente| Ações do sistema|
|----------------|-----------------|
|1e. O cliente tenta acessar a aba "Minhas Reservas" sem estar logado.|1e. O sistema redireciona o cliente para a tela de login.|
|4e. O cliente tenta cancelar uma reserva cuja data de check-in já passou.|4e. O sistema exibe uma mensagem informando que o cancelamento não pode ser realizado, pois a data de check-in já passou.|
|5e. O sistema encontra um erro ao tentar atualizar a disponibilidade do anfitrião.|5e. O sistema exibe uma mensagem de erro ao cliente, sugerindo que tente novamente mais tarde ou entre em contato com o suporte.|

## Regras de negócio <a name = "rn3"></a>
| Número | Regra de negócio |
|--------|------------------|
|RN01|O cliente deve estar logado no sistema para cancelar uma reserva.|
|RN02|O cancelamento só pode ser feito antes da data de check-in.|
|RN03|Reservas não podem ser canceladas após o cliente já ter realizado o Check-In.|
|RN04|O sistema deve informar o cliente sobre as políticas de cancelamento do hotel, incluindo possíveis taxas ou penalidades.|
|RN05|O sistema deve atualizar a disponibilidade do hotel após o cancelamento da reserva.|
|RN06|O sistema deve notificar o anfitrião|