# Vendinha · Controle de vendas a prazo

Projeto em dupla de **Mateus Oliveira e Carlos Heinrich**, desenvolvido na disciplina Plataforma de Desenvolvimento de Sistemas da Unimar, no segundo semestre de 2026 (cenário 1).

A aplicação registra compras no fiado e mostra quanto cada cliente ainda deve. A equipe pode usar o aplicativo Windows Forms ou a API REST. As duas interfaces compartilham as regras de negócio em C#.

**C# · .NET 8 · Entity Framework Core · PostgreSQL · Windows Forms · ASP.NET Core**

## Como funciona

A listagem ordena os clientes pelo valor devido, com busca por nome e dez registros por página. A idade é calculada a partir da data de nascimento. O cadastro exige nome, data de nascimento e CPF válido e único. O e-mail é opcional e passa por validação quando informado.

Cada cliente pode ter somente **uma dívida em aberto**, sempre com valor positivo. Depois da quitação, uma nova compra a prazo pode ser registrada.

## Organização do código

| Diretório | Responsabilidade |
| --- | --- |
| [Vendinha](Vendinha) | Modelos, contexto de banco, validações e serviços com regras de negócio. |
| [Vendinha.Api](Vendinha.Api) | Controladores REST e documentação Swagger. |
| [Vendinha.Desktop](Vendinha.Desktop) | Telas do aplicativo Windows Forms. |
| [database](database) | Script SQL para preparar a base. |

## Execução local

1. Instale o SDK do .NET 8 e o PostgreSQL. Para o aplicativo desktop, use Windows.
2. Crie um banco local com `CREATE DATABASE vendinha;` e execute [schema.sql](database/schema.sql) nele.
3. Confira os parâmetros de conexão locais em `Vendinha/Configuracao.cs` e `Vendinha.Api/appsettings.json`. Não publique credenciais pessoais.
4. Na raiz do projeto, execute a interface desejada.

~~~bash
dotnet run --project Vendinha.Api
~~~

Abra o [Swagger local](http://localhost:5080/swagger) e consulte os [exemplos HTTP](Vendinha.Api/Vendinha.Api.http). Para iniciar o desktop, abra a solução no Visual Studio ou execute em outro terminal no Windows o comando abaixo.

~~~bash
dotnet run --project Vendinha.Desktop
~~~

## Roteiro de verificação manual

Em uma base de teste, cadastre um cliente fictício e registre uma dívida de R$ 50. Tente registrar outra sem pagar a primeira. O sistema deve recusar a segunda dívida. Marque a primeira como paga e repita a operação. Agora o novo lançamento deve ser aceito.

## Rotas da API

| Método | Rota | O que faz |
|---|---|---|
| GET | `/api/clientes?pesquisa=&pagina=1` | Lista os clientes |
| GET | `/api/clientes/{id}` | Busca um cliente |
| POST | `/api/clientes` | Cadastra cliente |
| PUT | `/api/clientes/{id}` | Altera cliente |
| DELETE | `/api/clientes/{id}` | Exclui cliente |
| GET | `/api/clientes/{id}/dividas` | Lista as dívidas do cliente |
| POST | `/api/clientes/{id}/dividas` | Cadastra dívida |
| PUT | `/api/dividas/{id}/pagar` | Marca dívida como paga |
| DELETE | `/api/dividas/{id}` | Exclui dívida |

Exemplo para cadastrar cliente:

```json
{
  "nome": "Cliente de Teste",
  "cpf": "529.982.247-25",
  "dataNascimento": "1990-05-10",
  "email": "cliente@example.com"
}
```

Exemplo para cadastrar dívida:

```json
{ "valor": 50.00 }
```
