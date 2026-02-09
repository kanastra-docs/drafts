# 4-substituicao

## 1. Ter uma aquisição

O primeiro passo para realizar uma baixa de parcela é ter realizado uma aquisição. Para isso, siga os passos do guia de [Como fazer uma requisição](https://kanastra.mintlify.app/docs/guias/1-aquisicao).

## 2. Criar substituição

Para criar uma substituição, utilize o endpoint `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/substitutions`.

Ao criar uma substituição, você receberá notificações via callback sobre a situação da remessa enviada.

Este endpoint permite:

- Liquidar parcelas existentes (**settlements**);
- Criar novos títulos/bonds (**bonds**);
- Enviar informações do vendedor (**seller**);
- Anexar arquivos de suporte (**files**, se aplicável);
- Preencher dados personalizados (**customFields**, se aplicável).

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/substitutions"
-H "Content-Type: application/json"
-H "Accept: application/json"
-H "Authorization: Bearer YOUR_ACCESS_TOKEN"
-d '{
    "settlements": [
      {
        "externalId": "old-installment-001",   //STRING | OBRIGATÓRIO
        "paidAmount": 2000.00,                 //NUMBER | OBRIGATÓRIO
        "type": "TOTAL"                        //STRING/ENUM | OBRIGATÓRIO
      }
    ],
    "bonds": [
      {
        "externalId": "new-bond-001",          //STRING | OBRIGATÓRIO
        "assetType": "DUPLICATA_MERCANTIL",    //STRING/ENUM | OBRIGATÓRIO
        "nominalAmount": 3000.00,              //NUMBER | OBRIGATÓRIO
        "emissionDate": "20260110",            //STRING/DATE | OBRIGATÓRIO
        "paymentDate": "20260115",             //STRING/DATE | OBRIGATÓRIO
        "rateType": "PRE",                     //STRING/ENUM | OBRIGATÓRIO
        "installments": [
          {
            "externalId": "new-inst-001",      //STRING | OBRIGATÓRIO
            "nominalAmount": 3000.00,          //NUMBER | OBRIGATÓRIO
            "dueDate": "20260215"              //STRING/DATE | OBRIGATÓRIO
          }
        ],
        "sponsor": {
          "governmentId": "15581638000130",    //STRING | OBRIGATÓRIO
          "name": "Empresa Exemplo Ltda.",     //STRING | OBRIGATÓRIO
          "personType": "LEGAL_PERSON",        //STRING/ENUM | OBRIGATÓRIO
          "address": {
            "street": "Av. Paulista",          //STRING | OBRIGATÓRIO
            "number": "1000",                  //STRING | OBRIGATÓRIO
            "district": "Bela Vista",          //STRING | OBRIGATÓRIO
            "city": "São Paulo",               //STRING | OBRIGATÓRIO
            "state": "SP",                     //STRING | OBRIGATÓRIO
            "country": "BR",                   //STRING | OBRIGATÓRIO
            "zipCode": "01311000"              //STRING | OBRIGATÓRIO
          }
        }
      }
    ],
    "seller": {
      "governmentId": "42085718000178",        //STRING | OBRIGATÓRIO
      "name": "Vendedor Exemplo",              //STRING | OPCIONAL
      "personType": "LEGAL_PERSON"             //STRING/ENUM | OBRIGATÓRIO
    },
    "customFields": {
      "source": "docs-example"                 //OBJETO | OPCIONAL
    },
    "description": "Substituição de título vencido"  //STRING | OPCIONAL
  }'
```

Os parâmetros de URL `vehicleSlug` e `classSlug` são informações enviadas ao cliente durante o primeiro cadastro na Kanastra.

Caso não tenha acesso a essas informações, entre em contato com o time de suporte por email: `contato@kanastra.com.br`.

Exemplo de resposta:

```json
{
  "message": "Substitution created successfully",
  "remittanceUUID": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## 3. Enviar substituição

Após criar a substituição, é necessário enviá-la para processamento utilizando o endpoint `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit`.

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit"
-H "Content-Type: application/json" \
-H "Accept: application/json" \
-H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
-d '{
    "remittanceUuid": "550e8400-e29b-41d4-a716-446655440000", //STRING | OBRIGATÓRIO
    "type": "SUBSTITUTIONS",                                   //STRING | OBRIGATÓRIO
    "description": "Submeter substituição para processamento",  //STRING | OPCIONAL
    "customFields": {                                           //OBJETO | OPCIONAL
      "requestedBy": "tech-writer",
      "priority": "HIGH"
    }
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

Ao enviar uma substituição, você receberá notificações via callback sobre a situação da remessa enviada por este endpoint.