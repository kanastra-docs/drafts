# 1-aquisicao

## 1. Criar oferta

O primeiro passo para realizar uma aquisição de direitos creditórios é criar uma oferta através do endpoint *bonds* `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/bonds`.

Ao criar uma oferta, você receberá notificações via callback sobre a situação das ofertas criadas por este endpoint.

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/bonds" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer SEU-ACCESS-TOKEN" \
  -d '{
  "acquisitionId": "550e8400-e29b-41d4-a716-446655440000", // ID da remessa de aquisição à qual este lote pertence 
  "bonds": [ // Lista de títulos da oferta | OBRIGATÓRIO
    {
      "acquisitionPrice": 900.99, // Preço de aquisição do título em formato decimal 
      "assetType": "DUPLICATA_MERCANTIL", // Tipo do ativo financeiro (enumerado) | OBRIGATÓRIO
      "calculationBase": 252, // Base de contagem de dias/ex.: 252, 360, 365 
      "coobligation": false, // Indica se o título possui coobrigação 
      "customFields": {}, // Campos adicionais específicos do título 
      "emissionDate": "20251022", // Data de emissão do título (YYYYMMDD) | OBRIGATÓRIO
      "externalId": "550e8400-e29b-41d4-a716-446655440000", // Identificador único do título no sistema externo | OBRIGATÓRIO
      "fees": { // Estrutura de taxas 
        "fixedValue": 123.45, // Valor fixo da taxa 
        "percentage": 0.05 // Percentual (0–1) da taxa 
      },
      "files": [ // Arquivos/lastros associados ao título 
        {
          "category": "NFE,ZIP", // Categoria/tipo do arquivo | OBRIGATÓRIO
          "content": "string", // Conteúdo Base64 (mutuamente exclusivo com url e coverageFileId) 
          "coverageFileId": "550e8400-e29b-41d4-a716-446655440000", // ID de arquivo de lastro já enviado (exclusivo) 
          "name": "contract.pdf", // Nome do arquivo | OBRIGATÓRIO
          "url": "https://example.com/file.pdf" // URL do arquivo (exclusivo) 
        }
      ],
      "installments": [ // Parcelas do título (OBRIGATÓRIO; mínimo 1)
        {
          "acquisitionPrice": 900.99, // Preço de aquisição da parcela 
          "customFields": {}, // Campos adicionais da parcela 
          "dueDate": "20220101", // Data de vencimento (YYYYMMDD) | OBRIGATÓRIO
          "externalId": "550e8400-e29b-41d4-a716-446655440000", // Identificador único da parcela | OBRIGATÓRIO
          "nominalAmount": 1000.99 // Valor nominal da parcela (mínimo 1) | OBRIGATÓRIO
        }
      ],
      "interestRate": 0.05, // Taxa de juros do título (ex.: 0.05 = 5%) 
      "invoiceDate": "20220101", // Data da nota/fatura (YYYYMMDD) 
      "invoiceKey": "12345678901234567890123456789012345678901234", // Chave de acesso NFe 
      "invoiceNumber": "1234567890", // Número da nota/fatura 
      "nominalAmount": 1000.99, // Valor nominal (face value) do título | OBRIGATÓRIO
      "paymentDate": "20220101", // Data de pagamento prevista (YYYYMMDD) 
      "persons": [ // Pessoas associadas ao título 
        {
          "address": { // Endereço da pessoa 
            "city": "São Paulo", // Cidade (OBRIGATÓRIO se address enviado)
            "complement": "Apto 101", // Complemento 
            "country": "BR", // País (código) (OBRIGATÓRIO se address enviado)
            "district": "Centro", // Bairro (OBRIGATÓRIO se address enviado)
            "number": "1000", // Número (OBRIGATÓRIO se address enviado)
            "state": "SP", // UF (OBRIGATÓRIO se address enviado)
            "street": "Avenida Paulista", // Logradouro (OBRIGATÓRIO se address enviado)
            "zipCode": "01000-000" // CEP (OBRIGATÓRIO se address enviado)
          },
          "governmentId": "42085718000178", // Documento identificador (CPF/CNPJ) | OBRIGATÓRIO
          "name": "John Doe", // Nome/Razão social | OBRIGATÓRIO
          "paymentInfo": { // Informações de pagamento da pessoa 
            "bankAccount": { // Conta bancária 
              "account": "123456", // Número da conta (OBRIGATÓRIO se bankAccount enviado)
              "accountDigit": "0", // Dígito da conta (OBRIGATÓRIO se bankAccount enviado)
              "agency": "1234", // Agência (OBRIGATÓRIO se bankAccount enviado)
              "agencyDigit": "1", // Dígito da agência 
              "bankCode": "123" // Código do banco (OBRIGATÓRIO se bankAccount enviado)
            },
            "pixKey": "519992399192" // Chave Pix 
          },  
          "personType": "LEGAL_PERSON", // Tipo de pessoa: NATURAL_PERSON ou LEGAL_PERSON | OBRIGATÓRIO
          "persona": "INVESTOR" // Papel/Persona (ex.: INVESTOR, GUARANTOR etc.) | OBRIGATÓRIO
        }
      ],
      "postFixedSecuritiesFields": { // Configuração para títulos pós-fixados 
        "index": "IPCA", // Índice de correção (IPCA, IGPM, TR, DI, SELIC, INCC) 
        "indexLag": 0, // Defasagem do índice em meses 
        "indexPercentage": 1, // Percentual do índice aplicado (ex.: 1 = 100%) 
        "monetaryCorrectionDate": "FIRST_DAY_OF_MONTH", // Momento da correção monetária 
        "specificDayOfTheMonth": 15, // Dia do mês para correção (1–31) 
        "spread": 0.05 // Spread adicional sobre o índice 
      },
      "rateType": "PRE", // Tipo de taxa: PRE (pré) ou POS (pós) | OBRIGATÓRIO
      "referenceDate": "20220101", // Data de referência para cálculos (YYYYMMDD) 
      "sponsor": { // Patrocinador/garantidor do título | OBRIGATÓRIO
        "address": { // Endereço do patrocinador | OBRIGATÓRIO
          "city": "São Paulo", // Cidade | OBRIGATÓRIO
          "complement": "Apto 101", // Complemento 
          "country": "BR", // País (código) | OBRIGATÓRIO
          "district": "Centro", // Bairro | OBRIGATÓRIO
          "number": "1000", // Número | OBRIGATÓRIO
          "state": "SP", // UF | OBRIGATÓRIO
          "street": "Avenida Paulista", // Logradouro | OBRIGATÓRIO
          "zipCode": "01000-000" // CEP | OBRIGATÓRIO
        },
        "birthDate": "19800101", // Data de nascimento/constituição (YYYYMMDD) 
        "governmentId": "42085718000178", // Documento identificador (CPF/CNPJ) | OBRIGATÓRIO
        "name": "Kanastra S.A.", // Nome/Razão social do patrocinador | OBRIGATÓRIO
        "paymentInfo": { // Informações de pagamento do patrocinador 
          "bankAccount": { // Conta bancária do patrocinador 
            "account": "123456", // Número da conta (OBRIGATÓRIO se bankAccount enviado)
            "accountDigit": "0", // Dígito da conta (OBRIGATÓRIO se bankAccount enviado)
            "agency": "1234", // Agência (OBRIGATÓRIO se bankAccount enviado)
            "agencyDigit": "1", // Dígito da agência 
            "bankCode": "123" // Código do banco (OBRIGATÓRIO se bankAccount enviado)
          },
          "pixKey": "519992399192" // Chave Pix do patrocinador 
        },
        "personType": "LEGAL_PERSON" // Tipo do patrocinador: NATURAL_PERSON ou LEGAL_PERSON | OBRIGATÓRIO
      }
    }
  ],
  "customFields": {}, // Campos adicionais específicos da oferta/lote 
  "seller": { // Dados do vendedor | OBRIGATÓRIO
    "governmentId": "15581638000130", // Documento identificador do vendedor (CPF/CNPJ) | OBRIGATÓRIO
    "name": "Empresa Exemplo Ltda.", // Nome/Razão social do vendedor 
    "paymentInfo": { // Informações de pagamento do vendedor 
      "bankAccount": { // Conta bancária do vendedor 
        "account": "123456", // Número da conta (OBRIGATÓRIO se bankAccount enviado)
        "accountDigit": "0", // Dígito da conta (OBRIGATÓRIO se bankAccount enviado)
        "agency": "1234", // Agência (OBRIGATÓRIO se bankAccount enviado)
        "agencyDigit": "1", // Dígito da agência 
        "bankCode": "123" // Código do banco (OBRIGATÓRIO se bankAccount enviado)
      },
      "pixKey": "519992399192" // Chave Pix do vendedor 
    },
    "personType": "LEGAL_PERSON" // Tipo do vendedor: NATURAL_PERSON ou LEGAL_PERSON | OBRIGATÓRIO
  }
}'
```

Os parâmetros de URL `vehicleSlug` e `classSlug` são obrigatórios. Esses valores são enviados ao cliente durante a etapa de estruturação.

Substitua `SEU-ACCESS-TOKEN` pelo seu token de API. Exemplo: `-H "Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9" \`.

O campo `bonds.assetType` é um enum e pode ser `DUPLICATA_MERCANTIL`, `DUPLICATA_SERVICO`, `DUPLICATA_SERVICO_FISICO`, `CHEQUE`, `CONTRATOS`, `CONTRATO_FISICO`, `CONTRATO_DIGITAL`, `CONTRATO_DIGITAL_PAGALEVE`, `MULTIPLOS`, `NOTA_SERVICO`, `CARTAO_CREDITO`, `DIREITOS_CREDITORIOS`, `ARRANJO_PAGAMENTO`, `CEDULA_CREDITO_BANCARIO`, `CEDULA_PRODUTO_RURAL`, `CEDULA_PRODUTOR_RURAL_FINANCEIRA`, `NOTA_COMERCIAL`, `CONFISSAO_DIVIDA`, `ASSISTENCIA_FINANCEIRA`, `CEDULA_CREDITO_IMOBILIARIO`, `CCB_DIGITAL_CONSIGNADO_PRIVADO_PRE`, `CCB_DIGITAL_VEICULOS_PRE`, `CCB_DIGITAL_ATRASO`, `CCB_DIGITAL_COM_GARANTIA_PRE`, `CCB_DIGITAL_CONSIGNADO_PUBLICO_PRE`, `CCB_DIGITAL_EMPRESTIMO_PESSOAL_PRE`, `CCB_DIGITAL_PARCELAMENTO_COM_JUROS`, `CCB_DIGITAL_PARCELAMENTO_DE_FATURA`, `CCB_DIGITAL_REFINANCIAMENTO`, `CCB_DIGITAL_ROTATIVO`, `CCB_DIGITAL_SAQUE`, `CCB_DIGITAL_CONSIGNADO_FGTS`, `CCB_DIGITAL_CONSIGNADO_INSS`, `CCB_FISICA_CONSIGNADO_PRIVADO_PRE`, `CCB_FISICA_CONSIGNADO_PUBLICO_PRE`, `CCB_FISICA_EMPRESTIMO_PESSOAL_PRE`, `CCB_FISICA_VEICULOS_PRE`, `CCB_PRE_BALCAO`, `NOTA_FISCAL`, `CTE`, `NOTA_HIBRIDA`, `CREDITO_JUDICIAL`, `NOTA_PROMISSORIA` ou `NOTA_COMERCIAL_VEICULO_NOVO`.

O campo `personType` é um enum e pode ser `NATURAL_PERSON` ou `LEGAL_PERSON`.

O campo `persona` é um enum e pode ser `CONDOMINIUM_MANAGER`, `INVESTOR`, `GUARANTOR`, `WITNESS`, `CERTIFIER`, `REPRESENTATIVE`, `CONSULTANCY`, `CONDOMINIUM`, `CUSTODIAN`, `CONSULTANT` ou `MANAGER`. 

Exemplo de resposta:

```json
{
  "message": "Batch of bonds received", //Indica que o lote de títulos foram recebidos com sucesso
  "remittanceUuid": "550e8400-e29b-41d4-a716-446655440000" //Identificador único da remessa gerada a partir do envio na requisição
}
```

## 2. Enviar oferta

Após criar uma oferta, é necessário confirmar a operação enviando-a, para isso utilize o endpoint *submit* `/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit`.

Exemplo de requisição:

```json
curl -X POST "https://api.kanastra.com/api/v1/vehicles/{vehicleSlug}/classes/{classSlug}/submit" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -d '{
  "remittances": [
    {
      "remittancesUUIDs": [ // Array de UUIDs de remessas a serem submetidas | OBRIGATÓRIO
        "[\"550e8400-e29b-41d4-a716-446655440000\"",
        " \"550e8400-e29b-41d4-a716-446655440001\"]"
      ],
      "vehicleClassSlug": "fidc-creditas-ii" // Identificador da classe do veículo
    }
  ]
}'
```

Aqui os parâmetros de URL `vehicleSlug` e `classSlug` também são obrigatórios.

Ao enviar uma oferta, você receberá notificações via callback sobre a situação das ofertas enviadas por este endpoint.

Exemplo de resposta:

```json
{
  "remittances": [ 
    {
      "failedRemittancesUUIDs": [
        {
          "errorMessage": "Remittance not found", // Mensagem em casos de erro
          "remittanceUUID": "550e8400-e29b-41d4-a716-446655440032" // IDs das remessas com erro
        }
      ],
      
      "processedRemittancesUUIDs": [ // IDs das remessas que foram processadas
        "[\"550e8400-e29b-41d4-a716-446655440000\"",
        " \"550e8400-e29b-41d4-a716-446655440001\"]"
      ],
      "vehicleClassSlug": "fidc-creditas-ii" // Veículo referente as remessas
    }
  ]
}
```

Após o processamento e o retorno via callback, você terá um termo de cessão de direitos creditórios, sendo a posse de um direito creditório.