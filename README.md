# Hotel API

API REST para gestão de hotéis: cadastro de hotéis, quartos e hóspedes e criação de reservas com validação de período. Feita com Spring Boot, JPA e PostgreSQL, com documentação interativa no Swagger.

## Funcionalidades

- CRUD de hotéis, com busca por cidade e por categoria
- Cadastro de quartos por hotel, com status (novos quartos começam como `DISPONIVEL`)
- Cadastro e consulta de hóspedes por CPF
- Criação de reservas com validação das datas: entrada e saída obrigatórias, saída depois da entrada e nada no passado
- Cancelamento de reservas
- Datas de criação e atualização do hotel preenchidas pela auditoria do JPA
- Erros padronizados em JSON: `400` para dados inválidos, `404` para registros inexistentes e `409` para conflitos

## Tecnologias

Java 17, Spring Boot 4, Spring Data JPA, Bean Validation, PostgreSQL, springdoc-openapi, Lombok e Gradle.

## Rodando localmente

Pré-requisitos: Java 17 e PostgreSQL com um banco chamado `hotel_db`.

```powershell
git clone https://github.com/vsalescode/hotel-api.git
cd hotel-api
.\gradlew.bat bootRun
```

A conexão vem das variáveis `DB_URL`, `DB_USERNAME` e `DB_PASSWORD` (padrões: `jdbc:postgresql://localhost:5432/hotel_db`, `postgres` e `postgres`). Por exemplo, `$env:DB_PASSWORD = "sua-senha"` antes do `bootRun`. As tabelas são criadas pelo Hibernate (`ddl-auto=update`). A API sobe na porta `8080` e a documentação fica em `http://localhost:8080/swagger-ui.html`.

## Uso

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/hoteis` | Cadastra um hotel |
| `GET` | `/hoteis` | Lista os hotéis |
| `GET` | `/hoteis/{id}` | Busca um hotel |
| `GET` | `/hoteis/cidade/{cidade}` | Lista hotéis de uma cidade |
| `GET` | `/hoteis/categoria/{categoria}` | Lista hotéis de uma categoria |
| `PUT` | `/hoteis/{id}` | Atualiza um hotel |
| `DELETE` | `/hoteis/{id}` | Remove um hotel |
| `POST` | `/api/quartos/hotel/{hotelId}` | Cadastra um quarto no hotel |
| `GET` | `/api/quartos/hotel/{hotelId}` | Lista os quartos do hotel |
| `PATCH` | `/api/quartos/{id}/status` | Altera o status do quarto |
| `POST` | `/api/hospedes` | Cadastra um hóspede |
| `GET` | `/api/hospedes` | Lista os hóspedes |
| `GET` | `/api/hospedes/{cpf}` | Busca um hóspede pelo CPF |
| `POST` | `/reservas` | Cria uma reserva confirmada |
| `PATCH` | `/reservas/{id}/cancelar` | Cancela uma reserva |

Exemplo de cadastro de hotel:

```powershell
Invoke-RestMethod -Method Post http://localhost:8080/hoteis -ContentType 'application/json' -Body '{
  "nome": "Hotel Beira Mar",
  "categoria": "4 estrelas",
  "email": "contato@beiramar.com",
  "cidade": "Fortaleza",
  "estado": "CE"
}'
```

## Testes

O projeto tem apenas o teste de carregamento do contexto do Spring, que precisa de um PostgreSQL local.

## Decisões de projeto

- **Regras de reserva no serviço:** a validação do período fica em `ReservaService`, dentro de uma transação, e não no controller.
- **Tratamento global de erros:** um `@RestControllerAdvice` converte exceções em respostas com status, mensagem, caminho e horário.
- **Fuso horário explícito:** JPA e Jackson usam `America/Fortaleza`, então as datas não mudam conforme a máquina que roda a API.

## Limitações e próximos passos

- Impedir reservas sobrepostas no mesmo quarto (o modelo `ReservaQuarto` já existe, mas ainda não é usado)
- Endpoints para funcionários e pagamentos, que já têm entidade e repositório
- Testes de integração e CI
- Migrations com Flyway
