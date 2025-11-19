# Desafio de Projeto: Criando uma Máquina Virtual no Microsoft Azure

## Descrição
Este projeto documenta o passo a passo e os aprendizados adquiridos durante o laboratório prático da **DIO** (Digital Innovation One), focado na criação e configuração de uma **Máquina Virtual (VM)** no ambiente Azure. O objetivo foi entender na prática o conceito de IaaS (Infraestrutura como Serviço).

## Etapas do Laboratório

### 1. Configurações Básicas (Basics)
A primeira etapa envolveu a definição dos parâmetros principais da VM:
* **Subscription & Resource Group:** Criação de um Grupo de Recursos para organizar logicamente os ativos deste laboratório.
* **Nome da VM:** Definição de um hostname único.
* **Região:** Seleção da região (Ex: *East US* ou *Canada Central*) considerando a latência.
* **Imagem (OS):** Escolha do sistema operacional **Windows Server 2019 Datacenter** (ou 2022).
* **Tamanho (Size):** Seleção de um tamanho econômico para testes (Ex: *Standard_B1s* ou *D2s_v3*).

### 2. Disco e Armazenamento
* Configuração do tipo de disco (SSD ou HDD) para o Sistema Operacional, balanceando performance e custo.

### 3. Rede (Networking)
Esta etapa é crucial para a conectividade:
* **Virtual Network (VNet):** Criação da rede virtual isolada.
* **Public IP:** Atribuição de um IP público para acesso externo.
* **Network Security Group (NSG):** Configuração de regras de firewall.
    * *Regra de Entrada:* Liberação da porta **RDP (3389)** para permitir o acesso remoto ao servidor Windows.

### 4. Gerenciamento e Monitoramento
* **Auto-shutdown:** Configuração para desligamento automático da VM em horário específico. Isso é uma prática essencial de **FinOps** para evitar cobranças desnecessárias quando o recurso não está em uso.

## Conectando à VM
Após a implantação (deployment), realizei o teste de conexão:
1.  Download do arquivo `.rdp` via Portal do Azure.
2.  Acesso via **Remote Desktop Connection** usando o IP Público.
3.  Autenticação com usuário e senha definidos na etapa 1.

## Principais Aprendizados
* **Agilidade:** A capacidade de provisionar um servidor em minutos, comparado a dias ou semanas no modelo on-premise.
* **Modelo de Custo:** Entendimento prático de *Pay-as-you-go* (pagar pelo tempo que a VM fica ligada).
* **Segurança:** A importância de liberar apenas as portas estritamente necessárias (como a 3389 para RDP) para reduzir a superfície de ataque.

---
*Desafio realizado como parte da formação AZ-900 na DIO.*
