# 03 — Análise manual do serviço FTP

## 1. Objetivo

Verificar manualmente se o servidor FTP permite autenticação anônima e identificar quais informações e diretórios ficam acessíveis após o login.

## 2. Procedimento

Foi executado no Kali Linux:

```bash
ftp 192.168.56.101
```

Durante a autenticação, foi utilizado o usuário `anonymous`, sem informar uma senha.

Após o login, foram executados:

```ftp
pwd
ls
bye
```

## 3. Resultados

O servidor apresentou a seguinte resposta:

```text
220 (vsFTPd 2.3.4)
331 Please specify the password.
230 Login successful.
Remote system type is UNIX.
Remote directory: /
226 Directory send OK.
221 Goodbye.
```

A autenticação anônima foi aceita pelo servidor, conforme indicado pelo código FTP `230`.

O comando `pwd` identificou o diretório remoto atual como `/`.

O comando `ls` foi concluído com sucesso, mas não apresentou arquivos ou diretórios na listagem.

## 4. Análise de segurança

A possibilidade de autenticação anônima representa um risco potencial quando o acesso público não é necessário ou quando as permissões dos diretórios não estão adequadamente configuradas.

Neste teste, foi confirmada a autenticação anônima, mas não foi identificada exposição de arquivos na listagem realizada.

Ainda é necessário avaliar as permissões efetivas de leitura e escrita antes de determinar o impacto dessa configuração.

## 5. Conclusão parcial

O servidor FTP permite login anônimo e utiliza uma conexão sem criptografia, conforme identificado anteriormente pelo Nmap.

Essas configurações merecem atenção em uma auditoria de segurança, especialmente em ambientes que armazenam informações sensíveis.

## 6. Teste de envio de arquivos

### Objetivo

Verificar se o usuário anônimo possui permissão para enviar arquivos ao servidor FTP.

### Procedimento

Foi criado um arquivo local de teste no Kali Linux:

```bash
echo "Teste de auditoria FTP" > teste-ftp.txt
```

Após estabelecer uma conexão FTP e autenticar com o usuário `anonymous`, foi executado:

```ftp
put teste-ftp.txt
```

### Resultado

O servidor retornou:

```text
local: teste-ftp.txt remote: teste-ftp.txt
553 Could not create file.
```

### Análise

O código `553` indica que o servidor não conseguiu criar o arquivo remoto.

Portanto, o envio de arquivos pelo usuário anônimo foi recusado no diretório testado.

### Conclusão

O servidor permite autenticação anônima, mas não permite que esse usuário envie arquivos para o diretório remoto testado.

Essa configuração restringe operações de escrita não autenticadas, embora a disponibilização de login anônimo ainda deva ser avaliada conforme a finalidade do serviço.

## 7. Teste de autenticação com usuário local

### Objetivo

Verificar se uma conta local do sistema consegue autenticar-se no serviço FTP.

### Conta utilizada

- Usuário: `auditoria`
- Senha: redefinida previamente no servidor Metasploitable 2.
- Cliente: Kali Linux.
- Servidor: `192.168.56.101`.

### Resultado

Após informar as credenciais, o servidor retornou:

```text
331 Please specify the password.
230 Login successful.
```

### Análise

A autenticação da conta local `auditoria` foi aceita pelo serviço FTP.

Isso demonstra que o servidor permite autenticação tanto anônima quanto por uma conta local válida.

A senha foi mantida em sigilo e não foi incluída nesta documentação.