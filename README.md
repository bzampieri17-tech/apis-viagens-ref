# APIs para Sistema de Agência de Viagens — Bruno

**Data:** 2026-04-13
**Contexto:** Bruno é agente de viagens, quer unificar voos + hotéis + locação num sistema próprio. Hoje já usa Pátria Consolidadora (voos) e HotelDO (hotéis) como cliente.

---

## 1. Fornecedores identificados

### Pátria Consolidadora (voos)
- **Tipo:** Consolidador aéreo BR
- **API:** Não pública, integração sob contrato
- **Protocolo:** proprietário (base Travellink)
- **Contato:** `emissao@patriaconsolidadora.tur.br`
- **Modelo:** Net rate, Bruno paga net + aplica margem
- **Site:** https://patria.tur.br/

### HotelDO (hotéis + voos + cruzeiros + ingressos)
- **Tipo:** Broker/operador/consolidador LATAM (3-em-1)
- **Produtos via API:**
  - Hotéis (~100k hotéis / 30 países, foco LATAM)
  - Voos (250+ cias via parceria Wooba, lançado 2025)
  - Cruzeiros e ingressos (anunciados jan/2026, em rollout)
- **Protocolo:** SOAP/XML (não tem REST público)
- **Contato:** via gerente de conta / área de parceiros no site
- **Alternativa:** Omnibees como revendedor autorizado BR
- **Modelo:** B2B net rate com margem própria
- **Site:** https://hoteldo.com/

### Rentcars (locação de carros)
- **Tipo:** Agregador de locadoras
- **Cobertura:** 200+ locadoras, 160+ países (inclui Localiza/Movida/Unidas + internacionais)
- **Formatos de integração:** Banners, Widgets, White Label, Webservice/API
- **Modelo:** Afiliado (até 50% da comissão do Rentcars por reserva)
- **Cadastro:** auto-serviço em https://affiliates.rentcars.com/en/
- **Parceiros atuais:** GOL, Kayak, Skyscanner, ViajaNet

### Wooba / Travellink (agregador unificado)
- **Tipo:** Camada agregadora em cima de múltiplos fornecedores (inclusive Pátria e HotelDO)
- **Produtos via API (Travellink):** Voos, hotéis, carros, ônibus, seguro viagem, reservas/backoffice
- **Protocolo:** REST (único dos 3 que não é SOAP)
- **Documentação:**
  - Portal Developer: https://developer.wooba.com.br/developer/register
  - Travellink Air (Postman): https://documenter.getpostman.com/view/23392546/2s946pY8Vu
  - Travellink Sales (Postman): https://documenter.getpostman.com/view/23357974/2s7YYvbhkP
  - Travellink Bus (Postman): https://documenter.getpostman.com/view/24547348/2sAYJ7fyrA
- **Ambientes:**
  - Sandbox: `https://wooba-sandbox.travellink.com.br/TravellinkWebapi/`
  - Produção: `https://wooba.voagov.com.br/TravellinkWebApi`
- **Autenticação:** token de desenvolvedor + código de acesso (header) + credenciais de ambiente
- **Contatos:**
  - WhatsApp comercial: +55 61 9148-0799
  - Telefone: +55 61 3435-0420
  - Comercial: `comercial@wooba.com.br`
  - Suporte API: `api.travellink@wooba.com.br`
- **Preço:** a partir de R$ 190,40/mês (plano anual) + margem sobre transações
- **Base atual:** 10 mil+ agências ativas

---

## 2. Comparativo de caminhos de integração

| Caminho | Integrações | Custo fixo | Controle tarifa | Velocidade |
|---|---|---|---|---|
| **Direto** (Pátria + HotelDO + Rentcars) | 3 APIs distintas | Só comissão | Alto | Lento (SOAP + contratos) |
| **Wooba unificado** | 1 API REST | Mensalidade + margem Wooba | Médio | Rápido (sandbox imediato) |
| **Híbrido** (Wooba + HotelDO direto) | 2 APIs | Intermediário | Alto em hotel, médio em voo | Médio |

**Recomendação prática:**
Bruno cadastra no Wooba **hoje** pra pegar sandbox e avaliar cobertura/preços. Se as tarifas via Wooba forem aceitáveis, resolve tudo num fornecedor só (muito mais simples de desenvolver e manter). Se margem direta Pátria/HotelDO for significativamente melhor, mantém integração dupla.

---

## 3. Cadastro no Wooba — orientações pro Bruno

**Campo "Tipo de empresa":**
- Marcar **TravelAgency** — ele vai operar como agência dele primeiro. Mais simples, aprovação mais rápida.
- **SoftwareHouse** só se for distribuir pra terceiros desde o dia 1 (exige comprovação, trava contrato).
- **OnlineBookingTool** é pra ferramenta corporativa (empresa que viaja funcionários).

**Campo "Nome do produto":** nome comercial da agência/sistema do Bruno.

**Campo "Objetivo de uso":**
> Sistema próprio de busca e emissão de voos, hotéis e locação para operação da agência.

**Campos obrigatórios do form:**
- Razão social + CNPJ
- Site + telefone
- 3 emails: técnico, geral, credenciais
- Aceitar termo: "não usar aplicação robótica pra consumir API"

**Quando escalar pra SoftwareHouse:** quando Bruno efetivamente começar a licenciar o sistema pra outros agentes — aí reabre como revendedor, contrato de distribuição, white-label completo e pricing por volume/transação.

---

## 4. Pedidos a fazer aos fornecedores

### Pátria (Bruno já é cliente)
- Email/gerente: pedir **acesso à API aérea**
- Solicitar: credenciais sandbox, credenciais produção, documentação/WSDL, exemplos request/response

### HotelDO (Bruno já é cliente)
- Gerente comercial: pedir **acesso XML Gate / API**
- Solicitar: credenciais SOAP sandbox + produção, WSDL, documentação, limite de chamadas

### Rentcars
- Cadastro online em https://affiliates.rentcars.com/en/
- Aprovação em dias, documentação liberada após aprovação

### Wooba
- Cadastro auto-serviço em https://developer.wooba.com.br/developer/register
- Sandbox disponível quase imediato
- Escolher plano comercial via `comercial@wooba.com.br`

---

## 5. Stack sugerida (alto nível)

- **Backend:** API REST unificada (Node/Python/Go) que abstrai os fornecedores atrás de interfaces comuns (`FlightSearchProvider`, `HotelSearchProvider`, `CarSearchProvider`)
- **Agregação em tempo real:** chama fornecedores em paralelo, normaliza resposta, rankeia por preço/conveniência
- **Cache de resultados:** Redis com TTL curto (2–5 min) pra evitar hit repetido em buscas iguais
- **Worker de reservas:** fila para emissão (operações de booking são mais lentas e precisam retry)
- **Frontend:** busca unificada com filtros, igual Google Flights/Booking
- **Dashboard operacional:** gestão de reservas emitidas, margens, vouchers

---

## 6. Referências

- HotelDO API voos: https://www.panrotas.com.br/mercado/operadoras/2025/01/fitur-hoteldo-apresenta-api-de-voos-com-conteudo-de-mais-de-250-companhias-aereas_213685.html
- HotelDO expansão 2026: https://www.panrotas.com.br/mercado/operadoras/2026/01/hoteldo-cresce-52-em-cadastros-e-anuncia-api-de-cruzeiro-aereo-e-ingressos_225085.html
- HotelDO XML (WBE): https://www.wbe.travel/partner/hoteldo/
- Pátria Consolidadora: https://patria.tur.br/
- Rentcars Afiliados: https://affiliates.rentcars.com/en/
- Wooba Developer: https://www.wooba.tur.br/en/developer
- Wooba Travellink: https://www.wooba.tur.br/en/travellink
- Wooba Portal Developer (post): https://www.wooba.tur.br/en/post/wooba-lanca-portal-do-desenvolvedor
