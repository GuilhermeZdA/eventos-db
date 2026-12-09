# Trabalho Prático 1 - Projeto de Banco de Dados

## Sumário
* [Informações gerais](#informações-gerais)
* [Integrantes do Grupo](#integrantes-do-grupo)
* [Tema e Questão de Pesquisa](#tema-e-questão-de-pesquisa)
* [Contexto e Descrição do Trabalho](#contexto-e-descrição-do-trabalho)
* [Questão de Pesquisa](#questão-de-pesquisa)
* [Resumo do Modelo](#resumo-do-modelo)
* [Objetivos](#objetivos)
* [Artefatos e Documentação](#artefatos-e-documentação)
* [Estrutura do Repositório](#estrutura-do-repositório)

## Informações gerais

- **Instituição:** Universidade Federal do Cariri (UFCA)
- **Centro:** Centro de Ciência e Tecnologia (CCT)
- **Curso:** Bacharelado em Engenharia de Software
- **Disciplina:** Banco de Dados (ES0009)
- **Professor:** Dr. Rafael Will M. de Araujo
- **Período Letivo:** 2026.2
- **Equipe:** Organização - Eventos

## Integrantes do Grupo
* Ezequiel Ferreira de Sousa | [@EzequielFerreira35](https://github.com/EzequielFerreira35) 

* Guilherme Zacarias de Andrade | [@GuilhermeZdA](https://github.com/GuilhermeZdA) 

* Gustavo Gonçalves Xenofonte | [@gustavoxenofonte](https://github.com/gustavoxenofonte) 

* Joédson Maia de Melo | [@joedsonmaia02-spec](https://github.com/joedsonmaia02-spec) 

* Leonardo Kaio Pires de Mendonça | [@LeonardoMendonca-130](https://github.com/LeonardoMendonca-130) 

## Tema e Questão de Pesquisa

- **Tema Escolhido:** *16. Organização – Eventos*
- **Questão de Pesquisa:** *" Como um sistema poderia simplificar a organização e o gerenciamento
de eventos?"*

## Contexto e Descrição do Trabalho

Organizadores de eventos culturais, acadêmicos e profissionais costumam usar ferramentas diferentes para cada etapa: uma para inscrições, outra para divulgar informações, planilhas para controlar participantes e processos manuais para emitir certificados.
Isso torna a gestão trabalhosa e aumenta o risco de falhas de comunicação.

Este trabalho propõe o projeto de um banco de dados relacional que **centraliza essas informações em um único lugar**. 
O modelo atende a três perfis de usuário:

- **Participante:** toda conta criada nasce com esse perfil. Ele consulta o catálogo de eventos, se inscreve em eventos e atividades, recebe notificações e consulta seus certificados e horas acumuladas.
- **Organizador:** é um perfil adicional de uma conta já existente (um mesmo usuário pode ser participante e organizador). Ele cria e publica eventos, cadastra atividades e locais, vincula palestrantes, registra presenças e envia notificações aos inscritos.
- **Palestrante:** é apenas um registro de dados, sem conta de acesso, e pode ser vinculado a atividades de eventos de diferentes organizadores.

## Questão de Pesquisa

O sistema poderia simplificar a organização e o gerenciamento de eventos ao reunir em um só lugar tarefas que hoje costumam ficar espalhadas por várias ferramentas: inscrições, divulgação, controle de participantes e emissão de certificados. O sistema proposto faz isso da seguinte forma:

- Cadastro centralizado
- Programação organizada
- Incrições controladas
- Ingressos identificados
- Comunicação por notificações
- Gerenciamento de certificados

Para isso, o banco de dados organiza todas essas entidades para que cada informação estruturada possa ser consultada quando necessária.

## Resumo do Modelo

| Requisito do trabalho | Atendimento no projeto |
| :--- | :--- |
| Mínimo de 8 entidades | 10 entidades: Usuário, Organizador, Local, Evento, Atividade, Palestrante, Inscrição, Ingresso, Certificado e Notificação |
| Mínimo de 2 relacionamentos N:N | 3 relacionamentos: Inscrição ↔ Atividade, Palestrante ↔ Atividade e Usuário ↔ Notificação |
| Entidade fraca ou hierarquia | Os dois: `Atividade` é entidade fraca de `Evento`, e `Organizador` é especialização de `Usuário` |
| Normalização até a 3FN | Documentada em `tp1/modelagem.md` |

## Objetivos

- **Objetivo Geral:** Projetar e documentar um banco de dados relacional normalizado capaz de armazenar, organizar e consultar as informações necessárias para responder à questão de pesquisa proposta.
- **Objetivos Específicos:**
  - Levantar os requisitos de informação e as regras de negócio do domínio escolhido;
  - Elaborar o Modelo Entidade-Relacionamento (MER) e representá-lo graficamente por meio de um Diagrama Entidade-Relacionamento (DER);
  - Mapear o modelo conceitual para o Esquema Relacional, definindo chaves primárias (PK), chaves estrangeiras (FK) e restrições de integridade;
  - Aplicar o processo de normalização com justificativa formal das Dependências Funcionais (DFs);
  - Validar o modelo por meio de uma amostra de dados e consultas em linguagem natural.

## Artefatos e Documentação

A documentação técnica completa, contendo especificação de requisitos, MER, DER, Esquema Relacional, Normalização, amostra de dados e consultas, está disponível no arquivo abaixo:

- 📄 **[Acessar Modelagem do Banco de Dados (TP1)](tp1/modelagem.md)**

## Estrutura do Repositório

    eventos-db/
    ├── README.md
    └── tp1/
        └── modelagem.md