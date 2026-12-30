# Green Hell Dedicated Server

O [docker-compose.yml](docker-compose.yml) inicia **somente o servidor GHMC**. O executável Rust já contém o painel web e a base inicial de Sobrevivência. O servidor fica disponível na própria VPS em **`127.0.0.1:27817`**. Depois de iniciá-lo, [configure o proxy externo](#proxy-externo) para permitir acesso pela internet.

[Releases e somas SHA-256](https://github.com/sshturbo/greenhell-dedicated-server-releases/releases) · [Instalação](#instalação-na-vps) · [Proxy externo](#proxy-externo) · [Atualização](#atualização-e-retorno)

Projeto experimental da comunidade, sem vínculo oficial com a Creepy Jar. A série 0.7.19 usa o [Multiplayer Connect 0.7.19](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.7.19-installer.2) e uma cópia licenciada do jogo em cada PC. As cenas e o terreno ficam no cliente.

## Instalação na VPS

Use Linux AMD64 ou ARM64, Docker Engine com BuildKit e Docker Compose 2.23.1 ou superior. Os exemplos consideram o proxy instalado no sistema da mesma VPS e o domínio `jogo.example.org`. Substitua esse nome pelo domínio do seu certificado. Aponte o DNS para a VPS. Se usar Cloudflare, mantenha o nome do jogo em **Somente DNS**.

### 1. Obtenha a distribuição

O clone já traz o Compose e os dois executáveis prontos. O Docker identifica a arquitetura e copia apenas o executável correspondente para a imagem local. A VPS dispensa Rust, Node.js, Steam, instalação do jogo e autenticação no repositório de desenvolvimento.

```bash
git clone --depth 1 https://github.com/sshturbo/greenhell-dedicated-server-releases.git ghmc-vps
cd ghmc-vps
docker compose version
```

Se preferir baixar apenas uma arquitetura, execute `uname -m` e escolha um pacote em **Releases**. Compare `sha256sum NOME_DO_PACOTE` com a soma da versão e use `tar -xzf NOME_DO_PACOTE` em uma pasta exclusiva. Cada pacote traz o executável indicado e o mesmo `docker-compose.yml`. Mantenha os nomes originais.

| VPS | Executável na raiz | Pacote de release |
| --- | --- | --- |
| `x86_64` (Intel ou AMD) | [ghmc-linux-amd64](ghmc-linux-amd64) | `ghmc-linux-amd64.tar.gz` |
| `aarch64` (ARM64) | [ghmc-linux-arm64](ghmc-linux-arm64) | `ghmc-linux-arm64.tar.gz` |

### 2. Prepare os dados e o certificado

Na pasta do Compose, ajuste os dois caminhos de origem. Mantenha a chave, os certificados e o progresso fora do Git.

```bash
sudo install -d -m 700 -o 10001 -g 10001 data data/tls tls
sudo install -m 600 -o 10001 -g 10001 /caminho/fullchain.pem tls/fullchain.pem
sudo install -m 600 -o 10001 -g 10001 /caminho/privkey.pem tls/key.pem
```

O GHMC aceita conexões TLS, inclusive na porta local. Use um certificado válido para o domínio do jogo. Mesmo que o painel de hospedagem gerencie a emissão, o GHMC precisa de uma cópia do certificado e da chave. O processo usa UID e GID 10001 por padrão. A cada renovação, atualize as cópias com as mesmas permissões e reinicie `ghmc` com a sala vazia.

### 3. Inicie o servidor

Para migrar um mundo, leia [Migração opcional](#migração-opcional) antes da primeira inicialização.

```bash
docker compose config -q
docker compose up -d --build
docker compose ps
docker compose port ghmc 27816
```

### Primeiro acesso

Em uma instalação nova, o GHMC cria uma conta temporária. Consulte o usuário e a senha no terminal da VPS com `sudo cat data/primeiro-acesso.txt`. Abra o painel após configurar o proxy e troque as duas credenciais. O arquivo temporário é removido após a troca. Guarde os dados de acesso em local seguro. Se a instalação já tiver um administrador, entre com a conta existente.

A última linha deve mostrar `127.0.0.1:27817`. Caso a porta local já esteja em uso, defina `GHMC_LOCAL_PORT=27818` em `.env` antes de iniciar e ajuste os destinos dos proxies. A porta pública do jogo continua sendo 27816/TCP.

Uma instalação nova cria uma sessão de **Sobrevivência, dificuldade Normal, dia zero, 08h00**. O executável inclui a referência à build 21698250 e o ponto inicial. O progresso fica em `data/world` e a base para novos mundos em `data/worlds/base.dat`. O acesso inicial ao jogo é aberto. Restrinja a entrada no firewall ao seu IP durante a configuração.

Confira a resposta local antes de configurar o proxy. O comando abaixo usa o domínio correto para validar o certificado sem sair da VPS.

```bash
docker compose exec ghmc /ghmc --ops health
curl --fail --http1.1 --resolve jogo.example.org:27817:127.0.0.1 \
  https://jogo.example.org:27817/ghmc/v1/servers
```

## Proxy externo

Depois que o servidor estiver rodando, crie o proxy separadamente. O aaPanel é uma opção. O jogo e o painel chegam ao mesmo servidor, mas usam protocolos diferentes.

| Uso | Entrada pública | Destino na VPS | Tipo |
| --- | --- | --- | --- |
| Jogo e mundos adicionais | `jogo.example.org:27816` | `127.0.0.1:27817` | TCP transparente |
| Painel e API no domínio sem porta | `https://jogo.example.org` (443) | `https://127.0.0.1:27817` | Proxy reverso HTTPS |

**O jogo requer o encaminhamento TCP.** Essa entrada também atende o painel em `https://jogo.example.org:27816/painel/`. A segunda entrada é opcional e permite abrir o painel sem digitar a porta. Um proxy web sozinho não transporta o protocolo do jogo.

### Jogo no aaPanel

1. Em **Security → Port forwarding**, quando disponível, escolha `TCP`, porta de origem `27816`, IP de destino `127.0.0.1` e porta de destino `27817`. Use o IP sem `https://`. Se sua instalação não encaminhar para o endereço local, use um proxy TCP separado na VPS com esses mesmos endereços.
2. Preserve a conexão inteira. Não termine TLS na entrada TCP e deixe o PROXY protocol desativado. Mundos adicionais podem enviar o seletor `GHVS1` antes da negociação TLS.
3. Libere **27816/TCP** na VPS e no firewall do provedor para os jogadores autorizados. Deixe **27817** local. No plugin, informe o domínio do jogo e a porta `27816`.

### Painel no aaPanel

1. Em **Website → Proxy Project → Add proxy**, crie um projeto padrão para `jogo.example.org`.
2. Selecione **URL address**, use o destino **`https://127.0.0.1:27817`** e encaminhe a raiz `/` preservando os caminhos. O painel usa `/painel/`, `/api/` e `/ghmc/v1/servers`. Encaminhar somente `/painel/` impede o login.
3. Em **Send Host**, mantenha `$http_host` para que o diretório anuncie o domínio externo. Desative o cache. Ative o SSL do site em 443. Para validar o certificado do destino, configure o nome TLS/SNI do backend como `jogo.example.org` e a cadeia de confiança apropriada.
4. Acesse **`https://jogo.example.org/painel/`**. Ajuste a privacidade da sala antes de liberar o acesso ao público. Use uma senha forte. Restrições aplicadas apenas na 443 não abrangem o painel acessível pela porta do jogo.

O endereço `127.0.0.1` acima pressupõe que o proxy roda no próprio host. Dentro de outro contêiner, ele aponta para aquele contêiner. Nesse caso, conecte o proxy à rede Docker do projeto e use `ghmc:27816` como destino TCP ou `https://ghmc:27816` como destino HTTPS. Preserve o nome TLS público.

Referências do aaPanel para [proxy web](https://www.aapanel.com/docs/Function/proxy.html) e [encaminhamento de portas](https://www.aapanel.com/docs/Function/Security.html).

### Teste externo

Em outra rede, confira primeiro a porta do jogo. Se também configurou o site na 443, teste o segundo endereço.

```bash
curl --fail --http1.1 https://jogo.example.org:27816/ghmc/v1/servers
curl --fail --http1.1 https://jogo.example.org/api/session
```

Com o servidor público e ativo, a primeira resposta deve indicar o domínio externo, `port="27816"` e `online="true"`. A segunda indica `authenticated: false` antes do login. Teste uma entrada e reconexão pelo plugin. Para o diretório do plugin, use `Endpoint = https://jogo.example.org:27816` em `[Directory]`.

## Onde ficam os arquivos do painel

Os dois binários incorporam o HTML, o JavaScript, o CSS e as imagens. O GHMC serve o painel em `/painel/` e os recursos em `/painel/assets/`. Não é necessário criar uma pasta `static` no proxy. Quando atualizar o executável, reconstrua a imagem com `docker compose up -d --build`.

## Migração opcional

Para começar com um mundo personalizado no lugar da base embutida, copie antes do primeiro início uma revisão íntegra de um mundo GHMC compatível, parado e sem perfis privados. Um arquivo `.sav` sozinho não é um mundo GHMC.

```bash
sudo install -d -m 700 -o 10001 -g 10001 data/world
for arquivo in simulation.dat inventory.dat backpack.dat commit.manifest; do
  sudo install -m 600 -o 10001 -g 10001 "/copia/world/$arquivo" data/world/ || exit 1
done
```

Para gerar uma cópia personalizada em uma máquina Linux com o jogo licenciado e um save cooperativo compatível, use o executável da arquitetura **dessa máquina** em uma pasta privada, com bibliotecas compatíveis com Ubuntu 24.04. O exemplo é para AMD64. Em ARM64, use `./ghmc-linux-arm64`. O importador lê uma parte do save.

```bash
umask 077
mkdir -m 700 world
./ghmc-linux-amd64 --import-sim "$PWD/world" "/caminho/Green Hell" "/caminho/MPSlot1.sav" open
```

Para migrar um servidor existente, preserve a árvore inteira de dados, incluindo contas, vínculos, configurações e outros mundos. Pare a instalação anterior antes da cópia. Nunca use dois processos sobre os mesmos dados. Na cópia, ajuste o proprietário ao UID do serviço, com diretórios 0700 e arquivos 0600. Guarde o original e o TLS à parte. Se removeu todos os mundos pelo painel, crie ou selecione outro por lá. O servidor respeita essa escolha.

## Atualização e retorno

1. Com a sala vazia, execute `docker compose exec ghmc /ghmc --ops idle`. Pare o serviço com `docker compose stop` e guarde uma cópia completa dos executáveis, do Compose e das pastas `data` e `tls` em local privado.
2. Para migrar da versão com proxy incluído, execute `docker compose down` **com o Compose antigo**, antes de trocar os arquivos. Assim o contêiner do proxy anterior sai junto e libera a porta. Preserve `data` e `tls`. Se já mudou os arquivos, identifique e remova somente o contêiner de proxy antigo deste projeto.
3. Para atualizar um clone, execute `git pull --ff-only`. Para atualizar pelo pacote, valide o SHA-256 e extraia os dois arquivos na pasta do Compose. Inicie com `docker compose up -d --build --force-recreate`. Não recrie o dono.
4. Verifique o destino local com `docker compose port ghmc 27816`, ajuste o [proxy externo](#proxy-externo) e teste o acesso de outra rede. Em caso de reversão, pare os serviços e restaure os arquivos, os dados e as regras de encaminhamento da mesma versão.

## Diagnóstico

- **Painel indisponível** — consulte `docker compose logs --tail=100 ghmc` e confirme o cadastro do dono. Teste o destino local por HTTPS.
- **A página abre e o login falha** — confira se a raiz do site está encaminhada, inclusive `/api/`, com HTTPS e sem cache.
- **Painel acessível e jogo indisponível** — verifique o encaminhamento TCP, o domínio, o firewall, o certificado do GHMC e a porta 27816 anunciada pelo diretório.
- **Falha na imagem** — confirme se o executável correspondente a `uname -m` está ao lado do Compose e se o BuildKit está ativo.

Ao relatar problemas, informe a arquitetura, a versão e o erro sem dados pessoais. Nunca publique senhas, chaves ou saves.
