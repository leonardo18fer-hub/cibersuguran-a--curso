```
██████╗ ██████╗ ██╗  ██╗██████╗     ███████╗███████╗ ██████╗
██╔══██╗╚════██╗██║  ██║██╔══██╗    ██╔════╝██╔════╝██╔════╝
██║  ██║ █████╔╝███████║██║  ██║    ███████╗█████╗  ██║
██║  ██║ ╚═══██╗╚════██║██║  ██║    ╚════██║██╔══╝  ██║
██████╔╝██████╔╝     ██║██████╔╝    ███████║███████╗╚██████╗
╚═════╝ ╚═════╝      ╚═╝╚═════╝     ╚══════╝╚══════╝ ╚═════╝
```

<div align="center">

![Status](https://img.shields.io/badge/STATUS-ONLINE-00ff41?style=for-the-badge&logo=statuspage&logoColor=black)
![HTML](https://img.shields.io/badge/HTML5-PURE-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-VANILLA-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JAVASCRIPT-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/LICENSE-MIT-00ff41?style=for-the-badge)

**Plataforma de treinamento em cibersegurança — estética Mr. Robot × DedSec (Watch Dogs)**

[🔗 Demo ao Vivo](#) · [📋 Reportar Bug](#) · [💡 Sugerir Feature](#)

</div>

---

## 📡 Sobre o Projeto

**D34D_S3C** é um curso completo de cibersegurança em formato de site estático (HTML/CSS/JS puro), com design inspirado no hacker aesthetic de *Mr. Robot* e na interface da DedSec de *Watch Dogs*. Zero dependências externas, zero frameworks — funciona diretamente no browser.

O objetivo é fornecer conteúdo técnico de qualidade com uma experiência visual imersiva: scanlines CRT, matrix rain animado, efeitos de glitch e uma UI completamente em terminal green-on-black.

---

## 🖥️ Preview

```
┌─────────────────────────────────────────────────────┐
│  SYS: ONLINE  │  SEC_LEVEL: CLASSIFIED  │  MOD: 08  │
├─────────────────────────────────────────────────────┤
│                                                     │
│   ██████╗ ██████╗ ██╗  ██╗██████╗                  │
│   D34D_S3C // Cybersecurity Training Platform       │
│                                                     │
│   [08 MÓDULOS] [40+ LIÇÕES] [60+ QUESTÕES]          │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 📚 Conteúdo do Curso

| # | Módulo | Nível | Tópicos |
|---|--------|-------|---------|
| 01 | **Fundamentos de Cibersegurança** | 🟢 Free | Tríade CIA, tipos de hackers, fases do pentest |
| 02 | **Segurança em Redes** | 🟢 Free | Modelo OSI, ARP Spoofing, IPTables, Wireshark |
| 03 | **Criptografia** | 🟡 Advanced | Simétrica/assimétrica, hashing, bcrypt, hash cracking |
| 04 | **Tipos de Ataques** | 🟡 Advanced | Engenharia social, SQL Injection, DDoS |
| 05 | **Segurança Web (OWASP)** | 🟡 Advanced | OWASP Top 10, XSS, CSP, input sanitization |
| 06 | **Malware & Análise** | 🔴 Elite | Taxonomia, análise estática, WannaCry case study |
| 07 | **Forense Digital** | 🔴 Elite | Cadeia de custódia, volatilidade, coleta de evidências |
| 08 | **Defesa & Resposta** | 🔴 Elite | Hardening Linux, NIST IR, SIEM, Honeypot |

---

## ✨ Features

- **📖 Conteúdo técnico real** — exemplos de código funcionais em Bash, Python, SQL e JavaScript
- **💻 Terminais interativos** — outputs simulados de Nmap, Hashcat, arpspoof, dd e outros
- **🧠 Sistema de quiz** — 15 questões com feedback detalhado e placar final
- **🌧️ Matrix Rain** — animação canvas em background
- **📺 Efeito CRT** — scanlines e noise texture overlay
- **⚡ Glitch animado** — no logo e elementos de destaque
- **📊 Barra de progresso** — por módulo na sidebar
- **⏱️ Uptime counter** — tempo de sessão em tempo real
- **📱 Responsivo** — adaptado para mobile e desktop
- **🚀 Zero dependências** — HTML/CSS/JS puro, sem npm, sem build step

---

## 🚀 Como Usar

### Opção 1 — Direto no Browser
```bash
# Clone o repositório
git clone https://github.com/seu-usuario/d34d-sec.git

# Abra o arquivo no browser
cd d34d-sec
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

### Opção 2 — Live Server (VS Code)
1. Instale a extensão **Live Server** no VS Code
2. Clique com botão direito em `index.html`
3. Selecione **"Open with Live Server"**

### Opção 3 — Deploy Estático
Compatível com qualquer host estático:

```bash
# GitHub Pages
git checkout -b gh-pages
git push origin gh-pages

# Netlify / Vercel
# Basta arrastar a pasta para o dashboard
```

---

## 🗂️ Estrutura do Projeto

```
d34d-sec/
│
├── index.html          # Arquivo principal (curso completo)
├── README.md           # Este arquivo
└── LICENSE             # Licença MIT
```

> O projeto é intencionalmente single-file para máxima portabilidade.

---

## 🛠️ Stack Tecnológica

```
Frontend:   HTML5 · CSS3 (Custom Properties, Grid, Animations) · Vanilla JS ES6+
Fontes:     Google Fonts — Orbitron · Share Tech Mono · VT323
Gráficos:   Canvas API (Matrix Rain)
Design:     CRT Scanlines · Noise Texture · CSS Keyframes · Clip-path
```

---

## 🔒 Aviso Legal

> **Este curso é exclusivamente para fins educacionais.**
>
> O conhecimento aqui apresentado deve ser utilizado apenas em:
> - Ambientes de laboratório próprios (VMs, Kali Linux, DVWA)
> - Plataformas de prática autorizadas (Hack The Box, TryHackMe)
> - Sistemas com autorização explícita do proprietário
>
> Realizar testes de invasão sem autorização é crime no Brasil conforme a **Lei 12.737/2012 (Lei Carolina Dieckmann)**, podendo resultar em pena de **1 a 3 anos de detenção**.

---

## 📖 Recursos Recomendados para Continuar

| Plataforma | Tipo | Link |
|------------|------|------|
| Hack The Box | Labs práticos | [hackthebox.com](https://hackthebox.com) |
| TryHackMe | Aprendizado guiado | [tryhackme.com](https://tryhackme.com) |
| PicoCTF | CTF iniciantes | [picoctf.org](https://picoctf.org) |
| PortSwigger Web Academy | Web Security | [portswigger.net/web-security](https://portswigger.net/web-security) |
| OWASP | Documentação web sec | [owasp.org](https://owasp.org) |

### Certificações sugeridas
- `CompTIA Security+` — Fundamentos, reconhecimento global
- `CEH (Certified Ethical Hacker)` — Técnicas ofensivas
- `OSCP (Offensive Security)` — Pentest avançado, hands-on
- `CISSP` — Gestão de segurança, nível sênior

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Para contribuir:

```bash
# 1. Fork o repositório
# 2. Crie sua branch
git checkout -b feature/novo-modulo

# 3. Commit suas mudanças
git commit -m "feat: adiciona módulo de Cloud Security"

# 4. Push para a branch
git push origin feature/novo-modulo

# 5. Abra um Pull Request
```

### Ideias para contribuição
- [ ] Módulo de Cloud Security (AWS/Azure/GCP)
- [ ] Módulo de Active Directory & Kerberos
- [ ] Módulo de Reverse Engineering
- [ ] Modo escuro/claro toggle
- [ ] Sistema de progresso com localStorage
- [ ] Mais questões por módulo
- [ ] Tradução para inglês / espanhol

---

## 📄 Licença

```
MIT License — Copyright (c) 2025

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Software.
```

---

<div align="center">

```
// ACESSO CONCEDIDO. CONHECIMENTO É A MELHOR DEFESA. //
```

**D34D_S3C** — feito com `</> + ☕ + 🔒`

</div>
