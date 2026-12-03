# Documentação da Integração — PI-GOS

## 1. Introdução

A integração é responsável por conectar a aplicação G.O.S. (Gestão de Ordens de Serviço), desenvolvida em Windows Forms com C# e .NET 8, ao banco de dados MySQL.

Seu objetivo é permitir que as telas utilizem dados persistentes, substituindo o armazenamento temporário em memória por operações realizadas no banco de dados. Para isso, foi implementada uma camada de acesso a dados que centraliza as consultas, a conexão e a comunicação entre a interface e o banco.

Esta documentação apresenta exclusivamente a contribuição referente à **integração**, explicando sua arquitetura, os componentes desenvolvidos, os fluxos de comunicação e a forma como ela se relaciona com os demais módulos.

### 1.1 Escopo da integração

Esta documentação contempla:

- Configuração e abertura da conexão com o MySQL (`Database.cs`);
- Implementação dos repositórios responsáveis pelas operações de dados (`Repositories.cs`);
- Definição dos modelos utilizados na comunicação entre as camadas (`Models.cs`);
- Tratamento e tradução de erros para a aplicação (`Erros.cs`);
- Integração dos repositórios com as telas e com o fluxo de inicialização;
- Comunicação com os módulos de banco de dados e criptografia, por meio de seus contratos;
- Validação dos principais fluxos de integração.

Não são detalhados aqui a implementação interna do banco de dados, os algoritmos criptográficos, a construção visual das telas ou a análise de segurança. Esses assuntos pertencem às respectivas áreas do projeto e são mencionados somente quando necessários para explicar a comunicação entre os componentes.

## 2. Arquitetura da integração

A integração foi organizada para separar a interface gráfica do acesso ao banco de dados. As telas não executam consultas SQL diretamente: elas solicitam operações aos repositórios, que concentram a comunicação com o MySQL.

Essa organização facilita a manutenção, evita a repetição de consultas nas telas e mantém as responsabilidades de cada camada mais claras.

```mermaid
flowchart TD
    U["Usuário"] --> T["Interface Windows Forms"]
    T --> R["Repositories.cs"]
    R --> D["Database.cs"]
    D --> DB[("Banco de dados MySQL")]

    R -.-> M["Models.cs"]
    R -.-> E["Erros.cs"]
    E --> T

    R <-->|"Operações que exigem proteção de dados"| C["Módulo de criptografia"]
```

### 2.1 Responsabilidade de cada componente

| Componente | Responsabilidade na integração |
|---|---|
| `Database.cs` | Configurar e abrir conexões com o MySQL, além de preparar o contexto do usuário logado. |
| `Repositories.cs` | Executar as operações de consulta, cadastro, atualização, autenticação e exclusão. |
| `Models.cs` | Representar os dados utilizados pelas telas e pelos repositórios. |
| `Erros.cs` | Interpretar exceções e convertê-las em mensagens adequadas para a aplicação. |
| Telas Windows Forms | Solicitar operações aos repositórios e apresentar os resultados ao usuário. |

### 2.2 Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| C# | Implementação da camada de integração. |
| .NET 8 | Plataforma de execução da aplicação. |
| Windows Forms | Interface gráfica integrada aos repositórios. |
| MySqlConnector 2.6.2 | Comunicação entre a aplicação C# e o MySQL. |
| MySQL 8.0.16 ou superior | Persistência e consulta dos dados. |
| BCrypt.Net-Next 4.0.3 | Verificação de senhas no fluxo de autenticação. |

## 3. Componentes desenvolvidos

Os componentes relacionados à integração estão localizados em `src/GOS_Visual`.

### 3.1 `Database.cs` — Conexão com o banco de dados

O arquivo `Database.cs` centraliza a configuração e a abertura das conexões utilizadas pela aplicação.

Em vez de cada tela ou operação criar sua própria configuração de conexão, os repositórios utilizam esse componente para acessar o banco de maneira padronizada.

Principais responsabilidades:

- Obter as configurações de conexão por meio de variáveis de ambiente;
- Configurar servidor, porta, banco, usuário e senha;
- Criar e abrir conexões com o MySQL;
- Aplicar a configuração de TLS prevista para conexões remotas;
- Informar ao banco o identificador do usuário autenticado na aplicação;
- Disponibilizar comandos parametrizados para utilização pelos repositórios;
- Permitir o teste inicial de conectividade.

A identificação do usuário logado é enviada ao banco por meio da variável de sessão `@gos_usuario_id`. Esse contexto permite que os mecanismos de auditoria do banco associem as operações ao usuário da aplicação.

### 3.2 `Repositories.cs` — Camada de acesso a dados

O arquivo `Repositories.cs` concentra as operações realizadas pela aplicação sobre os dados persistidos no MySQL.

Os repositórios funcionam como intermediários entre as telas e o banco: recebem os dados enviados pela interface, executam as operações necessárias e devolvem os resultados à aplicação.

A implementação está dividida em quatro repositórios.

| Repositório | Principais operações |
|---|---|
| `UsuarioRepository` | Contagem de usuários, cadastro, autenticação, listagem e exclusão. |
| `ClienteRepository` | Cadastro, listagem, atualização e exclusão de clientes. |
| `ServicoRepository` | Garantia dos serviços padrão e listagem de serviços. |
| `OrdemServicoRepository` | Abertura, listagem, busca, atualização de status e exclusão de ordens. |

#### 3.2.1 `UsuarioRepository`

Responsável pelas operações relacionadas aos usuários do sistema.

Principais métodos:

- `Contar()`: verifica a quantidade de usuários cadastrados;
- `Criar()`: realiza o cadastro de um usuário;
- `Autenticar()`: valida as credenciais informadas;
- `Listar()`: consulta os usuários cadastrados;
- `Excluir()`: solicita a exclusão de um usuário.

O método `Autenticar()` integra a aplicação ao mecanismo de autenticação. Ele localiza o usuário, realiza a verificação da senha e retorna os dados necessários para que o programa prossiga com o acesso.

O controle de tentativas de login também é realizado nesse fluxo, com bloqueio após cinco tentativas incorretas por um período de quinze minutos.

#### 3.2.2 `ClienteRepository`

Responsável pelo gerenciamento dos clientes.

Principais métodos:

- `Criar()`: cadastra um novo cliente;
- `Listar()`: consulta os clientes registrados;
- `Atualizar()`: modifica os dados de um cliente;
- `Excluir()`: solicita a exclusão de um cliente.

Na atualização, o repositório utiliza uma transação para manter consistentes as alterações realizadas nas informações relacionadas ao cliente.

#### 3.2.3 `ServicoRepository`

Responsável por disponibilizar os tipos de serviço utilizados na abertura das ordens.

Principais métodos:

- `GarantirPadrao()`: verifica e garante a existência dos serviços padrão;
- `Listar()`: consulta os serviços disponíveis.

#### 3.2.4 `OrdemServicoRepository`

Responsável pelas operações relacionadas às ordens de serviço.

Principais métodos:

- `Abrir()`: registra uma nova ordem;
- `Listar()`: consulta ordens, permitindo filtrar pelo status;
- `BuscarPorId()`: localiza uma ordem pelo identificador;
- `AtualizarStatus()`: altera o status de uma ordem;
- `Excluir()`: solicita a exclusão de uma ordem.

As consultas de listagem utilizam a view `vw_ordens_detalhadas`, disponibilizada pelo módulo de banco de dados.

### 3.3 `Models.cs` — Modelos de dados

O arquivo `Models.cs` define as estruturas utilizadas para transportar informações entre a interface e os repositórios.

Entre os modelos estão:

- `Usuario`;
- `Cliente`;
- `Servico`;
- `OrdemServico`.

Esses modelos representam os dados utilizados pelas funcionalidades do sistema, evitando que as telas precisem trabalhar diretamente com estruturas específicas de retorno do MySQL.

O arquivo também reúne tipos relacionados aos status e cargos do sistema, além da exceção `ErroDeNegocio`, utilizada para representar situações previstas pelas regras da aplicação.

### 3.4 `Erros.cs` — Tratamento de erros

O arquivo `Erros.cs` centraliza a tradução de exceções que podem ocorrer durante as operações da aplicação.

A comunicação com o banco pode resultar em diferentes tipos de falhas, como registros duplicados, referências inválidas, restrições de integridade ou indisponibilidade do servidor.

Em vez de apresentar detalhes técnicos diretamente ao usuário, a integração interpreta essas ocorrências e fornece mensagens apropriadas à interface.

Exemplos:

| Situação | Mensagem apresentada |
|---|---|
| E-mail duplicado | Já existe um registro com esse e-mail. |
| Registro vinculado a ordens | Não é possível excluir: existem ordens de serviço vinculadas a este registro. |
| Referência inválida | Cliente, serviço ou responsável inválido. |
| Falha de decifragem | Solicitação para conferir a configuração das chaves. |
| Erro inesperado | Mensagem genérica, sem exposição de detalhes internos. |

Os detalhes técnicos podem ser habilitados durante o desenvolvimento por meio da variável de ambiente `GOS_DEBUG=1`.

## 4. Funcionamento dos fluxos de integração

Esta seção apresenta como os componentes trabalham em conjunto durante a execução do sistema.

### 4.1 Inicialização da aplicação

A integração também participa do processo de inicialização, garantindo que a aplicação tenha acesso ao banco e que os dados necessários estejam disponíveis antes de apresentar as funcionalidades ao usuário.

O fluxo implementado é:

1. O programa configura o tratamento global de exceções.
2. Executa `Database.TestarConexao()` para verificar a comunicação com o MySQL.
3. Verifica a configuração necessária para o módulo de criptografia.
4. Executa `ServicoRepository.GarantirPadrao()` para garantir a disponibilidade dos serviços padrão.
5. Executa `UsuarioRepository.Contar()` para verificar se existem usuários cadastrados.
6. Caso o banco ainda não possua usuários, inicia o cadastro do primeiro administrador.
7. Inicia o fluxo de autenticação e, após o login, abre a janela principal.

```mermaid
flowchart TD
    A["Inicialização do programa"] --> B["Testar conexão com MySQL"]
    B --> C{"Conexão disponível?"}
    C -- "Não" --> X["Exibir erro e encerrar"]
    C -- "Sim" --> D["Verificar configuração de criptografia"]
    D --> E["Garantir serviços padrão"]
    E --> F["Contar usuários cadastrados"]
    F --> G{"Existe usuário?"}
    G -- "Não" --> H["Cadastrar primeiro administrador"]
    G -- "Sim" --> I["Exibir login"]
    H --> I
    I --> J["Autenticar usuário"]
    J --> K["Abrir janela principal"]
```

### 4.2 Fluxo de conexão

Quando um repositório precisa acessar o banco, utiliza o componente `Database.cs`.

O processo ocorre da seguinte maneira:

1. O repositório solicita a abertura de uma conexão.
2. `Database.cs` obtém as configurações necessárias.
3. A conexão com o MySQL é aberta.
4. A variável de sessão `@gos_usuario_id` recebe o identificador do usuário autenticado, ou `NULL` quando ainda não existe usuário logado.
5. O repositório executa a operação solicitada.
6. A conexão é utilizada e liberada conforme o ciclo da operação.

```mermaid
sequenceDiagram
    participant R as Repositório
    participant D as Database.cs
    participant M as MySQL

    R->>D: Solicitar conexão
    D->>M: Abrir conexão
    M-->>D: Conexão estabelecida
    D->>M: SET @gos_usuario_id
    M-->>D: Contexto configurado
    D-->>R: Conexão disponível
    R->>M: Executar operação parametrizada
    M-->>R: Retornar resultado
```

### 4.3 Fluxo de autenticação

A autenticação é realizada pelo `UsuarioRepository.Autenticar()` e integra a interface, a camada de dados e os mecanismos de proteção de credenciais.

O fluxo resumido é:

1. O usuário informa e-mail e senha na tela de login.
2. O repositório solicita ao módulo de criptografia o hash de busca do e-mail.
3. O banco é consultado utilizando esse identificador.
4. O sistema verifica se a conta existe e se está bloqueada.
5. Quando a conta pode realizar login, a senha informada é verificada com bcrypt.
6. Se a senha estiver incorreta, o controle de tentativas é atualizado.
7. Após cinco falhas consecutivas, a conta é bloqueada por quinze minutos.
8. Se a autenticação for bem-sucedida, os dados do usuário são retornados à aplicação.
9. O programa armazena o identificador do usuário logado em `Database.UsuarioLogadoId` e abre a janela principal.

```mermaid
flowchart TD
    A["Informar e-mail e senha"] --> B["UsuarioRepository.Autenticar()"]
    B --> C["Obter hash de busca do e-mail"]
    C --> D["Consultar usuário no MySQL"]
    D --> E{"Usuário encontrado?"}
    E -- "Não" --> F["Verificação de tempo equivalente"]
    F --> X["Login recusado"]
    E -- "Sim" --> G{"Conta bloqueada?"}
    G -- "Sim" --> X
    G -- "Não" --> H["Verificar senha"]
    H --> I{"Senha correta?"}
    I -- "Não" --> J["Atualizar tentativas"]
    J --> K{"Atingiu 5 falhas?"}
    K -- "Sim" --> L["Bloquear por 15 minutos"]
    K -- "Não" --> X
    L --> X
    I -- "Sim" --> M["Retornar dados do usuário"]
    M --> N["Armazenar ID do usuário logado"]
    N --> O["Abrir janela principal"]
```

A implementação do hash do e-mail e da verificação de senha depende do módulo de criptografia. A responsabilidade da integração é coordenar essas operações com a consulta ao banco e com o fluxo de autenticação da aplicação.

### 4.4 Fluxo de cadastro e consulta

As funcionalidades de cadastro e consulta seguem o mesmo princípio: a tela coleta os dados, o repositório executa a operação e o resultado retorna à interface.

Exemplo de cadastro:

```mermaid
sequenceDiagram
    participant T as Tela
    participant R as Repositório
    participant D as Database.cs
    participant M as MySQL

    T->>R: Solicitar cadastro
    R->>R: Preparar os dados
    R->>D: Solicitar conexão
    D-->>R: Conexão disponível
    R->>M: Executar operação parametrizada
    M-->>R: Retornar resultado
    R-->>T: Informar sucesso ou erro
    T->>T: Atualizar apresentação dos dados
```

No cadastro de usuários e clientes, a integração utiliza as procedures disponibilizadas pelo banco. A edição de clientes utiliza uma transação para agrupar as atualizações necessárias.

As consultas retornam os dados em modelos utilizados pela interface, mantendo o acesso ao MySQL concentrado nos repositórios.

### 4.5 Fluxo das ordens de serviço

O gerenciamento das ordens também é realizado pelo `OrdemServicoRepository`.

- **Abertura:** o repositório envia os dados necessários para registrar a ordem.
- **Listagem:** consulta as ordens e permite filtrar os resultados pelo status.
- **Busca:** localiza uma ordem específica por seu identificador.
- **Atualização:** solicita a alteração do status da ordem.
- **Exclusão:** solicita a remoção do registro.

As regras de negócio que dependem do estado da ordem são tratadas pelo banco de dados. A integração executa a operação e encaminha à interface o resultado ou a mensagem de erro retornada.

## 5. Integração com os demais módulos

O PI-GOS foi desenvolvido com responsabilidades distribuídas entre os integrantes. A integração funciona como a camada de comunicação entre a interface e os recursos de persistência, utilizando serviços e estruturas fornecidos pelos demais módulos.

| Módulo | Relação com a integração |
|---|---|
| Banco de dados | Fornece tabelas, procedures, view e regras utilizadas pelos repositórios. |
| Criptografia | Fornece operações de proteção e recuperação dos dados sensíveis utilizados nos fluxos de cadastro e autenticação. |
| Visual | Utiliza os métodos dos repositórios para realizar operações e apresentar os resultados ao usuário. |
| Integração | Conecta esses componentes, organiza o acesso aos dados e trata os resultados das operações. |

### 5.1 Integração com o banco de dados

A comunicação com o MySQL é realizada por meio do `MySqlConnector`.

Os repositórios utilizam comandos parametrizados para executar consultas e operações. Para determinados cadastros e exclusões, são chamadas procedures disponibilizadas pelo módulo de banco de dados.

A integração também utiliza a view `vw_ordens_detalhadas` para consultar informações completas das ordens de serviço.

O identificador do usuário logado é enviado em cada conexão por meio de `@gos_usuario_id`, permitindo que os mecanismos do banco relacionem operações ao usuário da aplicação.

### 5.2 Integração com a criptografia

A integração utiliza os métodos disponibilizados pelo módulo de criptografia quando precisa cadastrar, consultar ou autenticar informações protegidas.

Entre os pontos de comunicação estão:

- Proteção e recuperação dos e-mails;
- Proteção e recuperação dos telefones;
- Geração do identificador utilizado na busca por e-mail;
- Verificação das configurações necessárias para iniciar o sistema.

A implementação dos algoritmos e o gerenciamento interno das chaves não fazem parte da camada de integração.

### 5.3 Integração com a interface

As telas Windows Forms utilizam os métodos dos repositórios para executar as funcionalidades do sistema.

A integração foi organizada para que a interface não precise conhecer os comandos SQL, a estrutura interna das tabelas ou os detalhes de conexão.

O componente `Tema.Executar` participa do tratamento das operações realizadas pelas telas, encaminhando as exceções para a tradução disponibilizada por `Erros.Traduzir`.

Dessa maneira, a interface recebe resultados e mensagens adequados para apresentá-los ao usuário.

## 6. Configuração da integração

Para que a aplicação consiga se comunicar com o MySQL, é necessário configurar as variáveis de ambiente utilizadas por `Database.cs`.

| Variável | Obrigatória | Finalidade |
|---|---|---|
| `GOS_DB_USER` | Sim | Usuário utilizado pela aplicação para acessar o banco. |
| `GOS_DB_PASSWORD` | Sim | Senha da conta de acesso ao banco. |
| `GOS_DB_HOST` | Não | Endereço do servidor. Padrão: `localhost`. |
| `GOS_DB_PORT` | Não | Porta do servidor. Padrão: `3306`. |
| `GOS_DB_NAME` | Não | Nome do banco. Padrão: `gos`. |
| `GOS_DEBUG` | Não | Quando definido como `1`, habilita detalhes técnicos de erros durante o desenvolvimento. |

As variáveis relacionadas às chaves criptográficas também precisam estar configuradas para que o fluxo completo da aplicação funcione. Sua geração e seu gerenciamento pertencem ao módulo de criptografia.

### 6.1 Exemplo de configuração no PowerShell

```powershell
$env:GOS_DB_USER = "gos_app"
$env:GOS_DB_PASSWORD = "senha_configurada_no_mysql"

# Configurações opcionais
$env:GOS_DB_HOST = "localhost"
$env:GOS_DB_PORT = "3306"
$env:GOS_DB_NAME = "gos"
```

### 6.2 Execução da aplicação

Com o banco preparado e as variáveis de ambiente configuradas, a aplicação pode ser executada a partir da pasta do projeto:

```powershell
cd src/GOS_Visual
dotnet run
```

A aplicação realiza os procedimentos de inicialização, testa a conexão e inicia o fluxo de acesso.

## 7. Verificação da integração

A validação da integração consiste em verificar se a interface consegue executar operações por meio dos repositórios e se os resultados são corretamente tratados e apresentados.

| Verificação | Resultado esperado |
|---|---|
| Iniciar a aplicação com o MySQL disponível | Conexão estabelecida e inicialização concluída. |
| Iniciar sem a senha de conexão configurada | Mensagem indicando a configuração necessária e encerramento da aplicação. |
| Realizar login com credenciais válidas | Acesso à janela principal. |
| Realizar login com credenciais inválidas | Acesso recusado e tratamento da tentativa. |
| Atingir cinco tentativas incorretas | Bloqueio da conta por quinze minutos. |
| Cadastrar um cliente | Registro persistido e disponibilizado na listagem. |
| Consultar clientes | Exibição dos registros retornados pelo repositório. |
| Atualizar um cliente | Alterações persistidas no banco. |
| Abrir uma ordem de serviço | Nova ordem registrada e disponível para consulta. |
| Alterar o status de uma ordem | Resultado da operação apresentado pela interface. |
| Tentar realizar uma operação com o banco indisponível | Erro tratado sem exposição de detalhes internos ao usuário. |

Essas verificações permitem avaliar o funcionamento da comunicação entre as camadas, incluindo conexão, execução de operações, retorno de dados e tratamento de falhas.

## 8. Resultado da contribuição

A implementação da integração permitiu conectar a aplicação Windows Forms ao banco de dados MySQL, substituindo o armazenamento temporário em memória por operações persistentes.

Com a criação dos componentes `Database.cs`, `Repositories.cs`, `Models.cs` e `Erros.cs`, o acesso aos dados passou a ser centralizado e organizado em uma camada própria.

Como resultado, as telas passaram a utilizar métodos específicos para executar cadastros, consultas, atualizações, exclusões e autenticação, sem precisar acessar diretamente o banco de dados.

A integração também tornou possível coordenar a comunicação com os módulos de banco de dados e criptografia, permitindo que as diferentes partes do PI-GOS funcionassem em conjunto.

---

**Nome:** Enrico Marcolini Rosselló  
**Repositório:** https://github.com/P21642/PI-GOS
