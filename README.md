# Lumivia

**Plataforma de acompanhamento terapêutico: área do paciente e painel da terapeuta.**

Lumivia é uma aplicação web (PWA) que criei para a minha prática como terapeuta de desenvolvimento pessoal. Ela organiza o que acontece entre uma sessão e outra: diário emocional, conteúdos liberados por fase, registro das sessões, exercícios guiados e ferramentas como a Roda da Vida. Está em uso real, com pacientes.

🔗 **[Abrir a demonstração](https://lumivia-demo.pages.dev)**: dados fictícios, entre como paciente ou como terapeuta.

> O código-fonte é privado. Este repositório é uma vitrine do projeto. Acesso ao código para processos seletivos sob pedido: sara.developi@gmail.com

<p>
  <img src="docs/paciente-inicio.png" width="200" alt="Início do paciente">
  <img src="docs/paciente-diario.png" width="200" alt="Diário do paciente">
  <img src="docs/paciente-roda.png" width="200" alt="Roda da Vida">
  <img src="docs/paciente-inicio-escuro.png" width="200" alt="Início no tema escuro">
</p>

---

## O problema

Entre as sessões, o acompanhamento costuma se perder em mensagens soltas, arquivos espalhados e anotações em papel. O paciente não tem um lugar para registrar como está, e a terapeuta chega à sessão sem saber como foi a semana. As plataformas prontas eram caras, genéricas ou não tratavam com cuidado dados que, pela LGPD, são dados sensíveis de saúde.

## A solução

Um app único, que abre no celular como aplicativo, com duas visões:

**Paciente**
- **Diário** com humor obrigatório, vários registros por dia, editor com negrito, listas e emojis, opção de registrar sobre o dia anterior e rascunho salvo automaticamente (o texto não se perde se o app fechar).
- **Conteúdos** liberados por fase da jornada (vídeos, textos, exercícios, PDFs e áudios) ou individualmente.
- **Sessões**: resumo, objetivos da semana e materiais de cada encontro. A sessão aparece na data em que aconteceu, com "resumo em breve" até a terapeuta liberar.
- **Metas** com a data em que foram combinadas e concluídas.
- **Roda da Vida** com histórico e comparação entre preenchimentos.
- **Exercícios guiados** em etapas, como o "Antes e depois do novo", para situações que geram ansiedade.
- **Compromisso consigo mesmo**, assumido uma única vez, com lembrete gentil nos dias difíceis.
- Gráfico de bem-estar, selo de "novo", novidades do app, tema claro/escuro e instalação como PWA.

**Terapeuta**
- Lista de pacientes com sinais de atenção (diário novo, termo pendente) e pacientes inativos separados.
- Ficha completa: fases, metas com resumo mensal (definidas e concluídas), tarefas, sessões com notas privadas e termos de acordo por paciente.
- Sessão registrada na hora e resumo escrito depois, sem bagunçar a linha do tempo do diário.
- Diário de cada paciente agrupado por mês, com busca, filtros, notas privadas e marcação "levar para a sessão".
- Relatório da Roda da Vida para imprimir ou salvar em PDF.
- Biblioteca de conteúdos e publicação de novidades para os pacientes.

<p>
  <img src="docs/terapeuta-pacientes.png" width="200" alt="Lista de pacientes">
  <img src="docs/terapeuta-diario.png" width="200" alt="Diário na visão da terapeuta">
  <img src="docs/paciente-sessoes.png" width="200" alt="Sessões do paciente">
  <img src="docs/terapeuta-relatorio-roda.png" width="200" alt="Relatório da Roda da Vida">
</p>

## Arquitetura

<p align="center"><img src="docs/arquitetura.png" alt="Arquitetura do Lumivia: PWA em JavaScript, Supabase (Auth, API REST, Postgres com RLS, Storage), Cloudflare Pages e CI/CD" width="100%"></p>

| Camada | Escolha | Por quê |
| --- | --- | --- |
| Front-end | JavaScript puro, sem framework | App leve, sem etapa de build, fácil de manter sozinha |
| Back-end | Supabase (Postgres, Auth, Storage) | Regras de acesso no próprio banco, sem servidor para manter |
| Hospedagem | Cloudflare Pages | Gratuita, HTTPS, deploy a cada push |
| Vídeos | YouTube não listado | Não consome armazenamento do banco |
| Custo mensal | **R$ 0** | Planos gratuitos de todos os serviços |

## Segurança e LGPD

Diário e sessões são dados de saúde. A segurança não depende do front-end: está no banco.

- **Row Level Security em todas as tabelas.** O paciente só lê os próprios dados e só os conteúdos das fases liberadas para ele. A terapeuta lê tudo, mas não consegue editar o diário do paciente.
- **Notas privadas em tabela separada**, sem nenhuma política de leitura para pacientes.
- **Datas e versões definidas pelo servidor** (triggers e funções `security definer`): aceite de termos, exercícios e diário não aceitam datas vindas do navegador.
- **Regras de negócio no banco**: um compromisso só pode ser assumido uma vez; as etapas de um exercício só podem ser feitas em ordem; depois de aceito, o termo guarda uma cópia exata das condições.
- **Arquivos privados**, acessados por URLs assinadas e temporárias.
- **Nenhum HTML vindo do usuário**: o texto formatado é guardado como markdown simples e renderizado com escape.
- **Cadastro fechado**: só a terapeuta cria acessos; paciente inativo perde o acesso aos dados, mas o histórico é preservado.

## Qualidade

Venho de 4 anos como QA, e o projeto tem uma suíte de testes automatizados que roda no **GitHub Actions** a cada mudança e barra a publicação se algo importante quebrar. O código dos testes fica no repositório privado; aqui está a estratégia.

| Camada | Ferramenta | Casos | O que garante |
|---|---|---|---|
| **Unitários** | `node:test` | 16 | Regras de cálculo: datas e fuso, média de humor, metas por mês, rascunho do diário, texto do usuário nunca vira código (XSS) |
| **Segurança do banco** | SQL em Postgres 16 com o Auth do Supabase simulado | 20 casos · 28 verificações | Cada regra de RLS testada com terapeuta, paciente A, paciente B, paciente inativo e visitante sem login |
| **Funcionais (E2E)** | Playwright | 42 | Todos os módulos nos dois perfis: diário, sessões, metas, acordos, conteúdos, Roda da Vida, exercícios, novidades, conta |
| **Não funcionais** | Playwright | 5 | Acessibilidade, navegação por teclado, tela de 360 px, carregamento em 4G, uso sem internet |
| **Regressão** | Playwright | 4 + 1 por bug corrigido | Cada bug que já aconteceu vira teste para não voltar |

- **Smoke** com os 39 casos críticos (P0) a cada push; **regressão completa** na branch principal e toda noite.
- Plano de testes com IDs, prioridades e rastreabilidade de defeitos.
- **Defeitos encontrados pelos próprios testes:** 6 corrigidos (entre eles, um layout que cortava em celulares de 360 px, pego pelo CI) e 1 de acessibilidade em aberto: contraste abaixo de 4,5:1 em elementos do tema escuro, monitorado por testes de "falha esperada" até a correção.
- Antes de criar os testes unitários, as regras foram extraídas da interface para um módulo próprio (refatoração para testabilidade), e os testes de tela confirmaram que o comportamento não mudou.
- **Migrações versionadas** (15 até agora); a instalação nova e a migração mais recente são testadas para rodar sem erro.

## Meu papel

Projeto individual. Fiz a concepção do produto a partir da minha prática clínica, o levantamento de requisitos, o design de cada tela, a modelagem das regras de acesso, os testes, a publicação e a evolução contínua. Várias funcionalidades, como o registro sobre o dia anterior e o tema escuro, nasceram de sugestões de pacientes.

**Stack:** JavaScript · HTML · CSS · Supabase · PostgreSQL · RLS · PWA · Playwright · node:test · GitHub Actions · Cloudflare Pages

## Próximos passos

- Exercício "Eu de antes, eu de agora", comparando duas semanas do diário.
- Lembretes por notificação.
- Exportação dos dados do paciente (portabilidade, LGPD).

---

© 2026 Sara Ingryd Alves Brito. Todos os direitos reservados. Veja [LICENSE](LICENSE).
