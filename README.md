
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0f0c,50:141a17,100:3fd68c&height=200&section=header&text=Byte%20Tunnel&fontSize=60&fontColor=e6efe9&fontAlignY=36&desc=VPN%20an%C3%B4nima%20sobre%20a%20rede%20Tor%2C%20em%20Rust&descSize=18&descAlignY=56&descColor=3fd68c&animation=fadeIn" width="100%" alt="Byte Tunnel" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=2600&pause=900&color=3FD68C&center=true&vCenter=true&width=620&lines=Todo+o+sistema+pela+rede+Tor;Sem+servidor.+Sem+conta.;Arti+%C2%B7+Rust+%C2%B7+Tauri+v2;Sem+logs.+Sem+telemetria." alt="Todo o sistema pela rede Tor · Sem servidor, sem conta · Arti, Rust e Tauri v2 · Sem logs" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-em%20planejamento-f0b429?style=for-the-badge&labelColor=0a0f0c" alt="Status: em planejamento" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/licen%C3%A7a-MIT-3fd68c?style=for-the-badge&labelColor=0a0f0c" alt="Licença MIT" /></a>
  <img src="https://img.shields.io/badge/Rust-Tauri%20v2-3fd68c?style=for-the-badge&logo=rust&logoColor=e6efe9&labelColor=0a0f0c" alt="Rust + Tauri v2" />
  <img src="https://img.shields.io/badge/rede-Tor%20(Arti)-3fd68c?style=for-the-badge&logo=torproject&logoColor=e6efe9&labelColor=0a0f0c" alt="Rede Tor via Arti" />
</p>

<p align="center">
  <a href="#-recursos">Recursos</a> ·
  <a href="#-como-funciona">Como funciona</a> ·
  <a href="#%EF%B8%8F-limites-honestos">Limites</a> ·
  <a href="docs/ARQUITETURA.md">Arquitetura</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="SECURITY.md">Segurança</a>
</p>

---

> [!WARNING]
> **Projeto em fase de planejamento.** Ainda não existe binário para baixar. Este repositório guarda a documentação de design; o código entra conforme o [roadmap](docs/ROADMAP.md).

## 💡 Por que o Byte Tunnel

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧅 Anonimato, não só privacidade</h3>
      Uma VPN comum tem um intermediário que sabe quem você é e o que você acessa. O Byte Tunnel manda seu tráfego por <b>três nós da rede Tor</b>, e nenhum deles sabe as duas coisas.
    </td>
    <td width="50%" valign="top">
      <h3>🛰️ Sem servidor, sem conta</h3>
      Nada de VPS, cadastro ou pagamento. O app usa a rede Tor, mantida por milhares de voluntários. Nada fica no seu nome.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧱 O sistema inteiro, sem vazamentos</h3>
      Uma interface de rede virtual captura o tráfego de <b>todos os apps</b>. DNS resolvido dentro do Tor, UDP e IPv6 bloqueados, kill switch no firewall.
    </td>
    <td width="50%" valign="top">
      <h3>🦀 100% Rust</h3>
      Usa o <b>Arti</b>, a implementação oficial do Tor em Rust, feita pelo Tor Project. Interface em Tauri v2, sem Electron.
    </td>
  </tr>
</table>

## ✨ Recursos

**MVP (v0.1)**

- [ ] Conectar / desconectar com um clique, ícone na bandeja
- [ ] Todo o tráfego TCP do sistema passa pelo Tor
- [ ] DNS resolvido pela rede Tor (sem vazamento para o provedor)
- [ ] Bloqueio de UDP e IPv6 fora do túnel
- [ ] Kill switch: se o túnel cair, a internet fica bloqueada
- [ ] Botão **Nova identidade** (troca os circuitos e o IP de saída)
- [ ] Mostrar o IP de saída atual e o país
- [ ] Windows e Linux

**Depois**

- [ ] Isolamento de circuitos por app (cada programa sai por um IP diferente)
- [ ] **Bridges** (obfs4 / Snowflake) para países que bloqueiam o Tor
- [ ] Acesso a sites `.onion` direto do navegador comum
- [ ] Escolher o país de saída
- [ ] Android, macOS

Detalhes em [docs/ROADMAP.md](docs/ROADMAP.md).

## 🧬 Como funciona

```mermaid
flowchart LR
    subgraph PC["Seu computador"]
        APPS["Navegador, apps..."] --> TUN["Interface TUN"]
        TUN --> STACK["Pilha TCP/IP<br/>em userspace"]
        STACK --> ARTI["Arti<br/>(cliente Tor)"]
    end
    ARTI -- "3 camadas de<br/>criptografia" --> G["Nó de entrada<br/>sabe quem você é"]
    G --> M["Nó do meio<br/>não sabe nada"]
    M --> E["Nó de saída<br/>sabe o destino"]
    E --> SITE["site.com"]
```

1. O app cria uma **placa de rede virtual** (TUN) e manda todo o tráfego do sistema para ela.
2. Uma **pilha TCP/IP em Rust** remonta os pacotes em conexões ("o navegador quer falar com `site.com:443`").
3. Cada conexão vira um **stream do Tor** aberto pelo Arti.
4. O Tor envolve os dados em **três camadas de criptografia** e passa por três nós aleatórios. O site vê só o IP do nó de saída.

Explicação completa em [docs/ARQUITETURA.md](docs/ARQUITETURA.md).

## ⚠️ Limites honestos

| ✅ O Byte Tunnel esconde | ❌ O Byte Tunnel não esconde |
| --- | --- |
| Seu IP real dos sites e apps | Quem você é quando faz **login** em alguma conta |
| O que você acessa do seu provedor / Wi-Fi | **Cookies** e **fingerprint** do navegador |
| Suas consultas DNS | Informações que você mesmo publica |
| Quem você é do nó de saída do Tor | Malware na sua máquina |

- **É mais lento** que uma VPN comum (três saltos pelo mundo). Ótimo para navegar, ruim para jogos e streaming pesado.
- **Só TCP.** Jogos online, chamadas de voz/vídeo e outros apps que dependem de UDP não funcionam no modo anônimo.
- Alguns sites bloqueiam ou pedem captcha para IPs do Tor.
- Para **navegar** com anonimato de verdade, use também o [Tor Browser](https://www.torproject.org/download/), que protege contra fingerprint. O Byte Tunnel protege o **sistema**; o Tor Browser protege o **navegador**.

Nenhuma ferramenta garante anonimato absoluto. O Byte Tunnel oferece **anonimato forte de rede**.

## 🦀 Compilar a partir do código

> Disponível quando o código do MVP for publicado.

```bash
# requisitos: Rust estável (rustup), Node 20+ e as dependências do Tauri v2
git clone https://github.com/Byte-Code-Group/byte-tunnel
cd byte-tunnel
cargo build --release -p byte-tunnel-service
cargo tauri build
```

No Windows o serviço precisa do `wintun.dll` ao lado do executável (empacotado automaticamente no instalador).

## 📚 Documentação

| Documento | Conteúdo |
| --- | --- |
| [ARQUITETURA.md](docs/ARQUITETURA.md) | Componentes, crates, TUN → Arti, DNS virtual, kill switch por SO |
| [GUIA-DE-IMPLEMENTACAO.md](docs/GUIA-DE-IMPLEMENTACAO.md) | Conceitos e passo a passo para construir do zero |
| [ROADMAP.md](docs/ROADMAP.md) | Fases, entregas e critérios de pronto |
| [SECURITY.md](SECURITY.md) | Modelo de ameaça e como reportar vulnerabilidades |

## ⚖️ Uso responsável

O Byte Tunnel é uma ferramenta de privacidade e anonimato para proteger jornalistas, ativistas e qualquer pessoa que não quer ser rastreada. Você é responsável pelo que faz com ela e por respeitar as leis do seu país.

O Byte Tunnel não é um produto do Tor Project. "Tor" é marca registrada do The Tor Project, Inc.

## 📄 Licença

[MIT](LICENSE) © 2026 Byte Code Group

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:3fd68c,50:141a17,100:0a0f0c&height=100&section=footer" width="100%" alt="" />
</p>
