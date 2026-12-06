# 6. Conclusão da Auditoria FTP

## Objetivo

O objetivo deste projeto foi realizar uma auditoria de segurança em um serviço FTP dentro de um laboratório virtual isolado, utilizando Kali Linux, Metasploitable 2, Nmap e Medusa.

## Resultados obtidos

Durante a auditoria, foram identificados os seguintes pontos:

1. **Serviço FTP identificado:** o Nmap detectou o serviço FTP na porta TCP 21, utilizando vsftpd 2.3.4.
2. **Acesso anônimo habilitado:** foi possível autenticar no servidor utilizando o usuário `anonymous`.
3. **Listagem de diretório:** o comando `ls` não apresentou arquivos no diretório testado.
4. **Restrição de escrita:** o servidor recusou o envio de arquivo pelo usuário anônimo, retornando o código `553`.
5. **Autenticação de usuário local:** o usuário de laboratório `auditoria` conseguiu autenticar no serviço FTP.
6. **Auditoria de senha:** o Medusa identificou a senha de teste utilizada pela conta `auditoria`, demonstrando o risco de credenciais fracas.

## Vulnerabilidades e riscos observados

- Utilização de FTP sem criptografia, permitindo que credenciais e dados possam ser interceptados por alguém com acesso adequado à rede.
- Acesso anônimo habilitado, que deve ser avaliado conforme a necessidade do serviço e as permissões concedidas.
- Utilização de uma senha de teste fraca, identificada durante a auditoria.
- Uso de uma versão antiga do vsftpd, que merece investigação e atualização. A identificação da versão pelo banner, isoladamente, não comprova que o binário esteja comprometido.

## Recomendações

- Substituir FTP sem criptografia por SFTP ou FTPS.
- Desabilitar o acesso anônimo quando não for necessário.
- Utilizar senhas fortes e exclusivas.
- Aplicar atualizações de segurança e manter o servidor atualizado.
- Restringir permissões de leitura e escrita.
- Monitorar tentativas de autenticação e implementar mecanismos contra tentativas repetidas.
- Realizar auditorias periódicas.

## Considerações finais

O projeto permitiu praticar reconhecimento de serviços, análise de autenticação, verificação de permissões e auditoria controlada de senhas.

Todos os testes foram realizados em ambiente virtual próprio e isolado, com finalidade educacional.

O laboratório demonstrou como configurações inadequadas e credenciais fracas podem aumentar a exposição de um serviço FTP.