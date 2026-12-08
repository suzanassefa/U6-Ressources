# U6 — Les ressources

Les fichiers des TP du module U6, administration des systèmes et des réseaux ont une archive par journée, et les machines virtuelles sont dans les Releases. 

Aucun compte n'est nécessaire pour télécharger.

## Télécharger une archive

Cliquez sur l'archive de la journée, dans le tableau ci-dessous : le téléchargement démarre.

| Journée | Archive |
|---|---|
| J01 — Les réseaux et l'adressage IPv4 | [J01.zip](../../raw/main/J01.zip) |
| J02 — La virtualisation et le laboratoire | [J02.zip](../../raw/main/J02.zip) |
| J03 — Linux : le système, les droits et le réseau | [J03.zip](../../raw/main/J03.zip) |
| J04 — DHCP et DNS | [J04.zip](../../raw/main/J04.zip) |
| J05 — La révision et l'épreuve E6 | [J05.zip](../../raw/main/J05.zip) |

## J01 — Les réseaux et l'adressage IPv4

| Fichier | Ce que c'est |
|---|---|
| `exercice0.pkt` à `exercice3_corrige.pkt` | Packet Tracer, exercice 0 à 3 |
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

Une archive par devoir : le modèle du schéma, et le schéma corrigé une fois le devoir rendu. Cliquez sur
l'archive : le téléchargement démarre. Décompressez-la, puis ouvrez le `.drawio` dans draw.io :
**Fichier → Ouvrir depuis → Appareil**.

| Devoir | Schéma | Archive | Ce qu'elle contient |
|---|---|---|---|
| S1 | SCH-01, l'état des lieux | [S1.zip](../../raw/main/projet_EEAR/S1.zip) | `SCH-00_etat-des-lieux_EEAR_v1.drawio` · `SCH-01_modele_etat-des-lieux_v1.drawio` · `SCH-01_corrige_etat-des-lieux_v1.drawio` · `SCH-01_corrige_etat-des-lieux_v1.png` |
| S2 | SCH-02, la maquette virtuelle | [S2.zip](../../raw/main/projet_EEAR/S2.zip) | `SCH-02_modele_maquette-vm_v1.drawio` · `SCH-02_corrige_maquette-virtuelle_v1.drawio` · `SCH-02_corrige_maquette-virtuelle_v1.png` |
| S3 | SCH-03, les partages et les droits | [S3.zip](../../raw/main/projet_EEAR/S3.zip) | `SCH-03_modele_partages-et-droits_v1.drawio` · `SCH-03_modele_partages-et-droits_v1.png` · le corrigé : après le rendu du 13/12 |
| S4 | SCH-04, le DHCP et le DNS | [S4.zip](../../raw/main/projet_EEAR/S4.zip) | `SCH-04_modele_dhcp-et-dns_v1.drawio` · `SCH-04_modele_dhcp-et-dns_v1.png` · le corrigé : après le rendu du 13/12 |

## Les machines virtuelles

Toutes dans une seule Release, [VM](../../releases/tag/VM), colonne de droite. La Release donne
l'empreinte de chacune, pour vérifier le téléchargement, et la marche à suivre pour l'importer dans VirtualBox.

| VM | Séance | Ce que c'est | Taille |
|---|---|---|---|
| [SRV-DEB.ova](../../releases/download/VM/SRV-DEB.ova) | J03 | Le serveur Debian du laboratoire | 636 Mo |
| [ALP-1.ova](../../releases/download/VM/ALP-1.ova) | J03 | Le poste client Alpine du laboratoire | 73 Mo |
| [SRV-DEB-S3.ova](../../releases/download/VM/SRV-DEB-S3.ova) | S3 | Le serveur d'EEAR du devoir S3 | 657 Mo |
| [SRV-DEB-S4.ova](../../releases/download/VM/SRV-DEB-S4.ova) | S4 | Le serveur d'EEAR du devoir S4 | 644 Mo |
| [SRV-DEB-ET1.ova](../../releases/download/VM/SRV-DEB-ET1.ova) | ET1 | Le serveur d'EEAR de l'examen type ET1 | 648 Mo |
