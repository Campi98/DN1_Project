# Projeto de Redes de Dados 1

[English Version](README.en.md)

Este repositório reúne as configurações, imagens e ficheiros Packet Tracer (PT) produzidos no âmbito da disciplina **Redes de Dados 1**. O objetivo é documentar o processo de conceção, implementação, teste e reflexão sobre tópicos fundamentais: modelo OSI / TCP-IP, protocolos de aplicação, transporte e rede, segmentação IPv4 e encaminhamento intra-AS.

Inclui duas fases principais:
- **Montagem 1** – Construção inicial de topologias base e validação de conectividade.
- **Montagem 2 (Final)** – Integração, refinamento do plano de endereçamento, configuração de routers interno/externo e validação funcional.

## Estrutura do Repositório
```
Montagem1/
   Montagem_1.1.pkt
   Montagem_1.2.pkt
Montagem2/
   G4_RT_EXT.txt
   G4_RT_INT.txt
   MontagemFinal.pkt
```

## Imagens
### Montagem 1
1. Diagrama lógico inicial  
   ![Diagrama Montagem 1](Montagem1/imgReadMe1/1_Montagem_Diagrama.png)
2. Packet Tracer cenário 1.1
   ![Topologia 1.1](Montagem1/imgReadMe1/2_Montagem1.1.png)
3. Packet Tracer cenário 1.2
   ![Topologia 2.2](Montagem1/imgReadMe1/2_Montagem2.2.png)
4. Montagem física 
   ![Montagem Real](Montagem1/imgReadMe1/3_MontagemReal.jpg)
5. Teste de conectividade (pings sucesso rede 2)  
   ![Pings Sucesso Net2](Montagem1/imgReadMe1/4_Pings_sucesso_net2.jpg)

### Montagem 2 (Final)
1. Diagrama final do Grupo 4  
   ![Diagrama Final G4](Montagem2/imgReadMe2/1_montagemFinal_G4_diagrama.png)
2. Vista Packet Tracer global  
   ![PT Global](Montagem2/imgReadMe2/2_montagemFinal_PT.png)
3. Diagrama proposto para a turma inteira  
   ![Diagrama Turma](Montagem2/imgReadMe2/3_montagemFinal_turma_diagrama.png)
4. Plano de endereçamento proposto para a turma
   ![Endereçamento](Montagem2/imgReadMe2/4_montagemFinal_enderecamento.png)
5. Ligações router externo (foto 1)  
   ![Router Externo 1](Montagem2/imgReadMe2/5_ligações_routerExterno.jpg)
6. Ligações router externo (foto 2)  
   ![Router Externo 2](Montagem2/imgReadMe2/6_ligações_routerExterno.jpg)
7. Ligações router interno (foto 1)  
   ![Router Interno 1](Montagem2/imgReadMe2/7_ligações_routerInterno.jpg)
8. Ligações router interno (foto 2)  
   ![Router Interno 2](Montagem2/imgReadMe2/8_ligações_routerInterno.jpg)
9. PC (Servidor)  
   ![PC e Servidor](Montagem2/imgReadMe2/9_pc_server.jpg)
10. Evidência de sucesso (estado final)  
   ![Sucesso 1](Montagem2/imgReadMe2/10_sucesso.jpg)
11. Pings finais com sucesso  
   ![Pings Sucesso Final](Montagem2/imgReadMe2/11_pings_sucesso.png)
12. Definições do desafio  
   ![Desafio Settings](Montagem2/imgReadMe2/12_desafio_settings.png)
13. Sucesso do desafio  
   ![Desafio Sucesso](Montagem2/imgReadMe2/13_desafio_sucesso!!!.png)

---
## Configurações de Routers

### G4_RT_EXT (Resumo)
- Sub-redes principais: `192.168.40.0/30`, `192.168.40.16/28`, `192.168.40.129/25`, várias /30 em `192.168.100.0/24` e uma em `192.168.0.0/30`.
- RIP v2 ativo (`network 192.168.0.0`, `192.168.40.0`, `192.168.100.0`), passive-interface nas Giga (supressão de updates em LANs).
- Rotas estáticas adicionais (algumas redundantes) incluindo `192.168.40.32/27` e rota flutuante com AD 5 para `192.168.40.128/25` via o router interno.

### G4_RT_INT (Resumo)
- Sub-redes: `192.168.40.32/27`, `192.168.40.254/25`, backbone `/30` para o externo (`192.168.40.2`).
- Apenas rotas estáticas; inclui default route para `192.168.40.1`.
- Rotas redundantes para rede diretamente conectada (`192.168.40.128/25`).