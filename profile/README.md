**Archived.** This is the bachelor thesis version of the module. Development continues at [Karilla/zephyr-nanostack](https://github.com/Karilla/zephyr-nanostack).

# Portage de la Nanostack (Wi-SUN) sur Zephyr RTOS

Travail de Bachelor de **Benoît Delay**. HEIG-VD, département TIC, filière Informatique et systèmes de communication, orientation Informatique embarquée, 2025-26. Travail encadré par le Prof. Pierre Favrat.

## Le projet

**Wi-SUN** est le standard de réseau maillé sans fil sub-GHz sécurisé utilisé pour les déploiements IoT à grande échelle (Smart Cities, compteurs intelligents, éclairage public). Sa pile open-source de référence, la **Nanostack** d'Arm, était liée à **Mbed OS**, abandonné en 2024.

Ce projet porte la Nanostack sous **Zephyr RTOS**, pour offrir une base Wi-SUN open-source sur un RTOS moderne et maintenu :

- **module Zephyr externe** : la Nanostack s'intègre à n'importe quelle application Zephyr ;
- **couche d'adaptation système** : timers, sections critiques, aléa et boucle d'événements réimplémentés avec les primitives Zephyr ;
- **ponts logiciels L2** (Ethernet et radio IEEE 802.15.4 sub-GHz) : ils relient la Nanostack aux pilotes Zephyr existants ;
- **sécurité** : authentification EAP-TLS et chiffrement de liaison via une instance Mbed TLS 3.6 embarquée ;
- **logs** : les traces de la pile passent par le système de logs de Zephyr.

## Dépôts

Le développement continue sur le compte de l'auteur :

| Dépôt | Contenu |
|---|---|
| [**zephyr-nanostack**](https://github.com/Karilla/zephyr-nanostack) | Le module Zephyr : sources Nanostack, couche d'adaptation, ponts Ethernet et radio |
| [**zephyr-nanostack-sample**](https://github.com/Karilla/zephyr-nanostack-sample) | Application Wi-SUN prête à cloner : routeur de bordure et nœud |

Archives du TB (lecture seule) :

| Dépôt | Contenu |
|---|---|
| [zephyr-nanostack](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-nanostack) | Le module, version du TB |
| [zephyr-first-step](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-first-step) | Applications de test du rapport |
| [Rapport](https://github.com/Travail-de-Bachelor-Delay-Benoit/Rapport) | Rapport du TB et affiche (Typst) |

## Résultats

| Scénario | Matériel | État |
|---|---|---|
| Pont Ethernet : SLAAC, ping6, serveur TCP | STM32F769I-DISCO | ✅ Validé, latence moyenne 0.68 ms |
| Pont radio : échange de trames TX/RX | 2 × TI LP-CC1352P7 | ✅ Validé |
| Réseau Wi-SUN complet : authentification EAP-TLS, 4-way handshake, routage RPL, UDP | 2 × TI LP-CC1352P7 (routeur de bordure + nœud) | ✅ Validé : join complet, 32 échanges UDP sur 32, aller-retour moyen de 41 ms |

Le réseau Wi-SUN nécessite trois correctifs du pilote radio et de la couche L2 IEEE 802.15.4 de Zephyr. Ils sont fournis sous forme de patchs dans [zephyr-first-step](https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-first-step) :
- commutateur d'antenne ;
- trames jusqu'à 2047 octets ;
- récupération des buffers de réception.

## Limitations connues

- **Canal unique** : le pilote radio Zephyr des TI CC13xx ne calcule que la fréquence du canal 0. Le réseau fonctionne donc sur un canal fixe, **sans saut de fréquence**, et n'est pas conforme à Wi-SUN FAN.
- **Fréquence** : les cartes de test (LP-CC1352P7-4) sont adaptées pour 433 MHz. La validation a été faite à 433,92 MHz. Pour la bande européenne 868 MHz, il faut des LP-CC1352P7-1.
- **Certificats de test publics** : ils ne doivent pas être utilisés en production.

## Démarrage rapide

```sh
west init -m https://github.com/Travail-de-Bachelor-Delay-Benoit/zephyr-first-step --mr master nanostack-ws
cd nanostack-ws
west update
git -C zephyr apply ../zephyr-first-step/patches/zephyr/*.patch

west build -b cc1352p7_lp zephyr-first-step/app_border_router -d build/br
west flash -d build/br
```

Les instructions détaillées se trouvent dans le README de chaque dépôt.

## Perspectives

- Proposer les correctifs du pilote IEEE 802.15.4 des CC13xx à Zephyr, puis y ajouter la gestion des 35 canaux européens pour réactiver le saut de fréquence (FHSS).
- Intégrer la pile aux sockets BSD de Zephyr via le *socket offloading*.
- Faire des mesures de performance et de consommation sur un réseau maillé multi-sauts.
