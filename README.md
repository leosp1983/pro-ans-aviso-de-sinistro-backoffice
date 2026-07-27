# pro-ans-aviso-de-sinistro-backoffice

## Objetivo

Faz o deploy de uma nova versão do artefato "backoffice" do Aviso de Sinistro: baixa o pacote do Nexus, remove a versão anterior e extrai a nova em `/var/www/{{produto}}` (e, na versão PRD, também em `/var/www/html/aviso-sinistro-{{produto}}`).

## Como funciona

- `playbook-a15o-backoffice.yml`: monta as variáveis do deploy a partir dos parâmetros recebidos (`co_*`) e roda a role `deploy` no grupo `grp_a15o_front`.
- `playbook-a15o-backoffice-prd.yml`: mesma lógica, roda em todos os hosts e usa a role `deploy-prd`, que publica o artefato em dois diretórios (`pasta_produto` e `folder_product_html`) e ajusta as permissões (`0655`, recursivo).
- `roles/deploy`/`roles/deploy-prd`: verificam o diretório de destino, removem o conteúdo anterior, baixam o artefato do Nexus e extraem o `.zip`.

## Requisitos

- Acesso de rede ao repositório Nexus interno.
- Permissão para escrever em `/var/www/`.

## Uso

```bash
ansible-playbook playbook-a15o-backoffice.yml \
  -e "co_version=1.0.0 co_produto=backoffice co_artifactId=backoffice co_url_nexus=https://nexus.example.local/repository/..."

ansible-playbook playbook-a15o-backoffice-prd.yml \
  -e "co_version=1.0.0 co_produto=backoffice co_artifactId=backoffice co_url_nexus=https://nexus.example.local/repository/..."
```

## Variáveis

- `co_version`, `co_produto`, `co_artifactId`, `co_url_nexus`: parâmetros do artefato a ser baixado do Nexus e implantado.

## Segurança

- O cabeçalho original de todos os arquivos identificava, em comentário, o nome real de duas pessoas (autor e atualização) e o nome de uma empresa terceirizada real que prestou o serviço de desenvolvimento — removido, mesmo padrão já encontrado em outros projetos desta migração.
- O README original era o template padrão do GitLab, ainda não preenchido, e referenciava a URL real do GitLab interno da empresa (`git.orizon.com.br`) — substituído por este README com o conteúdo real do projeto.
- Nenhuma credencial ou hostname real foi encontrado; este projeto não possui vault.
