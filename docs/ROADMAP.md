# Roadmap

Cada fase só começa quando a anterior cumpre o **critério de pronto**.

## Fase 0: aprender e provar o conceito (Linux)

- [ ] Programa com `arti-client` que acessa `check.torproject.org` pelo Tor
- [ ] Protótipo do sistema inteiro com `arti proxy` + `tun2proxy`
- [ ] Ler o código do `tun2proxy` (TUN, pilha, DNS virtual)

**Pronto quando:** com o protótipo ligado, `curl https://check.torproject.org/api/ip` mostra `"IsTor":true` sem configurar proxy no `curl`.

## Fase 1: MVP desktop (Windows + Linux)

- [ ] `tunnel-tor`: Arti embutido, bootstrap com progresso, nova identidade
- [ ] `tunnel-stack`: TUN + pilha TCP/IP + DNS virtual chamando o Arti direto
- [ ] Isenção do processo do serviço (sem loop) e roteamento de todo o resto para a TUN
- [ ] Bloqueio de UDP e IPv6, kill switch (WFP no Windows, nftables no Linux)
- [ ] `restore()` confiável após crash ou desligamento forçado
- [ ] Serviço privilegiado (Windows Service / systemd) + IPC
- [ ] App Tauri: conectar, progresso, IP/país de saída, nova identidade, bandeja, aviso de limites
- [ ] Instalador Windows (com `wintun.dll`) e `.deb`/AppImage para Linux
- [ ] CI: `cargo fmt`, `clippy`, testes; release assinada

**Pronto quando:** todo o checklist de vazamentos do [guia](GUIA-DE-IMPLEMENTACAO.md#passo-8-testar-vazamentos) passa nos dois sistemas.

## Fase 2: anonimato mais forte e anticensura

- [ ] Isolamento de circuitos por app (cada programa com seus circuitos)
- [ ] Bridges: obfs4 e Snowflake
- [ ] Acesso a `.onion` pelo navegador comum (via DNS virtual)
- [ ] Reconexão automática (troca de Wi-Fi, suspensão)
- [ ] Atualizações automáticas assinadas, baixadas pelo Tor

## Fase 3: controle

- [ ] Escolher país de saída (com aviso de que isso reduz o anonimato)
- [ ] Lista de apps que **não** passam pelo Tor (split tunneling), com aviso
- [ ] Liberar LAN (impressora, Chromecast) opcionalmente

## Fase 4: outras plataformas

- [ ] Android (`VpnService` + núcleo Rust via JNI / Tauri mobile)
- [ ] macOS (Network Extension; exige conta Apple Developer)

## Ideia futura: modo Privacidade

Um segundo modo, rápido, usando WireGuard com servidor próprio ou VPN comercial, para quem quer velocidade em vez de anonimato. Só depois do modo Anônimo estar sólido.
