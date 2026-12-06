# Segurança e modelo de ameaça

> O Byte Tunnel está em planejamento. Este documento descreve as garantias **pretendidas** para o MVP.

## Base

O anonimato vem da **rede Tor**, usando o **Arti** (implementação oficial do Tor em Rust, do Tor Project). O Byte Tunnel não implementa criptografia nem protocolo de anonimato próprios.

| Componente | Como funciona |
| --- | --- |
| Circuitos | 3 saltos (guard, meio, saída), escolhidos pelo Arti a partir do consenso da rede |
| Criptografia | Uma camada por salto (protocolo ntor/ntor-v3, AES-CTR + SHA, ligação TLS entre nós) |
| Guards | Persistidos em disco entre sessões, como recomenda o Tor Project |
| DNS | Resolvido pelo nó de saída; nenhuma consulta sai do computador |

## Contra quem protegemos

- **Provedor de internet / Wi-Fi público**: vê só que você usa Tor, não o que acessa.
- **Sites e serviços**: veem o IP do nó de saída, não o seu.
- **Nó de saída**: vê o destino, mas não sabe quem você é.
- **Guard**: sabe quem você é, mas não o que você acessa.
- **Queda do túnel**: o kill switch impede que o tráfego saia em claro.
- **Vazamento de DNS, UDP e IPv6**: bloqueados.

## Contra quem NÃO protegemos

- **Você se identificar**: login, cookies, nome em formulários.
- **Fingerprint do navegador**: use o Tor Browser para navegar.
- **Tráfego sem HTTPS**: o nó de saída consegue ler e alterar. Use sempre HTTPS.
- **Adversário global** que observa a entrada e a saída da rede ao mesmo tempo (correlação de tráfego): limite conhecido do Tor.
- **Malware** na sua máquina.
- **Apps UDP** (jogos, chamadas): bloqueados no modo anônimo, não protegidos.

## Medidas no cliente

- UI sem privilégios; só o serviço roda como administrador/`CAP_NET_ADMIN`.
- IPC restrito ao usuário logado.
- Estado do Arti em pasta com permissões restritas.
- Tabela do DNS virtual só em memória, apagada ao desconectar.
- Restauração de rotas, DNS e firewall após crash.
- Sem telemetria, sem conta; logs locais sem destinos.
- Atualizações assinadas.

## Reportar vulnerabilidades

Não abra issue pública. Use **GitHub → Security → Report a vulnerability** neste repositório (Private Vulnerability Reporting).
