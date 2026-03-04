# API Pública de Calamidade

A nossa plataforma disponibiliza uma API RESTful completa e gratuita para que outras aplicações, prefeituras e órgãos públicos possam consumir nossos dados de forma leve, direta e open source. 

**Importante:** Ao utilizar nossa API, pedimos que os devidos créditos sejam atribuídos à nossa plataforma.

---

## Estrutura da API

A API pública está versionada e disponível sob o caminho `/api/v1/`. Todos os endpoints retornam dados no formato JSON e possuem cabeçalhos CORS (`Access-Control-Allow-Origin: *`) para facilitar a integração em aplicações web.

### 1. Notícias (News)
Retorna as últimas notícias e informativos (alertas com severidade `info`).

- **Endpoint:** `GET /api/v1/news`
- **Cache:** 5 minutos
- **Exemplo de Resposta:**
  ```json
  [
    {
      "id": "news-123",
      "title": "Doações abertas no centro",
      "description": "Estamos recebendo doações de roupas e alimentos.",
      "severity": "info",
      "source": "Prefeitura",
      "date": "2026-03-04T10:00:00.000Z"
    }
  ]
  ```

### 2. Alertas (Alerts)
Retorna os alertas de calamidade, perigo e atenção (exclui informativos gerais).

- **Endpoint:** `GET /api/v1/alerts`
- **Cache:** 5 minutos
- **Exemplo de Resposta:**
  ```json
  [
    {
      "id": "alert-456",
      "title": "Risco de Alagamento",
      "description": "Cidade: Juiz de Fora",
      "severity": "danger",
      "source": "Defesa Civil",
      "city": "Juiz de Fora",
      "date": "2026-03-04T09:30:00.000Z"
    }
  ]
  ```

### 3. Denúncias (Reports)
Retorna as denúncias feitas pela população que já foram **aprovadas** ou **resolvidas** pela nossa moderação. Denúncias pendentes ou rejeitadas não são expostas publicamente.

- **Endpoint:** `GET /api/v1/reports`
- **Cache:** 5 minutos
- **Exemplo de Resposta:**
  ```json
  [
    {
      "id": "report-789",
      "type": "fake_news",
      "description": "Notícia falsa circulando no WhatsApp sobre a ponte.",
      "city": "Cataguases",
      "status": "resolved",
      "date": "2026-03-04T08:15:00.000Z"
    }
  ]
  ```

### 4. Clima e Tempo (Open-Meteo Proxy)
Para dados meteorológicos, nós atuamos como um proxy direto para a API do [Open-Meteo](https://open-meteo.com/). Isso significa que você tem **completa liberdade** para utilizar toda a estrutura, parâmetros e recursos que o Open-Meteo oferece, mas as requisições devem ser feitas passando pelo nosso servidor.

- **Endpoint:** `GET /api/v1/weather`
- **Cache:** 15 minutos
- **Como usar:** Basta pegar qualquer URL de requisição do Open-Meteo (ex: `https://api.open-meteo.com/v1/forecast?...`) e substituir o domínio base pelo nosso endpoint.
- **Exemplo de Requisição:**
  ```text
  GET /api/v1/weather?latitude=-21.7642&longitude=-43.3496&current=rain,wind_speed_10m&hourly=rain
  ```
- **Exemplo de Resposta:** (Mesmo formato do Open-Meteo)
  ```json
  {
    "latitude": -21.7642,
    "longitude": -43.3496,
    "current": {
      "time": "2026-03-04T10:00",
      "rain": 0.0,
      "wind_speed_10m": 5.2
    }
  }
  ```

---

## Limites de Utilização (Rate Limits)

Para garantir que a API continue leve e disponível para múltiplos aplicativos sem esgotar nossos recursos de servidor, implementamos as seguintes políticas de uso:

1. **Cache Global:** Nossos endpoints possuem cache na borda (Edge Cache) de 5 a 15 minutos. Requisições repetidas dentro desse período não sobrecarregam o banco de dados.
2. **Uso Razoável:** Pedimos que as aplicações clientes limitem suas requisições automáticas para, no máximo, **1 requisição a cada 5 minutos** por endpoint.
3. **Open-Meteo:** O proxy do Open-Meteo faz cache das respostas por 15 minutos. Não faça polling excessivo de dados climáticos em tempo real (abaixo de 15 minutos), pois os dados não mudarão e você estará consumindo banda desnecessariamente.

Agradecemos por utilizar nossa infraestrutura para ajudar a comunidade!
