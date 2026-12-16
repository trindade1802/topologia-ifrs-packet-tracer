# Topologia IFRS no Packet Tracer

Trabalho acadêmico de Arthur Trindade para o curso de TADS do IFRS Canoas. O arquivo [`teste_final.pkt`](teste_final.pkt) é a cópia incluída no pacote da entrega acadêmica.

O cenário simula laboratórios, administração e servidores usando VLANs, sub-redes VLSM, roteamento entre VLANs e serviços DHCP, DNS e HTTP. As VLANs 10, 20 e 30 representam os laboratórios, a 40 representa TI, a 50 representa a direção, a 60 representa os servidores e a 70 representa os alunos.

## Roteiro de verificação

1. Abra `teste_final.pkt` no Cisco Packet Tracer.
2. Confira o endereço IP, a máscara e o gateway de uma estação configurada por DHCP.
3. Em modo de simulação, envie um ping entre estações da mesma VLAN e entre duas VLANs. Observe os eventos ARP e ICMP.
4. Em uma estação do cenário, abra `http://www.tads.ifrs.edu.br` para verificar o DNS e o servidor HTTP simulados.

## Verificação no Packet Tracer 9.0

- O `LAB1-PC1` recebeu endereço IPv4, máscara, gateway e DNS por DHCP.
- O `DIR-PC1` e o `LAB1-PC1` alcançaram o `WEB-SERVER` por ICMP. No `LAB1-PC1`, o primeiro teste falhou e a nova tentativa passou.
- O navegador simulado no `DIR-PC1` resolveu `www.tads.ifrs.edu.br` e abriu a página do servidor HTTP.
- O teste entre `LAB1-PC1` e `LAB1-PC2` ficou bloqueado pelo aviso de que o `LAB1-PC2` não tinha portas funcionais.
