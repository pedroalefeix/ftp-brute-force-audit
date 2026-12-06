# FTP Security Audit — Kali Linux e Medusa

## Sobre o projeto

Este projeto tem como objetivo realizar uma auditoria de segurança em um serviço FTP utilizando Kali Linux, Medusa e Metasploitable 2.

A proposta consiste em construir um laboratório controlado para estudar vulnerabilidades relacionadas à autenticação FTP, com foco em ataques de força bruta (*Brute Force*).

Durante o desenvolvimento, serão realizados testes de reconhecimento, análise de autenticação, simulação controlada de tentativas de acesso e avaliação das medidas de proteção.

## Objetivos

- Compreender o funcionamento do protocolo FTP.
- Identificar serviços FTP disponíveis em um ambiente controlado.
- Investigar vulnerabilidades relacionadas à autenticação.
- Compreender o funcionamento de ataques de força bruta.
- Utilizar Medusa para auditoria de credenciais.
- Analisar evidências e registros de autenticação.
- Propor medidas para fortalecer a segurança do serviço.

## Ferramentas utilizadas

- Kali Linux
- Metasploitable 2
- Medusa
- Nmap
- VirtualBox

## Ambiente de testes

O laboratório será composto por duas máquinas virtuais conectadas por uma rede Host-only:

- Kali Linux: máquina utilizada para auditoria.
- Metasploitable 2: servidor vulnerável utilizado como alvo autorizado.

## Escopo e autorização

Todos os testes serão realizados exclusivamente em ambiente virtual próprio e isolado.

Nenhum endereço IP, servidor ou serviço de terceiros será utilizado nos experimentos.

## Resultados esperados

Demonstrar como configurações inadequadas de autenticação podem comprometer um serviço FTP e apresentar recomendações práticas para reduzir os riscos identificados.
