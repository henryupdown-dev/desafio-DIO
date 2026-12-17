# Desafio DIO - Laboratório de Cibersegurança e Pentest

## Sobre o Projeto

Este projeto foi desenvolvido como parte dos meus estudos em Cibersegurança pela plataforma DIO (Digital Innovation One).

O objetivo foi construir e executar um laboratório prático de Pentest (Testes de Invasão), utilizando máquinas virtuais em ambiente controlado para estudar técnicas de reconhecimento, enumeração, análise de serviços e identificação de vulnerabilidades.

Durante as atividades, foram utilizadas diferentes ferramentas de segurança disponíveis no Kali Linux, permitindo aplicar na prática os conhecimentos apresentados nas aulas.

## Ambiente de Laboratório

| Componente | Descrição |
|---|---|
| Sistema operacional de testes | Kali Linux |
| Máquina vulnerável | Metasploitable 2 |
| Virtualização | Oracle VirtualBox |
| Sistema hospedeiro | Windows |
| Configuração de rede | Host-only (Somente para o anfitrião) |

### Endereçamento IP

| Máquina | Endereço IP |
|---|---|
| Kali Linux | 192.168.56.101 |
| Metasploitable 2 | 192.168.56.102 |

A comunicação entre as máquinas foi configurada por meio de uma rede isolada Host-only, permitindo a realização dos testes dentro do ambiente virtual.

## Ferramentas Utilizadas

- **Kali Linux:** sistema operacional utilizado para as atividades de segurança.
- **Metasploitable 2:** máquina virtual propositalmente vulnerável para treinamento.
- **Nmap:** reconhecimento de portas, serviços e versões.
- **DVWA:** aplicação web vulnerável utilizada para estudos de segurança de aplicações.
- **Medusa:** ferramenta utilizada em exercícios de auditoria de autenticação.
- **FTP:** estudo de serviços de transferência de arquivos e autenticação.
- **SMBclient:** interação com compartilhamentos de arquivos SMB.
- **Enum4linux:** enumeração de informações relacionadas a serviços SMB.

## Objetivos do Desafio

- Configurar um laboratório de Cibersegurança.
- Compreender a comunicação entre máquinas virtuais.
- Realizar reconhecimento de portas e serviços.
- Identificar versões de serviços disponíveis.
- Praticar técnicas de enumeração.
- Estudar mecanismos de autenticação.
- Analisar vulnerabilidades em aplicações web.
- Desenvolver conhecimentos práticos em Pentest.

## Atividades Práticas

### 1. Configuração do Laboratório

Instalação e configuração das máquinas virtuais Kali Linux e Metasploitable 2 no Oracle VirtualBox. 
![Configuração Kali Linux](imagens/Kali_REDE_Host_Only.png)

![Configuração Metasploitable](imagens/Metasploitalbe2_REDE_Host_Only.png)

### Evidências da Configuração de Rede

Foi configurada uma rede Host-only para permitir a comunicação entre as máquinas em ambiente isolado.

### 2. Reconhecimento de Rede com Nmap

Utilização do Nmap para identificar portas abertas, serviços disponíveis e suas respectivas versões.

Comando utilizado:

```bash
nmap -sV 192.168.56.102
```

### 3. Análise de Aplicações Web com DVWA

Utilização do Damn Vulnerable Web Application (DVWA) para estudar vulnerabilidades de aplicações web e compreender os riscos relacionados à segurança dessas aplicações.

### 4. Auditoria de Autenticação com Medusa

Realização de exercícios práticos para compreender mecanismos de autenticação, testar a resistência de credenciais e estudar os riscos associados a senhas fracas.

### 5. Análise de Serviços FTP

Estudo do serviço FTP, seus mecanismos de autenticação e dos riscos relacionados à exposição de credenciais.

### 6. Enumeração SMB com SMBclient e Enum4linux

Utilização do SMBclient e Enum4linux para estudar compartilhamentos de rede, identificar informações disponibilizadas por serviços SMB e compreender possíveis exposições de informações.

## Evidências do Laboratório

As capturas de tela das atividades práticas estão organizadas na pasta `imagens/` deste repositório.

As evidências incluem:

- Configuração do laboratório Kali Linux e Metasploitable 2.
- Reconhecimento com Nmap.
- Atividades práticas com DVWA.
- Exercícios de auditoria de autenticação com Medusa.
- Análise de serviços FTP.
- Enumeração de informações com SMBclient e Enum4linux.

  ### Evidência de Configuração e Comunicação da Rede

Foi realizada a configuração de rede Host-only no VirtualBox, permitindo a comunicação entre o Kali Linux e o Metasploitable 2.

Endereços IP utilizados:

- Kali Linux: `192.168.56.101`
- Metasploitable 2: `192.168.56.102`

As capturas de tela demonstram as configurações de rede de ambas as máquinas virtuais e a identificação dos respectivos endereços IP.

**Evidências:**

![Configuração de rede do Kali Linux](images/Kali_REDE_Host_Only.png)

![Configuração de rede do Metasploitable](images/Metasploitalbe2_REDE_Host_Only.png)

## Aprendizados

O desenvolvimento deste laboratório proporcionou experiência prática em:

- Administração básica de sistemas Linux.
- Virtualização e configuração de redes.
- Reconhecimento de serviços e portas.
- Enumeração de informações.
- Fundamentos de segurança de aplicações web.
- Análise de mecanismos de autenticação.
- Identificação e compreensão de vulnerabilidades.

Além do conhecimento técnico, as atividades contribuíram para desenvolver a capacidade de investigação, análise e resolução de problemas relacionados à segurança da informação.

## Aviso de Segurança

Todas as atividades foram realizadas em ambiente virtual controlado, com finalidade exclusivamente educacional.

As ferramentas e técnicas apresentadas neste projeto devem ser utilizadas somente em sistemas próprios ou mediante autorização expressa para testes de segurança.

**Observação sobre os arquivos de credenciais**

Os arquivos de usuários e senhas presentes neste repositório foram gerados artificialmente para fins exclusivamente didáticos, durante os exercícios práticos de auditoria e testes de autenticação com a ferramenta Medusa.

Nenhuma credencial real ou de terceiros foi utilizada. Todas as atividades foram realizadas em ambiente virtual controlado.

## Autor

**Rafael Henrique Nogueira Alves**

Estudante de Cibersegurança | Sistemas de Informação

[GitHub](https://github.com/henryupdown-dev)
