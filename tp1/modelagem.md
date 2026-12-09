# TP1: Modelagem de Banco de Dados

## Sumário

* [**1.** Especificação dos Requisitos](#1-especificação-dos-requisitos-e-modelo-conceitual)
* [**2.** Modelo Entidade-Relacionamento (MER)](#2-mer-modelo-entidade-relacionamento)

    * [**2.1.** Entidades](#21---entidades)
    * [**2.2.** Relacionamentos](#22---relacionamentos)
    * [**2.3.** Modelo conceitual](#23-mer-simplificado-modelo-conceitual)
* [**3.** Diagrama Entidade-Relacionamento (DER)](#3-der-diagrama-entidade-relacionamento)
* [**4.** Esquema Relacional](#4-esquema-relacional)
* [**5.** Amostra Mínima de Dados](#5-amostra-mínima-de-dados)
* [**6.** Consultas em Linguagem Natural](#6-consultas-em-linguagem-natural)
* [**7.** Normalização](#7-normalização)
    * [**7.1.** Tabela Problema](#71-tabela-problema)
---

## 1. Especificação dos Requisitos e Modelo Conceitual

### **ID:** **RF01**
* **Título:** Cadastro de Usuário
* **Descrição:** O sistema deve permitir que um visitante crie uma conta informando nome completo, CPF, e-mail e senha.
  * └── **RN 01 - Dados do Cadastro:** O mesmo CPF e o e-mail utilizados para a criação de uma conta não devem ser usados como parte do cadastro de outra conta.
  * └── **RN 02 - Campos obrigatŕoios:** Nome, CPF, e-mail, e senha são obrigatórios.
  * └── **RN 03 - Validação:** O CPF deve ter 11 digitos váilidos e e-mail deve ser válido.
  * └── **RN 04 - Perfil Inicial:** Toda conta nasce com um perfil participante.
  * └── **RNF 01:** A senha é armazenada com hash.

---
### **ID:** **RF02**
* **Título:** Perfil de Organizador
* **Descrição:** Um usuário autenticado pode obter o perfil organizador informando instituição, CNPJ e contato.
  * └── **RN 01 - Conta única:** O perfil é adiciona a conta existente (não cria outra). Um usuário pode ser participante e organizador ao mesmo tempo.
  * └── **RN 02 - Unicidade:** O CNPJ não pode estar vinculado a outro organizador, e um usuário tem no máximo um perfil de organizador.
  * └── **RN 03 - Validação:** O CNPJ deve ter 14 dígitos válidos. Instituição, CNPJ e contato são obrigatórios.
---
### **ID:** **RF03**
* **Título:** Gerenciamento de locais
* **Descrição:** O organizador pode cadastrar locais informando nome, endereço e capacidade.
  * └── **RN 01:** A capacidade deve ser inteira ≥ 1.
  * └── **RN 02 - Unicidade:** Não pode haver dois locais com o mesmo nome, logradouro, número, cidade e UF..
  * └── **RN 03 - Exclusão:** Local vinculado a algum evento não pode ser excluído.
  * └── **RN 04:** Qualquer organizador pode cadastrar, e o local fica disponível para todos.
---
### **ID:** **RF04**
* **Título:** Cadastro de Eventos
* **Descrição:** O sistema deve permitir que o organizador crie um Evento informando título, tipo, modalidade, local (ou link, se online), data/hora de início e fim, número de vagas e se é gratuito ou pago (com valor).
  * └── **RN 01 - Permissão:** Apenas organizadores criam eventos, e o criador é o organizador do evento.
  * └── **RN 02 - Tipo:** Cultural, Acadêmico ou Profissional.
  * └── **RN 03 - Modalidade:** Presencial (exige local cadastrado) ou Online (exige link/plataforma).
  * └── **RN 04 - Datas:** O fim deve ser posterior ao início, e o início não pode estar no passado.
  * └── **RN 05 - Vagas:** Inteiro ≥ 1, e não pode exceder a capacidade do local (presencial).
  * └── **RN 06 - Valor:** Evento gratuito tem valor zero, e evento pago exige valor > 0.
  * └── **RN 07 - Duplicidade:** Não pode haver dois eventos Publicados ou Em andamento no mesmo local com períodos sobrepostos.  
---
### **ID:** **RF05**
* **Título:** Ciclo de vida e Publicação do Evento
* **Descrição:** O organizador publica e cancela eventos, que seguem os status Rascunho → Publicado → Em andamento → Encerrado (ou Cancelado).
  * └── **RN01:** Todo evento nasce como Rascunho.
  * └── **RN02 - Publicação:** Só publica se os dados obrigatórios estiverem preenchidos e houver pelo menos uma atividade.
  * └── **RN03:** As transições para Em andamento e Encerrado são automáticas pela data. Cancelado é ação do organizador.
  * └── **RN04:** Evento Publicado só pode ser cancelado, não excluído. Rascunho pode ser excluído.
  * └── **RN05:** Encerrado e Cancelado são somente leitura.
---
### **ID:** **RF06**
* **Título:** Edição de Eventos
* **Descrição:** O organizador edita dados do evento e de suas atividades conforme o status
  * └── **RN01:** Em Rascunho edita tudo. Em Publicado, as vagas não podem ficar abaixo do número de inscritos.
  * └── **RN02:** O organizador só edita eventos de sua autoria.
  * └── **RN03:** Mudança de data, horário, local ou cancelamento dispara notificação aos inscritos (RF18).
---
### **ID:** **RF07**
* **Título:** Cadastro de Atividades
* **Descrição:** O organizador cria atividades de um evento informando título, data/hora de início e fim e limite de vagas (opcional).
  * └── **RN01 - Permissão:** Só o organizador do evento cadastra.
  * └── **RN02 - Período:** A atividade deve estar dentro do período do evento.
  * └── **RN03 - Carga horária:** Calculada (fim − início), não digitada.
  * └── **RN04 - Vagas:** Sem limite informado, a atividade é aberta. Se informado, não pode exceder as vagas do evento.
  * └── **RN05:** A atividade só existe vinculada a um evento. É a entidade fraca do modelo.
---
### **ID:** **RF08**
* **Título:** Cadastro de Palestrantes
* **Descrição:** O organizador cadastra palestrantes informando nome, CPF, e-mail, instituição e área de atuação.
    * └── **RN 01 - Permissão:** Só organizadores cadastram.
    * └── **RN 02 - Unicidade:** CPF e e-mail não podem se repetir. Se o CPF já existir, reaproveita o registro.
    * └── **RN 03:** Palestrante é só um registro de dados e não possui conta nem senha.
    * └── **RN 04:** Nome, CPF e e-mail são obrigatórios. Instituição e área são opcionais.
---
### **ID:** **RF09**
* **Título:** Vinculação de Palestrantes
* **Descrição:** O organizador vincula e desvincula palestrantes às atividades.
    * └── **RN 01 - Permissão:** Só o organizador do evento.
    * └── **RN 02 - Conflito de horário:** Um palestrante não pode ser vinculado a atividades com horários sobrepostos, mesmo de eventos diferentes.
    * └── **RN 03 - Quantidade:** Uma atividade pode ter vários palestrantes, e um palestrante pode estar em várias atividades.
---
### **ID:** **RF10**
* **Título:** Catálogo e Filtragem de Eventos
* **Descrição:** O participante acessa o catálogo e filtra por tipo, data, local e modalidade.
    * └── **RN 01 - Visibilidade:** Só aparecem eventos Publicados ou Em andamento.
    * └── **RN 02 - Combinação:** Os filtros são cumulativos (E lógico).
---
### **ID:** **RF11**
* **Título:** Inscrição em Eventos
* **Descrição:** O participante autenticado se inscreve em um evento e, opcionalmente, em atividades dele.
    * └── **RN 01 - Unicidade:** Um usuário só tem uma inscrição por evento, e só se inscreve uma vez em cada atividade.
    * └── **RN 02 - Prazo e status:** Só em eventos Publicados e antes do início.
    * └── **RN 03 - Vagas:** Exige vaga no evento, e atividades com limite exigem vaga na atividade.
    * └── **RN 04 - Conflito:** Não pode se inscrever em atividades com horários sobrepostos.
    * └── **RN 05 - Confirmação:** Ao concluir, registra a inscrição e gera o ingresso (RF13).
---
### **ID:** **RF12**
* **Título:** Cancelamento de Inscrição
* **Descrição:** O participante consulta e cancela sua inscrição.
    * └── **RN 01:** Só antes do início do evento.
    * └── **RN 02:** Ao cancelar, as vagas voltam. A inscrição fica com status Cancelada (não é apagada).
---
### **ID:** **RF13**
* **Título:** Ingressos
* **Descrição:** O sistema gera automaticamente um ingresso por inscrição confirmada, com código único, valor e data de emissão.
    * └── **RN 01:** O código é único.
    * └── **RN 02:** Um ingresso por inscrição.
    * └── **RN 03:** O valor é o do evento no momento da inscrição.
---
### **ID:** **RF14**
* **Título:** Registro de Presença
* **Descrição:** O organizador registra a presença dos inscritos em cada atividade.
    * └── **RN 01:** Só inscritos na atividade (ou no evento, se for aberta).
    * └── **RN 02:** Só durante ou após a atividade.
    * └── **RN 03:** Pode ser corrigido até o evento ser encerrado.
---
### **ID:** **RF15**
* **Título:** Emissão de Certificados
* **Descrição:** Ao encerrar o evento, o sistema emite certificados em PDF com ID, data de emissão, código de validação, tipo (atividade ou evento) e horas.
    * └── **RN 01 - Momento:** Emitidos quando o evento muda para Encerrado.
    * └── **RN 02 - Elegibilidade:** Exige inscrição ativa, e inscrição cancelada não gera certificado.
    * └── **RN 03 - Por atividade:** Um certificado por atividade com presença confirmada, com a carga horária dela.
    * └── **RN 04 - Geral:** Um certificado do evento se a presença for ≥ 75% da carga horária das atividades inscritas.
    * └── **RN 05 - Unicidade:** O código de validação é único.
---
### **ID:** **RF16**
* **Título:** Consulta de Certificados
* **Descrição:** O participante consulta e baixa seus certificados.
    * └── **RN 01:** Só acessa os próprios.
---
### **ID:** **RF17**
* **Título:** Contagem de Horas
* **Descrição:** O sistema soma a carga horária das atividades com presença registrada.
    * └── **RN 01:** A inscrição sozinha não conta, só presença.
    * └── **RN 02:** O total pode ser filtrado por tipo de evento e período.
---
### **ID:** **RF18**
* **Título:** Notificações
* **Descrição:** O organizador envia notificações por e-mail aos inscritos sobre mudanças no evento.
    * └── **RN 01:** Só o organizador do evento redige e dispara.
    * └── **RN 02:** O público-alvo são os inscritos com inscrição confirmada.
    * └── **RN 03:** Assunto e corpo são obrigatórios.
    * └── **RN 04:** Registra histórico (data/hora, autor, evento, conteúdo).
    * └── **RN 05:** Ao disparar uma notificação, o sistema registra cada inscrito confirmado como destinatário, guardado se ela foi lida e quando.A
---
### **ID:** **RF19**
* **Título:** Lista de Inscritos
* **Descrição:** O organizador consulta os inscritos do seu evento, podendo filtrar por atividade.
---

## 2. MER (Modelo Entidade-Relacionamento)

### 2.1. - Entidades

| Entidade | Atributos | Chave primária | Observações |
| --- | --- | --- | --- |
| Usuário | id_usuario, cpf, nome, email, senha_hash | id_usuario | cpf e email devem ser `únicos` |
| Organizador | id_usuario, instituicao, cnpj, contato | id_usuario | é uma especialização de Usuário, `id_usuario` é chave estrangeira para `Usuario`. `cnpj` é único |
| Local | id_local, nome, logradouro, numero, bairro, cidade, uf, capacidade | id_local | `nome` + `logradouro` + `numero` + `cidade` + `uf` são únicos. `capacidade` >= 1 |
| Evento | id_evento, titulo, tipo, modalidade, link_online, data_inicio, data_fim, vagas, valor, status, id_organizador, id_local | id_evento | `tipo`: Cultural, Acadêmico ou Profissional. `modalidade`: Presencial ou Online. `status`: Rascunho, Publicado, Em andamento, Encerrado ou Cancelado. `id_local` é obrigatório se presencial e `link_online` se online. `valor` = 0 se gratuito. |
| Atividade (entidade fraca) |numero_atividade, titulo, data_hora_inicio, data_hora_fim, vagas, id_evento | id_evento + numero_atividade | Depende de Evento. `numero_atividade` é a chave parcial. `id_evento` é chave estrangeira para `Evento`. `vagas` é opcional (NULL = atividade aberta)|
| Palestrante | id_palestrante, nome, cpf, email, instituicao, area_atuacao | id_palestrante | `cpf` e `email` devem ser `únicos`. Entidade independente de Usuário, pois palestrante não precisa de login |
| Inscrição | id_inscricao, data_inscricao, status, id_evento, id_usuario | id_inscricao |Une Usuário e Evento. `status`: Confirmada ou Cancelada. O par (`id_usuario, id_evento`) é único. |
| Ingresso | codigo, valor, data_emissao, id_inscricao | codigo  | `codigo` é único. `id_inscricao` é FK única, então um ingresso por inscrição. |
| Certificado | id_certificado, data_emissao, codigo_validacao, tipo, horas, id_inscricao | id_certificado | `codigo_validacao` deve ser `único`. Atividade ou Evento. "O evento é obtido pela inscrição". |
| Certificado_Atividade | id_certificado, id_evento, numero_atividade | id_certificado | Detalha o certificado do tipo Atividade. `id_certificado` é FK para `Certificado`, e (`id_evento`, `numero_atividade`) é FK composta para `Atividade`. |
| Notificacao | id_notificacao, assunto, corpo, data_hora_envio, id_evento | id_notificacao | `assunto` e `corpo` obrigatórios. "O autor é o organizador do evento".. Serve como histórico|

### 2.2. - Relacionamentos

| Entidade 1 | Entidade 2 | Relacionamento | Observações |
| --- | --- | --- | --- |
| Usuário | Evento | N:N | Resolvido pela entidade Inscrição, que tem data e status. Um usuário não se inscreve duas vezes no mesmo evento. |
| Organizador | Usuário | É um | Sobreposta e parcial: um usuário pode ser participante e organizador. Nem todo usuário é organizador. |
| Inscrição | Atividade | N:N |	Atributo: presenca (booleano). É a base das horas e dos certificados. Opcional: o participante pode não escolher atividades. |
| Palestrante | Atividade | N:N | Um palestrante ministra várias atividades e uma atividade pode ter vários palestrantes. Um palestrante não pode ter duas atividades com horários sobrepostos|
| Organizador | Evento | 1:N | Um organizador pode criar vários eventos |
| Local | Evento | 1:N | 	Opcional no lado do evento (eventos online não têm local). |
| Evento | Atividade | 1:N | Um evento tem várias atividades. A atividade só existe se vinculada a um evento |
| Inscrição | Ingresso | 1:1 |  Uma inscrição é confirmado. |
| Inscrição | Certificado | 1:N | Vários por inscrição: um geral e um por atividade concluída. |
| Certificado | Certificado_Atividade | 1:1 | Só existe para certificados do tipo Atividade. |
| Atividade | Certificado_Atividade | 1:N | Uma atividade pode ter vários certificados, um por inscrito com presença. |
| Evento | Notificacao | 1:N | Cada notificação refere-se a um único evento. Os destinatários são os usuários com ingresso confirmado no evento.  O autor é o organizador do evento. |
| Usuário | Notificacao | N:N | Atributos: lida `(booleano)` e `data_leitura`. Registra quem recebeu cada notificação no momento do envio. Os destinatários são os usuários com inscrição confirmada no evento naquele instante. |

### 2.3. MER simplificado (Modelo conceitual)

```mermaid
flowchart LR
    ORG[ORGANIZADOR]
    USU[USUÁRIO]
    LOC[LOCAL]
    EVE[EVENTO]
    ATI[ATIVIDADE]
    PAL[PALESTRANTE]
    INS[INSCRIÇÃO]
    ING[INGRESSO]
    CER[CERTIFICADO]
    NOT[NOTIFICAÇÃO]

    RCB{RECEBE NOTIF.}
    CRI{CRIA}
    SED{SEDIA}
    CON{CONTÉM}
    REA{REALIZA}
    REC{RECEBE}
    PAR{PARTICIPA}
    MIN{MINISTRA}
    GER{GERA}
    DAR{DÁ DIREITO}
    CTF{CERTIFICA}
    ENV{ENVIA}

    ORG -->|É UM| USU

    ORG ---|1| CRI
    CRI -->|N| EVE

    LOC ---|1| SED
    SED -->|N| EVE

    EVE ---|1| CON
    CON -->|N| ATI

    USU ---|1| REA
    REA -->|N| INS

    EVE ---|1| REC
    REC -->|N| INS

    INS ---|N| PAR
    PAR -->|N| ATI

    PAL ---|N| MIN
    MIN -->|N| ATI

    INS ---|1| GER
    GER -->|1| ING

    INS ---|1| DAR
    DAR -->|N| CER

    EVE ---|1| ENV
    ENV -->|N| NOT

    USU ---|N| RCB
    RCB -->|N| NOT

    classDef laranja fill:#ff9f4a,stroke:#ff9f4a,color:#1c1c1e
    classDef azul fill:#85b8ff,stroke:#85b8ff,color:#1c1c1e
    classDef amarelo fill:#ffdc33,stroke:#ffdc33,color:#1c1c1e
    classDef roxo fill:#aca2ff,stroke:#aca2ff,color:#1c1c1e
    classDef relacao fill:#2e2f36,stroke:#2e2f36,color:#ffffff

    class ORG,PAL,ING,LOC laranja
    class USU azul
    class EVE,CER,INS amarelo
    class NOT,ATI roxo
    class CRI,SED,CON,REA,REC,PAR,MIN,GER,DAR,CTF,ENV relacao
```

## 3. DER (Diagrama Entidade-Relacionamento)

```mermaid
erDiagram
    USUARIO {
        int id_usuario PK
        string cpf UK
        string nome
        string email UK
        string senha_hash
    }

    ORGANIZADOR {
        int id_usuario PK, FK
        string instituicao
        string cnpj UK
        string contato
    }

    LOCAL {
        int id_local PK
        string nome
        string logradouro
        string numero
        string bairro
        string cidade
        char uf
        int capacidade
    }

    EVENTO {
        int id_evento PK
        string titulo
        string tipo
        string modalidade
        string link_online
        datetime data_inicio
        datetime data_fim
        int vagas
        decimal valor
        string status
        int id_organizador FK
        int id_local FK
    }

    ATIVIDADE {
        int id_evento PK, FK
        int numero_atividade PK
        string titulo
        datetime data_hora_inicio
        datetime data_hora_fim
        int vagas
    }

    PALESTRANTE {
        int id_palestrante PK
        string nome
        string cpf UK
        string email UK
        string instituicao
        string area_atuacao
    }

    INSCRICAO {
        int id_inscricao PK
        date data_inscricao
        string status
        int id_usuario FK
        int id_evento FK
    }

    INGRESSO {
        string codigo PK
        decimal valor
        date data_emissao
        int id_inscricao FK, UK
    }

    CERTIFICADO {
        int id_certificado PK
        date data_emissao
        string codigo_validacao UK
        string tipo
        decimal horas
        int id_inscricao FK
    }

    CERTIFICADO_ATIVIDADE {
        int id_certificado PK, FK
        int id_evento FK
        int numero_atividade FK
    }

    NOTIFICACAO {
        int id_notificacao PK
        string assunto
        string corpo
        datetime data_hora_envio
        int id_evento FK
    }

    USUARIO ||--o| ORGANIZADOR : "é um"
    ORGANIZADOR ||--o{ EVENTO : "cria"
    LOCAL |o--o{ EVENTO : "sedia"
    EVENTO ||--o{ ATIVIDADE : "contém"
    USUARIO ||--o{ INSCRICAO : "realiza"
    EVENTO ||--o{ INSCRICAO : "recebe"
    INSCRICAO }o--o{ ATIVIDADE : "participa de"
    PALESTRANTE }o--o{ ATIVIDADE : "ministra"
    INSCRICAO ||--o| INGRESSO : "gera"
    INSCRICAO ||--o{ CERTIFICADO : "dá direito a"
    CERTIFICADO ||--o| CERTIFICADO_ATIVIDADE : "detalhado em"
    ATIVIDADE ||--o{ CERTIFICADO_ATIVIDADE : "certifica"
    USUARIO }o--o{ NOTIFICACAO : "recebe"
```

## 4. Esquema Relacional

### Usuário
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | ---|
| id_usuario | INT | PK | identificador do usuário |
| cpf | CHAR | UK, NOT NULL | somente números |
| nome | VARCHAR | NOT NULL |  |
| email | VARCHAR | UK, NOT NULL |  |
| senha_hash | VARCHAR | NOT NULL | |

### Local
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | ---|
| id_local | INT | PK | identificador do local |
| nome | VARCHAR | NOT NULL | nome do local |
| logradouro | VARCHAR | NOT NULL | rua, avenida, praça etc. |
| numero | VARCHAR | NOT NULL | aceita "s/n" |
| bairro | VARCHAR | NOT NULL |  |
| cidade | VARCHAR | NOT NULL |  |
| uf | CHAR(2) | NOT NULL | sigla do estado |
| capacidade | INT | >= 1 |  |

`UK composta: (nome, logradouro, numero, cidade, uf)`

### Palestrante
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_palestrante | INT | PK | identificador do palestrante |
| nome | VARCHAR | NOT NULL |  |
| cpf | CHAR | UK, NOT NULL | somente números |
| email | VARCHAR | UK, NOT NULL |  |
| instituicao | VARCHAR |  | caso o palestrante não seja de nenhuma instituição o valor é NULL |
| area_atuacao | VARCHAR |  |  |

Entidade **independente de Usuário**, pois palestrante não precisa de login.

### Organizador
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_usuario | INT | PK, FK -> Usuario(id_usuario) | especialização de `Usuário` |
| instituicao | VARCHAR | NOT NULL |  |
| cnpj | VARCHAR | UK, NOT NULL | |
| contato | VARCHAR | NOT NULL | |

### Evento
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_evento | INT | PK | identificador do evento |
| titulo | VARCHAR | NOT NULL |  |
| tipo | VARCHAR | NOT NULL | Cultural, Acadêmico ou Profissional |
| modalidade | VARCHAR | NOT NULL | Presencial ou Online |
| link_online | VARCHAR |  | obrigatório se Online, NULL se Presencial |
| data_inicio | DATETIME | NOT NULL |  |
| data_fim | DATETIME | NOT NULL | deve ser posterior a `data_inicio` |
| vagas | INT | NOT NULL | deve ser maior ou igual a 1 |
| valor | DECIMAL | NOT NULL | 0 para eventos gratuitos, maior que 0 para pagos |
| status | VARCHAR | NOT NULL | Rascunho, Publicado, Em andamento, Encerrado ou Cancelado |
| id_organizador | INT | FK -> Organizador(id_usuario), NOT NULL | relação **1:N** |
| id_local | INT | FK -> Local(id_local) | obrigatório se Presencial, NULL se Online. Relação **1:N** |

**Atributos derivados (não armazenados):** `numero_inscritos` é a quantidade de `Inscrição` do evento com status `Confirmada`, e `vagas_disponiveis` = `vagas` - `numero_inscritos`.

### Notificação
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_notificacao | INT | PK | identificador da notificação |
| assunto | VARCHAR | NOT NULL | obrigatório |
| corpo | TEXT | NOT NULL | obrigatório |
| data_hora_envio | DATETIME | NOT NULL |  |
| id_evento | INT | FK -> Evento(id_evento), NOT NULL | serve como histórico, chave estrangeira para a chave primária de `Evento`, relação **1:N** |

### Atividade (Entidade Fraca)
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_evento | INT | PK (composta), FK -> Evento(id_evento) | entidade fraca, depende de Evento, relação **1:N** (1 evento pode ter várias atividades) |
| numero_atividade | INT | PK (composta) | chave parcial |
| titulo | VARCHAR | NOT NULL |  |
| data_hora_inicio | DATETIME | NOT NULL |  |
| data_hora_fim | DATETIME | NOT NULL | deve ser maior que `data_hora_inicio` |
| vagas | INT |  | opcional, NULL = atividade aberta |

### Inscrição
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_inscricao | INT | PK | identificador da inscrição |
| id_usuario | INT | FK -> Usuario(id_usuario), NOT NULL | chave estrangeira apontando para a chave primária de `Usuário`, relação **1:N** (resulta do relacionamento **N:M** de `Usuário` e `Evento`) |
| id_evento | INT | FK -> Evento(id_evento), NOT NULL | chave estrangeira apontando para a chave primária de `Evento`, relação **1:N** (resulta do relacionamento **N:M** de `Usuário` e `Evento`) |
| data_inscricao | DATE | NOT NULL | |
| status | VARCHAR | NOT NULL | confirmada ou cancelada |


### Ingresso
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| codigo | VARCHAR | PK | código único do ingresso |
| id_inscricao | INT | FK -> Inscricao(id_inscricao), UK, NOT NULL | um ingresso por inscrição, relação **1:1** |
| valor | DECIMAL | NOT NULL | se o evento for gratuito o valor é 0 |
| data_emissao | DATETIME | NOT NULL |  |

### Inscricao_Atividade
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_inscricao | INT | PK, FK -> Inscricao(id_inscricao) | inscrição do participante |
| id_evento | INT | PK, FK composta -> Atividade(id_evento, numero_atividade) | evento da atividade, deve ser o mesmo da inscrição |
| numero_atividade | INT | PK, FK composta -> Atividade(id_evento, numero_atividade) | atividade escolhida |
| presenca | BOOLEAN | NOT NULL, DEFAULT 0 | 1 se esteve presente, 0 se não. Base das horas e dos certificados |

### Certificado
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_certificado | INT | PK | identificador do certificado |
| data_emissao | DATE | NOT NULL |  |
| codigo_validacao | VARCHAR | UK, NOT NULL | usado para validar a autenticidade |
| tipo | VARCHAR | NOT NULL | os tipos são pré-definidos |
| horas | INT | NOT NULL | carga horária certificada |
| id_inscricao | INT | FK -> Inscricao(id_inscricao), NOT NULL | chave estrangeira apontando para a chave primária de `Inscrição`, relação **1:N** |

### Certificado_Atividade
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_certificado | INT | PK, FK -> Certificado(id_certificado) | só existe para certificados do tipo Atividade |
| id_evento | INT | NOT NULL, FK composta -> Atividade(id_evento, numero_atividade) | |
| numero_atividade | INT | NOT NULL, FK composta -> Atividade(id_evento, numero_atividade) | |

### Ministra
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_palestrante | INT | PK, FK -> Palestrante(id_palestrante) | Identifica o palestrante vinculado à atividade. |
| id_evento | INT | PK, FK composta -> Atividade(id_evento, numero_atividade) | Identifica o evento ao qual a atividade pertence. |
| numero_atividade | INT | PK, FK composta -> Atividade(id_evento, numero_atividade) | Identifica a atividade ministrada. |

### Notificacao_usuario
---
| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_usuario | INT | PK, FK composta -> Usuario(id_usuario) | chave estrangeira de Usuario |
| id_notificacao | INT | PK, FK composta -> Notificacao(id_notificacao) | chave estrangeira de Notificação |
| lida | INT | NOT NULL |valor 1 caso tenha sido lida e 0 se ainda não foi lida |
| data_leitura |  DATE |  | armazena a data e hora na hora que foi lida |

## 5. Amostra Mínima de Dados

### Usuario
---
| id_usuario | cpf | nome | email | senha_hash |
| --- | --- | --- | --- | --- |
| 1 | 52998224725 | Ana Souza | ana.souza@email.com | $2b$10$exemploHashAna |
| 2 | 11144477735 | Bruno Alves | bruno.alves@email.com | $2b$10$exemploHashBruno |
| 3 | 39053344705 | Carla Mendes | carla.mendes@email.com | $2b$10$exemploHashCarla |
| 4 | 93541134780 | Diego Ferreira | diego.ferreira@email.com | $2b$10$exemploHashDiego |
| 5 | 74528930188 | Elisa Costa | elisa.costa@email.com | $2b$10$exemploHashElisa |
| 6 | 86120453989 | Felipe Rocha | felipe.rocha@email.com | $2b$10$exemploHashFelipe |
| 7 | 30794618510 | Gabriela Lima | gabriela.lima@email.com | $2b$10$exemploHashGabriela |
| 8 | 41865297011 | Henrique Duarte | henrique.duarte@email.com | $2b$10$exemploHashHenrique |
| 9 | 65287319428 | Isabela Martins | isabela.martins@email.com | $2b$10$exemploHashIsabela |


### Local
---
| id_local | nome | logradouro | numero | bairro | cidade | uf | capacidade |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Auditório Central do CCT | Av. Exemplo | 100 | Centro | Juazeiro do Norte | CE | 200 |
| 2 | Teatro Municipal | Rua Modelo | 50 | Centro | Juazeiro do Norte | CE | 350 |
| 3 | Centro de Convenções do Cariri | Av. Amostra | 300 | Centro | Crato | CE | 500 |
| 4 | Laboratório de Informática 2 | Av. Exemplo | 100 | Centro | Juazeiro do Norte | CE | 40 |
| 5 | Praça de Eventos de Barbalha | Praça Fictícia | s/n | Centro | Barbalha | CE | 1000 |


### Palestrante
---
| id_palestrante | nome | cpf | email | instituicao | area_atuacao |
| --- | --- | --- | --- | --- | --- |
| 1 | Marcos Lima | 71309486204 | marcos.lima@ufca.exemplo | UFCA | Banco de Dados |
| 2 | Júlia Nunes | 84629501711 | julia.nunes@uni.exemplo | Universidade Regional | Inteligência Artificial |
| 3 | Paulo Henrique | 37261840580 | paulo.h@email.com | NULL | Engenharia de Software |
| 4 | Renata Barros | 59012784379 | renata.barros@cultura.exemplo | Instituto Cultural do Cariri | Produção Cultural |
| 5 | Tiago Menezes | 12873405635 | tiago.menezes@techcariri.exemplo | Tech Cariri | Computação em Nuvem |

### Organizador
---
| id_usuario | instituicao | cnpj | contato |
| --- | --- | --- | --- |
| 1 | Liga Acadêmica de Dados da UFCA | 11222333000181 | (88) 99999-0001 |
| 2 | Núcleo de Eventos do CCT | 12345678000195 | (88) 99999-0002 |
| 5 | Associação Cultural do Cariri | 98765432000198 | (88) 99999-0003 |
| 7 | Produtora Cariri Eventos | 45678912000155 | (88) 99999-0004 |
| 9 | Instituto de Tecnologia do Cariri | 32165498000139 | (88) 99999-0005 |

### Evento
---
| id_evento | titulo | tipo | modalidade | link_online | data_inicio | data_fim | vagas | valor | status | id_organizador | id_local |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Semana de Tecnologia UFCA | Acadêmico | Presencial | NULL | 2026-11-10 08:00 | 2026-11-12 18:00 | 100 | 20.00 | Encerrado | 2 | 1 |
| 2 | Oficina de Modelagem de Dados | Acadêmico | Online | https://oficina.exemplo/oficina-er | 2026-12-20 19:00 | 2026-12-20 21:00 | 80 | 0.00 | Publicado | 2 | NULL |
| 3 | Festival Cultural do Cariri | Cultural | Presencial | NULL | 2027-01-15 18:00 | 2027-01-16 23:00 | 300 | 30.00 | Rascunho | 5 | 2 |
| 4 | Encontro de Egressos | Profissional | Presencial | NULL | 2026-10-05 14:00 | 2026-10-05 18:00 | 150 | 0.00 | Encerrado | 7 | 1 |
| 5 | Mostra de Cinema Regional | Cultural | Presencial | NULL | 2026-09-18 18:00 | 2026-09-18 22:00 | 200 | 10.00 | Encerrado | 5 | 2 |
| 6 | Hackathon do Cariri | Acadêmico | Presencial | NULL | 2026-12-12 09:00 | 2026-12-12 18:00 | 40 | 0.00 | Cancelado | 1 | 4 |

### Notificacao
---
| id_notificacao | assunto | corpo | data_hora_envio | id_evento |
| --- | --- | --- | --- | --- |
| 1 | Alteração de horário do minicurso | O minicurso de SQL passou a começar às 14h, no mesmo local. | 2026-11-08 10:00 | 1 |
| 2 | Lembrete de credenciamento | O credenciamento começa às 8h, no hall do auditório. | 2026-11-09 09:00 | 1 |
| 3 | Link de acesso à oficina | O link de acesso está disponível na página do evento. | 2026-12-05 09:00 | 2 |
| 4 | Alteração de horário do debate | O debate com os realizadores começará às 20h. | 2026-09-16 12:00 | 5 |
| 5 | Cancelamento do Hackathon | O evento foi cancelado. Pedimos desculpas pelo transtorno. | 2026-12-04 10:00 | 6 |

### Atividade
---
| id_evento | numero_atividade | titulo | data_hora_inicio | data_hora_fim | vagas |
| --- | --- | --- | --- | --- | --- |
| 1 | 1 | Abertura e Palestra Magna | 2026-11-10 09:00 | 2026-11-10 11:00 | NULL (aberta) |
| 1 | 2 | Minicurso de SQL | 2026-11-11 14:00 | 2026-11-11 18:00 | 30 |
| 1 | 3 | Mesa-redonda sobre IA | 2026-11-12 09:00 | 2026-11-12 12:00 | NULL (aberta) |
| 2 | 1 | Oficina de Modelagem ER | 2026-12-20 19:00 | 2026-12-20 21:00 | 50 |
| 3 | 1 | Show de Abertura | 2027-01-15 20:00 | 2027-01-15 22:00 | NULL (aberta) |
| 4 | 1 | Painel de Trajetórias Profissionais | 2026-10-05 14:00 | 2026-10-05 16:00 | NULL (aberta) |
| 4 | 2 | Roda de Networking | 2026-10-05 16:00 | 2026-10-05 18:00 | 60 |
| 5 | 1 | Sessão de Curtas Regionais | 2026-09-18 18:00 | 2026-09-18 20:00 | NULL (aberta) |
| 5 | 2 | Debate com Realizadores | 2026-09-18 20:00 | 2026-09-18 22:00 | 100 |
| 6 | 1 | Maratona de Programação | 2026-12-12 09:00 | 2026-12-12 18:00 | 40 |

### Inscricao
---
| id_inscricao | id_usuario | id_evento | data_inscricao | status |
| --- | --- | --- | --- | --- |
| 1 | 1 | 1 | 2026-11-01 | Confirmada |
| 2 | 3 | 1 | 2026-11-02 | Confirmada |
| 3 | 4 | 1 | 2026-11-03 | Confirmada |
| 4 | 6 | 1 | 2026-11-04 | Cancelada |
| 5 | 1 | 2 | 2026-12-01 | Confirmada |
| 6 | 3 | 2 | 2026-12-02 | Confirmada |
| 7 | 1 | 4 | 2026-09-28 | Confirmada |
| 8 | 4 | 4 | 2026-09-29 | Confirmada |
| 9 | 1 | 5 | 2026-09-10 | Confirmada |
| 10 | 8 | 6 | 2026-11-20 | Confirmada |

### Ingresso
---
| codigo | id_inscricao | valor | data_emissao |
| --- | --- | --- | --- |
| ING-0001 | 1 | 20.00 | 2026-11-01 14:32 |
| ING-0002 | 2 | 20.00 | 2026-11-02 09:15 |
| ING-0003 | 3 | 20.00 | 2026-11-03 16:40 |
| ING-0004 | 5 | 0.00 | 2026-12-01 10:05 |
| ING-0005 | 6 | 0.00 | 2026-12-02 11:20 |
| ING-0006 | 7 | 0.00 | 2026-09-28 08:50 |
| ING-0007 | 8 | 0.00 | 2026-09-29 13:10 |
| ING-0008 | 9 | 10.00 | 2026-09-10 19:30 |
| ING-0009 | 10 | 0.00 | 2026-11-20 15:00 |

### Inscricao_Atividade
---
| id_inscricao | id_evento | numero_atividade | presenca |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 1 |
| 1 | 1 | 2 | 1 |
| 1 | 1 | 3 | 1 |
| 2 | 1 | 1 | 1 |
| 2 | 1 | 2 | 0 |
| 3 | 1 | 3 | 1 |
| 5 | 2 | 1 | 0 |
| 7 | 4 | 1 | 1 |
| 9 | 5 | 1 | 1 |
| 9 | 5 | 2 | 0 |

### Certificado
---
| id_certificado | data_emissao | codigo_validacao | tipo | horas | id_inscricao |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-11-13 | CERT-7F3A91 | Evento | 9 | 1 |
| 2 | 2026-11-13 | CERT-2B8D40 | Atividade | 2 | 1 |
| 3 | 2026-11-13 | CERT-9C1E55 | Atividade | 4 | 1 |
| 4 | 2026-11-13 | CERT-4A6F72 | Atividade | 3 | 1 |
| 5 | 2026-11-13 | CERT-E83B19 | Atividade | 2 | 2 |
| 6 | 2026-11-13 | CERT-5D0C86 | Atividade | 3 | 3 |
| 7 | 2026-11-13 | CERT-1F9A37 | Evento | 3 | 3 |
| 8 | 2026-10-06 | CERT-B62E04 | Atividade | 2 | 7 |
| 9 | 2026-10-06 | CERT-3C7D58 | Evento | 2 | 7 |
| 10 | 2026-09-19 | CERT-8A4B21 | Atividade | 2 | 9 |

### Certificado_Atividade
---
| id_certificado | id_evento | numero_atividade |
| --- | --- | --- |
| 2 | 1 | 1 |
| 3 | 1 | 2 |
| 4 | 1 | 3 |
| 5 | 1 | 1 |
| 6 | 1 | 3 |
| 8 | 4 | 1 |
| 10 | 5 | 1 |

### Ministra
---
| id_palestrante | id_evento | numero_atividade |
| --- | --- | --- |
| 2 | 1 | 1 |
| 1 | 1 | 2 |
| 2 | 1 | 3 |
| 3 | 1 | 3 |
| 1 | 2 | 1 |
| 3 | 4 | 1 |
| 5 | 4 | 2 |
| 4 | 5 | 1 |
| 4 | 5 | 2 |
| 5 | 6 | 1 |

### Notificacao_usuario
---
| id_usuario | id_notificacao | lida | data_leitura |
| --- | --- | --- | --- |
| 1 | 1 | 1 | 2026-11-08 |
| 3 | 1 | 0 | NULL |
| 4 | 1 | 1 | 2026-11-08 |
| 1 | 2 | 1 | 2026-11-09 |
| 3 | 2 | 0 | NULL |
| 4 | 2 | 0 | NULL |
| 1 | 3 | 1 | 2026-12-05 |
| 3 | 3 | 0 | NULL |
| 1 | 4 | 1 | 2026-09-16 |
| 8 | 5 | 0 | NULL |


## 6. Consultas em Linguagem Natural

| ID | Pergunta | Tabelas envolvidas |
| --- | --- | --- |
| Q1 | Quais participantes estão inscritos em um determinado evento? | `usuario`, `inscricao`, `evento` |
| Q2 | Quais atividades cada palestrante ministra, e em qual evento e horário elas ocorrem? | `palestrante`, `ministra`, `atividade`, `evento` |
| Q3 | Quantas horas de atividades um usuário acumulou com presença registrada, separadas por tipo de evento? | `usuario`, `inscricao`, `inscricao_atividade`, `atividade`, `evento` |
| Q4 | Quais certificados um determinado usuário recebeu, com o tipo, as horas e o evento correspondente? | `certificado`, `certificado_atividade`, `inscricao`, `evento`, `atividade` |
| Q5 | Quais notificações foram enviadas sobre um determinado evento, por qual organizador, e quantos destinatários já as leram? | `notificacao`, `organizador`, `notificacao_usuario` |

### Respostas com a amostra de dados 

#### **Q1**: Participantes inscritos no evento "Semana de Tecnologia UFCA" (id 1)

| Participante | E-mail | Data da inscrição |
| --- | --- | --- |
| Ana Souza | ana.souza@email.com | 2026-11-01 |
| Carla Mendes | carla.mendes@email.com | 2026-11-02 |
| Diego Ferreira | diego.ferreira@email.com | 2026-11-03 |

#### **Q2**: Atividades de cada palestrante, com evento e horário

| Palestrante | Atividade | Evento | Horário |
| --- | --- | --- | --- |
| Júlia Nunes | Abertura e Palestra Magna | Semana de Tecnologia UFCA | 2026-11-10, 09:00 às 11:00 |
| Júlia Nunes | Mesa-redonda sobre IA | Semana de Tecnologia UFCA | 2026-11-12, 09:00 às 12:00 |
| Marcos Lima | Minicurso de SQL | Semana de Tecnologia UFCA | 2026-11-11, 14:00 às 18:00 |
| Marcos Lima | Oficina de Modelagem ER | Oficina de Modelagem de Dados | 2026-12-20, 19:00 às 21:00 |
| Paulo Henrique | Painel de Trajetórias Profissionais | Encontro de Egressos | 2026-10-05, 14:00 às 16:00 |
| Paulo Henrique | Mesa-redonda sobre IA | Semana de Tecnologia UFCA | 2026-11-12, 09:00 às 12:00 |
| Renata Barros | Sessão de Curtas Regionais | Mostra de Cinema Regional | 2026-09-18, 18:00 às 20:00 |
| Renata Barros | Debate com Realizadores | Mostra de Cinema Regional | 2026-09-18, 20:00 às 22:00 |
| Tiago Menezes | Roda de Networking | Encontro de Egressos | 2026-10-05, 16:00 às 18:00 |
| Tiago Menezes | Maratona de Programação | Hackathon do Cariri | 2026-12-12, 09:00 às 18:00 |

#### **Q3**: Horas com presença registrada da usuária Ana Souza (id 1), por tipo de evento

| Tipo de evento | Atividades com presença | Horas |
| --- | --- | --- |
| Acadêmico | Abertura e Palestra Magna (2h), Minicurso de SQL (4h), Mesa-redonda sobre IA (3h) | 9 |
| Cultural | Sessão de Curtas Regionais (2h) | 2 |
| Profissional | Painel de Trajetórias Profissionais (2h) | 2 |
| **Total** | | **13** |

#### **Q4**: Certificados do usuário Diego Ferreira (id 4)

| Tipo | Horas | Evento | Atividade |
| --- | --- | --- | --- |
| Atividade | 3 | Semana de Tecnologia UFCA | Mesa-redonda sobre IA |
| Evento | 3 | Semana de Tecnologia UFCA | Certificado geral do evento |

#### **Q5**: Notificações do evento "Semana de Tecnologia UFCA" (id 1)

| Notificação | Enviada em | Organizador | Destinatários | Já leram |
| --- | --- | --- | --- | --- |
| Alteração de horário do minicurso | 2026-11-08 10:00 | Bruno Alves | 3 | 2 |
| Lembrete de credenciamento | 2026-11-09 09:00 | Bruno Alves | 3 | 1 |


## 7. Normalização 
### Dependências Funcionais (DFs)
---
| Tabela | Dependências funcionais |
| --- | --- |
| Usuario | `id_usuario` -> `cpf`, `nome`, `email`, `senha_hash`. `cpf` -> `id_usuario` e `email` -> `id_usuario` (chaves candidatas)|
| Organizador | `id_usuario` -> `instituicao`, `cnpj`, `contato`. Também `cnpj` -> `id_usuario` |
| Local | `id_local` -> `nome`, `logradouro`, `numero`, `bairro`, `cidade`, `uf`, `capacidade`. Também (`nome`, `logradouro`, `numero`, `cidade`, `uf`) -> `id_local` |
| Evento | `id_evento` -> `titulo`, `tipo`, `modalidade`, `link_online`, `data_inicio`, `data_fim`, `vagas`, `valor`, `status`, `id_organizador`, `id_local` |
| Atividade | (`id_evento`, `numero_atividade`) -> `titulo`, `data_hora_inicio`, `data_hora_fim`, `vagas` |
| Palestrante | `id_palestrante` -> `nome`, `cpf`, `email`, `instituicao`, `area_atuacao`. Também `cpf` -> `id_palestrante` e `email` -> `id_palestrante` |
| Ministra | Sem atributos fora da chave (`id_palestrante`, `id_evento`, `numero_atividade`) |
| Inscricao | `id_inscricao` -> `id_usuario`, `id_evento`, `data_inscricao`, `status`. Também (`id_usuario`, `id_evento`) -> `id_inscricao` |
| Inscricao_Atividade | (`id_inscricao`, `id_evento`, `numero_atividade`) -> `presenca` |
| Ingresso | `codigo` -> `id_inscricao`, `valor`, `data_emissao`. Também `id_inscricao` -> `codigo` |
| Certificado | `id_certificado` -> `data_emissao`, `codigo_validacao`, `tipo`, `horas`, `id_inscricao`. Também `codigo_validacao` -> `id_certificado` |
| Certificado_Atividade | `id_certificado` -> `id_evento`, `numero_atividade` |
| Notificacao | `id_notificacao` -> `assunto`, `corpo`, `data_hora_envio`, `id_evento` |
| Notificacao_usuario | (`id_usuario`, `id_notificacao`) -> `lida`, `data_leitura` |

`Ingresso.valor` não é derivado de `Evento.valor`: o RF13 (RN03) guarda o valor do evento **no momento da inscrição**, que pode mudar depois.

### Primeira Forma Normal (1FN)
---

**Regra:** todos os atributos devem ser atômicos (um único valor por coluna), sem grupos repetitivos nem colunas multivaloradas, e cada tabela deve ter uma chave primária definida.

**Análise:**

| Entidade | Atende? | Justificativa |
|---|---|---|
| Usuário | Sim | Atributos atômicos; PK `id_usuario` |
| Organizador | Sim | Atributos atômicos; PK `id_usuario` (também FK para Usuário) |
| Local | Sim | Endereço decomposto em logradouro, numero, bairro, cidade e uf, todos atômicos; PK id_local |
| Evento | Sim | `tipo`, `modalidade` e `status` guardam um único valor de domínio |
| Atividade | Sim | Atributos atômicos; PK composta |
| Palestrante | Sim | Atributos atômicos; PK `id_palestrante` |
| Inscrição | Sim | Atributos atômicos; PK `id_inscricao` |
| Ingresso | Sim | Atributos atômicos; PK `codigo`, com `id_inscricao` como FK única || Inscricao_Atividade | Sim | Atributos atômicos; PK composta (`id_inscricao`, `id_evento`, `numero_atividade`) |
| Certificado | Sim | Atributos atômicos; PK `id_certificado` |
| Notificação | Sim | Atributos atômicos; PK `id_notificacao` |

### Segunda Forma Normal (2FN)
---
**Regra:** Atributos não chave devem depender da chave primária como um e não parcialmente

**Verificação da tabela Atividade:**

| Atributo | Depende de | É Parcial? |
|---|---|---|
| `titulo` | (`id_evento`, `numero_atividade`) | Não |
| `data_hora_inicio` | (`id_evento`, `numero_atividade`) | Não |
| `data_hora_fim` | (`id_evento`, `numero_atividade`) | Não |
| `vagas` | (`id_evento`, `numero_atividade`) | Não |

### Terceira Forma Normal (3FN)
---
**Regra:** Nenhum atributo não chave pode depender de outro atributo não chave. Todo atributo deve depender **somente da chave primária** (Não pode ter Dependências Transitivas).

**Análise:**

| Tabela | Dependência problemática | Por que não se encaixa na 3FN |
|---|---|---|
| Atividade | `data_hora_inicio`, `data_hora_fim` → `carga_horaria` | A carga horária é calculada pelos horários, e não pela chave. |
| Notificação | `id_evento` → `id_organizador` | Só o organizador do evento envia a notificação (RF18, RN01), então o autor é determinado pelo evento. |
| Certificado | `id_inscricao` → `id_evento` | A inscrição já pertence a um único evento, então `id_evento` é determinado por `id_inscricao`. |
| Ingresso | `id_inscricao` → `id_usuario` | A inscrição já pertence a um único usuário. |

**Tabela Corrigida:**

| Tabela | Correção |
|---|---|
| Atividade | Remoção de `carga_horaria`, que passa a ser **atributo derivado** (`data_hora_fim − data_hora_inicio`) |
| Notificação | Remoção de `id_organizador`. O autor é obtido por `Notificacao → Evento → Organizador`. |
| Certificado | Remoção de `id_evento` e `numero_atividade`. O evento é obtido pela inscrição, e os dados da atividade passam para a nova tabela `Certificado_Atividade`. |
| Ingresso | Remoção de `id_usuario`. O usuário é obtido pela inscrição. |

**Certificado (após a correção):**

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_certificado | INT | PK | |
| data_emissao | DATE | NOT NULL | |
| codigo_validacao | VARCHAR | UK, NOT NULL | |
| tipo | VARCHAR | NOT NULL | Atividade ou Evento |
| horas | INT | NOT NULL | |
| id_inscricao | INT | FK -> Inscricao(id_inscricao), NOT NULL | o evento é obtido pela inscrição |

**Certificado_Atividade (Criação de nova Tabela):**

| Coluna | Tipo | Restrições | Observações |
| --- | --- | --- | --- |
| id_certificado | INT | PK, FK -> Certificado(id_certificado) | existe apenas para certificados do tipo Atividade |
| id_evento | INT | NOT NULL, FK composta -> Atividade(id_evento, numero_atividade) | |
| numero_atividade | INT | NOT NULL, FK composta -> Atividade(id_evento, numero_atividade) | |

## 7.1. Tabela Problema

**PROGRAMACAO**

| id_evento | titulo_evento | id_organizador | nome_organizador | numero_atividade | titulo_atividade | data_hora_inicio | palestrantes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Semana de Tecnologia UFCA | 2 | Bruno Alves | 1 | Abertura e Palestra Magna | 2026-11-10 09:00 | 2 - Júlia Nunes (Universidade Regional) |
| 1 | Semana de Tecnologia UFCA | 2 | Bruno Alves | 2 | Minicurso de SQL | 2026-11-11 14:00 | 1 - Marcos Lima (UFCA) |
| 1 | Semana de Tecnologia UFCA | 2 | Bruno Alves | 3 | Mesa-redonda sobre IA | 2026-11-12 09:00 | 2 - Júlia Nunes (Universidade Regional); 3 - Paulo Henrique (sem instituição) |

### Primeira Forma Normal (1FN)
---
**Problema:** a coluna `palestrantes` guarda vários valores na mesma célula e mistura id, nome e instituição. Isso viola a 1FN.

### Correção:

**Programação**

| id_evento | numero_atividade | id_palestrante | titulo_evento | id_organizador | nome_organizador | titulo_atividade | data_hora_inicio | nome_palestrante | instituicao |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2 | Semana de Tecnologia UFCA | 2 | Bruno Alves | Abertura e Palestra Magna | 2026-11-10 09:00 | Júlia Nunes | Universidade Regional |
| 1 | 2 | 1 | Semana de Tecnologia UFCA | 2 | Bruno Alves | Minicurso de SQL | 2026-11-11 14:00 | Marcos Lima | UFCA |
| 1 | 3 | 2 | Semana de Tecnologia UFCA | 2 | Bruno Alves | Mesa-redonda sobre IA | 2026-11-12 09:00 | Júlia Nunes | Universidade Regional |
| 1 | 3 | 3 | Semana de Tecnologia UFCA | 2 | Bruno Alves | Mesa-redonda sobre IA | 2026-11-12 09:00 | Paulo Henrique | NULL |


### Segunda Forma Normal (2FN)
---
**Problema:** o título do evento e o nome do organizador se repetem em todas as linhas, o que gera redundância.

### Correção:

**EVENTO** (PK: `id_evento`)

| id_evento | titulo_evento | id_organizador | nome_organizador |
| --- | --- | --- | --- |
| 1 | Semana de Tecnologia UFCA | 2 | Bruno Alves |

**ATIVIDADE** (PK: `id_evento`, `numero_atividade`)

| id_evento | numero_atividade | titulo_atividade | data_hora_inicio |
| --- | --- | --- | --- |
| 1 | 1 | Abertura e Palestra Magna | 2026-11-10 09:00 |
| 1 | 2 | Minicurso de SQL | 2026-11-11 14:00 |
| 1 | 3 | Mesa-redonda sobre IA | 2026-11-12 09:00 |

**PALESTRANTE** (PK: `id_palestrante`)

| id_palestrante | nome_palestrante | instituicao |
| --- | --- | --- |
| 1 | Marcos Lima | UFCA |
| 2 | Júlia Nunes | Universidade Regional |
| 3 | Paulo Henrique | NULL |

**MINISTRA** (PK: `id_palestrante`, `id_evento`, `numero_atividade`)

| id_palestrante | id_evento | numero_atividade |
| --- | --- | --- |
| 2 | 1 | 1 |
| 1 | 1 | 2 |
| 2 | 1 | 3 |
| 3 | 1 | 3 |


### Terceira Forma Normal (3FN)
---
**Problema:** Dependencência Funcional Transitiva entre `id_evento → id_organizador → nome_organizador`

### Correção:

**EVENTO**

| id_evento | titulo_evento | id_organizador |
| --- | --- | --- |
| 1 | Semana de Tecnologia UFCA | 2 |

**USUARIO**

| id_usuario | nome |
| --- | --- |
| 2 | Bruno Alves |