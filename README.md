<div align="center">

<img src="imagens/logo.svg" alt="Ixoye Connect" width="360">

**Gestão simples para igrejas, do cadastro ao culto.**

[ixoyeconnect.cloud](https://ixoyeconnect.cloud)

</div>

---

O **Ixoye Connect** é uma plataforma web para a gestão de igrejas. Ela reúne membros, agenda, eventos, escalas, contribuições, relatórios de culto e comunicação em um só lugar, funcionando no computador e como aplicativo instalável no celular.

O nome vem de **ΙΧΘΥΣ** (*Ichthys*), o peixe usado como símbolo pelos primeiros cristãos.

> O código-fonte é privado. Este repositório apresenta o projeto, suas funcionalidades e as decisões técnicas. Posso mostrar o código e a arquitetura em uma conversa.

<div align="center">
<img src="imagens/painel.webp" alt="Painel da igreja" width="780">
</div>

## Funcionalidades

| Módulo | O que faz |
|---|---|
| **Painel** | Resumo da igreja logo na entrada: membros, presença média, dízimos, ofertas e gráficos de evolução. |
| **Membros** | Cadastro de quem faz parte da igreja, com vínculo por código da igreja e funções. |
| **Agenda semanal** | A programação fixa da semana sempre à vista. |
| **Eventos** | Divulgação de eventos com confirmação de presença. |
| **Escalas** | Quem serve, quando e em qual função, com aviso para quem foi escalado. |
| **Contribuições** | Registro de dízimos e ofertas. |
| **Relatórios de culto** | Registro de cada culto (participantes, entradas, atividades) e relatório para impressão. |
| **Conteúdos** | Devocionais, avisos e aulas publicados para toda a igreja. |
| **Notificações** | Avisos que chegam direto no celular dos membros, por notificação push. |

Existem dois perfis de acesso: a **igreja**, que administra tudo, e o **membro**, que acompanha a programação, os eventos, as escalas e os avisos.

## No celular

<div align="center">
<img src="imagens/app-celular.webp" alt="Ixoye Connect no celular" width="300">
</div>

O sistema é um **PWA**: pode ser instalado na tela inicial e continua utilizável sem internet, mostrando a última versão salva das páginas. A navegação no celular tem barra inferior, alvos de toque adequados e notificações push.

## Destaques técnicos

- **Multi-igreja com isolamento de dados:** cada igreja só acessa os próprios registros. O filtro por igreja é aplicado na camada base das views, e as ações de administração exigem permissão de administrador.
- **PWA com modo offline:** service worker com estratégia *network-first* para páginas, *stale-while-revalidate* para arquivos estáticos e página offline de reserva.
- **Notificações push** com Web Push (VAPID).
- **Login com Google** e contas com django-allauth, com limite de tentativas.
- **Design system próprio:** tokens de espaçamento, tipografia, cores, raios e sombras; componentes com estados de hover, foco, carregamento e desabilitado; modo claro e escuro com contraste AA verificado.
- **Gráficos** de entradas e de distribuição de participantes que se adaptam ao tema.
- **Acessibilidade e movimento:** foco visível por teclado e respeito a `prefers-reduced-motion`.
- **Site institucional** com animações em GSAP (ScrollTrigger e SplitText) e fundo de ondas em SVG animado.

## Tecnologias

**Back-end:** Python 3.12, Django 5.2, django-allauth, django-pwa, django-webpush, django-filter, django-crispy-forms, CKEditor 5, MySQL 8

**Front-end:** Vite, Bootstrap 5, jQuery, Chart.js, GSAP, Font Awesome

**Infraestrutura:** Docker (build em múltiplas etapas, usuário sem privilégios), Docker Compose separado para desenvolvimento e produção, nginx como proxy reverso com HTTPS (Let's Encrypt)

## Contato

Para conhecer o sistema ou conversar sobre o projeto, use o formulário do site em [ixoyeconnect.cloud](https://ixoyeconnect.cloud) ou me chame pelo GitHub.
