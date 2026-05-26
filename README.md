````md
# Desafio DIO - Criando Máquinas Virtuais na Azure

![Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/STATUS-CONCLUIDO-success?style=for-the-badge)

---

# 📚 Introdução

Este projeto foi desenvolvido como parte do laboratório da DIO com o objetivo de praticar a criação e configuração de máquinas virtuais utilizando a plataforma Microsoft Azure.

O desafio permitiu aplicar conceitos fundamentais de computação em nuvem, infraestrutura virtual e gerenciamento de recursos na Azure.

---

# 🎯 Objetivos do Desafio

- Aplicar conceitos de computação em nuvem
- Criar uma máquina virtual no Microsoft Azure
- Configurar recursos básicos da VM
- Praticar acesso remoto utilizando RDP
- Documentar processos técnicos utilizando Markdown
- Utilizar o GitHub para compartilhamento do projeto

---

# ☁️ Plataforma Utilizada

- Microsoft Azure
- GitHub
- Markdown

---

# 🖥️ Configuração da Máquina Virtual

| Configuração | Valor |
|---|---|
| Nome da VM | vm-2026-dio |
| Região | Brazil South |
| Sistema Operacional | Windows Server 2025 Datacenter |
| Arquitetura | x64 |
| Tipo de Segurança | Computadores virtuais de inicialização confiável |
| Tamanho da VM | Standard_E2s_v3 |
| vCPUs | 2 |
| Memória RAM | 16 GB |
| Método de Acesso | RDP (3389) |

---

# ⚙️ Passo a Passo da Criação da VM

## 1. Acesso ao Portal Azure

Primeiramente foi realizado o acesso ao portal do Microsoft Azure para iniciar a criação da máquina virtual.

---

## 2. Criação do Grupo de Recursos

Foi criado um grupo de recursos chamado:

```bash
maquina-virtual-2026
```

O grupo de recursos permite organizar todos os componentes relacionados ao laboratório.

---

## 3. Configuração da Máquina Virtual

Durante a criação da VM foram configurados:

- Nome da máquina virtual
- Região de hospedagem
- Zona de disponibilidade
- Tipo de segurança
- Sistema operacional
- Arquitetura da VM
- Usuário administrador

---

## 4. Configuração do Sistema Operacional

Foi utilizada a imagem:

```bash
Windows Server 2025 Datacenter - x64 Gen2
```

---

## 5. Configuração de Rede

Foi habilitado acesso remoto utilizando:

```bash
RDP (3389)
```

Essa configuração permite administrar a máquina virtual remotamente.

---

## 6. Revisão e Criação

Após validar todas as configurações, a máquina virtual foi criada com sucesso através do portal Azure.

---

# 📸 Capturas de Tela

## Configuração da Instância

![Configuração da Instância](./imagens/configuracao-instancia.png)

---

## Sistema Operacional e Hardware

![Sistema Operacional](./imagens/sistema-operacional-vm.png)

---

## Configuração de Acesso Remoto

![Acesso Remoto](./imagens/configuracao-acesso.png)

---

# 🧠 Aprendizados

Durante este laboratório foi possível aprender:

- Conceitos básicos de computação em nuvem
- Criação de máquinas virtuais no Azure
- Configuração de recursos computacionais
- Configuração de acesso remoto
- Organização de documentação técnica
- Utilização do GitHub para versionamento

---

# 🚀 Tecnologias Utilizadas

- Microsoft Azure
- Windows Server 2025
- GitHub
- Markdown

---

# ✅ Conclusão

Este desafio permitiu compreender na prática o processo de criação e gerenciamento básico de máquinas virtuais utilizando o Microsoft Azure.

Além da criação da VM, também foi possível praticar documentação técnica e organização de projetos utilizando GitHub.

---

# 🔗 Referências

- https://learn.microsoft.com/pt-br/azure/virtual-machines/
- https://github.com/
- https://www.markdownguide.org/

---

# 👨‍💻 Autor

Projeto desenvolvido para fins educacionais durante os laboratórios da DIO.
````
