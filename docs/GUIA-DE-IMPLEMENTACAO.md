# Guia de implementação

Um caminho prático para sair do zero até o MVP, explicando os conceitos no caminho. Leia junto com [ARQUITETURA.md](ARQUITETURA.md).

## Parte 1: conceitos

### Privacidade × anonimato

- **VPN comum** = um intermediário. Ele sabe **quem você é** e **o que você acessa**. Você só troca em quem confia.
- **Tor** = três intermediários escolhidos ao acaso, com uma camada de criptografia para cada um. O primeiro sabe quem você é, mas não para onde vai. O último sabe para onde vai, mas não quem é. Ninguém tem as duas informações.

### Circuitos e nós

- **Guard (entrada)**: o único que vê seu IP real. O Tor mantém o mesmo guard por meses de propósito, porque trocar sempre aumenta a chance de um dia cair num nó malicioso.
- **Meio**: só repassa.
- **Saída (exit)**: conecta no site. É o IP que o site vê.
- **Circuito**: o caminho guard → meio → saída. Vários *streams* (conexões TCP) passam por um circuito; os circuitos são trocados periodicamente.

### TUN

Placa de rede virtual. O sistema manda pacotes IP para ela e o seu programa lê esses pacotes como bytes. Quando você escreve bytes nela, o sistema acha que chegou um pacote da rede.

### Por que precisa de uma pilha TCP/IP

A TUN entrega **pacotes IP**; o Tor só transporta **conexões TCP** (streams). Alguém precisa fazer o papel do servidor TCP para o navegador: responder o SYN, montar os segmentos na ordem e entregar um fluxo de bytes. Essa é a função da pilha em userspace (`ipstack`/`smoltcp`).

### DNS virtual (fake-IP)

Se o navegador resolver `site.com` pelo DNS normal, o provedor fica sabendo o que você acessa (**vazamento de DNS**). Então o app responde toda consulta com um IP falso (`198.18.x.x`) e anota `IP falso → nome`. Quando chega a conexão TCP para esse IP, o app pede ao Tor `connect("site.com", 443)` e quem resolve o nome é o nó de saída.

## Parte 2: passo a passo

### Passo 1: brincar com o Arti

```bash
cargo new --vcs none tor-hello && cd tor-hello
cargo add arti-client tokio --features tokio/full
cargo add futures
```

```rust
use arti_client::{TorClient, TorClientConfig};
use futures::io::{AsyncReadExt, AsyncWriteExt};

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let tor = TorClient::create_bootstrapped(TorClientConfig::default()).await?;
    let mut s = tor.connect(("check.torproject.org", 80)).await?;
    s.write_all(b"GET /api/ip HTTP/1.1\r\nHost: check.torproject.org\r\nConnection: close\r\n\r\n").await?;
    s.flush().await?;
    let mut resp = String::new();
    s.read_to_string(&mut resp).await?;
    println!("{resp}");   // {"IsTor":true,"IP":"<ip do nó de saída>"}
    Ok(())
}
```

> A API pode mudar entre versões; confira com `cargo doc --open` a versão que instalar.

**Pronto quando:** aparece `"IsTor":true`. Você acabou de usar o Tor de dentro do seu código.

### Passo 2: protótipo do sistema inteiro (sem escrever a pilha)

Use peças prontas para ver o conceito funcionando no Linux (VM ou máquina real):

```bash
cargo install arti        # cliente Tor com proxy SOCKS em 127.0.0.1:9150
cargo install tun2proxy   # TUN -> SOCKS5, com DNS virtual
arti proxy &
sudo tun2proxy-bin --setup --proxy socks5://127.0.0.1:9150 --dns virtual
curl https://check.torproject.org/api/ip
```

Isso é exatamente a arquitetura do Byte Tunnel, só que com as peças separadas. Leia o código do `tun2proxy` para entender como ele trata TUN, pilha e DNS virtual.

**Fim da Fase 0.**

### Passo 3: workspace e serviço

- Crie o workspace com as crates da [arquitetura](ARQUITETURA.md#2-componentes).
- `tunnel-tor`: embrulhe o `TorClient` (bootstrap com progresso, `connect`, nova identidade).
- `tunnel-stack`: TUN + `ipstack` + DNS virtual chamando `tunnel-tor` direto (sem SOCKS).
- Laço principal, por conexão:

```rust
while let Some(conn) = stack.accept().await {
    let tor = tor.clone();
    let dns = dns_table.clone();
    tokio::spawn(async move {
        match conn {
            IpStackStream::Tcp(mut tcp) => {
                let dst = tcp.peer_addr();
                let target = dns.lookup(dst.ip()).unwrap_or(dst.ip().to_string());
                let mut tor_stream = tor.connect((target.as_str(), dst.port())).await?;
                copy_bidirectional(&mut tcp, &mut tor_stream.compat()).await?;
            }
            IpStackStream::Udp(udp) if udp.peer_addr().port() == 53 => dns.answer(udp).await?,
            _ => {} // UDP comum: descarta
        }
        anyhow::Ok(())
    });
}
```

### Passo 4: rotas e o problema do loop

Teste manualmente no Linux antes de codar:

```bash
sudo useradd --system byte-tunnel
sudo ip route add default dev bt0 table 100
sudo ip rule add uidrange $(id -u byte-tunnel)-$(id -u byte-tunnel) lookup main priority 100
sudo ip rule add lookup 100 priority 200
```

Rodando o serviço como `byte-tunnel`, as conexões do Arti saem pela rede normal e todo o resto vai para a TUN. Depois traduza para `rtnetlink` em `tunnel-net`, guardando tudo que mudou para poder desfazer.

### Passo 5: IPC e app

- `tunnel-ipc` com `Connect/Disconnect/Status/NewIdentity`.
- Faça o CLI funcionar via IPC primeiro; o app Tauri é só outro cliente do mesmo IPC.
- Reaproveite a base visual do Byte Vault. Nada de privilégio no app.

### Passo 6: Windows

- `wintun.dll` oficial (wintun.net) ao lado do binário.
- IP e rotas da TUN: `CreateUnicastIpAddressEntry`, `CreateIpForwardEntry2` (crate `windows`).
- Loop: ligue os sockets do Arti à interface física (`IP_UNICAST_IF`). Isso exige um *runtime* customizado ou um *hook* de criação de socket no Arti; estude `tor-rtcompat`.
- Serviço com `windows-service`. Para testar, rode num terminal como administrador.

### Passo 7: kill switch

Regra de ouro: **se o processo morrer, a internet fica bloqueada ou volta ao normal de forma previsível, nunca "meio configurada"**.

- Linux: nftables com `meta skuid "byte-tunnel" accept`, `oifname "bt0" accept`, `oifname "lo" accept`, resto `drop`.
- Windows: WFP com regra de bloqueio geral + exceções para a TUN e o App ID do serviço.

### Passo 8: testar vazamentos

Checklist antes de qualquer release:

- [ ] `check.torproject.org` diz que você está usando Tor
- [ ] ipleak.net e browserleaks.com/ip não mostram seu IP real (IPv4 nem IPv6)
- [ ] dnsleaktest.com (teste estendido) não mostra o DNS do seu provedor
- [ ] browserleaks.com/webrtc não mostra o IP real
- [ ] `tcpdump` na interface física mostra **só** tráfego para nós do Tor
- [ ] Matar o serviço com kill switch ligado: internet bloqueada
- [ ] Desconectar normalmente: rotas, DNS e firewall voltam ao original
- [ ] Trocar de Wi-Fi, suspender e reiniciar o PC: nada vaza

## Parte 3: cuidados de produto

- **Nunca prometa anonimato total.** Use "anonimato forte de rede" e explique os limites na primeira execução.
- **Recomende o Tor Browser** para navegar; o Byte Tunnel cobre o resto do sistema.
- **Nada de servidor próprio**: o app é só cliente. Não rode nós de saída do Tor com a sua identidade.
- **Marca**: dá para dizer que o app "usa a rede Tor", mas não use o nome/logo do Tor como se fosse do Tor Project. Leia a política de marca deles.
- **Bridges** são importantes para usuários em países com censura; planeje para a fase 2.

## Parte 4: referências

- Tor: como funciona: https://support.torproject.org/about/
- Arti: https://gitlab.torproject.org/tpo/core/arti
- Documentação `arti-client`: https://docs.rs/arti-client
- tun2proxy: https://github.com/tun2proxy/tun2proxy
- ipstack: https://github.com/narrowlink/ipstack
- Orbot (Tor como VPN no Android, referência de produto): https://github.com/guardianproject/orbot
- Mullvad VPN app (kill switch maduro em Rust): https://github.com/mullvad/mullvadvpn-app
- wireguard-windows (WFP e rotas no Windows): https://git.zx2c4.com/wireguard-windows
- Tauri v2: https://v2.tauri.app
