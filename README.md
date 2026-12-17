# Desafio DIO - Laboratório de Cibersegurança

## Sobre o Projeto

Este projeto foi desenvolvido como parte dos estudos em Cibersegurança pela plataforma DIO (Digital Innovation One).

O objetivo foi realizar atividades práticas em um ambiente controlado de testes de invasão (Pentest), utilizando máquinas virtuais para análise de serviços e vulnerabilidades.

## Ambiente de Laboratório

- **Sistema Operacional de testes:** Kali Linux
- **Máquina vulnerável:** Metasploitable 2
- **Virtualização:** Oracle VirtualBox
- **Sistema hospedeiro:** Windows
- **Rede virtual:** Host-only

### Endereçamento IP

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

## Ferramentas Utilizadas

- Kali Linux
- Metasploitable 2
- VirtualBox
- Nmap

## Objetivos do Desafio

- Configurar um laboratório de Cibersegurança.
- Compreender a comunicação entre máquinas virtuais.
- Realizar reconhecimento de serviços.
- Praticar conceitos fundamentais de Pentest.
- Desenvolver conhecimentos em análise de vulnerabilidades.

## Atividades Práticas

### Configuração do laboratório

Foi realizada a configuração das máquinas virtuais Kali Linux e Metasploitable 2 no VirtualBox, utilizando uma rede Host-only para comunicação isolada entre os sistemas.

### Reconhecimento de rede

Foi utilizado o Nmap para realizar atividades de reconhecimento da máquina Metasploitable 2.

Comando utilizado:

```bash
nmap -sV 192.168.56.102
```

### Análise e aprendizado

Durante as atividades, foram explorados conceitos relacionados a:

- Reconhecimento de portas e serviços.
- Identificação de versões de serviços.
- Segurança de redes.
- Análise de vulnerabilidades em ambiente de laboratório.

## Aprendizados

A realização deste desafio contribuiu para o desenvolvimento de conhecimentos práticos em Linux, redes de computadores, virtualização e fundamentos de Cibersegurança.

## Aviso de Segurança

Todas as atividades foram realizadas em ambiente virtual controlado, exclusivamente para fins educacionais.

## Autor

**Rafael Henrique Nogueira Alves**

Estudante de Cibersegurança | Sistemas de Informação

