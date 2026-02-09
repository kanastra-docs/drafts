# Introdução à API de Operations Receiver

Este documento apresenta todas as informações necessárias para utilizar a API de **Operations Receiver**.

## Organização dos documentos

A documentação de API de Operations Receiver está dividida em três categorias:

- **Introdução e contexto**: esta página
- **Referências**: informações completas sobre determinado endpoint
- **Guias**: manual passo a passo de como realizar determinado objetivo

## Contexto

Esta API oferece requisições para realizar as seguintes operações de **direitos creditórios**:

- **Aquisição**: compra de um direito creditório
- **Baixa**: retirada do direito creditório da carteira, por **pagamento**, **cancelamento** ou **liquidação**
- **Renegociação**: alteração de contrado de direito creditório, como valores, prazos, forma de pagamento, entre outros
- **Substituição**: troca de um direito creditório por outro, mantendo o valor ou garantias equivalentes
- **Prorrogação**: extensão do prazo de vencimento ou cumprimento do direito creditório originalmente pactuado

Direitos creditórios são valores a receber (recebíveis) que uma pessoa ou empresa tem **direito de receber** de outra entidade. O direito de receber um valor existe após uma prestação de serviços, oferta de crédito, vendas parceladas, financiamentos e outros tipos de contrato.

Uma compra de mil reais, parcelada em 10 vezes, por exemplo, gera para a loja (credor) um direito creditório de receber 100 reais por mês, por 10 meses. As parcelas são os direitos creditórios da loja que vendeu um produto ou serviço.

Os direitos creditórios são oficializados por meio de contratos e funcionam com diversos outros documentos:

- Boletos
- Duplicatas
- Notas promissórias
- Notas comerciais
- Faturas de cartão
- Cédulas de Créditos Bancários (CCBs)
- Contratos de Crédito Direto ao Consumidor (CDC)
- Contratos de empréstimo pessoal
- Outros contratos e documentos

## Ambientes

Esta API possui dois ambientes, um de homologação/sandbox e um de produção. O ambiente de homologação possui dados fictícios para testar todos os endpoints.

Utilize o ambiente de homologação para realizar a implantação nos seus sistemas, depois atualize os endpoints para produção quando estiver tudo testado.

- URL base de **Sandbox**: `https://api-operation-receiver-sandbox.kanastra.com.br`
- URL base de **Produção**: `https://api-operation-receiver.kanastra.com.br`

## Autenticação

Antes de utilizar a API, é necessário ter credenciais do Tech Hub, geradas pela Kanastra. Se ainda não tiver credenciais Kanastra, entre em contato com o time comercial (comercial@kanastra.com.br).

Serão geradas as informações:

- `grant_type`: define o tipo de fluxo usado para solicitar o token de autenticação
- `client_id`: identificador único da sua aplicação fornecido pela Kanastra
- `client_secret`: chave secreta usada para validar sua aplicação na geração do token

Essas informações são **obrigatórias** para a geração do token de autenticação da API e devem ser informadas no cabeçalho da requisição, conforme o exemplo de requisição abaixo.

Exemplo de requisição:

```json
curl \
  --request POST \
  --url 'https://api-operation-receiver.kanastra.com.br/auth/token' \
  --header 'Accept: application/json' \
  --header 'Content-Type: application/x-www-form-urlencoded' \
  --data-urlencode 'grant_type=SEU-GRANT-TYPE' \
  --data-urlencode 'client_id=SEU-CLIENT-ID' \
  --data-urlencode 'client_secret=SEU-CLIENT-SECRET'
```

Substitua o valor dos campos do corpo, pelas suas credenciais.

**Importante**: esta requisição utiliza o cabeçalho `Content-Type: application/x-www-form-urlencoded` e, por conta disso, o corpo deve ser informado por `--data-urlencode` ou `-d`, sua versão menos verbosa.

Exemplo de resposta (200 OK):

```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "expires_in": 300,
  "not-before-policy": 0,
  "refresh_expires_in": 0,
  "scope": "profile email",
  "token_type": "Bearer"
}
```

Salve o valor da chave `access_token` em algum lugar seguro, essa informação deve ser informada no cabeçalho das próximas requisições.

Após ser gerado, o token de API tem validade de 5 minutos.