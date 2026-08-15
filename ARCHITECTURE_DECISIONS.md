# Architecture Decisions — v9.1.0 Author Transfer / Qwen Code Native

## ADR-910-01 — A é autoria; B é conteúdo
O objetivo deixou de ser “ficar mais próximo de A do que de B”. A hipótese de release é “mesmo autor de A, novo conteúdo de B”.

## ADR-910-02 — Writer pode ler A diretamente
A v8.3 perdia detalhes ao comprimir A antes da escrita. O Writer agora recebe A bruto como referência de autoria/forma, mais DNA/métricas. A não pode fornecer fatos ao novo roteiro.

## ADR-910-03 — B bruto continua oculto do Writer
B é decompilado em Writer Ledger neutralizado e de-ordered. Evidence Ledger literal e scaffold permanecem critic-only. Isso reduz paráfrase estrutural de B.

## ADR-910-04 — Authorship é um gate independente
`rh-authorship` vê A + draft e nunca B. Ele mede identidade em 12 dimensões e não concede crédito por bordões/cópia.

## ADR-910-05 — Similaridade relativa não basta
O deterministic audit preserva A-vs-B distance e adiciona uma banda absoluta calibrada pela variabilidade interna de A.

## ADR-910-06 — Falha de autoria é global
Voz profunda/raciocínio não se corrige com cosmética local. Qualquer falha de autoria/style identity força global rewrite; reparo local é reservado a problemas semanticamente localizados.

## ADR-910-07 — Runtime continua nativo
`.qwen/agents`, `.qwen/commands`, `QWEN.md`, `CALL_SUBAGENT` e `modelFallbacks` permanecem nativos do Qwen Code. Python continua como autoridade de estado/release.
