# Green Hell Dedicated Server

Servidor dedicado experimental da comunidade para Linux AMD64 e ARM64. Um único [docker-compose.yml](docker-compose.yml) inicia dois serviços na rede do projeto. O **GHMC** roda o servidor Rust, o painel web e o mundo. O **Nginx** recebe as conexões em `27816/TCP` e as encaminha ao GHMC. Só o Nginx publica uma porta na VPS.

[Releases e somas SHA-256](https://github.com/sshturbo/greenhell-dedicated-server-releases/releases) · [Instalação](#instalação-na-vps) · [Atualização](#atualização-e-retorno) · [Multiplayer Connect](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases)

Esta é uma distribuição independente, sem vínculo oficial com a Creepy Jar. A série 0.7.18 usa o [plugin 0.7.18](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases/tag/v0.7.18) e uma cópia licenciada do jogo em cada PC. Na VPS, o painel compilado e o mapa inicial do servidor estão embutidos no executável. O terreno e as cenas permanecem no cliente.

## Instalação na VPS

Use Linux de 64 bits, Docker Engine com BuildKit, Docker Compose 2.23.1 ou superior, um domínio apontado para a VPS e um certificado TLS válido com a respectiva chave em PEM. Reserve a porta **27816/TCP**. Restrinja a entrada no firewall ao seu IP durante a configuração inicial. Para um domínio na Cloudflare, use **Somente DNS**.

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

O servidor usa UID e GID 10001 por padrão. A configuração `stream` do Nginx está dentro do Compose. Ela preserva o HTTPS do painel, o protocolo do jogo e o código de seleção de mundos adicionais. O GHMC encerra a conexão TLS e lê os dois PEM. A emissão e a renovação do certificado ficam a cargo do operador. Após renovar os PEM, atualize as cópias com as mesmas permissões e reinicie `ghmc` com a sala vazia.

### 3. Inicie os dois serviços

```bash
docker compose config -q
docker compose up -d --build
docker compose exec ghmc /ghmc --ops add-admin dono owner
docker compose ps
```

O primeiro comando valida o Compose. O segundo baixa as imagens base, monta a imagem local com o binário pronto e inicia os dois contêineres. O terceiro cria o dono **apenas na primeira instalação** e pede a senha no terminal. Até esse cadastro, o GHMC aguarda e o painel fica indisponível. O acesso inicial ao jogo é aberto. Ajuste a privacidade e as senhas no painel antes de liberar a porta para os jogadores.

Com o diretório de dados novo, o GHMC cria um mundo de **Sobrevivência, dificuldade Normal, dia zero, 08h00** e gera uma sessão exclusiva. O ponto inicial e a referência à build 21698250 vêm no executável. O progresso fica em `data/world` e a base de novos mundos em `data/worlds/base.dat`. Para começar com uma cópia existente, leia [Migração opcional](#migração-opcional) antes da primeira inicialização.

### 4. Verifique o acesso

Substitua `jogo.example.org` pelo domínio do certificado. O painel usa a mesma porta do jogo. Use uma senha forte e individual. Os limites por IP do servidor podem ser compartilhados entre jogadores atrás do Nginx.

| Acesso | Endereço de exemplo |
| --- | --- |
| Painel | `https://jogo.example.org:27816/painel/` |
| Lista pública | `https://jogo.example.org:27816/ghmc/v1/servers` |
| Plugin | Host `jogo.example.org`, porta `27816` |
| Configuração do diretório no plugin | `[Directory]` e `Endpoint = https://jogo.example.org:27816` |

```bash
docker compose exec nginx nginx -t -c /tmp/nginx.conf
docker compose exec ghmc /ghmc --ops health
curl --fail --http1.1 https://jogo.example.org:27816/ghmc/v1/servers
```

Verifique se a resposta contém `online="true"`. Confirme o estado do mundo e teste uma entrada, saída e reconexão com o plugin da versão indicada nas notas. Teste também um mapa por código se usar servidores adicionais. A verificação de saúde pode passar com o mundo deliberadamente parado.

## Onde ficam os arquivos do painel

Os dois binários incorporam o HTML, o JavaScript, o CSS e as imagens do painel. O GHMC serve a página em `/painel/` e os recursos compilados em `/painel/assets/`. O Nginx encaminha a conexão TCP. Você pode instalar o servidor sem criar uma pasta `static` ou copiar arquivos para o Nginx. Ao atualizar o binário, reconstrua a imagem com `docker compose up -d --build` para atualizar o painel junto.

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

1. Com a sala vazia, execute `docker compose exec ghmc /ghmc --ops idle` e depois `docker compose stop`. Guarde uma cópia completa dos executáveis, do Compose e das pastas `data` e `tls` em local privado, fora da VPS.
2. **Se migrar da prévia com Traefik**, retire apenas a antiga publicação de 27816/TCP e a entrada `ghmc` do proxy anterior. Preserve o restante dos sites. O Nginx precisa da porta livre. As pastas de dados e os nomes dos arquivos PEM continuam iguais.
3. Se instalou pelo Git, execute `git pull --ff-only` na pasta do clone. Se instalou pelo pacote, confira o SHA-256 e extraia o novo pacote na pasta do Compose. Mantenha os dados e o TLS.
4. Execute `docker compose up -d --build --force-recreate`. Confira os dois serviços, o diretório e a reconexão pelo plugin. Para reverter, pare os serviços e restaure os arquivos e os dados da mesma versão. Ao retornar para um proxy externo, restaure também a configuração anterior da porta.

## Diagnóstico

- **Porta ocupada** — execute `sudo ss -ltnp 'sport = :27816'` e verifique quem já usa a porta.
- **Falha de imagem** — confirme se o arquivo da arquitetura indicada por `uname -m` está ao lado do Compose e se o BuildKit está ativo.
- **Falha de TLS** — confira o domínio, o certificado completo, a chave e as permissões. O Compose aceita `GHMC_BIND_IP` para vincular a porta a um IPv4 específico. Por padrão, escuta em `0.0.0.0`.
- **Logs** — execute `docker compose logs --tail=100 ghmc nginx`. Se o servidor estiver aguardando o dono, finalize o cadastro da etapa 3.

Ao relatar problemas, informe a arquitetura, a versão e o erro sem dados pessoais. Nunca publique chaves, senhas, certificados privados ou saves.
