<p align="center">
  <img src="assets/logo.png" alt="Logo do OCSwitch" width="160">
</p>

<h1 align="center">OCSwitch</h1>

<p align="center"><strong>Switch accounts. Keep coding.</strong></p>

<p align="center">
  Troque entre as contas <strong>pessoal</strong> e <strong>trabalho</strong> do
  OpenCode em uma janela — sem editar chave na mão e sem digitar segredo no
  terminal.
</p>

<p align="center">
  <a href="https://github.com/SanRicl/oc-switch/releases/latest/download/OCSwitch-amd64-installer.exe"><strong>⬇ Baixar o instalador (Windows)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/SanRicl/oc-switch/releases/latest">Todas as versões</a>
</p>

---

## Descrição

O **OCSwitch** é um app desktop para Windows que guarda as chaves de API do
OpenCode nos perfis `personal` e `work` e deixa você alternar entre elas sem
tocar em arquivo de configuração. Você cola as duas chaves uma vez; o app grava
cada uma no lugar certo — dentro do **WSL** ou no **Windows nativo** — e, no
Windows nativo, cria atalhos que abrem o OpenCode já com o perfil escolhido.

Feito em Go + Wails, com interface escura em PT-BR e um único executável.

## Funcionalidades

- **Dois perfis lado a lado** — campos separados para pessoal e trabalho; campo
  vazio mantém a chave atual.
- **Destino escolhível** — grava na distro WSL que você selecionar ou direto no
  `%USERPROFILE%` do Windows (sem WSL instalado, o modo nativo continua
  funcionando).
- **Validação antes de gravar** — a chave precisa começar com `oc_` e ter o
  formato esperado; se uma das duas for inválida, nada é gravado (sem estado
  parcial).
- **Zero terminal no Windows nativo** — atalhos **“OpenCode Pessoal”** e
  **“OpenCode Trabalho”** no Menu Iniciar e no menu de contexto do Explorer
  (pasta e fundo). O atalho abre a TUI já com a chave e o perfil certos.
- **Histórico separado por perfil** — no destino Windows nativo, cada atalho usa
  seu próprio `XDG_DATA_HOME` (`%LOCALAPPDATA%\OCSwitch\data-personal` e
  `data-work`), então sessões e credenciais salvas do Desktop não se misturam.
- **Atalhos de terminal opcionais** — `ocp`, `ocw` e `ocwho` via
  `profiles.sh` (WSL) ou `profiles.ps1` (Windows). O script do WSL também
  sourceia `personal.local.env` / `work.local.env`, úteis para proxy,
  `XDG_DATA_HOME` e outras variáveis por perfil.
- **Launcher por linha de comando** — `ocswitch.exe --launch personal|work
  [pasta]` (destino Windows nativo).
- **Sem telemetria** — o app não faz chamadas de rede e não coleta nada.

## Requisitos

| Item | Detalhe |
| --- | --- |
| Windows | 10 ou 11, 64 bits |
| WSL (opcional) | WSL2 com uma distro Linux instalada |
| OpenCode | CLI ou Desktop instalado **no destino escolhido** (dentro do WSL ou no Windows) |
| WebView2 | O instalador baixa da Microsoft se ainda não existir |
| Espaço | ~12 MB para o app |

> O destino precisa existir na máquina: se você escolher WSL, a distro e o
> `opencode` precisam estar instalados dentro dela.

## Instalação

### Instalador (recomendado)

1. Baixe o
   [OCSwitch-amd64-installer.exe](https://github.com/SanRicl/oc-switch/releases/latest/download/OCSwitch-amd64-installer.exe).
2. Execute o arquivo. A instalação é **por usuário** (não pede admin) e coloca o
   app em `%LOCALAPPDATA%\Programs\OCSwitch`.
3. Abra o **OCSwitch**, escolha o destino, cole as chaves pessoal e/ou de
   trabalho e clique em **Salvar**.
4. **Destino Windows nativo:** use os atalhos “OpenCode Pessoal” / “OpenCode
   Trabalho” no Menu Iniciar ou clique com o botão direito em uma pasta do
   Explorer. **Destino WSL:** carregue o `profiles.sh` no shell e use `ocp` /
   `ocw` (o app mostra a linha exata).

### Portátil

Baixe o `OCSwitch-portable.exe` na
[página de releases](https://github.com/SanRicl/oc-switch/releases/latest) e
rode de uma pasta local (evite caminho de rede/UNC). O executável é
autocontido; os atalhos do Windows nativo são criados quando esse destino é
salvo.

### Windows SmartScreen

O executável **não tem assinatura digital de código**. Na primeira execução o
SmartScreen pode exibir “O Windows protegeu o seu PC”. Isso é esperado para
binários sem certificado; clique em **Mais informações → Executar assim
mesmo**. Você pode conferir a integridade pelo SHA-256 publicado na release:

```powershell
Get-FileHash .\OCSwitch-amd64-installer.exe -Algorithm SHA256
```

### Desinstalar

O desinstalador remove o app, os atalhos e os itens do Explorer. **As chaves e
os data dirs dos perfis são preservados.**

## Capturas de tela

<p align="center">
  <img src="assets/screenshot-main.png" alt="Janela do OCSwitch com os perfis pessoal e trabalho" width="620">
</p>

<p align="center"><em>Captura com dados de exemplo; nenhuma chave real aparece.</em></p>

## Como usar

- **Windows nativo — Menu Iniciar / Explorer:** “OpenCode Pessoal” ou “OpenCode
  Trabalho” abrem a TUI do OpenCode no perfil escolhido. No Explorer, o atalho
  usa a pasta atual como diretório do projeto.
- **Windows nativo — linha de comando:** `ocswitch.exe --launch personal|work
  [pasta]`.
- **WSL — scripts de terminal:** carregue o `profiles.sh` no shell e use `ocp`
  (pessoal), `ocw` (trabalho) e `ocwho` (perfil atual). Os scripts usam
  `opencode --standalone` para que a variável de ambiente prevaleça sobre a
  credencial salva do Desktop.

## Segurança e privacidade

O OCSwitch existe para lidar com chaves de API, então vale ser explícito:

**Onde as chaves ficam.** Cada chave é gravada no destino escolhido, no arquivo
que o próprio OpenCode lê:

| Destino | Arquivo |
| --- | --- |
| WSL | `$HOME/.config/opencode/personal.env` e `work.env` dentro da distro |
| Windows nativo | `%USERPROFILE%\.config\opencode\personal.env` e `work.env` |

Formato do arquivo:

```sh
export OPENCODE_PROFILE='personal'
export OPENCODE_API_KEY='oc_...'
```

**Como são protegidas.** No WSL o arquivo é escrito com `umask 077`, permissão
`600`, diretório `700` e escrita atômica (arquivo temporário + `rename`). No
Windows o arquivo fica sob o seu perfil de usuário, herdando a ACL do NTFS, com
escrita atômica. As chaves ficam em **texto puro** — é o formato que o OpenCode
consome; a proteção é a permissão do sistema de arquivos, não criptografia.
Quem tiver acesso ao seu usuário (ou admin/SYSTEM) consegue ler.

**A chave não passa por argv.** No WSL o conteúdo vai para o `wsl.exe` pelo
**stdin**; a chave nunca aparece em `ps`, em argumento de processo ou no
histórico do shell. O launcher exporta a variável apenas no processo filho.

**O app não transmite a chave.** OCSwitch não faz chamadas de rede, não tem
telemetria nem analytics e não envia credenciais para lugar nenhum. Quem fala
com o provedor é o OpenCode, depois, usando a variável que o app gravou. O
instalador pode baixar o WebView2 da Microsoft; o app em si não acessa a rede.

**Nada de segredo no pacote.** O instalador e o portátil não incluem chaves nem
arquivos de configuração. O `config.json` do app (`%APPDATA%\ocswitch\`) guarda
apenas o destino escolhido. A chave nunca aparece em log ou mensagem de erro — a
interface mostra somente a dica mascarada (`••••abcd`).

**Antes de compartilhar um print ou log:** confira se nenhum `.env` apareceu.

## Limitações conhecidas

- Executável sem assinatura digital: SmartScreen pode alertar (veja acima).
- Atalhos do Menu Iniciar e do Explorer existem apenas para o destino **Windows
  nativo**; no WSL, use `ocp` / `ocw`.
- O destino WSL usa o `$HOME` do usuário padrão da distro; usuários diferentes
  na mesma distro precisam de perfis separados.
- A TUI é aberta com `--standalone`; abrir o `opencode` sem `ocp`/`ocw` (ou sem
  o atalho) não carrega a chave do perfil.
- Não há atualização automática; baixe a versão nova na página de releases.
- Linux é suportado apenas para desenvolvimento local; o alvo de distribuição é
  Windows.

## Versionamento

A versão atual é **v1.0.0**. Cada release publica:

- `OCSwitch-amd64-installer.exe` — instalador NSIS per-user;
- `OCSwitch-portable.exe` — executável portátil;
- `SHA256SUMS` — hashes dos dois arquivos.

## Licença

**PolyForm Strict License 1.0.0** — você pode **usar** o OCSwitch para fins
não comerciais (uso pessoal, estudo, hobby, pesquisa etc.). Você **não pode**:

- usar para fins comerciais;
- copiar, replicar ou distribuir o app ou os arquivos;
- modificar o app ou criar trabalhos derivados.

É uma licença **proprietária** (não é open source). Uso comercial exige uma
licença separada com o autor. Para indicar o app a alguém, compartilhe o link
desta página — não redistribua o executável.

Texto completo: [LICENSE.md](LICENSE.md).
