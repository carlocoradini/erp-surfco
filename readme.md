# ERP SurfCO - Um sistema de gestão de fábrica de prancha de surf

## Estrutura do Projeto

### Entidades

#### Admin/Dono:
- Funções:
  - Gestão de Recursos;
  - Gestão de Colaboradores;
  - Gestão de Clientes;

#### Employee/Colaborador:
- Funções:
  - Gestão de Pedidos;
  - Gestão de Serviços;
  - Gestão de Prazos e Entregas;

#### Cliente:
- Funções:
  - Realizar pedidos, encomendas;

#### Pedidos;
- PedidoEntity:
  - id
  - serviços[] < Um ou mais
    - tipo_serviço
    - descrição
  - cliente_id < O cliente que pediu o pedido
  - feito_em
  - entregar_em

#### Serviços;
- ServiçoEntity:
  - tipo_serviço (Prancha ou Geral)
  - descrição
  - colaborador_id < Quem vai prestar o serviço

#### Tipos de Serviços
##### Pranchas:
- Tipos:
  - Shortboard (De 4' até 7')
  - Longboard (de 7' a 11')

##### Serviços(Geral):
- Tipos:
  - Reparo de Prancha;
  - Design da Prancha;
  - Corte do Bloco (Operar CNC);
  - Resinagem;
  - Lixamento;
  - Finalização (Pintura, Acabamento);
  - Produtos (Quilhas, Parafina, Cordinha);


### Fluxo do Sistema
- Cliente -Faz-> Pedido/s (OneToMany)
- Pedidos -Contém-> Serviço/s (ManyToMany)
- Dono -Direciona-> Colaboradores (OneToMany)
- Colaboradores -Registram-> Serviços (OneToMany)
