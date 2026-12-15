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

## 8. Validação Ponta a Ponta e Análise em Modo Simulation

Para assegurar a conformidade da topologia com os requisitos das camadas do modelo TCP/IP, foram executados testes funcionais de ponta a ponta e inspeção de pacotes no modo **Simulation** do Cisco Packet Tracer:

### 8.1. Validação de Endereçamento Dinâmico (DHCP) e Resolução de Nomes (DNS)
* **Concessão automática via DHCP:** Verificação nas estações de cada departamento (`PC2` no Comercial, `Laptop3` no RH, `Laptop0` na Logística e `PC0` na Produção) por meio de `ipconfig /all`, confirmando a atribuição correta dos prefixos VLSM, gateways padrão (`.1`) e servidor DNS interno (`192.168.50.10`).
* **Resolução de nomes interna:** Execução de `nslookup intranet.empresa.local`, validando a tradução do domínio corporativo para o endereço `192.168.50.10` via protocolo DNS (porta `53/UDP`).

### 8.2. Validação dos Serviços de Aplicação (HTTP) e Políticas de Segurança (ACL)
* **Acesso ao portal corporativo (HTTP — `80/TCP`):** Acesso bem-sucedido à página `http://intranet.empresa.local` a partir do setor Comercial (`PC2`), comprovando o roteamento inter-VLAN (*Router-on-a-Stick*) entre a VLAN 10 e a VLAN 50 e a liberação explícita na `ACL-COMERCIAL-IN`.
* **Bloqueio de protocolos não autorizados (HTTPS — `443/TCP`):** Tentativas de acesso via `https://intranet.empresa.local` a partir do Comercial resultaram em *Request Timeout*, evidenciando o descarte de portas TCP diferentes da `80` na sub-rede de servidores.
* **Isolamento inter-VLAN (Comercial $\rightarrow$ RH):** Testes de conectividade a partir do `PC2` (`192.168.10.x`) para a rede do RH (`ping 192.168.20.2`) retornaram `Reply from 192.168.10.1: Destination host unreachable`, confirmando que o `Router0` bloqueia o tráfego destinado a dados sensíveis diretamente na entrada (`in`) da subinterface `GigabitEthernet0/0.10`.
* **Conectividade irrestrita nos demais setores:** Testes a partir da Produção (`PC0`, VLAN 40) para o servidor (`ping 192.168.50.10`) obtiveram resposta normal (`0%` de perda, `TTL=127`), demonstrando que as restrições de ICMP aplicam-se exclusivamente ao perfil do setor Comercial.

### 8.3. Inspeção de Encapsulamento (Modo Simulation)
* **Filtragem de eventos:** Configuração dos filtros de visualização para os protocolos **DNS**, **HTTP**, **TCP** e **ICMP**.
* **Análise de PDUs:** Acompanhamento passo a passo do fluxo de requisição web do `PC2` até o `Server0`, evidenciando nas janelas *Inbound/Outbound PDU Details* a inserção e troca das etiquetas IEEE 802.1Q (VLAN 10 $\rightarrow$ VLAN 50) no enlace *Trunk* entre o `Switch-GERAL` e o `Router0`, bem como o encapsulamento nas camadas de Enlace, Rede (IPv4) e Transporte (UDP/TCP).

## 9. Documentação e Entregáveis
* **Topologia simulada:** `Trabalho-Redes-Computadores-UFBA.pkt` (Cisco Packet Tracer).
* **Especificação técnica:** Documentação consolidada neste `README.md` com plano de endereçamento VLSM, regras de roteamento, hardening de serviços e evidências de teste.
* **Material de apresentação:** Slides contendo contextualização do cenário corporativo, diagramas da topologia, justificativas de escolha entre TCP e UDP por serviço e decisões de arquitetura.


