# 3-renegociacao

## 1. Ter uma aquisição

O primeiro passo para realizar uma baixa de parcela é ter realizado uma aquisição para. Para isso, siga os passos do guia de [Como fazer uma requisição](https://kanastra.mintlify.app/docs/guias/1-aquisicao).

## 2. Criar renegociação

Para criar uma renegociação, utilize o endpoint `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/renegotiations`

Ao criar uma renegociação, você receberá notificações via callback sobre a situação da remessa enviada.

Este endpoint permite:

- Liquidar parcelas existentes (**liquidated**);
- Criar novas condições (**conditions**);
- Realizar liquidações substitutivas (**settlements**);
- Anexar arquivos de suporte (**files**);

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/renegotiations" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "conditions": [
      {
        "externalId": "new-installment-001",   //STRING | OBRIGATÓRIO
        "amount": 5000.00,                     //NUMBER | OBRIGATÓRIO
        "dueDate": "20261231",                 //STRING/DATE | OBRIGATÓRIO
        "acquisitionPrice": 4800.00,           //NUMBER | OPCIONAL
        "installmentNumber": 1                 //INTEGER | OPCIONAL
      }
    ],
    "settlements": [
      {
        "externalId": "old-inst-003",          //STRING | OBRIGATÓRIO
        "paidAmount": 2500.00                  //NUMBER | OPCIONAL
      }
    ],
    "liquidated": [
      {
        "externalId": "old-inst-002",          //STRING | OBRIGATÓRIO
        "paidAmount": 1500.00                  //NUMBER | OBRIGATÓRIO
      }
    ],
    "files": [
      {
        "category": "contrato",                //STRING/ENUM | OBRIGATÓRIO
        "name": "renegotiation.pdf",           //STRING | OBRIGATÓRIO
        "content": "JVBERi0xLjQKJc..."         //STRING (BASE64) | OPCIONAL
      }
    ]
  }'
```

Os parâmetros de URL `vehicleSlug` e `classSlug` são informações enviadas ao cliente durante o primeiro cadastro na Kanastra.

Caso não tenha acesso a essas informações, entre em contato com o time de suporte por email: `contato@kanastra.com.br`

Exemplo de resposta:

```json
{
  "message": "Renegotiation created successfully",
  "remittanceUUID": "550e8400-e29b-41d4-a716-446655440000"
}
```

## 3. Enviar renegociação

Ponto 1: esse passo é necessário?

Após criar a renegociação, é necessário enviá-la para processamento utilizando o endpoint `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit`

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
  "remittances": [
    {
      "remittancesUUIDs": [
        "[\"550e8400-e29b-41d4-a716-446655440000\"",
        " \"550e8400-e29b-41d4-a716-446655440001\"]"
      ],
      "vehicleClassSlug": "fidc-creditas-ii"
    }
  ]
}'

```

Exemplo de resposta:

```json
{
  "message": "Remittance submitted successfully",
  "remittanceUuid": "550e8400-e29b-41d4-a716-446655440000",
  "status": "QUEUED",
  "submittedAt": "2026-01-16T21:03:18Z",
  "processingId": "a3c9f8b2-7c1d-4f35-9af6-12b4f3c0d9e1"
}
```

Ao enviar uma renegociação, você receberá notificações via callback sobre a situação da remessa enviada por este endpoint.