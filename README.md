# Green Hell Dedicated Server

Servidor dedicado experimental da comunidade, em Rust, para Linux AMD64 e ARM64. A VPS executa o mundo, a ponte TLS e o painel web. Os jogadores usam o jogo licenciado no PC e o [Multiplayer Connect](https://github.com/sshturbo/greenhell-multiplayer-connect-releases/releases). Projeto independente, sem vínculo oficial com a Creepy Jar.

[Baixar uma versão](https://github.com/sshturbo/greenhell-dedicated-server-releases/releases) · [Instalar na VPS](#instalação-na-vps) · [Atualizar](#atualização-e-retorno)

## Qual pacote baixar

Use `uname -m` na VPS e escolha o arquivo da sua arquitetura na página da versão. Confira o SHA-256 publicado nas notas. As prévias são identificadas como *pre-release*.

| Resultado | Pacote |
| --- | --- |
| `x86_64` (Intel ou AMD) | `ghmc-linux-amd64.tar.gz` |
| `aarch64` (ARM de 64 bits) | `ghmc-linux-arm64.tar.gz` |

Cada pacote contém **ghmc** e **docker-compose.yml**. O executável inclui o painel. Os links automáticos *Source code* do GitHub contêm esta documentação. Use o pacote Linux para instalar.

## Instalação na VPS

Você precisa de Docker Engine com Compose v2, Traefik com o provedor Docker ativo, um domínio, certificado TLS válido e um mundo compatível para jogar. Reserve uma pasta exclusiva para o servidor. Faça um ensaio com cópia do mundo antes de migrar uma instalação existente.

### 1. Configurar a entrada do Traefik

Aponte o DNS do domínio para a VPS. No proxy padrão da Cloudflare, use **Somente DNS** para este nome. Libere **27816/TCP** no firewall. No serviço Traefik existente, acrescente a opção e a porta abaixo, preservando as demais entradas. Se configurar o Traefik por arquivo, adicione `entryPoints.ghmc.address` com o valor `:27816/tcp` nesse arquivo.

```yaml
# Trecho do serviço traefik existente
command:
  - "--entrypoints.ghmc.address=:27816/tcp"
ports:
  - "27816:27816/tcp"
```

Recrie o Traefik após alterar sua configuração estática. Reserve a entrada `ghmc` para estes dois roteadores TCP. Restrinja os roteadores HTTPS dos demais sites às entradas web correspondentes. O Compose do jogo usa a rede externa `traefik`. Verifique o nome com `docker network ls`. Se o seu Traefik usar outra rede, execute, por exemplo, `export TRAEFIK_NETWORK=proxy` antes de usar o Compose. Mantenha o mesmo valor nas execuções seguintes.

O Traefik encaminha TLS diretamente ao Rust. Mapas adicionais enviam um seletor antes do TLS, por isso há dois roteadores no mesmo endereço. Mantenha ambos e deixe o PROXY protocol desligado. O login do painel é acessível a quem alcança a porta do jogo. Use senhas individuais fortes. O limite por IP pode ser compartilhado entre clientes atrás do proxy.

### 2. Preparar o pacote e o certificado

Em uma pasta nova e privada, baixe um dos arquivos. O exemplo usa AMD64 e um certificado já emitido para o servidor. Ajuste os caminhos da origem do certificado e da chave.

```bash
sha256sum ghmc-linux-amd64.tar.gz
tar -xzf ghmc-linux-amd64.tar.gz
chmod 755 ghmc
sudo install -d -m 700 -o 10001 -g 10001 data data/tls tls
sudo install -m 600 -o 10001 -g 10001 /caminho/fullchain.pem tls/fullchain.pem
sudo install -m 600 -o 10001 -g 10001 /caminho/privkey.pem tls/key.pem
```

O UID e GID padrão são 10001. O binário lê apenas o par PEM desse domínio. Mantenha o arquivo ACME do Traefik fora do contêiner. Na renovação, substitua os dois PEM com as mesmas permissões e reinicie o serviço com a sala vazia.

### 3. Usar um mundo

Para o primeiro servidor aberto, copie uma revisão íntegra de um mundo GHMC compatível, parado e sem perfis privados. Um arquivo `.sav` sozinho não é um mundo GHMC. O jogo e a Steam não são necessários na VPS.

```bash
sudo install -d -m 700 -o 10001 -g 10001 data/world
for arquivo in simulation.dat inventory.dat backpack.dat commit.manifest; do
  sudo install -m 600 -o 10001 -g 10001 "/copia/world/$arquivo" data/world/ || exit 1
done
```

Para gerar a primeira cópia em uma máquina Linux com o jogo licenciado e um save cooperativo compatível, use o executável da arquitetura **dessa máquina** em uma pasta privada, com bibliotecas compatíveis com Ubuntu 24.04. O importador lê uma parte do save.

```bash
umask 077
mkdir -m 700 world
./ghmc --import-sim "$PWD/world" "/caminho/Green Hell" "/caminho/MPSlot1.sav" open
```

Para migrar um servidor existente, preserve a árvore inteira de dados, incluindo contas, vínculos, configurações e outros mundos. Pare a instalação anterior antes da cópia. Nunca use dois processos sobre os mesmos dados. Na cópia, ajuste o proprietário ao UID do serviço, com diretórios 0700 e arquivos 0600. Guarde o original e o TLS à parte. Se iniciar o painel sem mapa, o mundo ficará parado. Copie os dados com o serviço parado, reinicie e selecione o mundo no painel.

### 4. Iniciar

```bash
docker compose config -q
docker compose up -d
docker compose exec ghmc /ghmc --ops add-admin dono owner
docker compose ps
docker compose logs --tail=50 ghmc
```

A imagem base Ubuntu 24.04 é baixada pelo Docker na primeira execução. A criação do primeiro dono é feita uma única vez. A senha é solicitada no terminal. O serviço aguarda uma conta de dono antes de abrir a ponte. A primeira instalação usa acesso aberto. Restrinja o firewall até configurar o acesso desejado no painel e validar o mundo.

| Acesso | Endereço de exemplo |
| --- | --- |
| Painel | `https://jogo.example.org:27816/painel/` |
| Lista pública | `https://jogo.example.org:27816/ghmc/v1/servers` |
| Plugin | Host `jogo.example.org`, porta `27816` |
| Configuração do diretório no plugin | `[Directory]` e `Endpoint = https://jogo.example.org:27816` |

```bash
docker compose exec ghmc /ghmc --ops health
curl --fail --http1.1 https://jogo.example.org:27816/ghmc/v1/servers
```

Confirme o estado do mundo e teste uma entrada, saída e reconexão com o plugin da versão indicada nas notas. Teste também um mapa por código se usar servidores adicionais. A verificação de saúde pode passar com o mundo deliberadamente parado.

## Atualização e retorno

1. Com a sala vazia, execute `docker compose exec ghmc /ghmc --ops idle` e `docker compose stop`. Aguarde a parada completa.
2. Guarde a versão anterior de `ghmc`, do Compose, de toda a pasta `data` e do TLS em local privado fora da VPS. Os backups automáticos dos mundos não substituem essa cópia completa.
3. Confira a soma SHA-256 do novo pacote, extraia os dois arquivos e execute `docker compose up -d --force-recreate`. Atualize o plugin nos clientes quando necessário.
4. Verifique painel, diretório e reconexão. Em caso de incompatibilidade, pare o serviço e restaure em outra pasta a versão anterior com a cópia completa correspondente. Evite misturar revisões de arquivos persistentes.

## Diagnóstico

- **Aguardando o dono** — consulte `docker compose logs ghmc` e crie a primeira conta no terminal.
- **Falha de rede** — confira se o Traefik e o GHMC usam a mesma rede Docker externa e se a porta 27816/TCP é publicada apenas pelo Traefik.
- **Falha TLS** — confira o domínio, a cadeia completa, a chave, o proprietário e as permissões. Um certificado configurado apenas para o HTTPS do Traefik na 443 não chega à ponte.
- **Logs** — use `docker compose logs -f ghmc`. A leitura do journal do systemd pelo painel não se aplica ao contêiner.

Ao relatar problemas, informe arquitetura, versão, tipo de mundo e o erro sem dados pessoais. Nunca publique chaves, senhas, certificados privados ou saves.
