# 02 — Reconhecimento do Servidor FTP

## 1. Objetivo

Identificar o serviço FTP em execução no Metasploitable 2, verificar sua disponibilidade e descobrir a versão do software utilizado.

## 2. Identificação do serviço

Foi utilizado o Nmap para realizar uma análise específica da porta TCP 21.

### Comando executado

```bash
nmap -sV -p 21 192.168.56.101
```

### Resultado

| Informação | Resultado |
|---|---|
| Endereço IP | 192.168.56.101 |
| Porta | 21/TCP |
| Estado | Open |
| Serviço | FTP |
| Software | vsftpd |
| Versão | 2.3.4 |
| Sistema identificado | Unix |

## 3. Análise técnica

O reconhecimento identificou o serviço FTP ativo na porta TCP 21, utilizando o software vsftpd na versão 2.3.4.

Essa versão possui uma associação histórica com a vulnerabilidade CVE-2011-2523, relacionada a uma distribuição comprometida do software.

Entretanto, a identificação da versão não é suficiente para confirmar a presença dessa vulnerabilidade.

## 4. Próxima investigação

Será realizada uma análise das configurações disponibilizadas pelo servidor, incluindo:

- Verificação de autenticação anônima.
- Identificação de informações do sistema.
- Análise das possibilidades de autenticação.

## 5. Conclusão parcial

O serviço FTP está ativo e acessível na máquina Metasploitable 2.

A identificação do vsftpd 2.3.4 representa um ponto de atenção para a auditoria e justifica uma investigação mais aprofundada.

## 6. Análise das informações do servidor FTP

Para aprofundar o reconhecimento do serviço FTP, foram utilizados dois scripts NSE (Nmap Scripting Engine):

- `ftp-anon`: verifica a possibilidade de autenticação anônima.
- `ftp-syst`: consulta informações disponibilizadas pelo servidor FTP.

### Comando executado

```bash
nmap -p 21 --script ftp-anon,ftp-syst 192.168.56.101
```

### Resultado obtido

```text
PORT   STATE SERVICE
21/tcp open  ftp
| ftp-syst:
|   STAT:
| FTP server status:
|      Connected to 192.168.56.102
|      Logged in as ftp
|      TYPE: ASCII
|      No session bandwidth limit
|      Session timeout in seconds is 300
|      Control connection is plain text
|      Data connections will be plain text
|      vsFTPd 2.3.4 - secure, fast, stable
|_End of status
|_ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

### 6.1. Informações identificadas

O script `ftp-syst` retornou informações sobre o estado da sessão FTP.

| Informação | Resultado |
|---|---|
| Endereço do cliente conectado | 192.168.56.102 |
| Usuário da sessão | ftp |
| Tipo de transferência | ASCII |
| Limite de largura de banda | Não informado |
| Timeout da sessão | 300 segundos |
| Conexão de controle | Texto sem criptografia |
| Conexão de dados | Texto sem criptografia |
| Software | vsFTPd 2.3.4 |

### 6.2. Análise das informações

**Conexão de controle sem criptografia**

O servidor informa que a conexão de controle é realizada em texto simples (*plain text*).

Essa conexão é responsável pela comunicação de comandos e respostas entre o cliente e o servidor FTP.

Em um ambiente sem proteção adicional, informações transmitidas podem ficar expostas à interceptação.

**Conexão de dados sem criptografia**

O servidor também informa que as conexões de dados não utilizam criptografia.

Isso representa um risco à confidencialidade dos arquivos transferidos, pois o conteúdo pode ser interceptado por alguém com capacidade de monitorar o tráfego da rede.

**Timeout da sessão**

O servidor informa um tempo limite de sessão de 300 segundos, equivalente a cinco minutos.

Esse parâmetro está relacionado ao encerramento de sessões por inatividade.

**Tipo de transferência ASCII**

O servidor informa que a sessão consultada utiliza o tipo de transferência ASCII, destinado à transferência de arquivos de texto.

## 7. Verificação de autenticação anônima

O script `ftp-anon` identificou que o servidor permite autenticação utilizando o usuário anônimo.

### Resultado obtido

```text
ftp-anon: Anonymous FTP login allowed (FTP code 230)
```

### Interpretação

O código FTP 230 indica que a autenticação foi realizada com sucesso.

Isso demonstra que o servidor permite estabelecer uma sessão FTP sem utilizar uma conta individual convencional.

### Riscos de segurança

A autenticação anônima pode representar riscos quando não existe uma necessidade operacional para sua utilização ou quando as permissões concedidas não estão adequadamente restritas.

Entre os riscos potenciais estão:

- Exposição de arquivos disponíveis no servidor.
- Acesso não autorizado a informações.
- Possibilidade de download de arquivos sem identificação individual.
- Envio de arquivos, caso as permissões de escrita estejam habilitadas.

É importante destacar que o reconhecimento realizado não comprova que todas essas possibilidades estejam disponíveis. As permissões efetivas ainda precisam ser verificadas.

## 8. Avaliação preliminar de segurança

Com base nos resultados obtidos, foram identificados os seguintes pontos:

| Item analisado | Resultado | Avaliação |
|---|---|---|
| Serviço FTP | Ativo | Identificado |
| Porta TCP 21 | Aberta | Exposta no laboratório |
| Software | vsFTPd 2.3.4 | Requer investigação |
| Autenticação anônima | Permitida | Ponto de atenção |
| Criptografia de controle | Ausente | Risco de confidencialidade |
| Criptografia de dados | Ausente | Risco de confidencialidade |
| Timeout | 300 segundos | Informação identificada |

### Observação sobre a versão do software

A versão vsFTPd 2.3.4 possui associação histórica com a vulnerabilidade CVE-2011-2523, relacionada a uma distribuição comprometida do software.

Entretanto, a identificação da versão pelo Nmap não comprova que a instalação utilizada no laboratório contenha essa vulnerabilidade.

Uma investigação específica seria necessária para confirmar sua presença.

Referência: https://nvd.nist.gov/vuln/detail/CVE-2011-2523

## 9. Recomendações preliminares

Com base nas informações identificadas, são recomendadas as seguintes medidas:

1. Desabilitar o acesso anônimo caso não seja necessário.
2. Restringir permissões de leitura e escrita dos usuários FTP.
3. Substituir o FTP tradicional por SFTP ou FTPS em ambientes reais.
4. Utilizar versões atualizadas e confiáveis do software servidor.
5. Aplicar políticas de senhas fortes.
6. Monitorar tentativas de autenticação e acessos realizados.

## 10. Conclusão parcial

O reconhecimento do servidor FTP permitiu identificar o serviço ativo na porta TCP 21, utilizando vsFTPd 2.3.4.

A análise também confirmou a possibilidade de autenticação anônima e identificou que as conexões de controle e transferência de dados são realizadas sem criptografia.

Essas características representam pontos importantes para a continuidade da auditoria.

Na próxima etapa, será realizada uma conexão manual com o servidor FTP para verificar o comportamento da autenticação anônima e investigar os diretórios e permissões disponibilizados.