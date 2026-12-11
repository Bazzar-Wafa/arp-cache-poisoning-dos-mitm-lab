# ARP Cache Poisoning : DoS et Man-in-the-Middle – Lab GNS3

Lab de sécurité réseau (niveau 2) réalisé sous GNS3 : empoisonnement du cache ARP
avec des paquets forgés, puis exploitation en déni de service (DoS) et en
attaque de l'homme du milieu (Man-in-the-Middle).

> ⚠️ Projet strictement pédagogique, réalisé dans un environnement de
> laboratoire isolé. Ne pas reproduire sur un réseau sans autorisation.

## Objectifs
- Comprendre le protocole ARP et son cache
- Construire des paquets ARP falsifiés avec CommView Visual Packet Builder
- Réaliser un empoisonnement de cache ARP (Lab 2.1)
- Réaliser une attaque DoS basée sur l'ARP Cache Poisoning (Lab 2.2)
- Réaliser une attaque MiM et analyser le trafic intercepté (Lab 2.3)

## Environnement
- GNS3, switch Cisco vIOS-L2
- HOSTA et HOSTB : VPCS (victimes)
- HOSTC : VM Windows 10 sous VMware Workstation (attaquant), avec CommView
- Réseau 192.168.1.0/24

## Déroulement
| Lab | Attaque | Principe | Résultat |
|-----|---------|----------|----------|
| 2.1 | ARP Cache Poisoning | IP de HOSTB associée à la MAC de HOSTC dans le cache de HOSTA | Cache de HOSTA corrompu |
| 2.2 | DoS | IP de HOSTB associée à une MAC inexistante (AA:AA:AA:AA:AA:AA) | Ping HOSTA → HOSTB en timeout |
| 2.3 | Man-in-the-Middle | Empoisonnement des deux caches + routage IP activé sur HOSTC | Trafic ICMP intercepté et relayé |

## Points techniques
- Paquets ARP Request forgés avec CommView Visual Packet Builder
- Activation du routage IP sur Windows (clé de registre `IPEnableRouter` = 1)
- Capture et analyse du trafic avec CommView : incohérences entre adresses MAC et IP

## Contre-mesures
Entrées ARP statiques, Dynamic ARP Inspection (DAI), chiffrement de bout en bout.
Voir le lab de mitigation : [tp-arp-spoofing](https://github.com/Bazzar-Wafa/tp-arp-spoofing)

## Contenu
- 📄 [Rapport complet (PDF)](./Rapport_TP_ARP_Poisoning_DOS%26MitM_Wafa_Bazzar.pdf)

## Compétences mises en œuvre
Sécurité réseau L2 · ARP · GNS3 · Analyse de trafic (CommView) · Attaques DoS et MiM en laboratoire

## Auteure
Wafa Bazzar – Étudiante ingénieure en Réseaux & Télécoms, option Cybersécurité (EMI, Rabat)
