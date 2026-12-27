# Integração do Backstage com GitOps e Observabilidade

Este documento registra as diretrizes e atualizações da branch `feat/2712` para conectar o portal Backstage ao ecossistema GitOps (ArgoCD) e à observabilidade (OpenTelemetry / Grafana).

## Evolução da Plataforma

1. **Catálogo de Componentes**:
   - Registro de componentes gerenciados via GitOps no Backstage (`catalog-info.yaml`).
2. **Templates de Software**:
   - Preparação de estruturas para criação automatizada de repositórios que já nascem com suporte a GitOps (`k8s/gitops/application.yaml`) e instrumentação OpenTelemetry.
3. **Segurança e RBAC**:
   - Integração contínua com Keycloak para autenticação e autorização por grupos baseados em papéis.
