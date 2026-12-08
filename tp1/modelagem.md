# TP1: Modelagem de Banco de Dados

## 1. Especificação dos Requisitos e Modelo Conceitual

### **ID:** **RF01**
* **Título:** Cadastro de Participante
* **Descrição:** O sistema deve permitir que o usuário crie uma conta informando nome completo, CPF, e-mail e senha para ele interagir com o sistema.
  * └── **RN 01 - Dados do Cadastro:** O mesmo CPF e o e-mail utilizados para a criação de uma conta não devem ser usados como parte do cadastro de outra conta.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF02**
* **Título:** Cadastro de Atividades
* **Descrição:** O sistema deve permitir criar e associar uma ou mais atividades (título, horário, local e carga horária) a um evento.
  * └── **RN 01 - Permissão de Cadastro:** Apenas o organizador do evento tem permissão de cadastrar uma atividade.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF03**
* **Título:** Inscrição em Eventos
* **Descrição:** O sistema deve permitir que usuários possam se inscrever em eventos para garantir a sua participação.
  * └── **RN 01 - Autenticação:** O usuário deve estar obrigatoriamente autenticado no sistema para iniciar e concluir o processo de inscrição.
  * └── **RN 02 - Unicidade:** O sistema deve impedir que um mesmo usuário realize mais de uma inscrição para o mesmo evento.
  * └── **RN 03 - Disponibilidade e Prazo:** A inscrição só deve ser permitida se o evento ainda possuir vagas disponíveis e estiver dentro do período estipulado para as inscrições.
  * └── **RN 04 - Confirmação:** Após a validação e conclusão da inscrição, o sistema deve registrar a participação na base de dados, abater uma vaga do total disponível e exibir uma mensagem ou comprovante de confirmação ao usuário.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF04**
* **Título:** Emissão de Certificados
* **Descrição:** O sistema deve permitir a criação e emissão de certificados únicos para cada participante de um evento, contendo ID, data de emissão, código de validação, tipo do certificado e quantidade de horas complementares fornecidas pelo evento.
  * └── **RN 01 - Confirmação:** Um certificado somente pode ser emitido quando o participante cumprir os critérios estabelecidos para o evento ou atividade.
  * └── **RN 02 - Formato do Certificado:** O certificado deve ser emitido utilizando o formato PDF.
* **Prioridade:** Alta
* **Status:** Concluído


### **ID:** **RF05**
* **Título:** Cadastro de Organizador
* **Descrição:** O sistema deve permitir que o usuário crie uma conta informando nome completo, CPF, e-mail, senha e instituição para ele cadastrar eventos no sistema.
  * └── **RN 01 - Dados do Cadastro:**  O mesmo CPF e o e-mail utilizados para a criação de uma conta não devem ser usados como parte do cadastro de outra conta.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF06**
* **Título:** Cadastro de Eventos
* **Descrição:** O sistema deve permitir que o organizador crie um Evento informando título, data de início, data de fim, local, vagas e tipo de evento para que o participante possa se inscrever.
  * └── **RN 01 - Duplicidade de Evento:** Não pode haver o cadastramento de um evento com a mesma data, local e horário que outro que ainda está disponível.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF07**
* **Título:** Criação de Ingressos
* **Descrição:** O sistema deve permitir a criação de ingressos para os participantes de eventos, contendo um código de identificação único, o valor e a data de emissão.
  * └── **RN 01 - Unicidade do Código:** O código de cada ingresso deve ser único para cada participante.
  * └── **RN 02 - Unicidade do Ingresso:** Cada participante deve possuir apenas um ingresso por evento.
* **Prioridade:** Alta
* **Status:** Concluído

### *ID:* *RF08*
* *Título:* Gerenciamento de Palestrantes
* *Descrição:*  O sistema deve permitir o cadastro de palestrantes, armazenando suas informações como nome, e-mail, instituição, e área de atuação. 
  * └── **RN 01 - Unicidade:** O sistema deve impedir que dois palestrantes se cadastrem com o mesmo e-mail ou cpf.
* *Prioridade:* Alta
* *Status:* Concluído

### *ID:* *RF09*
* *Título:* Acesso ao Catálogo 
* *Descrição:* O sistema deve permitir que o participante acesse o catálogo que é composto por um conjunto de eventos que ele pode acessar.
* *Prioridade:* Alta
* *Status:* Concluído

### **ID:** **RF10**
* **Título:** Sistema de Notificações
* **Descrição:** O sistema deve permitir o envio de notificações por parte do organizador para todos os inscritos no evento por e-mail, informando eventuais modificações nas atividades ou datas do evento.
  * └── **RN 01 - Permissão de Acesso:** Apenas o organizador tem permissão para redigir e disparar notificações.
  * └── **RN 02 - Público-Alvo:** O envio deve contemplar exclusivamente os usuários com inscrição confirmada no respectivo evento, utilizando o endereço de e-mail cadastrado no perfil de cada participante.
  * └── **RN 03 - Conteúdo Obrigatório:** O organizador deve informar o assunto e o corpo da mensagem antes de confirmar o envio.
  * └── **RN 04 - Registro de Envio:** O sistema deve registrar o histórico das notificações enviadas (data, hora, autor e conteúdo) para fins de auditoria e consulta.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF11**
* **Título:** Vinculação de Palestrantes
* **Descrição:** O sistema deve permitir que organizadores vinculem palestrantes às atividades dos eventos.
  * └── **RN 01 - Conflito de Horário:** Um palestrante não pode ser vinculado em duas atividades ou eventos que ocorram no mesmo horário.
  * └── **RN 02 - Vinculação:** Apenas o organizador pode vincular um palestrante.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF12**
* **Título:** Consulta de Certificados
* **Descrição:** O sistema deve permitir que os participantes consultem e obtenham seus certificados emitidos pela plataforma.
  * └── **RN 01 - Certificado Próprio:** O participante deve ser capaz de acessar apenas os seus próprios certificados.
* **Prioridade:** Alta
* **Status:** Concluído

### *ID:* *RF13*
* *Título:*  Filtragem de eventos
* *Descrição:* O sistema deve permitir que os participantes filtrem os eventos disponíveis por categorias  (Sociais, Acadêmicos, Esportivos) , data, local, e modalidade (presencial ou online).
  * └── **RN 01 - Visibilidade:** A filtragem deve considerar apenas ventos que estejam com status  “Ativo” no sistema.
  * └── **RN 02 - Combinação de Filtros:** O sistema deve permitir a aplicação simultânea de múltiplos filtros (ex: eventos Acadêmicos + Online + em determinada data), retornando apenas os eventos que atendam a todos os critérios selecionados.
* *Prioridade:* Alta
* *Status:* Concluído

### **ID:** **RF14**
* **Título:** Contagem de Horas
* **Descrição:** O sistema deve contabilizar automaticamente a carga horária dos eventos para cada participante.
  * └── **RN 01 - Registro de Horas:** A carga horária de um evento somente deve ser contabilizada quando o participante possuir o certificado correspondente.
* **Prioridade:** Alta
* **Status:** Concluído


## 2. MER (Modelo Entidade-Relacionamento)

### 2.1 - Entidades

| Entidade | Atributos | Chave primária | Observações |
| --- | --- | --- | --- |
| Usuário | id_usuario, cpf, nome, email | id_usuario | cpf e email devem ser `únicos` |
| Evento | id_evento, titulo, descricao, data_inicio, data_fim, local, tipo, vagas_totais, numero_inscritos, vagas_disponiveis | id_evento | vagas_disponiveis é um atributo derivado: `vagas_disponiveis` = `vagas_totais` - `numero_inscritos`. `numero_inscritos` é equivalente a quantidade de `Ingresso` do evento |
| Certificado | id_certificado, data_emissao, codigo_validacao, tipo, horas | id_certificado | `codigo_validacao` deve ser `único` |
| Organizador | id_usuario | id_usuario | é uma especialização de Usuário, `id_usuario` é chave estrangeira para `Usuario` |
| Ingresso | codigo, valor, data_emissao, id_usuario | codigo + id_usuario | Um ingresso por usuário para cada evento, `id_usuario` é chave estrangeira para `Usuario`. `codigo` e `id_usuario` formam uma chave composta |
| Palestrante | id_palestrante, nome, cpf, email, instituicao, area_atuacao | id_palestrante | `cpf` e `email` devem ser `únicos`. Entidade independente de Usuário, pois palestrante não precisa de login |
| Atividade (entidade fraca) | numero_atividade, titulo, data_hora_inicio, data_hora_fim, local, carga_horaria | id_evento + numero_atividade | Depende de Evento. `numero_atividade` é a chave parcial. `id_evento` é chave estrangeira para `Evento`|
| Notificacao | id_notificacao, assunto, corpo, data_hora_envio, id_organizador, id_evento | id_notificacao | `assunto` e `corpo` obrigatórios. `id_organizador` é o autor. Serve como histórico|

### 2.2 - Relacionamentos

| Entidade 1 | Entidade 2 | Relacionamento | Observações |
| --- | --- | --- | --- |
| Usuário | Evento | N:N | Um usuário não pode se increver no mesmo evento duas vezes. Um usuário não pode se inscrever se não houver vagas disponíveis |
| Organizador | Usuário | É um | Organizador é uma especialização de Usuário |
| Organizador | Evento | 1:N | Um organizador pode criar vários eventos |
| Evento | Certificado | 1:N | Um evento gera vários certificados por evento, um para cada usuário |
| Usuário | Certificado | 1:N | Um usuário pode receber vários certificados (um por evento) |
| Evento | Ingresso | 1:N | Um evento tem vários ingressos (um por participante), cada ingresso pertence a um evento |
| Usuário | Ingresso | 1:N | Um usuário pode ter vários ingressos (um por evento) |
| Palestrante | Atividade | N:N | Atributo do relacionamento: `data_vinculacao`. Um palestrante ministra várias atividades e uma atividade pode ter vários palestrantes. Um palestrante não pode ter duas atividades com horários sobrepostos|
| Evento | Atividade | 1:N | Um evento tem várias atividades. A atividade só existe se vinculada a um evento |
| Organizador | Notificacao | 1:N | Um organizador redige e envia várias notificações |
| Evento | Notificacao | 1:N | Cada notificação refere-se a um único evento. Os destinatários são os usuários com ingresso confirmado no evento |

## 3. DER (Diagrama Entidade-Relacionamento)

```mermaid
erDiagram
    USUARIO {
        int id_usuario PK
        string CPF UK
        string Nome
        string Email
    }

    ORGANIZADOR {
        int id_usuario PK, FK
    }

    EVENTO {
        int id_evento PK
        string titulo
        string descricao
        date data_inscricao
        date data_fim
        string local
        string tipo
        int vagas_totais
        int vagas_disponiveis
        int numeros_inscritos
    }

    CERTIFICADO {
        int id_certificado PK
        date data_emissao
        string codigo_validado
        string tipo
        int horas
    }

    INGRESSO {
        string codigo PK
        decimal valor
        date data_emissao
        int id_usuario FK
    }

    ATIVIDADE {
        int numero_atividade PK
        string titulo
        string local
        int carga_horaria
        datetime data_hora_inicio
        datetime data_hora_fim
    }

    PALESTRANTE {
        int id_palestrante PK
        string nome
        string email
        string CPF UK
        string area_atuacao
        int id_envio FK
    }

    NOTIFICACAO {
        int id_notificacao PK
        string Assunto
        string Corpo
        datetime data_hora_envio
        int id_organizador FK
        int id_envio
    }

    USUARIO ||--o| ORGANIZADOR : "É um"
    USUARIO }o--o{ EVENTO : "Inscreve-se"
    USUARIO ||--o{ CERTIFICADO : "Recebe"
    USUARIO ||--o{ INGRESSO : "Tem"
    ORGANIZADOR ||--o{ EVENTO : "Cria"
    ORGANIZADOR ||--o{ NOTIFICACAO : "Envia"
    EVENTO ||--o{ CERTIFICADO : "Gera"
    EVENTO ||--o{ INGRESSO : "Possui"
    EVENTO ||--o{ ATIVIDADE : "Contém"
    EVENTO ||--o{ NOTIFICACAO : "Refere-se"
    ATIVIDADE }o--o{ PALESTRANTE : "Administra"
    NOTIFICACAO }o--o{ USUARIO : "Notifica"
```

### 3.1 Modelo conceitual

```mermaid
flowchart LR
    ORG[ORGANIZADOR]
    USU[USUÁRIO]
    EVE[EVENTO]
    ATI[ATIVIDADE]
    PAL[PALESTRANTE]
    ING[INGRESSO]
    CER[CERTIFICADO]
    NOT[NOTIFICAÇÃO]

    CRI{CRIAÇÃO}
    INS{INSCRIÇÃO}
    ENV{ENVIA}
    CON{CONTÉM}
    MIN{MINISTRA}
    REC{RECEBE}
    UTI{UTILIZA}
    FOR{FORNECE}

    ORG -->|É UM| USU

    ORG ---|1| CRI
    CRI -->|N| EVE

    USU ---|N| INS
    INS -->|N| EVE

    ORG ---|1| ENV
    EVE ---|1| ENV
    ENV -->|N| NOT

    EVE ---|1| CON
    CON -->|N| ATI

    PAL ---|N| MIN
    MIN -->|N| ATI

    USU ---|1| REC
    REC -->|N| CER

    USU ---|N| UTI
    UTI -->|N| ING

    EVE ---|1| FOR
    FOR -->|N| ING
    FOR -->|N| CER

    classDef laranja fill:#ff9f4a,stroke:#ff9f4a,color:#1c1c1e
    classDef azul fill:#85b8ff,stroke:#85b8ff,color:#1c1c1e
    classDef amarelo fill:#ffdc33,stroke:#ffdc33,color:#1c1c1e
    classDef roxo fill:#aca2ff,stroke:#aca2ff,color:#1c1c1e
    classDef relacao fill:#2e2f36,stroke:#2e2f36,color:#ffffff

    class ORG,PAL,ING laranja
    class USU azul
    class EVE,CER amarelo
    class NOT,ATI roxo
    class CRI,INS,ENV,CON,MIN,REC,UTI,FOR relacao
```

Exemplo: 
```mermaid
erDiagram
    USUARIO {
        int id_usuario Pk
        string cpf UK
        string nome
        string email
    }
```

## 4. Esquema Relacional

### Usuário

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | ---|
| id_usuario | INT | PK| identificador do usuário |
| cpf | CHAR | UK, NOT NULL | somente números |
| nome | VARCHAR | NOT NULL |  |
| email | VARCHAR | UK, NOT NULL |  |

### Evento

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_evento | INT | PK | identificador do evento |
| titulo | VARCHAR | NOT NULL |  |
| descricao | TEXT |  | descrição do evento é opcional |
| data_inicio | DATETIME | NOT NULL |  |
| data_fim | DATETIME | NOT NULL | deve ser maior ou igual a `data_inicio` |
| local | VARCHAR | NOT NULL |  |
| tipo | VARCHAR | NOT NULL | os tipos são pré-definidos |
| vagas_totais | INT | NOT NULL | deve ser maior que 0 |

**Atributos derivados (não armazenados):** `numero_inscritos` é a quantidade de `Ingresso` do evento, e `vagas_disponiveis` = `vagas_totais` - `numero_inscritos`.

### Certificado

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_certificado | INT | PK | identificador do certificado |
| data_emissao | DATE | NOT NULL |  |
| codigo_validacao | VARCHAR | UK, NOT NULL | usado para validar a autenticidade |
| tipo | VARCHAR | NOT NULL | os tipos são pré-definidos |
| horas | INT | NOT NULL | carga horária certificada 

### Organizador

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_usuario | INT | PK, FK -> Usuario(id_usuario) | especialização de Usuário |

### Ingresso

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| codigo | VARCHAR | PK (composta) | forma a chave composta com `id_usuario` |
| id_usuario | INT | PK (composta), FK -> Usuario(id_usuario) | um ingresso por usuário para cada evento |
| valor | DECIMAL | NOT NULL | se o evento for gratuito o valor é 0 |
| data_emissao | DATETIME | NOT NULL |  |

### Palestrante

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_palestrante | INT | PK | identificador do palestrante |
| nome | VARCHAR | NOT NULL |  |
| cpf | CHAR | UK, NOT NULL | somente números |
| email | VARCHAR | UK, NOT NULL |  |
| instituicao | VARCHAR |  | caso o palestrante não seja de nenhuma instituição o valor é NULL |
| area_atuacao | VARCHAR |  |  |

Entidade **independente de Usuário**, pois palestrante não precisa de login.

### Notificação

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_notificacao | INT | PK | identificador da notificação |
| assunto | VARCHAR | NOT NULL | obrigatório |
| corpo | TEXT | NOT NULL | obrigatório |
| data_hora_envio | DATETIME | NOT NULL |  |
| id_organizador | INT | FK -> Organizador(id_usuario), NOT NULL | autor da notificação |
| id_evento | INT | FK -> Evento(id_evento), NOT NULL | serve como histórico |

### Atividade - entidade fraca

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_evento | INT | PK (composta), FK -> Evento(id_evento) | entidade fraca, depende de Evento |
| numero_atividade | INT | PK (composta) | chave parcial |
| titulo | VARCHAR | NOT NULL |  |
| data_hora_inicio | DATETIME | NOT NULL |  |
| data_hora_fim | DATETIME | NOT NULL | deve ser maior que `data_hora_inicio` |
| local | VARCHAR |  |  |
| carga_horaria | INT | NOT NULL | em horas |

## 6. Amostra Mínima de Dados
## 7. Consultas em Linguagem Natural
