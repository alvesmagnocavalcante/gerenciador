# Instalação rápida do Ongma

Este é o caminho usado para instalar o servidor em uma VPS Lightsail e o agente em um computador Windows. O agente é opcional.

## 1. Instalar o servidor

Com Docker instalado na VPS Linux, execute:

```bash
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
docker ps --filter "name=^/ongma$"
```

Espere aparecer `healthy`. Em um servidor Windows com Docker Desktop, os mesmos comandos funcionam no PowerShell. Na Lightsail, libere **TCP 8000** no firewall da instância.

## 2. Criar o administrador

Na VPS, consulte o token de configuração:

```bash
docker exec ongma cat /app/data/setup-token
```

Abra `http://IP-PUBLICO-DA-VPS:8000`, cole o token e escolha usuário e senha. Não envie o token nem a senha a outras pessoas.

## 3. Configurar o agente Windows

Na VPS, consulte a **chave de API**, que é diferente do token anterior:

```bash
docker exec ongma python -c "from app.core.config import settings; print(settings.API_KEY)"
```

No computador Windows que executará as automações, abra o PowerShell:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\OngmaAgent"
Set-Location "$env:USERPROFILE\OngmaAgent"
Invoke-WebRequest "https://github.com/alvesmagnocavalcante/gerenciador/releases/latest/download/ongma-agent.exe" -OutFile "ongma-agent.exe"
.\ongma-agent.exe -configure
```

No assistente, informe `http://IP-PUBLICO-DA-VPS:8000`, cole a chave de API e pressione **Enter** para aceitar o nome do worker e a pasta sugeridos. Anote o nome do worker. Depois inicie o agente:

```powershell
.\ongma-agent.exe
```

Deixe o PowerShell aberto. Ao criar uma automação no painel, use o mesmo nome em **Máquina / Worker Alvo**.

O agente funciona sem Python. Instale Python 3.12 ou superior no Windows somente quando quiser executar scripts Python nessa máquina. O `uv` é opcional. Para automações HTTP, não precisa de nenhum dos dois.

## Atualizar sem apagar os dados

Depois de enviar as mudanças para a branch `main`, espere o workflow [Test and publish Ongma](https://github.com/alvesmagnocavalcante/gerenciador/actions) terminar com sucesso. Então execute **na VPS**:

```bash
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
docker stop ongma
docker rm ongma
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
docker ps --filter "name=^/ongma$"
```

Espere aparecer `healthy` e atualize a página no navegador. O volume `ongma-data` mantém o administrador, as automações e a chave do agente. **Não execute `docker volume rm` para atualizar.** Se usou outra porta ou outro volume na instalação, repita os mesmos valores no `docker run`.

Para apagar tudo e começar de novo, veja [Reinstalar do zero](GUIA_AVANCADO.md#reinstalar-do-zero).
