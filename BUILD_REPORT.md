# Build Report — Roteirista Harness v9.1.0 Author Transfer / Qwen Code Native

## Resultado
Build criada sobre a base correta **v8.3.0 QWENCODE_NATIVE**, preservando o runtime nativo do Qwen Code e transplantando/reforçando a arquitetura de Author Transfer.

## Mudanças centrais
- 9 named subagents em `.qwen/agents/` (novo `rh-authorship`).
- `CALL_SUBAGENT` nativo preservado.
- Writer autorizado a ler A bruto somente como referência de autoria/forma.
- B bruto, Evidence Ledger e scaffold continuam proibidos ao Writer.
- DNA operacional: decision rules, reasoning engine, rhetorical move grammar, evidence→interpretation, sentence motion, audience relationship, certainty stance, negative space e invariantes.
- Architect cria decision trace/author move sequence.
- Writer faz synthesis reasoning-first + cadence-first + retention-first.
- Authorship Auditor cego vê A + draft, nunca B.
- `AUTHORSHIP_PASS` obrigatório antes de Critic/release.
- Banda absoluta de estilo de A adicionada à distância relativa A/B.
- Falha de autoria força global rewrite.
- MAX_DRAFTS: 7.
- Release manifest inclui Authorship.

## Modelos
- Core/Writer: qwen3.8-max
- Normalizer: qwen3.7-plus
- Authorship: deepseek-v4-pro
- Critic: deepseek-v4-pro
- Fallbacks: configuração nativa do Qwen Code

## Validação
- `py_compile`: PASS
- `doctor`: PASS
- `selftest`: PASS
- `golden-failure-check`: REJECT esperado / REJECT obtido
- unit tests: 63 executados, 55 PASS, 8 SKIP, 0 FAIL

Os 8 SKIPs são testes legados condicionais de backends Direct/Proxy e não se aplicam ao perfil `qwencode-native`.
