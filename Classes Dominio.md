4. Logo Ali: Diagrama de Classes de Domínio
# Diagrama de classes

![image](https://github.com/user-attachments/assets/2aa871bd-ef6b-44cd-a2cd-c09a0b892522)

## Dicionário de Classes:

- **Hóspede**: Representa o usuário que faz a reserva, com dados pessoais como nome, CPF, idade, e-mail e senha.

- **Reserva**: Contém informações sobre a reserva, incluindo o calção e a multa por cancelamento.

- **Avaliação**: Guarda as avaliações feitas pelos hóspedes, com nota e comentários sobre a hospedagem.

- **Pagamento**: Detalha o valor pago pelo hóspede pela reserva efetuada.

- **Meio de Pagamento**: Armazena informações sobre os métodos de pagamento utilizados, como nome e limite disponível.

- **Conta bancária**: Contém dados da conta bancária, incluindo o banco, agência e número da conta.

- **Banco**: Informações sobre o banco, incluindo o nome e CNPJ.

- **Diária**: Representa a disponibilidade de um dia específico para reserva, incluindo dia, mês, ano e status de disponibilidade.

- **Estadia**: Registra a estadia do hóspede, incluindo data de início, número de diárias, calção e multa por cancelamento.

- **Booking**: Indica se o sistema de reservas está cheio.

- **Hospedagem**: Detalha o tipo de quarto, preço, tipo de cama, café incluído, e o número de quartos e pessoas.

- **Catálogo**: Representa a capacidade total do sistema de hospedagem, indicando se está cheio.

- **Anfitrião**: Informações sobre o anfitrião, incluindo nome, CNPJ, endereço, dados bancários, quartos disponíveis e amenidades.

- **Localização**: Armazena dados sobre a localização da hospedagem, como rua, número, bairro, cidade, estado, país, complemento e código postal.

## Relacionamentos:

- **Hóspede** 1:n **Reserva**: Um hóspede pode fazer várias reservas, mas cada reserva está associada a um único hóspede.

- **Reserva** 1:1 **Avaliação**: Cada reserva pode ter uma avaliação, e cada avaliação está relacionada a uma única reserva.

- **Reserva** 1:1 **Pagamento**: Cada reserva tem um pagamento associado, e cada pagamento corresponde a uma única reserva.

- **Pagamento** 1:n **Meio de Pagamento**: Um pagamento pode ser feito utilizando vários meios de pagamento, mas cada meio de pagamento pode estar associado a múltiplos pagamentos.

- **Conta bancária** 1:n **Meio de Pagamento**: Uma conta bancária pode ter vários meios de pagamento associados, mas cada meio de pagamento pertence a uma única conta bancária.

- **Estadia** 1:n **Diária**: Uma estadia inclui várias diárias, mas cada diária pertence a uma única estadia.

- **Booking** 1:1 **Estadia**: Cada booking (reserva) tem uma única estadia, e cada estadia está associada a um único booking.

- **Hospedagem** n:m **Catálogo**: Uma hospedagem pode aparecer em vários catálogos, e um catálogo pode listar várias hospedagens.

- **Anfitrião** 1:n **Hospedagem**: Um anfitrião pode oferecer várias hospedagens, mas cada hospedagem é gerida por um único anfitrião.

- **Localização** 1:n **Anfitrião**: Uma localização pode ter vários anfitriões, mas cada anfitrião tem uma única localização.