# Ongma

Ongma agenda e executa automações Python, repositórios Git e chamadas HTTP. O servidor roda em Docker; o agente é opcional e executa tarefas em outro computador.

O caminho abaixo é o que usamos na VPS Lightsail. O agente Windows é opcional: instale-o apenas se quiser executar automações nesse computador.

## 1. Instalar o servidor

Instale Docker Engine no Linux/Lightsail ou Docker Desktop no Windows. No terminal da máquina que será o **servidor**, execute os mesmos comandos nos dois sistemas:

```text
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
docker ps --filter "name=^/ongma$"
```

Espere a coluna `STATUS` mostrar `healthy`. Não é preciso clonar o projeto nem criar um arquivo `.env`. O volume `ongma-data` guarda os dados mesmo quando o container é recriado. Se já existe um container chamado `ongma`, veja [reinstalação](docs/GUIA_AVANCADO.md#reinstalar-do-zero).

## 2. Criar o administrador

No terminal do **servidor**, leia o token de configuração:

```text
docker exec ongma cat /app/data/setup-token
```

No navegador, abra `http://IP-PUBLICO-DA-VPS:8000` (ou `http://localhost:8000` se estiver no próprio servidor). Cole o token e crie seu usuário e senha. Na Lightsail, libere a porta **TCP 8000** no firewall da instância se a página não abrir. O token de configuração serve somente para esse cadastro; não o envie a outras pessoas.

O acesso por HTTP na internet transmite senha e chave de API sem criptografia. Para restringir o acesso, use uma VPN ou um [túnel SSH](docs/GUIA_AVANCADO.md#primeiro-acesso-por-ssh).

## 3. Configurar o agente no Windows (opcional)

Faça estes passos **no computador Windows que executará a automação**. O servidor continua na VPS. Para instalar o agente em Linux, veja o [guia avançado](docs/GUIA_AVANCADO.md#agente-em-linux).

1. **No servidor**, copie a chave de API em uso. Ela é diferente do token de primeiro acesso:

   ```text
   docker exec ongma python -c "from app.core.config import settings; print(settings.API_KEY)"
   ```

2. **No Windows**, abra o PowerShell e execute:

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\OngmaAgent"
   Set-Location "$env:USERPROFILE\OngmaAgent"
   Invoke-WebRequest "https://github.com/alvesmagnocavalcante/gerenciador/releases/latest/download/ongma-agent.exe" -OutFile "ongma-agent.exe"
   .\ongma-agent.exe -configure
   ```

   O arquivo ficará em `C:\Users\SEU_USUARIO\OngmaAgent\ongma-agent.exe`. O programa vem do [GitHub Releases](https://github.com/alvesmagnocavalcante/gerenciador/releases/latest).

3. **Responda ao assistente:** informe `http://IP-PUBLICO-DA-VPS:8000` e cole a chave de API do passo 1. Para nome da máquina/worker e pasta de trabalho, pode pressionar **Enter**. Use esse mesmo nome de worker ao criar uma automação no painel. A chave de API é diferente do token de configuração.

4. **Inicie o agente** na pasta `OngmaAgent`:

   ```powershell
   .\ongma-agent.exe
   ```

   Deixe essa janela aberta. O agente se conecta ao servidor; não é preciso abrir uma porta no Windows.

O `ongma-agent.exe` funciona sem Python. **Para executar scripts Python no Windows**, inclusive o teste abaixo, instale Python antes de iniciar a automação:

```powershell
winget install --id Python.Python.3.12 -e
```

O `uv` é opcional: acelera a criação do ambiente e a instalação de dependências. Sem ele, o agente usa `python` e `pip`. Para instalá-lo, execute `winget install --id astral-sh.uv -e`. Para automações HTTP, Python e `uv` não são necessários. Se a automação usa um repositório Git, instale Git com `winget install --id Git.Git -e`. Para executar no próprio servidor, selecione `local` no painel; o agente não é necessário.

## 4. Fazer o primeiro teste

Com o agente em execução, abra o painel Ongma e clique em **Automações → Nova automação**. Preencha apenas:

| Campo | Valor para testar |
|---|---|
| Nome da Automação | `Teste do agente` |
| Tipo de Origem | `Script Python Local` |
| Código Python | `print("Agente conectado")` |
| Máquina / Worker Alvo | O mesmo nome configurado no agente. Para testar no servidor, use `local`. |

Deixe os demais campos com os valores padrão. Clique em **Salvar e Criar Automação** e depois em **Executar Agora**. Abra a execução e confira se o status é `SUCCESS` e se o log contém `Agente conectado`.

Depois do teste, você pode editar a automação para usar um script real, um repositório Git ou uma chamada HTTP e definir um agendamento. Para projetos Python com dependências, inclua `requirements.txt` ou `pyproject.toml`; o Ongma prepara o ambiente automaticamente.

## 5. Atualizar o servidor

Ao enviar alterações para a branch `main`, o GitHub Actions testa e publica uma nova imagem `ghcr.io/alvesmagnocavalcante/ongma:latest`. Espere a execução terminar com sucesso na aba **Actions** antes de atualizar a VPS. A primeira publicação precisa deixar o pacote `ongma` público em **GitHub → Packages → ongma → Package settings → Change visibility → Public**. Veja [como publicar uma versão](docs/GUIA_AVANCADO.md#publicar-pelo-github).

Depois da publicação, execute **na VPS** estes comandos para atualizar o container criado com `docker run`:

```bash
docker pull ghcr.io/alvesmagnocavalcante/ongma:latest
docker stop ongma
docker rm ongma
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
docker ps --filter name=ongma
```

O volume `ongma-data` preserva usuários, automações e histórico. Se sua instalação usa outro nome de volume ou a porta local `127.0.0.1:8000:8000`, repita esses valores ao recriar o container. Não remova o volume.

**Chaves e tokens após a atualização:** usando o mesmo volume, a senha do administrador e a `API_KEY` continuam iguais. O agente já configurado pode continuar usando a mesma chave. O token de primeiro acesso só serve para criar o administrador e não é pedido novamente.

## Próximos passos

Para repetir só os comandos da instalação, veja o [guia rápido](docs/INSTALACAO_RAPIDA.md). Para Docker Compose, agente Linux ou problemas comuns, veja o [guia avançado](docs/GUIA_AVANCADO.md).

## Licença

Distribuído sob a licença [MIT](LICENSE).
