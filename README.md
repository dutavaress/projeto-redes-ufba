# projeto-redes-ufba

## 1. Visão geral

Implementação da infraestrutura lógica da rede no Cisco Packet Tracer, utilizando VLANs, roteamento inter-VLAN (Router-on-a-Stick) e DHCP centralizado.

## 2. Topologia

- 1 roteador Cisco 2911 (Router0).
- 1 switch central (Switch-GERAL).
- 1 servidor Server-PT (HTTP e DNS)
- 4 switches de acesso:
  - Switch-Comercial
  - Switch-RH
  - Switch-Logística
  - Switch-Produção
- Computadores distribuídos entre os quatro departamentos.

O roteador está conectado ao switch central por um enlace trunk IEEE 802.1Q.

## 3. Plano de endereçamento IP

Foi utilizado VLSM (Variable Length Subnet Mask), permitindo dimensionar as sub-redes conforme a necessidade de cada departamento.

| Departamento | VLAN | Rede | Máscara | Gateway |
|---|---:|---|---|---|
| Comercial | 10 | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.1 |
| RH | 20 | 192.168.20.0/27 | 255.255.255.224 | 192.168.20.1 |
| Logística | 30 | 192.168.30.0/27 | 255.255.255.224 | 192.168.30.1 |
| Produção | 40 | 192.168.40.0/28 | 255.255.255.240 | 192.168.40.1 |
| Servidores | 50 | 192.168.40.0/28 | 255.255.255.240 | 192.168.50.1 |

## 4. Roteamento inter-VLAN

Foi implementada a técnica Router-on-a-Stick no roteador Cisco 2911, utilizando a interface GigabitEthernet0/0 e quatro subinterfaces:

- G0/0.10 — VLAN 10
- G0/0.20 — VLAN 20
- G0/0.30 — VLAN 30
- G0/0.40 — VLAN 40
- G0/0.50 - VLAN 50

Cada subinterface utiliza encapsulamento IEEE 802.1Q e possui o endereço IP correspondente ao gateway de sua rede.

## 5. Configuração DHCP

O roteador foi configurado como servidor DHCP, com quatro pools independentes:

- COMERCIAL
- RH
- LOGISTICA
- PRODUCAO

Cada pool distribui automaticamente:
- Endereço IPv4.
- Máscara de sub-rede.
- Gateway padrão.

Os endereços dos gateways foram excluídos da distribuição automática.

## 6. Testes realizados

Foram realizados os seguintes testes no Packet Tracer:

- Verificação das interfaces do roteador com `show ip interface brief`.
- Verificação das redes diretamente conectadas com `show ip route`.
- Verificação dos pools DHCP com `show ip dhcp pool`.
- Verificação dos endereços distribuídos com `show ip dhcp binding`.
- Testes de conectividade com `ping` entre computadores de departamentos diferentes e o servidor.

**Resultado:** distribuição DHCP funcionando nos quatro departamentos e comunicação inter-VLAN validada com sucesso.

## 7. Próximas etapas

- Integrar o servidor DNS e HTTP à infraestrutura.
- Definir o endereço DNS nos pools DHCP.
- Implementar e validar as políticas de segurança da rede.
- Finalizar a documentação técnica do projeto.

