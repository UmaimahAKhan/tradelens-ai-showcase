# TradeLens AI
**Validate before you trade.**  
AI-native trading research product in development by Umaimah Abdullah Khan.

## The problem
Trading signals rarely explain the underlying market evidence, strategy conditions, trade costs and capital exposure together. TradeLens AI is designed to provide a transparent, research-first workflow for assessing signals, without executing orders.

## MVP v0.1
| Capability | Status |
| --- | --- |
| Responsive signal research interface | Implemented |
| Eight-strategy diagnostic framework | Implemented; exact rule definitions pending |
| Risk sizing and estimated fees/slippage | Implemented |
| Bybit V5 GET-only client | Implemented; live connection not yet tested |
| Synthetic backtesting baseline | Implemented; not an approved strategy |
| Automated unit tests | 7 passed locally |
| ChatGPT and TradingView integrations | Planned |

## Architecture
```mermaid
flowchart TD
  A[Signal input] --> B[Private FastAPI backend]
  C[Bybit read-only data] --> B
  B --> D[Strategy diagnostics]
  B --> E[Risk sizing]
  B --> F[Historical research]
  D --> G[Evidence report]
  E --> G
  F --> G
  G --> H[Human review]
```

**Technology:** Python, FastAPI, REST APIs, responsive HTML/CSS/JavaScript, Git and unit testing.

## Development roadmap
- Confirm the eight strategy rule definitions and introduce reproducible historical tests.
- Validate read-only market and account connectivity securely.
- Add an authenticated ChatGPT integration and permitted personal chart review.
- Build a paper-trading journal and out-of-sample evaluation.

## Project scope
This repository is a public portfolio showcase. The implementation and rulebook are retained in a private repository. No real account data or credentials are published. Example results are synthetic; this project is not investment advice or an automated trading service.

**Product focus:** Business analysis, AI-native workflow design, data integration, risk modelling and intelligent automation.

