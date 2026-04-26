# 🌐 Lab réseau - NAT (Accès Internet)

---

## 🎯 Objectif

Permettre à un réseau interne d’accéder à Internet grâce au NAT (Network Address Translation).

---

## 🧱 Topologie

* 2 PC
* 1 switch
* 1 routeur (NAT)
* 1 routeur (Internet)

👉 Schéma du réseau :

![Topologie réseau](topologie-nat.png)

---

## 🌐 Plan d’adressage

### Réseau interne

* PC1 : 192.168.1.10 /24
* PC2 : 192.168.1.20 /24
* Passerelle : 192.168.1.1

---

### Réseau externe

* Routeur NAT : 200.0.0.1
* Routeur Internet : 200.0.0.2

---

## ⚙️ Configuration

### 🔹 Routeur NAT

#### Interface LAN

interface g0/0/0
ip address 192.168.1.1 255.255.255.0
no shutdown

---

#### Interface WAN

interface g0/0/1
ip address 200.0.0.1 255.255.255.0
no shutdown

---

### 🔹 Configuration NAT

interface g0/0/0
ip nat inside

interface g0/0/1
ip nat outside

access-list 1 permit 192.168.1.0 0.0.0.255

ip nat inside source list 1 interface g0/0/1 overload

---

### 🔹 Route par défaut

ip route 0.0.0.0 0.0.0.0 200.0.0.2

---

### 🔹 Routeur Internet

interface g0/0/0
ip address 200.0.0.2 255.255.255.0
no shutdown

---

## 🧪 Tests

### 🔹 Test de connectivité

* Ping vers Internet (200.0.0.2)
  ✔ Fonctionnel

👉 Résultat :

![Test ping NAT](test-ping-nat.png)

---

### 🔹 Vérification du NAT

👉 Commande :

show ip nat translations

👉 Résultat :

![NAT translations](nat-translations.png)

---

## ❗ Problèmes rencontrés

* Utilisation du cloud Packet Tracer
  → difficile à configurer et non adapté

---

## 🔧 Solution

* Utilisation d’un second routeur pour simuler Internet
  → fonctionnement stable et compréhensible

---

## 📈 Résultat

Le réseau interne accède à Internet grâce au NAT.

---

## 💼 Utilité en entreprise

* Permettre l’accès Internet depuis un réseau interne
* Utiliser une seule IP publique pour plusieurs machines
* Améliorer la sécurité
* Gérer les flux sortants

---

## 🧠 Résumé simple

IP privée → non routable sur Internet
NAT → traduction vers IP publique

---

## 📁 Fichiers

* lab-nat-acces-internet.pkt
* topologie-nat.png
* test-ping-nat.png
* nat-translations.png

---

## 🧾 Sources / outils utilisés

* Cisco Packet Tracer
* Cisco IOS CLI
* Documentation personnelle issue du lab
