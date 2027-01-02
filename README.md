![NethunterOS](assets/banner.svg)

# 🐉 NethunterOS v1.3.0

![Logo Kali NetHunter](images/nethunter-git-logo.png)

> Plateforme mobile de test de sécurité basée sur Kali NetHunter, documentée en français.

Kali NetHunter est une plateforme Android de test de pénétration, ciblant notamment Nexus et OnePlus, construite sur Kali Linux. Elle donne accès aux outils Kali, à une session VNC graphique via chroot, et à des fonctions spécialisées.

## 🧭 Sommaire
- [Installation](docs/INSTALLATION.md)
- [Utilisation](docs/UTILISATION.md)
- [Changelog](docs/CHANGELOG.md)

## 🏗️ Structure
- `nethunter-fs/` : système de fichiers Kali NetHunter
- `nethunter-installer/` : installateur
- `nethunter-rootless/` : édition sans root via Termux, interface KeX

## ❓ FAQ
- **Est-ce une ROM Android ?** Non, NetHunter s’installe par-dessus une image Android existante.
- **Documentation officielle** : https://www.kali.org/docs/nethunter/

> Usage légal uniquement, sur vos propres appareils et réseaux ou avec autorisation écrite.


## 🖼️ Captures

![Installation Rootless](images/010-NH-Rootless-Installation_Start.jpg)

![Interface KeX](images/020-NH-Rootless-KeX.jpg)


## 🐉 Noyaux NetHunter

Fork GitLab : https://gitlab.com/the-maddog/kali-nethunter-kernels · Officiel : https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-kernels


## 🔗 Projet officiel Kali NetHunter

- Officiel GitLab : https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-project
- Documentation : https://www.kali.org/docs/nethunter/
- Noyaux officiels : https://gitlab.com/kalilinux/nethunter/build-scripts/kali-nethunter-kernels

## 🧪 Isolation du laboratoire

- Réserver un SSID et un VLAN de laboratoire sans route vers le réseau domestique ni vers Internet, sauf fenêtre de mise à jour explicitement ouverte puis refermée.
- N'inscrire dans le périmètre de test que des appareils que l'on possède ou pour lesquels on dispose d'une autorisation écrite, avec leurs adresses MAC relevées à l'avance.
- Vérifier avant chaque session, depuis l'appareil de test, qu'aucune ressource hors périmètre n'est joignable.
- Conserver les journaux de session hors de l'appareil et les purger selon une durée définie, sans y inclure de données personnelles.
