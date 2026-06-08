# Pulso Urbano

> **Transformando dados de satélite em saúde pública acessível.**

Pulso Urbano é um sistema completo de monitoramento de qualidade ambiental para São Paulo, desenvolvido como projeto de conclusão da **Global Solution 2026/1 da FIAP**. Ele coleta dados do satélite Sentinel-5P (NO₂) e de temperatura de superfície, calcula um score ambiental de 0 a 100 para cada zona da cidade, e entrega isso para o usuário no celular junto com uma recomendação personalizada — diferente para quem faz corrida, para quem tem asma, para quem tem criança em casa.

Do ESP32 que mede o ar localmente ao satélite que orbita a 824 km de altitude, passando por um Oracle rodando em Azure e chegando até o app — cada camada foi pensada, implementada e documentada pelo time.

---

## A ideia por trás do projeto

*Como traduzir dados de satélite em algo que uma pessoa comum consiga usar no dia a dia?*

Essa foi a pergunta que guiou o Pulso Urbano. A qualidade do ar em São Paulo varia muito por zona, horário e estação — mas essa informação fica presa em portais técnicos que ninguém usa. Nós resolvemos isso combinando:

- **Dados orbitais reais** do Sentinel-5P (ESA/Copernicus) — NO₂ com resolução de 3,5 km
- **Sensor local** ESP32 + DHT22 + MQ135 — temperatura e CO₂ no ponto exato
- **Score inteligente** — uma única nota de 0 a 100 que qualquer pessoa entende
- **Recomendações personalizadas** — baseadas no perfil de saúde do usuário

---

## Repositórios

| Repositório | Stack | Descrição |
|-------------|-------|-----------|
| [**backend-java**](https://github.com/Pulso-Urbano-Global-Solutions-2026/backend-java) | Java 21 · Spring Boot 3.2.5 · Oracle | API principal: score ambiental, HATEOAS, JWT, scheduler de ingestão orbital, stored procedures |
| [**backend-dotnet**](https://github.com/Pulso-Urbano-Global-Solutions-2026/backend-dotnet) | .NET 8 · EF Core · Oracle | API secundária: histórico de alertas por zona, relatórios e consultas analíticas |
| [**banco-de-dados**](https://github.com/Pulso-Urbano-Global-Solutions-2026/banco-de-dados) | Oracle 23c · PL/SQL · MongoDB | DDL completo, package PL/SQL com 3 procedures / 3 functions / 3 triggers, 5 relatórios JOIN, modelagem NoSQL |
| [**devops**](https://github.com/Pulso-Urbano-Global-Solutions-2026/devops) | Docker · Azure · Nginx | Azure VM Standard_D2s_v3, Docker Compose 3 containers, Dockerfiles multi-stage, pipeline completa |
| [**iot**](https://github.com/Pulso-Urbano-Global-Solutions-2026/iot) | ESP32 · HiveMQ · Node-RED | Firmware C++ (Wokwi), MQTT 3 tópicos, fluxo Node-RED, integração com Java via REST |
| [**frontend**](https://github.com/Pulso-Urbano-Global-Solutions-2026/frontend) | React Native · Expo SDK 56 · TypeScript | App mobile: 7 telas, score em tempo real, mapa Leaflet por zona, histórico, recomendações personalizadas |

---

## Arquitetura geral

```
  ┌─────────────────────────────────────────────────────────────────────┐
  │                      FONTES DE DADOS                                │
  │                                                                     │
  │  Sentinel-5P (ESA/Copernicus) ──▶ NO₂ em ppb (3,5 km resolução)   │
  │  Open-Meteo  (proxy CAMS/NASA) ──▶ Temperatura de superfície °C    │
  │  ESP32 + DHT22 + MQ135 (local) ──▶ Temperatura, umidade, CO₂ raw  │
  └──────────────────────────────┬──────────────────────────────────────┘
                                 │  cron 6h UTC + MQTT (HiveMQ Cloud)
                                 ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │                  JAVA API (Railway)                                 │
  │                                                                     │
  │  IngestaoOrbitalScheduler → CopernicusApiService / OpenMeteo       │
  │  ScoreService → StoredProcedureQuery → Oracle calcular_score_zona  │
  │  RecomendacaoService → texto personalizado por perfil              │
  │  Spring Security 6 + JWT (JJWT 0.12.5)                            │
  │  Spring HATEOAS 2.2.x → _links em todos os resources              │
  │  SpringDoc 2.5.0 → Swagger UI em produção                          │
  └──────────────────┬───────────────────────────┬──────────────────────┘
                     │ JPA + StoredProcedureQuery │ REST
                     ▼                           ▼
  ┌───────────────────────────┐   ┌──────────────────────────────────────┐
  │      ORACLE 23c           │   │        .NET API (Azure)              │
  │   (Azure VM / Railway)    │   │                                      │
  │                           │   │  AlertaHistorico → EF Core           │
  │  PKG_PULSO_URBANO:        │   │  CRUD histórico de alertas           │
  │  calcular_score_zona()    │   │  Consultas analíticas por zona       │
  │  registrar_recomendacao() │   └──────────────────────────────────────┘
  │  verificar_alerta()       │
  │  3 triggers automáticos   │
  │  8 tabelas · 80+ registros│
  └──────────────────┬────────┘
                     │ REST API (HTTPS)
                     ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │              APP MOBILE — React Native / Expo SDK 56                │
  │                                                                     │
  │  Home: score atual + gauge animado + recomendação do dia           │
  │  Mapa: Leaflet + GeoJSON — círculos coloridos por zona             │
  │  Histórico: gráfico 7 dias (score + temperatura)                   │
  │  Perfil: exercício / crianças / problemas respiratórios            │
  │  JWT via expo-secure-store · Axios interceptor · authEvents        │
  └─────────────────────────────────────────────────────────────────────┘
```

---

## Fórmula do score ambiental

```
score = ( (1 − NO₂ / 50) × 0,60  +  (1 − max(0, Temp − 30) / 20) × 0,40 ) × 100
```

| Score | Classificação | Cor |
|-------|--------------|-----|
| 80 – 100 | **BOM** | Verde `#3ddc84` |
| 60 – 79  | **MODERADO** | Laranja `#f5a623` |
| 40 – 59  | **RUIM** | Salmão `#ff8c42` |
| 0 – 39   | **CRÍTICO** | Vermelho `#ff4757` |

A mesma fórmula roda na stored procedure Oracle `calcular_score_zona()`, no `ScoreService.java` (para testes unitários) e no firmware do ESP32 (para score local).

---

## Links de produção

| Serviço | URL |
|---------|-----|
| **Java API** | `https://hearty-adaptation-production-6de3.up.railway.app` |
| **Swagger UI** | `https://hearty-adaptation-production-6de3.up.railway.app/swagger-ui.html` |
| **Health check** | `https://hearty-adaptation-production-6de3.up.railway.app/actuator/health` |

---

## Stack completa

| Camada | Tecnologias |
|--------|------------|
| **Mobile** | React Native 0.85 · Expo SDK 56 · TypeScript strict · Expo Router v3 |
| **Java API** | Java 21 · Spring Boot 3.2.5 · Spring Security 6 · JJWT 0.12.5 · HATEOAS 2.2.x · SpringDoc 2.5.0 |
| **.NET API** | .NET 8 · ASP.NET Core · EF Core 8 · Oracle.EntityFrameworkCore |
| **Banco** | Oracle 23c · PL/SQL (PKG_PULSO_URBANO) · MongoDB Atlas |
| **IoT** | ESP32 · DHT22 · MQ135 · HiveMQ Cloud · Node-RED · Wokwi |
| **DevOps** | Azure VM Standard_D2s_v3 · Docker Compose · Nginx · Railway |
| **Satélite** | ESA/Copernicus Sentinel-5P · Open-Meteo · NASA AppEEARS |

---

## Equipe

| Integrante | RM | Papel |
|------------|-----|-------|
| **Felipe Ferrete** | 562999 | Tech Lead · Java API completa · integração orbital · arquitetura |
| **Clayton Alves** | 562285 | Database (Oracle DDL, PL/SQL) · DevOps (Azure, Docker) |
| **Guilherme Sola** | 563674 | Mobile (React Native / Expo SDK 56) |
| **Gustavo Bosak** | 566315 | QA · Arquitetura TOGAF |
| **Nikolas Brisola** | 564371 | IoT (ESP32, HiveMQ, Node-RED) |

---

## Como o sistema funciona no dia a dia

1. **6h UTC** — o scheduler Java acorda, busca dados do Sentinel-5P via Copernicus OAuth2 e temperatura via Open-Meteo, persiste as leituras e chama `calcular_score_zona()` para cada zona de SP
2. **Oracle** — a stored procedure aplica a fórmula, insere em `score_diario`, os 3 triggers disparam automaticamente (`log_consulta`, `registrar_recomendacao`, `verificar_alerta`)
3. **App abre** — o usuário vê o score atual com gauge animado; o _link HATEOAS leva direto à recomendação personalizada
4. **Mapa** — `GET /api/v1/mapa/camadas` retorna GeoJSON; a WebView com Leaflet renderiza círculos coloridos por zona
5. **ESP32** — a cada 10s publica no HiveMQ; Node-RED transforma e faz POST para `/api/v1/iot/telemetria`; o score local aparece no LCD e no app

---

*Global Solution 2026/1 · FIAP · 2TDS · Análise e Desenvolvimento de Sistemas*
