# Solguard Security

Auditorias Blockchain, DeFi, DTL & Web3 Security.

![banner](../assets/banner.png)

Solguard es una herramienta experimental para apoyar auditorias Web3.
Su objetivo es mapear repositorios, detectar superficies criticas, generar hipotesis y ayudar a priorizar revisiones manuales.

El pipeline combina analisis estatico, grafo interprocedural, modelado de estado,
flujos economicos, invariantes tipadas y validacion determinista. Cada finding
publicado debe pasar por `VALIDATE`, que separa findings soportados, cola de
revision, leads revisables y no-findings.

La herramienta esta pensada para acelerar auditorias y bug bounty: reduce tiempo
de exploracion, localiza rutas sensibles y conserva evidencia trazable desde el
codigo hasta el veredicto.

No confirma vulnerabilidades por si sola. Cada finding debe validarse con PoC, impacto real y revision de scope.

## Releases

- v0.5.0: [release](https://github.com/SolguardSecurity/solguard-docs/blob/main/releases/v0.5.0.md)
- v0.6.0: [release](https://github.com/SolguardSecurity/solguard-docs/blob/main/releases/v0.6.0.md)
- v0.7.0: [release](https://github.com/SolguardSecurity/solguard-docs/blob/main/releases/v0.7.0.md)
- **v0.8.0:** [new](https://github.com/SolguardSecurity/solguard-docs/blob/main/releases/v0.8.0.md)

## Benchmarks

**Documentacion:** [benchmarks](https://github.com/SolguardSecurity/solguard-docs/blob/main/docs/solguard-benchmarks/README.md)

En `v0.8.0`, Solguard se valida contra benchmarks de protocolos reales con snapshots fijados y ground truth versionado.

| Grupo | Protocolos | Vulnerabilidades | Tiempo | Findings | FP | Detectados | Recall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Benchmark v1 | 24 | 380 | 06:06:34 | 432 | 15 | 380 | 100% |
| Benchmark v2 | 20 | 20 | 03:23:31 | 40 | 20 | 20 | 100% |
| Benchmark v3 | 19 | 22 | 04:26:35 | 31 | 7 | 22 | 100% |
| **Total** | **63** | **422** | **13:56:40** | **503** | **42** | **422** | **100%** |
