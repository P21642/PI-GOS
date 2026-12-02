# Relatório de Análise de Segurança — PI-GOS

## 1. Resumo e escopo

A análise combinou ferramentas automáticas e revisão manual do projeto principal (`src/GOS_Visual`) e resultou em duas alterações no app: a atualização do **MySqlConnector** de 2.3.7 para 2.6.2, que corrige a vulnerabilidade **GHSA-473q-m89c-ghf8**, e a inclusão do analisador **SecurityCodeScan**, que passa a checar problemas de segurança a cada compilação. As demais verificações não encontraram vulnerabilidades.

A análise foi feita de forma local, em um clone do repositório. O Git rastreou 26 arquivos, em dois projetos: `src/GOS_Visual` e `legado/GOS_Console`.

## 2. Processos realizados

### 2.1 Análise estática com Semgrep via Docker

Foram realizadas duas execuções: a configuração `auto` (80 regras em 26 arquivos) e os conjuntos `p/csharp`, `p/owasp-top-ten` e `p/security-audit` (34 regras).

**Resultado:** 0 findings nas duas.

### 2.2 Segredos com Gitleaks e Trivy

O Gitleaks analisou os 17 commits do histórico completo e resultou em: *no leaks found*.

No Trivy, o scanner de segredos rodou dentro do projeto sem achados. Os scanners de vulnerabilidades e de configuração não encontraram arquivos para analisar, então a verificação de dependências foi feita com o `dotnet list`.

### 2.3 Dependências NuGet

Para checar as dependências do projeto foi usado o comando:

```bash
dotnet list package --vulnerable --include-transitive
```

O comando lista os pacotes com falhas de segurança conhecidas, incluindo as dependências indiretas, e apontou o MySqlConnector 2.3.7 (aviso NU1902, gravidade moderada).

A correção da falha existe desde a versão 2.6.1, então o app foi atualizado para a 2.6.2. A 3.0.0 não foi usada porque é uma versão principal nova e pode quebrar o código existente. Depois da atualização, a busca por vulnerabilidades foi rodada de novo e não apontou nenhum pacote vulnerável, e o aviso NU1902 deixou de aparecer no build.

### 2.4 Análise do aviso GHSA-473q-m89c-ghf8

O aviso trata de uma falha do MySqlConnector 2.3.7. O app se conecta ao MySQL por uma conexão protegida (TLS) e, em uma configuração específica, essa versão enviava a senha do banco antes de terminar de conferir se o canal era confiável. Um atacante posicionado entre o app e o banco poderia se passar pelo servidor e capturar a senha. Isso só acontecia quando três condições valiam juntas: o `SslMode` era `VerifyCA` ou `VerifyFull`, não havia certificado de CA configurado (opção `SslCa`) e a senha não era vazia.

O app usa `Preferred` (banco local) ou `Required` (banco remoto), que não fazem a verificação de certificado envolvida na falha, e conexões locais também não são afetadas. Por isso não havia risco real. A falha foi corrigida na versão 2.6.1, e o app foi atualizado para a 2.6.2 mesmo assim, para ficar protegido caso o `SslMode` seja alterado no futuro.

### 2.5 Analisador SecurityCodeScan

Instalado o SecurityCodeScan e feito o build com a opção `no-incremental`, repetido várias vezes: nenhum aviso SCS.

Para confirmar que o analisador estava funcionando, foi criado um arquivo temporário que provocava propositalmente um erro. O build gerou o aviso **SCS0006** (função de hash fraca), o que confirma que os builds limpos anteriores são confiáveis. O arquivo serviu só ao teste e foi deletado logo em seguida, não sendo commitado ao GitHub.

## 3. Revisão manual do código

A revisão usou buscas com `grep` e a leitura dos arquivos `Database.cs`, `Repositories.cs`, `Cripto.cs`, `Program.cs`, `Erros.cs` e dos scripts SQL.

### 3.1 Acesso ao banco e SQL injection

Existe um único `new MySqlConnection` por projeto, em `Database.cs`. Todas as chamadas a `Database.Open()` usam `using var`, e o método descarta a conexão se a abertura falhar.

Buscas por interpolação, concatenação e `string.Format` com SQL não encontraram nada. O helper `Database.Cmd` recebe os valores como parâmetros.

O único ponto dinâmico é `Repositories.cs`, linha 317 (`SelectBase` mais `where`). O método `Consultar` é privado, `SelectBase` é constante e as três chamadas passam textos fixos, com os valores em parâmetro.

A única transação é revertida automaticamente em caso de erro.

### 3.2 Login e senhas

Quando o e-mail não existe, o app verifica contra um hash falso para igualar o tempo de resposta.

O bloqueio de conta fica no banco: 5 falhas seguidas bloqueiam por 15 minutos, com contagem atômica em SQL e reset ao acertar a senha. Com a conta bloqueada, o app mostra uma mensagem específica sem verificar a senha.

### 3.3 Histórico do Git

Buscas por linhas alteradas em arquivos `.cs`, `.config`, `.json`, `.sql`, `.md`, `.txt` e `.yml` encontraram apenas placeholders, a leitura de variáveis de ambiente e textos de interface.

Nenhum arquivo `.env`, `.pem`, `.key`, `.pfx`, `.p12` ou `id_rsa` passou pelo histórico, e nenhuma chave de 32 bytes em Base64 foi encontrada.

Arquivos de build (`bin` e `obj`) foram versionados no passado e depois removidos, sem segredos.
