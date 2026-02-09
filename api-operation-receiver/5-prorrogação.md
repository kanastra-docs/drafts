# 5-prorrogação

## 1. Ter uma aquisição

O primeiro passo para realizar uma prorrogação é ter realizado uma aquisição. Caso ainda não tenha criado uma aquisição, siga o guia de https://kanastra.mintlify.app/docs/guias/1-aquisicao.

## 2. Criar extensão

Para criar uma extensão (prorrogação de vencimento), utilize o endpoint: `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/extensions`.

Ao criar uma extensão, você receberá notificações via callback sobre a situação da remessa enviada.

Este endpoint permite:

Prorrogar o vencimento de ativos existentes (assets)Enviar justificativa da operação (justification, se aplicável).

```curl
curl -X POST "<https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/extensions>" \\
- H "Content-Type: application/json" \\
- H "Accept: application/json" \\
- H "Authorization: Bearer YOUR_ACCESS_TOKEN" \\
- d '{
	"assets": [
		{
			"externalId": "installment-001",     //STRING | OBRIGATÓRIO
			"extensionDate": "20260315"          //STRING/DATE | OBRIGATÓRIO
		}
	],
	"justification": "Prorrogação solicitada pelo cliente"  //STRING | OPCIONAL
}'
```