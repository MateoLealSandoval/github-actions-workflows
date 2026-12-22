# GitHub Actions: workflows reutilizables

Workflows de CI/CD reutilizables para que cada servicio tenga un pipeline corto y la lógica de compilar, probar y desplegar viva en un solo lugar.

## Qué incluye

| Workflow | Para qué sirve |
|---|---|
| `ci-node.yml` | Instala, hace lint, ejecuta pruebas, valida una cobertura mínima y (opcional) analiza con SonarQube. |
| `build-push-image.yml` | Construye la imagen con Buildx y la publica en GHCR, con caché. Devuelve la referencia publicada. |
| `cd-kubernetes.yml` | Despliega con `kubectl set image`, espera el rollout y **revierte automáticamente** si falla. |
| `ci-self-test.yml` | Valida con `actionlint` los propios workflows en cada pull request. |

## Flujo

```mermaid
flowchart LR
    A[Pull request] --> B[CI: lint, pruebas, cobertura]
    B --> C[Merge a main]
    C --> D[Imagen en GHCR]
    D --> E[Deploy dev]
    E --> F{Aprobación}
    F --> G[Deploy production]
    G --> H{Rollout OK}
    H -->|no| I[Rollback automático]
    H -->|sí| J[Entregado]
```

## Cómo usarlo

1. Copia `examples/ci-cd.yml` a `.github/workflows/ci-cd.yml` de tu servicio.
2. Reemplaza `TU_USUARIO` y los nombres de imagen, namespace y deployment.
3. Crea los ambientes `dev` y `production` en *Settings, Environments*. En `production` agrega **required reviewers**.
4. Guarda como secretos el kubeconfig en base64 de cada clúster (`KUBE_CONFIG_DEV`, `KUBE_CONFIG_PROD`).

## Decisiones de diseño

- **Permisos mínimos** en cada workflow (`permissions` explícito).
- **Un despliegue a la vez por ambiente** (`concurrency`), para evitar carreras.
- **Rollback automático** si `rollout status` falla.
- **Credenciales eliminadas** del runner al terminar.

## Limitaciones

Es una base didáctica. Para producción real conviene autenticarse con OIDC en lugar de un kubeconfig guardado como secreto, y fijar las acciones por SHA.
