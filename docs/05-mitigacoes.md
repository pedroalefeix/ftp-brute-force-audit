# 05 — Análise de riscos e medidas de mitigação

## 1. Introdução

Nesta etapa foram analisados os resultados obtidos durante a auditoria do serviço FTP no ambiente Metasploitable 2.

O objetivo é identificar os riscos observados e apresentar recomendações para melhorar a segurança do serviço.

## 2. FTP sem criptografia

**Evidência:** o reconhecimento com Nmap identificou conexões de controle e dados em texto claro.

**Risco:** credenciais e informações transferidas podem ser interceptadas por indivíduos com acesso ao tráfego da rede.

**Mitigação:**
- Substituir FTP convencional por SFTP ou FTPS.
- Utilizar criptografia nas transferências.
- Restringir o acesso ao serviço por rede e firewall.

## 3. Autenticação anônima habilitada

**Evidência:** o servidor aceitou autenticação utilizando o usuário `anonymous`, retornando o código `230`.

O teste de listagem não apresentou arquivos ou diretórios. O envio de arquivo também foi recusado com o código `553`.

**Risco:** a autenticação anônima pode permitir acesso não autenticado a recursos disponibilizados pelo servidor.

**Mitigação:**
- Desabilitar autenticação anônima quando não for necessária.
- Restringir permissões de leitura e escrita.
- Isolar diretórios públicos dos dados internos.

## 4. Senha previsível

**Evidência:** durante o teste controlado com Medusa, a senha temporária `welcome123` foi identificada na lista de três senhas.

**Risco:** senhas previsíveis ou reutilizadas podem ser descobertas por tentativas automatizadas.

**Mitigação:**
- Utilizar senhas longas e exclusivas.
- Evitar sen