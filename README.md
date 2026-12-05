# Ongma

Ongma agenda e executa automações Python, repositórios Git e chamadas HTTP. O servidor roda em Docker; o agente é opcional e executa tarefas em outro computador.

**Já instalou o Ongma e o container aparece como `healthy`?** Vá direto para **2. Criar o administrador**. Se já consegue entrar no painel, vá para **3. Configurar o agente**.

## 1. Instalar o servidor

A imagem pronta fica no **GitHub** (`ghcr.io/alvesmagnocavalcante/ongma:latest`). Não é preciso clonar o projeto, instalar Python no servidor ou criar um arquivo `.env`.

Escolha o sistema operacional do **servidor**:

### Linux

Instale o Docker Engine e execute no terminal:

```bash
docker run -d --name ongma -p 127.0.0.1:8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
```

### Windows

Instale e inicie o Docker Desktop. Execute no PowerShell:

```powershell
docker run -d --name ongma -p 127.0.0.1:8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
```

Nos dois sistemas, o Docker baixa a imagem automaticamente do GitHub. Verifique se o container está ativo:

```text
docker ps --filter name=ongma
```

Os comandos acima deixam a porta 8000 acessível apenas no próprio servidor. Os dados ficam no volume `ongma-data` e sobrevivem à remoção do container.

## 2. Criar o administrador

Na máquina do servidor, leia o token de primeiro acesso:

```text
docker exec ongma cat /app/data/setup-token
```

Abra `http://localhost:8000`, informe o token e crie o usuário administrador. O Ongma remove o token após o cadastro. Se o arquivo não existir, a instalação já foi configurada.

| Código | Para que serve |
|---|---|
| **Token de primeiro acesso** | Criar o administrador uma única vez. |
| **Chave de API (`API_KEY`)** | Conectar o agente ao Ongma. É outra chave. |

Se o servidor estiver em uma VPS, `localhost` no seu computador não aponta para a VPS. Para fazer o primeiro cadastro sem abrir a porta ao público, use um túnel SSH no seu computador e depois abra `http://localhost:8000`:

```text
ssh -L 8000:127.0.0.1:8000 USUARIO@IP-DA-VPS
```

### Acesso de outra rede

Para que um agente fora da rede alcance uma VPS **sem proxy reverso**, pare e recrie o container usando o mesmo volume e publicando a porta:

```bash
docker stop ongma
docker rm ongma
docker run -d --name ongma -p 8000:8000 --restart unless-stopped -v ongma-data:/app/data ghcr.io/alvesmagnocavalcante/ongma:latest
```

Libere TCP 8000 no firewall da VPS. O agente usará `http://IP-PUBLICO:8000`. HTTP pela internet transmite a senha e a chave de API sem criptografia; uma VPN permite acesso remoto sem expor a porta publicamente.

## 3. Configurar o agente (Windows)

Faça estes passos **no computador Windows que executará a automação**. O servidor Ongma continua na máquina onde foi instalado. Se o agente também for Linux, use o [passo a passo Linux](docs/GUIA_AVANCADO.md#agente-em-linux).

1. **No servidor**, copie a chave de API em uso. Ela é diferente do token de primeiro acesso:

   ```text
   docker exec ongma python -c "from app.core.config import settings; print(settings.API_KEY)"
   ```

2. **No Windows**, abra o PowerShell e instale Python e `uv`:

   ```powershell
   winget install --id Python.Python.3.12 -e
   winget install --id astral-sh.uv -e
   ```

3. **No mesmo PowerShell**, crie uma pasta para o agente e baixe o programa:

   ```powershell
   New-Item -ItemType Directory -Force "$env:USERPROFILE\OngmaAgent"
   Set-Location "$env:USERPROFILE\OngmaAgent"
   Invoke-WebRequest "https://github.com/alvesmagnocavalcante/gerenciador/releases/latest/download/ongma-agent.exe" -OutFile "ongma-agent.exe"
   .\ongma-agent.exe -configure
   ```

   O arquivo ficará em `C:\Users\SEU_USUARIO\OngmaAgent\ongma-agent.exe`.

4. **Responda ao assistente**:

   | Pergunta | O que informar |
   |---|---|
   | URL do servidor | Endereço do servidor Ongma acessível no Windows, como `http://IP-PUBLICO:8000`. Não use `localhost` se estiver em outra máquina. |
   | Chave de API | Cole a chave copiada no passo 1. A digitação fica oculta. |
   | Nome da máquina/worker | Pressione Enter para usar o nome sugerido ou digite um nome simples, como `pc-financeiro`. |
   | Pasta de trabalho | Pressione Enter para aceitar a pasta sugerida. |

   Se aparecer **“chave de API recusada”**, use a chave do passo 1 e tente novamente. Não use o token de primeiro acesso.

5. **Inicie o agente** na pasta `OngmaAgent`:

   ```powershell
   .\ongma-agent.exe
   ```

   Deixe essa janela aberta. No painel Ongma, use exatamente o mesmo nome em **Máquina / Worker Alvo**. O agente se conecta ao servidor; não é preciso abrir uma porta no computador Windows.

Se a automação usa um repositório Git, instale Git no Windows com `winget install --id Git.Git -e`. Para executar no próprio servidor, selecione `local` no painel; o agente não é necessário.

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

Para usar Docker Compose, instalar o agente Linux ou consultar problemas comuns, veja o [guia avançado](docs/GUIA_AVANCADO.md).

## Licença

Distribuído sob a licença [MIT](LICENSE).
