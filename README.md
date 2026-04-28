# Projeto de Laboratório de Cybersecurity - DIO

## 🛡️ Descrição do Projeto
Este repositório contém a documentação da configuração de um ambiente de Pentest utilizando o VirtualBox. O objetivo foi estabelecer uma conexão segura entre uma máquina atacante (Kali Linux) e uma máquina alvo (Metasploitable 2).

## 🛠️ Tecnologias Utilizadas
* **Kali Linux:** Sistema operacional para testes de invasão.
* **Metasploitable 2:** Máquina virtual intencionalmente vulnerável.
* **VirtualBox:** Hypervisor para gestão das VMs.

## ⚙️ Configurações Realizadas
Durante o desafio, foram superados os seguintes obstáculos técnicos:
1. **Rede:** Configuração de "Placa de Rede Exclusiva de Hospedeiro" (Host-Only) para isolamento do ambiente.
2. **Armazenamento:** Reatribuição de discos virtuais (.vdi e .vmdk) após movimentação de diretórios.
3. **Teclado:** Configuração do layout ABNT2 no Kali Linux.

## 🔍 Testes de Conectividade
Foi realizado o teste de comunicação entre as máquinas através do comando:
`ping -c 3 [IP_DO_ALVO]`

## 📂 Estrutura do Repositório
* `/images`: Capturas de ecrã dos testes e configurações.
* `README.md`: Documentação principal.
