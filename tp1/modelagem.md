# TP1: Modelagem de Banco de Dados

## 1. Especificação dos Requisitos e Modelo Conceitual

### **ID:** **RF01**
* **Título:** Cadastro de Participante
* **Descrição:** O sistema deve permitir que o usuário crie uma conta informando nome completo, CPF, e-mail e senha para ele interagir com o sistema.
  * └── **RN 01 - Dados do Cadastro:** O mesmo CPF e o e-mail utilizados para a criação de uma conta não devem ser usados como parte do cadastro de outra conta.
* **Prioridade:** Alta
* **Status:** Concluído

### **ID:** **RF05**
* **Título:** Cadastro de Organizador
* **Descrição:** O sistema deve permitir que o usuário crie uma conta informando nome completo, CPF, e-mail, senha e instituição para ele cadastrar eventos no sistema.
  * └── **RN 01 - Dados do Cadastro:**  O mesmo CPF e o e-mail utilizados para a criação de uma conta não devem ser usados como parte do cadastro de outra conta.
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

### *ID:* *RF13*
* *Título:*  Filtragem de eventos
* *Descrição:* O sistema deve permitir que os participantes filtrem os eventos disponíveis por categorias  (Sociais, Acadêmicos, Esportivos) , data, local, e modalidade (presencial ou online).
  * └── **RN 01 - Visibilidade:** A filtragem deve considerar apenas ventos que estejam com status  “Ativo” no sistema.
  * └── **RN 02 - Combinação de Filtros:** O sistema deve permitir a aplicação simultânea de múltiplos filtros (ex: eventos Acadêmicos + Online + em determinada data), retornando apenas os eventos que atendam a todos os critérios selecionados.
* *Prioridade:* Alta
* *Status:* Concluído


## 2. MER (Modelo Entidade-Relacionamento)

### 2.1 - Entidades

| Entidade | Atributos | Chave primária | Observações |
| --- | --- | --- | --- |
| Usuário | id_usuario, cpf, nome, email | id_usuario | cpf e email devem ser `únicos` |
| Evento | id_evento, titulo, descricao, data_inicio, data_fim, local, tipo, vagas_totais, numero_inscritos, vagas_disponiveis | id_evento | vagas_disponiveis é um atributo derivado: `vagas_disponiveis` = `vagas_totais` - `numero_inscritos`. `numero_inscritos` é equivalente a quantidade de `Ingresso` do evento |
| Certificado | id_certificado, data_emissao, codigo_validacao, tipo, horas | id_certificado | `codigo_validacao` deve ser `único` |
| Organizador | id_usuario | id_usuario | é uma especialização de Usuário, `id_usuario` é chave estrangeira para `Usuario` |
| Ingresso | codigo, valor, data_emissao, id_usuario | codigo + id_usuario | Um ingresso por usuário para cada evento, `id_usuario` é chave estrangeira para `Usuario`. `codigo` e `id_usuario` formam uma chave composta |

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

## 3. DER (Diagrama Entidade-Relacionamento)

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

Exemplo:
### Aluno
| Colunas | Tipo | Restrições | Observações |
| --- | --- | --- | ---|
| id_usuario | INT | PK, AUTO_INCREMENT | identificador do usuário |
| cpf | CHAR(11) | UK, NOT NULL | somente números |
| nome | VARCHAR(50) | NOT NULL |  |
| email | VARCHAR(50) | NOT NULL |  |

## 6. Amostra Mínima de Dados
## 7. Consultas em Linguagem Natural
