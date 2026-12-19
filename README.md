# renovate-config

Preset compartilhado do [Renovate](https://docs.renovatebot.com/) para os repositórios de `dudullsc`.

Para usar num repositório, crie `renovate.json` na raiz:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dudullsc/renovate-config"]
}
```

## O que ele faz

- Roda no dia 1 de cada mês (horário de Brasília). Alertas de segurança saem a qualquer hora.
- Fora desse dia não mexe nos PRs abertos, e só refaz um PR se ele tiver conflito. Assim um push no `main` não refaz todos os PRs nem roda o CI de cada um de novo.
- Só propõe versões publicadas há pelo menos 3 dias (release quebrada costuma ser corrigida ou retirada nesse prazo). Correções de segurança não esperam.
- **Minor, patch e digest**: um PR só, com merge automático quando o CI passa.
- **Major**: aparece na issue "Dependency Dashboard" e só vira PR quando você marca a caixa.
- Bancos de dados (postgres, mongo, minio) nunca são mesclados sozinhos.
- Imagens próprias (`ghcr.io/dudullsc/*`, `localhost:32000/*`) são ignoradas: o CI de cada repo cuida delas.
- Lê imagens em manifests Kubernetes (`k8s/`, `base/`, `overlays/`, `*deployment*.yaml` etc.).
- Cada repo ganha uma issue "Dependency Dashboard" com tudo que está pendente.

Mudar este arquivo muda o comportamento em todos os repositórios de uma vez.
