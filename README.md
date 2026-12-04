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

- Roda às segundas-feiras antes das 6h (horário de Brasília). Alertas de segurança saem a qualquer hora.
- Só propõe versões publicadas há pelo menos 3 dias (release quebrada costuma ser corrigida ou retirada nesse prazo). Correções de segurança não esperam.
- **Minor, patch e digest**: merge automático quando o CI passa.
- **Major**: abre PR com o label `major` para revisão manual.
- Bancos de dados (postgres, mongo, minio) nunca são mesclados sozinhos.
- Imagens próprias (`ghcr.io/dudullsc/*`, `localhost:32000/*`) são ignoradas: o CI de cada repo cuida delas.
- Lê imagens em manifests Kubernetes (`k8s/`, `base/`, `overlays/`, `*deployment*.yaml` etc.).
- Cada repo ganha uma issue "Dependency Dashboard" com tudo que está pendente.

Mudar este arquivo muda o comportamento em todos os repositórios de uma vez.
