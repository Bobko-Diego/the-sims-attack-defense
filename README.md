# 🔐 Simulação de Ataque e Defesa em Ambiente Virtual

## 📌 Objetivo
Este projeto tem como objetivo demonstrar, de forma prática, a execução de um ataque a um servidor vulnerável e a aplicação de medidas de defesa para mitigar as vulnerabilidades encontradas.  
A proposta é mostrar habilidades em **cibersegurança prática**, incluindo:  
- Uso de ferramentas de análise e ataque.  
- Configuração de defesas no servidor.  
- Documentação técnica dos resultados.  

---

## 🛠️ Ambiente e Ferramentas
- **VirtualBox**: para criação das máquinas virtuais.  
- **Máquina atacante**: Kali Linux.  
- **Máquina alvo**: Ubuntu + Apache + DVWA (Damn Vulnerable Web App).  
- **Ferramentas utilizadas**:  
  - [Nmap](https://nmap.org/) → varredura de portas.  
  - [Nikto](https://cirt.net/Nikto2) → análise de vulnerabilidades web.  
  - [Hydra](https://github.com/vanhauser-thc/thc-hydra) → força bruta em login.  
  - [Wireshark](https://www.wireshark.org/) → captura e análise de tráfego.  
  - [UFW](https://help.ubuntu.com/community/UFW) → firewall.  
  - [Fail2Ban](https://www.fail2ban.org/) → prevenção de ataques brute-force.  

---

## ⚔️ Etapa 1 - Ataque
1. **Descoberta de portas abertas com Nmap**  
   ```bash
   nmap -A 192.168.56.101
