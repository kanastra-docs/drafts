# 2-baixa

## 1. Ter uma aquisição

O primeiro passo para realizar uma baixa de parcela é ter realizado uma aquisição para. Para isso, siga os passos do guia de [Como fazer uma requisição](https://kanastra.mintlify.app/docs/guias/1-aquisicao).

## 2. Criar baixa

Para criar uma baixa de parcela, utilize o endpoint `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/settlements`.

Ao criar baixas, você receberá notificações via callback sobre a situação da remessa enviada.

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/settlements" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
    "settlements": [
      {
        "externalId": "settlement-12345",
        "category": "TOTAL_LIQUIDATION",
        "payer": {
          "governmentId": "12345678900",
          "name": "John Doe",
          "country": "Brazil"
        },
        "payment": {
          "amount": 1500.75,
          "date": "20241015",
          "method": "PIX",
          "reference": "234XYZ5678",
          "interest": 15.50,
          "discount": 10,
          "defaultInterest": 5,
          "contractualFine": 2
        },
        "files": [
          {
            "category": "contrato",
            "name": "document.pdf",
            "content": "JVBERi0xLjQKJcfs..."
          }
        ],
        "customFields": {
          "source": "docs-example"
        }
      }
    ]
  }'
```

Os parâmetros de URL `vehicleSlug` e `classSlug` são enviados ao cliente durante o primeiro cadastro na Kanastra.

Caso não tenha acesso a essas informações, entre em contato com o time de suporte por email: `contato@kanastra.com.br`.

Exemplo de resposta:

```json
{
  "message": "Settlement created successfully",
  "remittanceUUID": "550e8400-e29b-41d4-a716-446655440000"
}
```

Após enviar a requisição de baixa, você receberá notificações via callback sobre a situação das baixas enviadas por este endpoint.