# projeto-redes-ufba

## 1. Visão geral

Implementação da infraestrutura lógica e de controle de acesso da rede no Cisco Packet Tracer, utilizando VLANs, roteamento inter-VLAN (*Router-on-a-Stick*), servidor DHCP centralizado com distribuição de DNS, serviços internos de rede (DNS e HTTP com *hardening*) e filtragem de tráfego com ACL estendida no roteador.

## 2. Topologia

- 1 roteador Cisco 2911 (`Router0`).
- 1 switch central (`Switch-GERAL`).
- 1 servidor `Server-PT` (serviços HTTP e DNS, com IP estático `192.168.50.10/28`).
- 4 switches de acesso setoriais:
  - `Switch-Comercial`
  - `Switch-RH`
  - `Switch-Logística`
  - `Switch-Produção`
- Computadores distribuídos entre os departamentos.

O `Router0` conecta-se ao `Switch-GERAL` por um enlace *trunk* IEEE 802.1Q transportando as VLANs da rede (incluindo VLAN 10, 20, 30, 40 e a sub-rede/VLAN 50 dos servidores). A integração com o Firewall Cisco ASA 5506-X foi postergada/não aplicada nesta versão da topologia, permanecendo o controle de acesso e a segmentação inter-VLAN concentrados no `Router0` e nas VLANs.

## 3. Plano de endereçamento IP

Foi utilizado VLSM (*Variable Length Subnet Mask*), permitindo dimensionar as sub-redes conforme a necessidade de cada departamento e da rede de servidores, com a sub-rede dos servidores corrigida para `192.168.50.0/28` (substituindo a inconsistência anterior com `.40.0/28`).

| Departamento / Zona | VLAN | Rede | Máscara | Wildcard | Gateway |
|---|---:|---|---|---|---|
| Comercial | 10 | 192.168.10.0/26 | 255.255.255.192 | 0.0.0.63 | 192.168.10.1 |
| RH (dados sensíveis) | 20 | 192.168.20.0/27 | 255.255.255.224 | 0.0.0.31 | 192.168.20.1 |
| Logística | 30 | 192.168.30.0/27 | 255.255.255.224 | 0.0.0.31 | 192.168.30.1 |
| Produção | 40 | 192.168.40.0/28 | 255.255.255.240 | 0.0.0.15 | 192.168.40.1 |
| Servidores | 50 | 192.168.50.0/28 | 255.255.255.240 | 0.0.0.15 | 192.168.50.1 |

> **Observações:**
> - Caso sejam adicionados switches/VLANs dedicadas para **Diretoria** e **Financeiro**, aplica-se a mesma política de isolamento do RH.
> - Caso o grupo decida adicionar futuramente o **Cisco ASA 5506-X** (`inside` em `172.16.0.0/30`, `dmz` em `192.168.50.0/28` e `outside` em `200.0.0.0/30`), o `Server-PT` migra para a interface DMZ do firewall e a subinterface `G0/0.50` deixa de ser necessária no `Router0`.

## 4. Roteamento inter-VLAN

Foi implementada a técnica *Router-on-a-Stick* no roteador Cisco 2911 (`Router0`), utilizando a interface `GigabitEthernet0/0` com encapsulamento IEEE 802.1Q e cinco subinterfaces:

- `G0/0.10` — VLAN 10 (Comercial): `192.168.10.1/26`
- `G0/0.20` — VLAN 20 (RH): `192.168.20.1/27`
- `G0/0.30` — VLAN 30 (Logística): `192.168.30.1/27`
- `G0/0.40` — VLAN 40 (Produção): `192.168.40.1/28`
- `G0/0.50` — VLAN 50 (Servidores): `192.168.50.1/28`

Cada subinterface utiliza encapsulamento IEEE 802.1Q e possui o endereço IP correspondente ao gateway de sua respectiva sub-rede.

## 5. Configuração DHCP

O `Router0` atua como servidor DHCP centralizado, com quatro pools independentes:

- `COMERCIAL`
- `RH`
- `LOGISTICA`
- `PRODUCAO`

Cada pool distribui automaticamente:
- Endereço IPv4.
- Máscara de sub-rede.
- Gateway padrão.
- Servidor DNS interno (`192.168.50.10`).

Os endereços dos gateways foram excluídos da distribuição automática, e o `Server-PT` utiliza endereçamento IP estático (`192.168.50.10/28`, gateway `192.168.50.1`, DNS `192.168.50.10`). Após a atualização do parâmetro `dns-server`, os clientes tiveram seus leases renovados (`ipconfig /release` e `ipconfig /renew`).

## 6. Serviços de Rede (DNS e HTTP)

O servidor `Server-PT` centraliza os serviços internos essenciais:

- **HTTP:** hospedagem da página da intranet corporativa personalizada (`index.html`), acessível pelo navegador via `http://intranet.empresa.local`.
- **DNS:** resolução de nomes interna com registros do tipo `A` (`intranet.empresa.local` e `www.empresa.local` apontando para `192.168.50.10`).
- **Hardening básico:** apenas os serviços **HTTP** (e opcionalmente **HTTPS**) e **DNS** ficam ativos no `Server-PT`; os demais serviços não utilizados (DHCP, DHCPv6, TFTP, FTP, SYSLOG, EMAIL, AAA, NTP, IoT) permanecem desativados (`Off`).

## 7. Segurança e Controle de Acesso (ACLs)

Como o Firewall Cisco ASA 5506-X não foi adicionado nesta etapa, o controle de tráfego inter-VLAN e o acesso à rede de servidores são realizados por ACL estendida no `Router0`, aplicada na entrada (`in`) da subinterface `GigabitEthernet0/0.10` (VLAN 10 — Comercial):

- Bloqueia tráfego originado na rede do Comercial (`192.168.10.0/26`) com destino ao RH (`192.168.20.0/27`) e a eventuais redes sensíveis (Diretoria/Financeiro).
- Permite que o Comercial acesse no `Server-PT` (`192.168.50.10`) **apenas** DNS (`53/UDP`, `eq domain`) e HTTP (`80/TCP`, `eq www`).
- Bloqueia o restante do tráfego destinado à sub-rede dos servidores (`192.168.50.0/28`) antes da regra final de permissão, fechando acessos a outras portas ou hosts da rede de servidores.

```cisco
ip access-list extended ACL-COMERCIAL-IN
 deny ip 192.168.10.0 0.0.0.63 192.168.20.0 0.0.0.31
 permit udp 192.168.10.0 0.0.0.63 host 192.168.50.10 eq domain
 permit tcp 192.168.10.0 0.0.0.63 host 192.168.50.10 eq www
 deny ip 192.168.10.0 0.0.0.63 192.168.50.0 0.0.0.15
 permit ip any any
!
interface GigabitEthernet0/0.10
 ip access-group ACL-COMERCIAL-IN in
```

## 8. Testes e validação

Foram executados os seguintes testes e verificações no Cisco Packet Tracer:

- Verificação das interfaces e subinterfaces com `show ip interface brief` e das rotas com `show ip route`.
- Verificação dos pools e concessões DHCP com `show ip dhcp pool` e `show ip dhcp binding`, além da renovação de IP nas estações (`ipconfig /release`, `ipconfig /renew` e `ipconfig /all`).
- Validação da resolução de nomes com `nslookup intranet.empresa.local` e abertura da página interna no navegador via `http://intranet.empresa.local`.
- Validação da `ACL-COMERCIAL-IN` com `show access-lists` e testes de `ping`:
  - Tráfego do Comercial para o RH (`192.168.20.x`) bloqueado.
  - Consultas DNS (`53/UDP`) e requisições HTTP (`80/TCP`) para `192.168.50.10` permitidas, enquanto `ping` e outras conexões para `192.168.50.0/28` são descartados pela ACL.

**Resultado:** infraestrutura de VLANs, *Router-on-a-Stick*, DHCP com DNS, serviços DNS/HTTP com *hardening* e bloqueios da `ACL-COMERCIAL-IN` configurados e validados no Packet Tracer.

## 9. Pontos para Apresentação e Próximos Passos

- **Política de segurança:** aplicação do princípio do menor privilégio, isolando dados sensíveis (RH e eventuais VLANs de Diretoria/Financeiro) do setor Comercial e restringindo o acesso à rede de servidores às portas necessárias.
- **Funcionamento do DNS e do roteamento/ACL:** o roteador interliga as VLANs via subinterfaces 802.1Q, entrega IP e DNS (`192.168.50.10`) via DHCP e aplica a ACL para filtrar fluxos indesejados; ao acessar `http://intranet.empresa.local`, o cliente consulta o DNS interno, obtém `192.168.50.10` e carrega a página HTTP do `Server-PT`.
- **Próximos passos (opcional / documentação):**
  - Avaliar a inclusão futura do Firewall Cisco ASA 5506-X caso o grupo deseje demonstrar inspeção *stateful* entre zonas (`inside`, `dmz`, `outside`).
  - Finalizar o documento de especificação, os slides e a demonstração prática no Packet Tracer (incluindo o modo *Simulation* para evidenciar o encapsulamento dos pacotes).
