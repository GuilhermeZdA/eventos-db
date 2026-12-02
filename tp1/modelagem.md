# TP1: Modelagem de Banco de Dados

## 1. Especificação dos Requisitos e Modelo Conceitual
## 2. MER (Modelo Entidade-Relacionamento)

Exemplo: 
| Entidade | Atributos | Chave primária |
| --- | --- | --- |
| Usuário | id_usuario, cpf, nome, email | id_usuario |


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
