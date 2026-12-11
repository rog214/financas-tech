# Finanças Tech

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

O **Finanças Tech** é um projeto pessoal desenvolvido para consolidar conhecimentos no ecossistema Angular, oferecendo uma aplicação web moderna e intuitiva para o controle de finanças pessoais.

## Demonstração ao Vivo

A aplicação está disponível online e pode ser testada diretamente pelo navegador:
**[Acessar Finanças Tech](https://financas-tech.vercel.app/)**

## Sobre a Arquitetura e Persistência

Por se tratar de um projeto pessoal de pequeno porte com foco principal na construção da interface, experiência do usuário (UX) e lógicas de front-end, optei por utilizar **Persistência Local (Local Storage)**.

Todos os dados inseridos são salvos diretamente no navegador do usuário, permitindo que a aplicação seja rápida, autossuficiente e fácil de testar, sem depender de servidor ou banco de dados externo.

## Funcionalidades

- **Dashboard Completa**: visão clara e resumida do saldo atual, total de receitas e despesas.
- **Gestão de Transações**: interface direta para adicionar, editar e remover registros financeiros.
- **Status de Pagamento**: controle dinâmico do que já foi pago e do que ainda está pendente.
- **Modo Escuro/Claro**: interface adaptável para melhor conforto visual.
- **Interface Responsiva**: layout adaptado para desktop, tablet e celular.

## Tecnologias Utilizadas

- **[Angular](https://angular.io/)**: framework principal para a construção da SPA.
- **[TypeScript](https://www.typescriptlang.org/)**: tipagem estática e segurança no código.
- **CSS3**: estilização customizada com Design System próprio.
- **[Lucide Icons](https://lucide.dev/)**: ícones em SVG leves.

## Como rodar localmente

1. Clone este repositório:
   ```bash
   git clone https://github.com/rog214/financas-tech.git
   ```
2. Acesse a pasta do projeto:
   ```bash
   cd financas-tech
   ```
3. Instale as dependências:
   ```bash
   npm install
   ```
4. Inicie o servidor de desenvolvimento:
   ```bash
   npm start
   ```
5. Acesse `http://localhost:4200/` no navegador.
