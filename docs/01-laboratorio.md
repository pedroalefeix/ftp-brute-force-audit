## Configuração da rede

As máquinas virtuais foram configuradas utilizando uma rede Host-only no VirtualBox, permitindo comunicação direta entre o ambiente de auditoria e o servidor vulnerável.

### Endereçamento IP

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.102 |
| Metasploitable 2 | 192.168.56.101 |

**Máscara de sub-rede:** 255.255.255.0

**Rede:** 192.168.56.0/24

### Verificação

No Kali Linux, foi utilizado o comando:

```bash
ip -br addr
```

O comando permitiu identificar a interface `eth0` e seu respectivo endereço IPv4.

No Metasploitable 2, foi identificado o endereço IP `192.168.56.101`.

A próxima verificação consiste em testar a conectividade entre as máquinas utilizando o protocolo ICMP (Ping).

# 01 — Preparação do Laboratório

## 1. Objetivo

Configurar um ambiente controlado para realizar testes de segurança em um serviço FTP, utilizando Kali Linux como máquina de auditoria e Metasploitable 2 como servidor vulnerável.

## 2. Ambiente utilizado

O laboratório foi desenvolvido utilizando duas máquinas virtuais no VirtualBox.

| Máquina | Função |
|---|---|
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Servidor de testes |

## 3. Configuração da rede

As máquinas foram conectadas por meio de uma rede Host-only, permitindo comunicação direta entre elas.

### Endereçamento IP

| Máquina | Interface | Endereço IP |
|---|---|---|
| Kali Linux | eth0 | 192.168.56.102 |
| Metasploitable 2 | eth0 | 192.168.56.101 |

**Máscara:** 255.255.255.0

**Rede:** 192.168.56.0/24

## 4. Verificação de conectividade

Para verificar a comunicação entre as máquinas, foi executado no Kali Linux:

```bash
ping -c 4 192.168.56.101
```

### Resultado obtido

- Pacotes transmitidos: 4
- Pacotes recebidos: 4
- Pacotes perdidos: 0
- Perda de pacotes: 0%
- Tempo médio: 7,568 ms

### Análise

O teste demonstrou que existe comunicação entre o Kali Linux e o Metasploitable 2.

A ausência de perda de pacotes indica que a conectividade básica entre as máquinas está funcionando corretamente.

## 5. Conclusão

A configuração do laboratório foi concluída com sucesso.

As duas máquinas estão conectadas por uma rede Host-only, permitindo a realização dos testes de auditoria FTP em ambiente isolado.

**Status:** Concluído.