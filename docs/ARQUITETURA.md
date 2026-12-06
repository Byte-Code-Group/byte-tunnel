# Arquitetura do Byte Tunnel

Este documento descreve **como o Byte Tunnel é montado**: componentes, crates Rust, o caminho de uma conexão e as particularidades de cada sistema operacional.

## 1. Decisões principais

| Decisão | Escolha | Por quê |
| --- | --- | --- |
| Rede de anonimato | **Tor** | Roteamento em cebola com 3 saltos; nenhum nó sabe ao mesmo tempo origem e destino. Rede madura, estudada há 20 anos. **Não vamos inventar protocolo de anonimato.** |
| Cliente Tor | **Arti** (`arti-client`) | Implementação oficial do Tor em Rust, feita pelo Tor Project, pensada para ser embutida em outros apps. Licença MIT/Apache-2.0. |
| Captura do tráfego | **Interface TUN** | Pega o tráfego de todos os apps, não só dos que aceitam proxy. |
| TCP/IP | **Pilha em userspace** (`ipstack` ou `smoltcp`) | O Tor transporta *streams* TCP, não pacotes IP. Precisamos remontar os pacotes da TUN em conexões. |
| DNS | **DNS virtual (fake-IP)** | Os nomes são resolvidos pelo nó de saída do Tor, nunca pelo provedor. Também permite acessar `.onion`. |
| Interface gráfica | **Tauri v2** | Mesmo stack do Byte Vault e Byte Cleaner. |
| Privilégios | **UI sem privilégios + serviço privilegiado** | Criar TUN, rotas e regras de firewall exige admin/root. |

## 2. Componentes

```
byte-tunnel/                    (workspace Cargo)
├── crates/
│   ├── tunnel-tor/             # lib: Arti, bootstrap, circuitos, isolamento, nova identidade
│   ├── tunnel-stack/           # lib: TUN + pilha TCP/IP + DNS virtual -> streams Tor
│   ├── tunnel-net/             # lib: rotas, DNS do sistema, firewall/kill switch por SO
│   ├── tunnel-ipc/             # lib: protocolo de mensagens UI <-> serviço
│   ├── byte-tunnel-service/    # bin: serviço/daemon privilegiado
│   └── byte-tunnel-cli/        # bin: CLI para testes (connect/disconnect/status)
├── src-tauri/                  # app desktop (Tauri v2)
└── ui/                         # front-end do app
```

### 2.1 `tunnel-tor`

Encapsula o Arti:

```rust
let config = TorClientConfig::default();
let tor = TorClient::create_bootstrapped(config).await?;   // baixa o consenso e monta circuitos

// abrir um stream: o nó de saída resolve o nome e conecta
let stream = tor.connect(("example.com", 443)).await?;      // AsyncRead + AsyncWrite
```

Responsabilidades:

- **Bootstrap** com progresso (para a barra "Conectando à rede Tor… 45%").
- **Diretório de estado** (`state_dir`/`cache_dir`) em pasta do app, com permissões restritas. Guardar o estado mantém os mesmos *guards* (nós de entrada) entre sessões, o que é **mais seguro** que sortear um novo a cada vez.
- **Isolamento**: `StreamPrefs` + `IsolationToken` para que apps ou destinos diferentes não compartilhem o mesmo circuito.
- **Nova identidade**: trocar o token de isolamento (e/ou criar um `TorClient` isolado), forçando circuitos novos.
- **Bridges** (fase 2): configurar obfs4/Snowflake via *pluggable transports* para redes que bloqueiam o Tor.

### 2.2 `tunnel-stack`

O coração técnico: transforma **pacotes IP** em **streams Tor**.

```mermaid
flowchart LR
    TUN["TUN<br/>(pacotes IP)"] --> STACK["Pilha TCP/IP<br/>ipstack / smoltcp"]
    STACK -- "TCP 198.18.0.5:443" --> MAP["Tabela DNS virtual<br/>198.18.0.5 → example.com"]
    MAP --> TOR["tor.connect(example.com, 443)"]
    STACK -- "UDP :53" --> DNS["Servidor DNS virtual"]
    STACK -- "outro UDP" --> DROP["Descartar"]
```

1. **TCP**: a pilha aceita a conexão localmente (faz o *handshake* TCP com o app). Pegamos o IP/porta de destino, traduzimos o IP falso para o nome original e abrimos `tor.connect((nome, porta))`. Depois é só copiar bytes nos dois sentidos (`tokio::io::copy_bidirectional`).
2. **DNS** (UDP 53 para o endereço DNS do túnel): respondemos na hora com um **IP falso** da faixa reservada `198.18.0.0/15` e guardamos `IP falso → nome`. Nenhuma consulta sai do computador. Nomes `.onion` funcionam do mesmo jeito.
3. **Outro UDP**: descartado (o Tor não transporta UDP). Navegadores que tentam QUIC/HTTP3 caem automaticamente para TCP.
4. **IP sem nome** (app conectando direto num IP): `tor.connect((ip, porta))`.
5. **IPv6**: tratado igual pela pilha, ou bloqueado no MVP.

> Atalho para o protótipo: a crate `tun2proxy` já faz TUN → SOCKS5 com DNS virtual. Rodando o Arti como proxy SOCKS local (`arti proxy`), dá para ter a primeira versão funcionando sem escrever a pilha. Na versão final, o Arti fica embutido e chamamos `tor.connect` direto, sem SOCKS no meio.

### 2.3 `tunnel-net`

Tudo que mexe na rede do sistema. Uma trait com implementação por SO:

```rust
pub trait NetConfig {
    fn set_address(&self, iface: &str, addr: IpNet) -> Result<()>;
    fn route_all_to(&self, iface: &str) -> Result<()>;
    fn set_dns(&self, iface: &str, server: IpAddr) -> Result<()>;
    fn enable_kill_switch(&self, iface: &str) -> Result<()>;
    fn restore(&self) -> Result<()>; // desfaz tudo, inclusive após crash
}
```

**O problema do loop:** se toda a internet vai para a TUN, as conexões que o **próprio Arti** abre com os nós do Tor também iriam para a TUN, entrando em loop. Diferente de uma VPN, não dá para fazer uma rota de exceção para "o IP do servidor", porque os nós do Tor são milhares e mudam. A solução é **isentar o processo do serviço**:

- **Linux**: o serviço roda com um usuário próprio (`byte-tunnel`) e o *policy routing* manda o tráfego desse usuário pela rota normal (`ip rule add uidrange … lookup main`), ou os sockets do Arti recebem `SO_MARK` e uma regra por *fwmark*.
- **Windows**: os sockets do Arti são ligados (*bind*) à interface física real (`IP_UNICAST_IF`), e o WFP libera o executável do serviço pelo **App ID**.

### 2.4 `tunnel-ipc`

Mensagens em JSON por **named pipe** (Windows) ou **Unix socket** (Linux), com a crate `interprocess`.

```rust
enum Request  { Connect, Disconnect, Status, NewIdentity, SetKillSwitch(bool) }
enum Response { Ok, Status(TunnelStatus), Error(String) }

struct TunnelStatus {
    state: State,              // Disconnected | Bootstrapping(u8) | Connected | Error
    exit_ip: Option<IpAddr>,
    exit_country: Option<String>,
    rx_bytes: u64, tx_bytes: u64,
}
```

O pipe/socket só aceita o usuário logado, para que outro programa não consiga mandar o serviço desligar o kill switch.

### 2.5 `byte-tunnel-service`

- Windows: **Windows Service** (`windows-service`), instalado pelo instalador.
- Linux: **systemd unit** com usuário próprio e `CAP_NET_ADMIN`.
- Ao iniciar, se encontrar estado de uma sessão que crashou, chama `restore()` antes de tudo.

### 2.6 App Tauri

- Botão conectar com progresso do bootstrap, IP e país de saída, tráfego.
- Botão **Nova identidade**.
- Bandeja do sistema.
- Aviso na primeira execução explicando os limites (login, cookies, UDP, Tor Browser).

## 3. Caminho de uma conexão

```mermaid
sequenceDiagram
    participant B as Navegador
    participant S as tunnel-stack
    participant T as Arti
    participant G as Guard
    participant M as Meio
    participant E as Saída
    participant W as site.com

    B->>S: DNS: site.com?
    S-->>B: 198.18.0.5 (IP falso)
    B->>S: TCP 198.18.0.5:443
    S->>T: connect("site.com", 443)
    T->>G: célula com 3 camadas
    G->>M: 2 camadas
    M->>E: 1 camada
    E->>W: TCP para site.com (IP do nó de saída)
    W-->>E: resposta
    E-->>B: volta pelo mesmo circuito
```

## 4. Kill switch e vazamentos

| Vazamento | Proteção |
| --- | --- |
| Túnel cai e tráfego sai pela rede normal | Firewall só permite: tráfego pela TUN + tráfego do processo do serviço (Arti) + loopback + DHCP |
| DNS para o provedor | DNS da TUN apontando para o DNS virtual; porta 53 bloqueada fora da TUN |
| UDP (QUIC, WebRTC, jogos) | Descartado na pilha e bloqueado no firewall |
| IPv6 | Bloqueado fora do túnel |
| App falando direto com o IP do provedor/roteador | LAN bloqueada por padrão (opção para liberar impressora etc.) |

**Por SO:**

- **Windows**: **WFP (Windows Filtering Platform)** via crate `windows` (APIs `Fwpm*`). *Sublayer* própria com peso alto; regra "bloquear tudo" + exceções para a TUN e para o App ID do serviço. Referências: wireguard-windows (`tunnel/firewall`) e Mullvad (`talpid-core`).
- **Linux**: tabela própria no **nftables** (`table inet byte_tunnel`): `oifname "bt0" accept`, `meta skuid "byte-tunnel" accept`, `oifname "lo" accept`, o resto `drop`. DNS via `systemd-resolved` (D-Bus `SetLinkDNS`, `SetLinkDomains ~.`).

## 5. Crates previstas

| Crate | Uso |
| --- | --- |
| `arti-client`, `tor-rtcompat` | Cliente Tor embutido |
| `tun-rs` ou `tun` | Interface TUN (Linux; no Windows usa wintun) |
| `wintun` | Driver TUN no Windows (`wintun.dll` assinado, redistribuível) |
| `ipstack` ou `smoltcp` | Pilha TCP/IP em userspace |
| `tun2proxy` | Atalho para o protótipo (TUN → SOCKS5 com DNS virtual) |
| `hickory-proto` | Ler e montar pacotes DNS do servidor virtual |
| `tokio` | Async I/O |
| `ipnet` | Tipos de rede |
| `serde`, `serde_json` | IPC e configuração |
| `interprocess` | Named pipe / Unix socket |
| `windows-service`, `windows` | Serviço e WFP no Windows |
| `rtnetlink`, `nftables` | Rotas e firewall no Linux |
| `tracing` | Logs locais (sem destinos) |
| `tauri` v2 | App desktop |

## 6. Privacidade do próprio app

- Nenhuma telemetria, nenhuma conta.
- O IP de saída é consultado **pelo próprio Tor** (ex.: `check.torproject.org`), nunca por fora do túnel.
- Logs locais registram só eventos (bootstrap, conectado, erro), nunca destinos ou nomes resolvidos.
- A tabela do DNS virtual fica só na memória e é apagada ao desconectar.
- Atualizações assinadas (updater do Tauri com chave de assinatura), baixadas **pelo Tor** quando conectado.
