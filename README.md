# U6 — Les ressources

Les fichiers des TP du module U6, administration des systèmes et des réseaux : une archive par journée,
et les machines virtuelles dans les Releases. Aucun compte n'est nécessaire pour télécharger.

## Télécharger une archive

1. Cliquez sur l'archive de la journée, dans le tableau ci-dessous.
2. Sur sa page, cliquez sur l'icône de téléchargement, à droite (*Download raw file*).
3. Décompressez-la : sous Windows, clic droit, puis **Extraire tout**. Elle crée un dossier à son nom.

| Journée | Archive |
|---|---|
| J01 — Les réseaux et l'adressage IPv4 | [J01.zip](J01.zip) |
| J02 — La virtualisation et le laboratoire | [J02.zip](J02.zip) |
| J03 — Linux : le système, les droits et le réseau | [J03.zip](J03.zip) |
| J04 — DHCP et DNS | [J04.zip](J04.zip) |
| J05 — La révision et l'épreuve E6 | [J05.zip](J05.zip) |

## J01 — Les réseaux et l'adressage IPv4

| Fichier | Ce que c'est |
|---|---|
| `exercice0.pkt` | Packet Tracer, exercice 0 : communiquer avec un hub |
| `exercice1_corrige.pkt` | Packet Tracer, exercice 1 : le switch et la table MAC, le réseau terminé |
| `exercice2_corrige.pkt` | Packet Tracer, exercice 2 : le protocole ARP, le réseau terminé |
| `exercice3_corrige.pkt` | Packet Tracer, exercice 3 : communiquer avec un routeur, le réseau terminé |
| `ex4.pcapng` | Exercice 4 : une capture de `ping`, à ouvrir dans Wireshark |
| `exercice5a_enonce.pdf` | Exercice 5a, sur papier : lire une adresse IPv4 et son masque |
| `exercice5b_enonce.pdf` | Exercice 5b, sur papier : calculer le réseau, la diffusion, la plage utilisable |
| `fiche_installation_packet_tracer.pdf` | Installer Packet Tracer |
| `fiche_installation_wireshark.pdf` | Installer Wireshark |

## J02 — La virtualisation et le laboratoire

| Fichier | Ce que c'est |
|---|---|
| `exercice4_enonce.pdf` | Exercice 4, sur papier : choisir le bon mode réseau |
| `exercice5_enonce.pdf` | Exercice 5, sur papier : lire et préparer un partitionnement |
| `fiche_installation_virtualbox.pdf` | Installer VirtualBox et son Extension Pack |

## J03 — Linux : le système, les droits et le réseau

| Fichier | Ce que c'est |
|---|---|
| `TP_J03_besoin_droits.pdf` | Le besoin du TP Linux : les comptes, les groupes et les droits à mettre en place |
| `TP_J03_commandes.pdf` | Le mémento des commandes du TP Linux |
| `panne` | Les tickets de dépannage réseau. Déjà installé dans SRV-DEB : `sudo panne`. La copie sert à le réinstaller |
| `raccourci` | Rattraper le TP à un point d'étape : `sudo raccourci comptes`, `partages` ou `interfaces`. Déjà installé dans SRV-DEB |

Les VM SRV-DEB et ALP-1 : la Release `J03_Ressources`, plus bas.

## J04 — DHCP et DNS

| Fichier | Ce que c'est |
|---|---|
| `TP_J04_exercices_papier.pdf` | Les exercices sur papier du TP DHCP et DNS |
| `TP_J04_commandes.pdf` | Le mémento des commandes du TP DHCP et DNS |
| `dora.pcap` | Une capture de l'échange DHCP, DORA, à ouvrir dans Wireshark |
| `double-serveur.pcap` | Une capture où deux serveurs DHCP répondent au même client |
| `panne-dhcp` | Les tickets de dépannage du DHCP, et les raccourcis du TP. À copier dans SRV-DEB avec `scp`, puis à installer |

## J05 — La révision et l'épreuve E6

| Fichier | Ce que c'est |
|---|---|
| `QCM_J05_diagnostic.pdf` | Le QCM diagnostic : savoir par quel palier commencer la révision |
| `J05_E6_exemple.pdf` | L'exemple d'épreuve E6 : le bureau des stages |
| `J05_E6_exemple_corrige.pdf` | Son corrigé, fait en classe |
| `raccourci-stages` | Les tests de l'exemple : `sudo bash raccourci-stages tests`, dans SRV-DEB |

## Le projet EEAR : les schémas

Les modèles de chaque devoir, et le schéma corrigé une fois le devoir rendu. Un `.drawio` s'ouvre dans
draw.io : sur sa page, l'icône de téléchargement, puis dans draw.io **Fichier → Ouvrir depuis → Appareil**.

| Devoir | Schéma | Les fichiers |
|---|---|---|
| S1 | SCH-01, l'état des lieux | [SCH-00_etat-des-lieux_EEAR_v1.drawio](projet_EEAR/S1/SCH-00_etat-des-lieux_EEAR_v1.drawio) · [SCH-01_modele_etat-des-lieux_v1.drawio](projet_EEAR/S1/SCH-01_modele_etat-des-lieux_v1.drawio) · [SCH-01_corrige_etat-des-lieux_v1.drawio](projet_EEAR/S1/SCH-01_corrige_etat-des-lieux_v1.drawio) · [SCH-01_corrige_etat-des-lieux_v1.png](projet_EEAR/S1/SCH-01_corrige_etat-des-lieux_v1.png) |
| S2 | SCH-02, la maquette virtuelle | [SCH-02_modele_maquette-vm_v1.drawio](projet_EEAR/S2/SCH-02_modele_maquette-vm_v1.drawio) · [SCH-02_corrige_maquette-virtuelle_v1.drawio](projet_EEAR/S2/SCH-02_corrige_maquette-virtuelle_v1.drawio) · [SCH-02_corrige_maquette-virtuelle_v1.png](projet_EEAR/S2/SCH-02_corrige_maquette-virtuelle_v1.png) |
| S3 | SCH-03, les partages et les droits | [SCH-03_modele_partages-et-droits_v1.drawio](projet_EEAR/S3/SCH-03_modele_partages-et-droits_v1.drawio) · [SCH-03_modele_partages-et-droits_v1.png](projet_EEAR/S3/SCH-03_modele_partages-et-droits_v1.png) · le corrigé : après le rendu du 13/12 |
| S4 | SCH-04, le DHCP et le DNS | [SCH-04_modele_dhcp-et-dns_v1.drawio](projet_EEAR/S4/SCH-04_modele_dhcp-et-dns_v1.drawio) · [SCH-04_modele_dhcp-et-dns_v1.png](projet_EEAR/S4/SCH-04_modele_dhcp-et-dns_v1.png) · le corrigé : après le rendu du 13/12 |

## Les machines virtuelles

Dans les [Releases](../../releases), colonne de droite. Chaque Release donne la VM, son empreinte SHA-256
pour vérifier le téléchargement, et la marche à suivre pour l'importer dans VirtualBox.

| Release | Fichiers | Pour |
|---|---|---|
| [J03_Ressources](../../releases/tag/J03_Ressources) | `SRV-DEB.ova`, `ALP-1.ova`, `SHA256SUMS` | Le laboratoire, à partir du J03 : le serveur Debian SRV-DEB et le poste Alpine ALP-1 |
| [S3_Ressources](../../releases/tag/S3_Ressources) | `SRV-DEB-S3.ova`, `SHA256SUMS` | Le devoir S3 du projet EEAR |
