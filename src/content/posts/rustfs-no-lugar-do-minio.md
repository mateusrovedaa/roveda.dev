---
title: "RustFS no lugar do MinIO: o compose para testar"
date: 2026-12-10T15:00:00-03:00
draft: false
author: Mateus Roveda
categorias:
  - tutoriais
  - software livre
tags:
  - rustfs
  - minio
  - s3
  - object storage
  - docker
description: "O MinIO foi arquivado. Este post traz o compose que usei para subir o RustFS, como entrar no console e por onde começar a migração."
---
Olá jovem, bão? O repositório do MinIO foi arquivado em abril de 2026. Se você ainda precisa de um object storage aberto, rodando na sua infraestrutura, este post tem o compose que usei no vídeo para subir o RustFS e o caminho para migrar.

<iframe width="100%" height="400" src="https://www.youtube.com/embed/NxjL-O7Q1xU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen loading="lazy"></iframe>

## O que aconteceu com o MinIO

- **Maio de 2025:** a [release de 24/05](https://github.com/minio/minio/releases/tag/RELEASE.2025-05-24T17-08-30Z) tirou a administração do console da edição comunitária. Sobrou o navegador de objetos.
- **Outubro de 2025:** pararam de publicar as imagens Docker. Ficou só o código-fonte.
- **Dezembro de 2025:** modo manutenção. Foi quando gravei o vídeo sobre a morte do MinIO.
- **Fevereiro de 2026:** o README passou a dizer que o projeto não é mais mantido.
- **Abril de 2026:** repositório arquivado.

## Subindo o RustFS

O [RustFS](https://github.com/rustfs/rustfs) é escrito em Rust e compatível com S3. A versão 1.0 saiu em setembro de 2026, e aqui uso a 1.0.7.

Crie um `.env` com as duas chaves. Gere valores seus, porque estes são só o formato:

```bash
RUSTFS_ACCESS_KEY=troque-esta-chave
RUSTFS_SECRET_KEY=troque-este-segredo
```

E o `compose.yaml`:

```yaml
services:
  rustfs:
    image: docker.io/rustfs/rustfs:1.0.7
    ports:
      - "9000:9000" # API S3
      - "9001:9001" # console web
    environment:
      - RUSTFS_VOLUMES=/data
      - RUSTFS_ADDRESS=0.0.0.0:9000
      - RUSTFS_CONSOLE_ADDRESS=0.0.0.0:9001
      - RUSTFS_CONSOLE_ENABLE=true
      - RUSTFS_ACCESS_KEY=${RUSTFS_ACCESS_KEY}
      - RUSTFS_SECRET_KEY=${RUSTFS_SECRET_KEY}
    volumes:
      - rustfs_data:/data

volumes:
  rustfs_data:
```

Suba e confira se a API responde:

```bash
docker compose up -d
curl -i localhost:9000/health/ready
```

O `curl` deve devolver `HTTP/1.1 200 OK`. O console fica em `http://localhost:9001/rustfs/console/`. No login, **Account** é a `RUSTFS_ACCESS_KEY` e **Key** é a `RUSTFS_SECRET_KEY`.

Para derrubar e apagar os dados: `docker compose down -v`.

## E as outras opções

| | Ponto forte | Ponto de atenção |
|---|---|---|
| [Garage](https://garagehq.deuxfleurs.fr/) | leve, feito para rodar espalhado em vários lugares | a [tabela de compatibilidade](https://garagehq.deuxfleurs.fr/documentation/reference-manual/s3-compatibility/) ainda marca versionamento de bucket como ausente |
| [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | feito para bilhões de arquivos | em cluster são várias peças para operar |
| RustFS | console pronto e a cara do MinIO | a 1.0 é de setembro de 2026 |

Para quem está saindo do MinIO, o RustFS é o caminho mais curto: mesmas portas e console parecido.

## Migrando do MinIO

A documentação do RustFS não tem um guia de migração a partir do MinIO. O melhor que encontrei é o post [How to migrate from MinIO to RustFS 1.0 with Docker](https://jacar.es/en/migrate-minio-to-rustfs-with-docker/), que copia os buckets com `rclone`, confere o resultado e lista o que precisa ser refeito à mão: versões antigas, tags e acesso anônimo. Eu não testei essa migração.

## Para quem decide

- O compose acima é de laboratório: um nó, um disco, sem TLS e sem backup. Serve para avaliar, não para produção.
- O RustFS tem poucos meses de versão estável. Comece por dados que você consegue recriar.
- Ficar no MinIO arquivado significa ficar sem correção de segurança. O custo de sair é uma cópia de dados e a revisão de políticas e versões.

// see you later
