# G.O.S. - Gestão de Ordens de Serviço

Aplicação desktop (Windows Forms, C#/.NET 8) para registrar, consultar e acompanhar
ordens de serviço, com banco de dados MySQL.

> Trabalho de faculdade - integra POO, banco de dados, criptografia e
> desenvolvimento de software seguro. Entrega: 30/11/2026.

## 1. Escopo da solução

O G.O.S. (Gestão de Ordens de Serviço) é um aplicativo desktop para uma equipe que presta serviços
técnicos (manutenção e instalação) registrar, consultar e acompanhar ordens de serviço. Como o sistema
guarda dados pessoais de clientes e funcionários, a segurança foi tratada como requisito desde o projeto
do banco, e não como um acréscimo no final.

**Perfis de acesso**

| Perfil          | O que pode fazer |
| --------------- | ---------------- |
| Administrador   | Tudo o que o usuário padrão faz, mais cadastrar e excluir usuários e corrigir ordens já concluídas ou canceladas. |
| Usuário padrão  | Entrar no sistema, cadastrar e editar clientes, abrir ordens de serviço e mudar o status das ordens em aberto. |

O primeiro usuário cadastrado no sistema é sempre administrador, para que exista alguém com permissão de
cadastrar os demais.

**Funcionalidades**

- **Login:** autenticação por e-mail e senha, com bloqueio temporário da conta após 5 tentativas erradas seguidas.
- **Usuários** (somente administrador): cadastro, listagem e exclusão. O último administrador não pode ser excluído nem rebaixado.
- **Clientes:** cadastro, edição e exclusão. O e-mail e o telefone são guardados cifrados.
- **Ordens de serviço:** abertura (sempre com status `aberto`), com cliente, responsável e tipo de serviço (`manutencao` ou `instalacao`), e acompanhamento do status (`aberto`, `em andamento`, `concluido`, `cancelado`).
- **Regras de negócio no banco:** ordem concluída ou cancelada só pode ser alterada por administrador, e a data de abertura nunca muda.
- **Auditoria:** inserções, alterações e exclusões de ordens, usuários, clientes e pessoas são registradas automaticamente, com o usuário do sistema e o usuário do banco que fez a operação.

## 2. Arquitetura

Aplicação desktop que conecta diretamente ao MySQL:

```
Usuário -> Telas (Windows Forms) -> Repositórios (C#) -> MySQL
```

_(Diagrama arquitetural com fronteiras de confiança: a preencher em `docs/`.)_

## 3. Tecnologias e dependências

- C# / .NET 8 (Windows Forms)
- MySQL 8.0.16 ou superior
- MySqlConnector (acesso ao MySQL)
- BCrypt.Net-Next (hash de senhas)
- System.Security.Cryptography (AesGcm, HMACSHA256 e RandomNumberGenerator)

## 4. Como compilar, instalar e executar

Pré-requisitos: Windows, .NET 8 SDK, MySQL 8.0.16+ (e MySQL Workbench, se quiser). Na primeira
compilação o `dotnet` baixa os pacotes (MySqlConnector e BCrypt.Net-Next), então é preciso internet.

1. **Criar o banco:** no Workbench, como `root`, executar `database/database.sql` e depois
   `database/triggers.sql`.
2. **Criar o usuário do banco da aplicação (`gos_app`):** copiar o bloco comentado no fim do
   `triggers.sql` para uma aba nova, remover os `--`, trocar `<definir_fora_do_repositorio>` por uma
   senha própria e executar como `root`. **Não salvar nem commitar a senha.**
   (Opcional: `database/testes_gos_app.sql` testa as permissões do `gos_app`.)
3. **Variáveis de ambiente** (PowerShell; valem só para a janela em que foram definidas):

   ```powershell
   $env:GOS_DB_USER     = "gos_app"
   $env:GOS_DB_PASSWORD = "a-senha-escolhida-no-passo-2"
   # opcionais (padrões: localhost, 3306, gos)
   # $env:GOS_DB_HOST = "localhost"; $env:GOS_DB_PORT = "3306"; $env:GOS_DB_NAME = "gos"
   ```

   **Criptografia (chaves):** o aplicativo usa duas chaves AES/HMAC de 32 bytes, em Base64, lidas de
   variáveis de ambiente (nunca ficam no código nem no banco). Elas precisam ser **diferentes** entre si
   e **guardadas com segurança**: sem elas, os e-mails e telefones já cadastrados não podem ser decifrados.
   Para gerar cada chave (rode duas vezes, uma para cada variável):

   ```powershell
   $b = New-Object byte[] 32
   [System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($b)
   [Convert]::ToBase64String($b)
   ```

   ```powershell
   $env:GOS_HMAC_KEY = "<valor gerado 1>"   # hash do e-mail (HMAC-SHA256)
   $env:GOS_AES_KEY  = "<valor gerado 2>"   # cifragem de e-mail e telefone (AES-256-GCM)
   ```

   > Para as chaves valerem sempre (e não só nesta janela), use
   > `[Environment]::SetEnvironmentVariable("GOS_HMAC_KEY","<valor>","User")` e o mesmo para `GOS_AES_KEY`,
   > e abra um PowerShell novo.

4. **Compilar e executar** (na mesma janela do PowerShell):

   ```
   cd src/GOS_Visual
   dotnet run
   ```

   No primeiro acesso (banco sem usuários) abre a tela de cadastro do administrador; depois, o login.
   Para ver detalhes de erros do banco durante o desenvolvimento: `$env:GOS_DEBUG = "1"`.

## 5. Estrutura do repositório

| Pasta                | Conteúdo                                                         |
| -------------------- | ---------------------------------------------------------------- |
| `src/GOS_Visual`     | Aplicação desktop (versão final)                                 |
| `database`           | Esquema do banco (tabelas, triggers, view, procedures)           |
| `docs`               | Relatório técnico, modelagem de ameaças, relatórios de segurança |
| `legado/GOS_Console` | Primeira versão em console, só como referência                   |

## 6. Segurança

A segurança foi organizada em camadas: se uma falhar, a seguinte ainda protege os dados.

| Ameaça | Controle | Onde está |
| ------ | -------- | --------- |
| Vazamento ou roubo do banco de dados | E-mail e telefone cifrados com AES-256-GCM (nonce aleatório por valor, com tag de autenticação). Senhas guardadas só como hash BCrypt. | `Cripto.cs`, `Repositories.cs` |
| Descobrir quem tem determinado e-mail sem as chaves | E-mail único e busca de login por `email_hash`, um HMAC-SHA256 com chave própria, diferente da chave do AES. | `Cripto.cs`, `database/database.sql` |
| Chaves expostas no código ou no Git | As duas chaves de 32 bytes, geradas com gerador aleatório criptográfico, ficam em variáveis de ambiente (`GOS_AES_KEY`, `GOS_HMAC_KEY`). O programa não abre se faltarem ou se forem iguais. O Gitleaks não achou segredos no histórico. | `Cripto.cs`, `.gitignore`, `docs/seguranca.md` |
| Adulteração dos dados cifrados | O AES-GCM autentica o dado: se alguém alterar o valor no banco, a decifragem falha, sem devolver texto parcial. | `Cripto.cs` |
| Adivinhação de senhas | Bloqueio de 15 minutos após 5 falhas seguidas, contado no banco. Quando o e-mail não existe, o tempo de resposta é igualado com um hash falso. | `Repositories.cs` |
| Injeção de SQL | Todas as consultas usam parâmetros. A análise estática (Semgrep) não encontrou achados. | `Database.cs`, `Repositories.cs` |
| Aplicativo com acesso demais ao banco | O aplicativo usa o usuário `gos_app`, sem privilégio de administrador: não altera a estrutura, não cria usuários e só lê o log. O script `database/testes_gos_app.sql` comprova o que é permitido e o que é negado. | `database/triggers.sql` |
| Apagar ou alterar rastros | `log_auditoria` só é escrita por triggers; o `gos_app` não consegue inserir, alterar nem apagar. O log nunca guarda e-mail, telefone ou hash de senha. | `database/triggers.sql` |
| Uso indevido por conta comum | Regras em triggers (que valem mesmo fora do aplicativo): só administrador corrige ordem fechada, o último administrador não pode ser excluído ou rebaixado, a data de abertura é imutável. | `database/triggers.sql` |
| Vazamento de detalhes em mensagens de erro | Os erros do banco são traduzidos para mensagens genéricas. Detalhes técnicos só aparecem com `GOS_DEBUG` ligado. | `Erros.cs` |
| Interceptação da conexão com o banco | Conexão com `SslMode=Required` quando o banco não é local, e `Preferred` no `localhost`. | `Database.cs` |
| Vulnerabilidade em dependência | O MySqlConnector foi atualizado de 2.3.7 para 2.6.2 (GHSA-473q-m89c-ghf8) e o analisador SecurityCodeScan passou a rodar em todo build. | `GOS.csproj`, `docs/seguranca.md` |

**Documentos**

- [Relatório de análise de segurança](docs/seguranca.md): análise estática, segredos, dependências e revisão manual do código.
- [Diagrama do banco (MER)](docs/MER%20PI-GOS.png)
- [Triggers, decisões de projeto e limitações do banco](docs/triggers%2C%20decis%C3%B5es%20e%20limita%C3%A7%C3%B5es.pdf)

**Limitações conhecidas**

- **TLS no `localhost`:** com o banco na mesma máquina, a conexão usa `Preferred` (cifra se o servidor oferecer, mas sem verificar o certificado). Para um banco remoto, é preciso configurar uma CA e usar `VerifyCA`.
- **Identificação do usuário no log:** o id do usuário logado é informado pelo aplicativo (`@gos_usuario_id`). Quem tiver acesso direto ao banco com a conta `gos_app` poderia informar outro id. O campo `usuario_db` do log continua mostrando a conta real do MySQL.
- **Perda das chaves:** sem `GOS_AES_KEY` e `GOS_HMAC_KEY`, os dados cifrados não podem ser lidos e o login por e-mail deixa de funcionar. As chaves precisam de cópia segura fora do repositório.
- **Administrador do MySQL:** quem tem a conta `root` pode alterar triggers e o log; a proteção vale para a conta do aplicativo.
- **E-mail único por pessoa:** quem já é cliente não pode ser cadastrado como usuário com o mesmo e-mail.

Regra do repositório: senhas, chaves e certificados **nunca** são commitados
(ver `.gitignore`).


## 7. Equipe

| Integrante                              | RA        | Área                 |
| --------------------------------------- | --------- | -------------------- |
| _(Matheus Hofstetter Trevisan Pereira)_ | 25021642  | Banco de dados       |
| _(Enrico Marcolini Rosselló)_           | 25021062  | Integração           |
| _(Luan Victor Fuzinatto)_               | 25005577  | Criptografia         |
| _(Gabriel Montagner Ferraz de Toledo)_  | preencham | Visual               |
| _(Caetano Bertoni Squarcini Vicco)_     | 25022360  | Análise de segurança |

## 8. Convenções de Git

- `main` só recebe código via Pull Request revisado por outra pessoa.
- Uma branch por área: `feat/banco`, `feat/integracao`, `feat/cripto`,
  `feat/visual`, `docs/seguranca`.
- Mensagens de commit começam pela área, por exemplo:
  `banco: adiciona trigger de auditoria em ordem_servicos`.
- Cada pessoa faz commit do próprio trabalho. Sem `push --force` e sem
  reescrever histórico.
- Nos Pull Requests, usar "Merge commit" ou "Rebase and merge" (não "Squash"),
  para manter os commits individuais.
