# Data Networks 1 Project

[Versão Portuguesa](README.md)

This repository gathers the configurations, images, and Packet Tracer (PT) files produced for the **Data Networks 1** class. The goal is to document the design, implementation, testing, and reflection process around fundamental topics: OSI / TCP-IP models, application / transport / network protocols, IPv4 subnetting, and intra-AS routing.

It includes two main phases:
- **Project nº 1** – Initial construction of base topologies and basic connectivity validation.
- **Project nº 2 (Final)** – Integration, refinement of the addressing plan, configuration of internal/external routers, and functional validation.

## Repository Structure
```
Montagem1/
   Montagem_1.1.pkt
   Montagem_1.2.pkt
Montagem2/
   G4_RT_EXT.txt
   G4_RT_INT.txt
   MontagemFinal.pkt
```

## Images
### Project nº 1
1. Initial logical diagram  
   ![Project nº 1 Diagram](Montagem1/imgReadMe1/1_Montagem_Diagrama.png)
2. Packet Tracer scenario 1.1  
   ![Topology 1.1](Montagem1/imgReadMe1/2_Montagem1.1.png)
3. Packet Tracer scenario 1.2  
   ![Topology 2.2](Montagem1/imgReadMe1/2_Montagem2.2.png)
4. Physical setup  
   ![Physical Build](Montagem1/imgReadMe1/3_MontagemReal.jpg)
5. Connectivity test (successful pings – network 2)  
   ![Successful Pings Net2](Montagem1/imgReadMe1/4_Pings_sucesso_net2.jpg)

### Project nº 2 (Final)
1. Final Group 4 diagram  
   ![Final G4 Diagram](Montagem2/imgReadMe2/1_montagemFinal_G4_diagrama.png)
2. Global Packet Tracer view  
   ![Global PT View](Montagem2/imgReadMe2/2_montagemFinal_PT.png)
3. Proposed diagram for the whole class  
   ![Class Diagram](Montagem2/imgReadMe2/3_montagemFinal_turma_diagrama.png)
4. Proposed addressing plan for the class  
   ![Addressing Plan](Montagem2/imgReadMe2/4_montagemFinal_enderecamento.png)
5. External router cabling (photo 1)  
   ![External Router 1](Montagem2/imgReadMe2/5_ligações_routerExterno.jpg)
6. External router cabling (photo 2)  
   ![External Router 2](Montagem2/imgReadMe2/6_ligações_routerExterno.jpg)
7. Internal router cabling (photo 1)  
   ![Internal Router 1](Montagem2/imgReadMe2/7_ligações_routerInterno.jpg)
8. Internal router cabling (photo 2)  
   ![Internal Router 2](Montagem2/imgReadMe2/8_ligações_routerInterno.jpg)
9. PC (Server)  
   ![PC and Server](Montagem2/imgReadMe2/9_pc_server.jpg)
10. Success evidence (final state)  
    ![Success 1](Montagem2/imgReadMe2/10_sucesso.jpg)
11. Final successful pings  
    ![Final Successful Pings](Montagem2/imgReadMe2/11_pings_sucesso.png)
12. Challenge settings  
    ![Challenge Settings](Montagem2/imgReadMe2/12_desafio_settings.png)
13. Challenge success  
    ![Challenge Success](Montagem2/imgReadMe2/13_desafio_sucesso!!!.png)

---
## Router Configurations

### G4_RT_EXT (Summary)
- Main subnets: `192.168.40.0/30`, `192.168.40.16/28`, `192.168.40.129/25`, several /30 blocks within `192.168.100.0/24` and one in `192.168.0.0/30`.
- RIP v2 enabled (`network 192.168.0.0`, `192.168.40.0`, `192.168.100.0`), passive-interface on Gigabit (suppress updates on LANs).
- Additional static routes (some redundant) including `192.168.40.32/27` and a floating route with AD 5 to `192.168.40.128/25` via the internal router.

### G4_RT_INT (Summary)
- Subnets: `192.168.40.32/27`, `192.168.40.254/25`, backbone /30 toward the external (`192.168.40.2`).
- Only static routes; includes a default route to `192.168.40.1`.
- Redundant routes for directly connected network (`192.168.40.128/25`).


