# Adendo: sugestões de melhoria

**Data:** 16/12/2026.
**Origem:** comparação deste repositório com os 51 repositórios públicos do [GoogleChrome](https://github.com/GoogleChrome), feita pelo TI com o Claude Code.
**Como foi feito:** só leitura (árvore, README e configurações via API). Nenhum código foi alterado.
**Formato:** cada sugestão aponta a evidência neste repo e o exemplo correspondente lá. Esforço: P (horas), M (1 a 2 dias), G (uma semana ou mais).

## 1. Decidir o destino do fork
- **O quê:** se não houver mudança própria planejada, apagar o fork e usar o upstream. Se for manter, sincronizar toda semana (`gh repo sync`).
- **Por quê:** em 16/12/2026 o fork não tinha nenhum commit próprio e estava 21 commits atrás do upstream.
- **Inspiração:** [modern-web-guidance-src `update-web-features.yml`](https://github.com/GoogleChrome/modern-web-guidance-src/blob/HEAD/.github/workflows/update-web-features.yml).
- **Esforço:** P · **Impacto:** médio

## 2. Se for desenvolver aqui: CI e matriz conferida
- **O quê:** CI com pytest em Python 3.11 e 3.12 (há mais de 20 testes em `tests/`), e um passo que roda `scripts/build_endpoint_harness.py` e falha se `docs/API_ENDPOINT_MATRIX.*` ficar desatualizado.
- **Por quê:** a matriz é gerada a partir dos Swagger, mas nada impede que ela se afaste de `tools/*.py`.
- **Inspiração:** [webstatus.dev `.tbls.yml`](https://github.com/GoogleChrome/webstatus.dev/blob/HEAD/.tbls.yml) (documentação gerada e conferida).
- **Esforço:** P · **Impacto:** médio

---
Este adendo é ponto de partida, não decisão: confira a evidência antes de aplicar. Apague o arquivo quando as sugestões forem tratadas.
