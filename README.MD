# Desafio Técnico DevOps — Lacrei Saúde

API simples em Django com endpoint de saúde, containerizada com Docker e com pipeline de CI no GitHub Actions (Ruff, testes e build da imagem).

## O que é

Um endpoint `/health` que responde `{"status": "ok"}`, usado para verificar se a aplicação está no ar e saudável (health check).

## Como rodar localmente

1. Crie e ative o ambiente virtual: `python -m venv .venv`
2. Instale as dependências: `pip install -r requirements.txt`
3. Rode o servidor: `python manage.py runserver`
4. Acesse http://127.0.0.1:8000/health/

## Como rodar com Docker

1. Construa a imagem: `docker build -t lacrei-api .`
2. Rode o container: `docker run -p 8000:8000 lacrei-api`
3. Acesse http://127.0.0.1:8000/health/

## Pipeline de CI/CD

A cada push na branch `main`, o GitHub Actions executa:

1. Checkout do código
2. Configuração do Python 3.13
3. Instalação das dependências
4. Lint com Ruff
5. Testes automatizados (`python manage.py test`)
6. Build da imagem Docker

Se qualquer etapa falhar, o pipeline para e sinaliza o erro antes de qualquer deploy.

## Deploy

O deploy seria feito publicando a imagem Docker gerada pelo pipeline em um registro de containers e executando essa imagem em um servidor ou serviço de containers na nuvem, com variáveis de ambiente vindas de um cofre de segredos. Antes de liberar para os usuários, o endpoint /health é consultado para confirmar que a nova versão subiu saudável.

## Rollback

Se algo der errado após o deploy, o rollback é voltar para a imagem Docker da versão anterior, que já passou pelo pipeline, e reiniciar o container com ela. Como cada versão é uma imagem fechada e testada, voltar atrás não depende de corrigir código na pressa.

## Segurança

- Nenhum segredo versionado: o arquivo .env fica fora do Git e o
  repositório traz apenas o .env.example com valores de exemplo.
- Segredos de verdade ficam em cofre (GitHub Secrets no pipeline e,
  em produção, um gerenciador de segredos da nuvem), nunca no código.
- Container roda com usuário sem privilégios (appuser), não como root.
- Imagem enxuta (python:3.13-slim) e .dockerignore para não enviar
  arquivos desnecessários para dentro da imagem.
- Em produção: HTTPS/TLS na frente da aplicação, DEBUG desligado,
  ALLOWED_HOSTS restrito aos domínios reais e CORS liberado apenas
  para as origens conhecidas do front-end.
- Princípio do menor privilégio: cada serviço e cada pessoa só tem
  acesso ao que realmente precisa (IAM restrito na nuvem).

## Logs

Os logs da aplicação saem no stdout/stderr do container, então podem ser lidos com `docker logs` e coletados pela plataforma de nuvem. Os logs do pipeline ficam na aba Actions do GitHub.

## Erros encontrados e decisões

- O pipeline reprovou no lint com Ruff por formatação; corrigi e
  conferi até passar limpo.
- O Ruff também apontou que o manage.py não estava marcado como
  executável no Git, um erro que só aparece no Linux do CI;
  corrigi a permissão do arquivo.
- Fixei a versão do Ruff no pipeline para o CI usar a mesma versão
  testada localmente, evitando surpresas com regras novas.
- Decisão: entregar o escopo obrigatório bem feito, sem deploy em
  nuvem, Terraform ou monitoramento nesta etapa.

## Melhorias futuras

- Deploy real em nuvem com HTTPS e domínio próprio.
- Monitoramento e alertas (por exemplo, CloudWatch e SNS).
- Infraestrutura como código com Terraform.
- Mais testes, cobrindo outros endpoints além do /health.

## Uso de IA e Refatoração

Usei IA como apoio durante a construção, de forma transparente, principalmente para revisar o andamento do desafio e conferir os erros apontados pelo pipeline. A implementação, os testes e os commits foram feitos por mim. A refatoração partiu dos apontamentos do Ruff e da leitura dos logs do CI, corrigindo a causa de cada falha até o pipeline ficar verde.