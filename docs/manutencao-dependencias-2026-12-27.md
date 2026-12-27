# Manutenção de dependências, 27/12/2026

Base `e94cef9fb235a5d58af4261e09bafd51b5aa223b`; lote congelado no registry às 06h21 BRT. 27 componentes radix-ui + TanStack Query 5.108.10 → 5.108.11 (28 atualizações). Sem mudança de geração React/Vite/Tailwind ou código funcional. Sem valores reais, chamadas remotas ou configuração de produção. `.env` não foi lido, nem necessário para a aplicação estática.

## Evidência independente
- Reconstrução de 120 blobs com SHA Git confirmado; npm ci, npm ls, npm audit sem vulnerabilidades, lint (0 erros, 8 avisos preexistentes), tsc --noEmit -p tsconfig.app.json, build baseline/candidato OK.
- Chromium 161.0.8219.4, quatro execuções (desktop 1440x1000 e mobile 390x844, base e candidato), oito seções, navegação, drawer de naturezas com foco confinado e restaurado após Escape, busca Ctrl+K com navegação por teclado, tema e cópia de descrição sintética de mockup. Observações idênticas, zero pageerrors. Warning de preload de fonte idêntico; rede externa bloqueada. Capturas iniciais byte-idênticas: desktop 2cea26417355dc86ef4c6ee71be2f3d87cbc33cbb7eeba855f143f196169f0d9, mobile 7803646fe552bb68c3c997c9c9194a4108f3dd0b1a2951f76e2c17a359051b45.
- JS principal gzip 146,39 → 146,70 kB (+0,31 kB), sem promessa de ganho perceptível. Lock 433 → 414 registros (19 duplicatas transitivas Radix eliminadas). Nenhuma dependência alheia ao lote alterada.
- Rollback: reverter o commit de manutenção; manter gate e configurações de publicação. GitHub Actions deve ser observado separadamente; as verificações locais não são execução do runner.
