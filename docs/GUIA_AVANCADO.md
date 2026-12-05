# Guia avançado do Ongma

Este documento reúne procedimentos que não são necessários na instalação padrão.

Para a instalação direta que usamos no Lightsail e no Windows, siga o [guia rápido](INSTALACAO_RAPIDA.md).

## Reinstalar do zero

**Isto apaga usuários, automações, histórico e chaves da instalação antiga.** Primeiro confira o volume usado pelo container:

```bash
docker inspect ongma --format '{{range .Mounts}}{{.Name}} -> {{.Destination}}{{println}}{{end}}'
```

Se a saída mostrar `ongma-data -> /app/data`, remova apenas esse container e volume:

```bash
docker stop ongma
docker rm ongma
docker volume rm ongma-data
```

Depois siga o [passo 1 do guia rápido](INSTALACAO_RAPIDA.md#1-instalar-o-servidor). Se o volume tiver outro nome, confira-o antes de apagar; não use `docker system prune` para esta tarefa.

## Primeiro acesso por SSH

Para deixar a porta acessível apenas na VPS, crie o container com `-p 127.0.0.1:8000:8000` no lugar de `-p 8000:8000`. No seu computador, abra o túnel e acesse `http://localhost:8000`:

```bash
ssh -L 8000:127.0.0.1:8000 USUARIO@IP-DA-VPS
```

Nesse modo, um agente fora da VPS precisa de VPN ou outro caminho privado até o servidor.

## Docker Compose (opcional)

A instalação principal do [README](../README.md) usa a imagem `ghcr.io/alvesmagnocavalcante/ongma:latest` do GitHub com `docker run`. Para usar Docker Compose, baixe `compose.yaml` e execute os comandos **na pasta que contém esse arquivo**. Não use os dois métodos ao mesmo tempo com o container `ongma`.

### Linux

```bash
mkdir -p ~/ongma
cd ~/ongma
curl -fsSLO https://raw.githubusercontent.com/alvesmagnocavalcante/gerenciador/main/compose.yaml
docker compose up -d
```

### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force ongma
Set-Location ongma
Invoke-WebRequest https://raw.githubusercontent.com/alvesmagnocavalcante/gerenciador/main/compose.yaml -OutFile compose.yaml
docker compose up -d
```

O Compose baixa a imagem do GitHub e cria um volume persistente. O `compose.yaml` atual publica a porta `8000` em todas as interfaces. Para atualizar, na mesma pasta, execute `docker compose pull ongma` e `docker compose up -d --force-recreate`. Não use `docker compose down -v` se quiser preservar os dados.

Para definir `SECRET_KEY`, `API_KEY` ou `ADMIN_PASSWORD` manualmente, baixe também [.env.example](../.env.example) como `.env` na mesma pasta e preencha os valores antes de iniciar. Sem `.env`, o Ongma gera chaves internas e oferece a tela de primeiro cadastro.

## Atualizar uma instalação com `docker run`

Baixe a imagem nova, remova apenas o container e recrie-o com o **mesmo volume** e a **mesma opção `-p`** usada na instalação:

```text
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
docker stop ongma
docker rm ongma
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
docker ps --filter "name=^/ongma$"
```

Se a instalação usava `-p 127.0.0.1:8000:8000`, repita essa opção ao recriar o container. Remover o container não apaga o volume; não remova `ongma-data` se quiser preservar usuários e automações.

## Problemas comuns

- `Conflict. The container name "/ongma" is already in use`: o container já existe. Para mudar a porta, pare e remova apenas o container e recrie-o com o mesmo volume.
- `no configuration file provided`: `docker compose` precisa ser executado na pasta que contém `compose.yaml`. Uma instalação feita com `docker run` não usa esse arquivo.
- Agente não conecta: confirme a URL do servidor, a chave de API, a porta publicada pelo Docker e a regra de firewall da VPS.
- Arquivo `/app/data/setup-token` inexistente: o primeiro administrador já foi criado ou foi configurado por variáveis de ambiente.

## Agente em Linux

O agente também funciona em Linux. Baixe o programa pronto do GitHub Releases. Para executar scripts Python, instale Python 3.12 ou superior; `uv` é opcional. Para automações HTTP, o agente funciona sem Python.

```bash
mkdir -p ~/OngmaAgent
cd ~/OngmaAgent
curl -fL https://github.com/alvesmagnocavalcante/gerenciador/releases/latest/download/ongma-agent-linux-amd64 -o ongma-agent
chmod +x ongma-agent
```

Informe a chave de API sem deixá-la no histórico de comandos e inicie o agente:

```bash
read -rsp 'API_KEY: ' ONGMA_KEY
echo
export ONGMA_KEY
export ONGMA_SERVER=http://IP-DO-SERVIDOR:8000
export ONGMA_WORKER=linux-worker
export ONGMA_WORKDIR="$HOME/ongma-worker"
./ongma-agent
```

Use `linux-worker` em **Máquina / Worker Alvo** no painel. Instale Git se executar automações de origem Git. O processo precisa continuar ativo para buscar tarefas.

## WSL 2 em modo `mirrored`: agente remoto não conecta

> **Uso exclusivo:** aplique este procedimento somente quando o servidor Ongma estiver dentro do WSL 2 em modo `mirrored`. Não use em Linux nativo, Windows sem WSL, VM comum ou servidor externo.

Na máquina do agente:

```powershell
Test-NetConnection IP-DO-SERVIDOR -Port 8000
```

Se `TcpTestSucceeded` for `False`, execute no PowerShell administrativo do servidor Windows:

```powershell
netsh interface portproxy delete v4tov4 `
  listenport=8000 `
  listenaddress=0.0.0.0

Get-NetFirewallHyperVRule `
  -Name "Ongma-8000" `
  -ErrorAction SilentlyContinue |
  Remove-NetFirewallHyperVRule

New-NetFirewallHyperVRule `
  -Name "Ongma-8000" `
  -DisplayName "Ongma Server 8000" `
  -Direction Inbound `
  -VMCreatorId "{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}" `
  -Protocol TCP `
  -LocalPorts 8000
```

O erro informando que `portproxy` não existe pode ser ignorado. Depois, teste novamente da máquina do agente.

Referência: [rede no WSL](https://learn.microsoft.com/windows/wsl/networking).

## Testar a API

```bash
curl -i \
  -H "X-API-Key: SUA_API_KEY" \
  http://localhost:8000/api/automations
```

Resultado esperado: HTTP `200`. Uma resposta `[]` significa que ainda não existem automações.

Endpoints principais:

```text
GET  /api/automations
POST /api/automations/{id}/run
GET  /api/executions/{id}
POST /api/executions/{id}/cancel
```

OpenAPI: `http://localhost:8000/docs`.

## Executar pelo código-fonte

Requisitos: Python 3.12+, `uv` e Git.

```powershell
Copy-Item .env.example .env
uv sync
uv run alembic upgrade head
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Testes:

```powershell
uv run pytest -q
go test -C agent ./...
```

## Configuração principal

| Variável | Padrão | Uso |
|---|---|---|
| `SECRET_KEY` | gerada no volume | Assina sessões; uma variável explícita tem precedência. |
| `API_KEY` | gerada no volume | Autentica a API e o Ongma Agent; uma variável explícita tem precedência. |
| `SETUP_TOKEN` | arquivo no volume | Autorização opcional do primeiro cadastro gerenciada externamente. |
| `ADMIN_USERNAME` | `admin` | Usuário administrador inicial. |
| `ADMIN_PASSWORD` | vazia | Se definida, cria o administrador legado; caso contrário, usa `/setup`. |
| `TIMEZONE` | `America/Sao_Paulo` | Fuso do agendador e das datas do painel. |
| `MAX_CONCURRENT_EXECUTIONS` | `5` | Limite de automações locais simultâneas. |
| `DEFAULT_TIMEOUT_SECONDS` | `3600` | Timeout padrão das automações. |

Consulte [.env.example](.env.example) para as demais opções.

## Modos de execução

O **Ongma Agent é opcional**. Você pode instalar o Ongma e executar suas automações diretamente no servidor onde a plataforma está rodando, sem instalar ou configurar o agente.

- **Execução local (padrão):** selecione `local` em **Máquina / Worker Alvo**. A automação é executada no ambiente do servidor Ongma, inclusive quando ele está em um container Docker.
- **Execução remota (opcional):** instale o Ongma Agent apenas se precisar executar automações em outra máquina, com acesso aos recursos daquele computador.

> Em instalações Docker, a execução `local` ocorre **dentro do container**, não diretamente no sistema operacional do computador hospedeiro. Para acessar arquivos, dispositivos ou programas externos ao container, configure o ambiente adequadamente ou utilize o agente remoto.

## Mostrar etapas e progresso

### Etapas com RunTrail

```python
from runtrail import step

@step("Gerando relatório")
def gerar_relatorio():
    ...
```

O `runtrail` é fornecido pelo Ongma. Não o adicione ao `requirements.txt`.

### Progresso percentual

```python
import json


def report_progress(percent: int, message: str) -> None:
    print(
        "PYAUTO_PROGRESS:" + json.dumps(
            {"percent": percent, "message": message},
            ensure_ascii=False,
        ),
        flush=True,
    )

report_progress(25, "Baixando arquivos")
report_progress(70, "Processando dados")
report_progress(100, "Concluído")
```

## Observações de segurança

- Nunca versione `.env`, banco, tokens ou senhas;
- use um token Git somente de leitura para repositórios privados;
- não envie `API_KEY` em mensagens ou prints;
- mantenha o pacote `ongma` público no GitHub Packages para instalação sem autenticação;
- execute somente uma instância enquanto o banco for SQLite.

## Publicar pelo GitHub

Esta seção é destinada aos mantenedores. Usuários finais precisam apenas baixar a imagem e o agente publicados.

1. Envie as alterações para `main`. O workflow [publish-ghcr.yml](../.github/workflows/publish-ghcr.yml) executa os testes e publica `ghcr.io/alvesmagnocavalcante/ongma:latest` automaticamente:

```powershell
git push origin main
```

2. Na primeira publicação, abra **GitHub → Packages → ongma → Package settings → Change visibility → Public**. Aguarde a aba **Actions** mostrar a execução concluída com sucesso. Depois, a VPS pode fazer `docker pull` sem login.

```powershell
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
```

3. Para publicar também os executáveis do agente como GitHub Release, crie uma tag de versão e envie-a:

```powershell
git tag v0.1.5
git push origin v0.1.5
```

Use uma versão ainda não publicada. Quando a execução da tag terminar, o GitHub Release terá `ongma-agent.exe` (Windows), `ongma-agent-linux-amd64` (Linux) e `SHA256SUMS.txt`. O instalador Windows do README usa sempre o executável do Release mais recente.
