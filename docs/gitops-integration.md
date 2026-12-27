# Imagem do portal para o EKS

O workflow de deploy constrói o portal com `deploy/Dockerfile`. Para disponibilizar esse build no EKS, configure a variável de environment `BACKSTAGE_EKS_REPOSITORY` com o caminho completo do registro e do repositório, sem tag. O Docker do runner precisa estar autenticado para publicar nesse destino.

O resumo do workflow informa `BACKSTAGE_IMAGE` com o digest publicado. Use essa referência no renderizador do repositório `terraform`, conforme `docs/eks-platform-waf.md`. O deploy existente do portal na VM continua usando a tag local.
