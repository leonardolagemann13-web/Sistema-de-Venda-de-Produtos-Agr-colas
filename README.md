# Sistema de Venda de Produtos Agrícolas

Sistema desktop desenvolvido em Java para gestão completa de vendas, encomendas, estoque, entregas, pagamentos e despesas da **Chácara Santa Bárbara**.

## Objetivo do Projeto

Automatizar e centralizar o controle operacional e financeiro da comercialização direta de produtos agrícolas (queijo, leite, ovos, aipim, mel, entre outros), substituindo controles manuais por uma aplicação estruturada com persistência em banco de dados relacional.

## Funcionalidades Principais

- **Autenticação e Controle de Usuários:** login com validação de credenciais e cadastro/gerenciamento de usuários do sistema.
- **Gestão de Produtos e Estoque:** cadastro de itens, atualização de preços, controle de saldo disponível e validação automática de estoque (`EstoqueInsuficienteException`) no momento da venda.
- **Cadastro de Clientes:** registro completo de clientes com dados de contato e endereço para entrega.
- **Carrinho e Encomendas:** montagem de pedidos com múltiplos itens, cálculo automático de totais e acompanhamento do status das encomendas.
- **Entregas e Pagamentos:** organização das entregas por cliente/pedido e controle financeiro de recebimentos e pendências.
- **Controle de Despesas e Relatórios PDF:** registro de custos operacionais e exportação de relatórios gerenciais em PDF (`RelatorioPDF`).
- **Inicialização Automática do Banco:** criação automática das tabelas necessárias na primeira execução através de `CriarBancoDAO.inicializarBanco()`.

## Tecnologias Utilizadas

- **Linguagem:** Java (JDK 8+)
- **Interface Gráfica:** Java Swing (`JFrame`, `JInternalFrame`, `JDesktopPane`)
- **Banco de Dados:** SQLite (via JDBC)
- **Geração de Documentos:** Exportação de relatórios em PDF
- **Arquitetura:** Padrão DAO (Data Access Object) separado por camadas
- **Ferramentas:** IntelliJ IDEA, Git e GitHub

## Estrutura do Projeto

```text
src/
 ├── connection/   # Fábrica de conexões JDBC com o banco de dados (ConnectionFactory)
 ├── dao/          # Camada de acesso a dados (ClienteDAO, ProdutoDAO, EncomendaDAO, EstoqueDAO, etc.)
 ├── icones/       # Recursos visuais e ícones utilizados na interface gráfica
 ├── model/        # Classes de domínio e entidades (Clientes, Produtos, Encomendas, Pagamentos, etc.)
 ├── util/         # Classes utilitárias e geração de relatórios em PDF (RelatorioPDF)
 ├── view/         # Telas do sistema em Java Swing (TelaLogin, TelaPrincipal, TelaCarrinho, etc.)
 └── Main.java     # Ponto de entrada da aplicação e inicialização do banco
