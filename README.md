# JeeAlexa — Plugin Jeedom

[![Jeedom Compatibility](https://img.shields.io/badge/Jeedom-v4.2%2B-24b35b.svg)](https://www.jeedom.com)
[![Version](https://img.shields.io/badge/version-1.0.0--beta.1-00CAFA.svg)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs)
[![Languages](https://img.shields.io/badge/lang-fr__FR%20%7C%20en__US%20%7C%20es__ES-informational.svg)](#jeealexa--plugin-jeedom)
[![License: GPL](https://img.shields.io/badge/License-GPL-blue.svg)](LICENSE)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support_My_Work-FF5E5B?style=flat&logo=ko-fi&logoColor=white)](https://ko-fi.com/fjleon)

🌐 **Languages / Langues / Idiomas :** [🇫🇷 Français](#-français) • [🇬🇧 English](#-english) • [🇪🇸 Español](#-español)

📚 **Documentation publique / Public Documentation / Documentación pública (`plugin-jeealexa-docs`) :**
- 🇫🇷 [Documentation (fr_FR)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/fr_FR/index.md) • [Changelog (fr_FR)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/fr_FR/changelog.md)
- 🇬🇧 [Documentation (en_US)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/en_US/index.md) • [Changelog (en_US)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/en_US/changelog.md)
- 🇪🇸 [Documentación (es_ES)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/es_ES/index.md) • [Changelog (es_ES)](https://github.com/FranciscoJoseLeon/plugin-jeealexa-docs/blob/main/docs/es_ES/changelog.md)

---

## 🇫🇷 Français

Plugin d'intégration native pour les appareils **Amazon Echo et Alexa** dans **Jeedom v4.2+**, basé sur la bibliothèque asynchrone moderne [`aioamazondevices`](https://github.com/chemelli74/aioamazondevices) avec prise en charge du protocole push temps réel **HTTP/2 d'Amazon AVS** et une interface moderne Slate + Cyan (`#00CAFA`).

### 🚀 Fonctionnalités principales

- **Interface modulaire en 2 niveaux** : barre d'état en direct (démon, HTTP/2 Push, appareils connectés, version `aioamazondevices`), recherche instantanée, filtres rapides (Echo, groupes WHA, capteurs, hors ligne) et cartes groupées par type.
- **Gestionnaire de Routines Alexa** : tableau interactif avec recherche, filtre d'état, déclencheurs lisibles, exécution directe et copie du nom pour les scénarios.
- **Centre d'Historique et d'Activité** : file circulaire des 200 derniers événements temps réel (voix, multimédia, DND, notifications, système) avec copie rapide des phrases vocales.
- **Panneau Alarmes, Minuteurs et Rappels** : vue chronologique unifiée avec libellés (`next_*_label`) et création/suppression de rappels.
- **Studio TTS / SSML** : éditeur visuel avec boutons SSML (`<break>`, `<emphasis>`, `<prosody>`), test en direct et générateur de code pour scénarios Jeedom.
- **Panneau Santé et Diagnostic** : état du démon, port REST, session Amazon, stream HTTP/2 Push et dernières erreurs du démon.
- **Commandes avancées & Mode Ask** : commandes ordonnées par blocs logiques, contrôle d'écran Echo Show (`display_on`/`display_off`), volume de notifications, `last_response` et mode interactif `ask`.

### 🛠️ Installation depuis GitHub dans Jeedom

1. Dans Jeedom, allez dans **Plugins → Gestion des plugins → Ajouter un plugin depuis GitHub** :
   - **ID logique du plugin** : `jeealexa`
   - **Utilisateur ou organisation** : `FranciscoJoseLeon`
   - **Nom du dépôt** : `plugin-jeealexa`
   - **Branche** : `beta` (ou `main`)
2. Activez le plugin et installez les **Dépendances** (Python 3 + environnement virtuel).
3. Configurez votre domaine Amazon, connectez-vous via **Connexion Amazon**, démarrez le **Démon**, puis cliquez sur **Synchroniser**.

### ⚖️ Avertissement

Ce plugin est un projet communautaire open source sous licence **GPL**, non affilié ni approuvé par Amazon.com, Inc. ou Jeedom SAS. Fourni « tel quel », sans garantie.

---

## 🇬🇧 English

Native integration plugin for **Amazon Echo and Alexa** devices in **Jeedom v4.2+**, powered by [`aioamazondevices`](https://github.com/chemelli74/aioamazondevices) with **Amazon AVS HTTP/2** real-time push support and a modern Slate + Cyan (`#00CAFA`) interface.

### 🚀 Key Features

- **2-Level Modular Interface**: live status bar (daemon, HTTP/2 Push, online devices, `aioamazondevices` version), instant search, quick type filters (Echo, WHA groups, sensors, offline), and grouped device cards.
- **Alexa Routines Manager**: searchable table with status filter, human-readable triggers, one-click execution, and routine name copy for Scenarios.
- **Activity & History Center**: circular buffer of the last 200 real-time events (voice, media, DND, notifications, system) with one-click voice phrase copy.
- **Alarms, Timers & Reminders Panel**: unified chronological view with real-time labels (`next_*_label`) and reminder creation/deletion.
- **TTS / SSML Studio**: visual editor with SSML quick-insert buttons, live device testing, and ready-to-paste Jeedom Scenario code.
- **Health & Diagnostics Panel**: daemon status, REST port, Amazon session, HTTP/2 Push status, and recent daemon warnings/errors.
- **Advanced Commands & Ask Mode**: logically ordered commands, Echo Show display controls (`display_on`/`display_off`), notification volume, `last_response`, and interactive `ask` mode.

### 🛠️ Installation from GitHub in Jeedom

1. In Jeedom, go to **Plugins → Plugin Management → Add plugin from GitHub**:
   - **Plugin logical ID**: `jeealexa`
   - **User or organization**: `FranciscoJoseLeon`
   - **Repository name**: `plugin-jeealexa`
   - **Branch**: `beta` (or `main`)
2. Activate the plugin and install **Dependencies** (Python 3 + virtual environment).
3. Select your Amazon domain, sign in with **Connect with Amazon**, start the **Daemon**, and click **Synchronize**.

### ⚖️ Disclaimer

This plugin is an independent open-source community project licensed under **GPL**, not affiliated with or endorsed by Amazon.com, Inc. or Jeedom SAS. Provided "AS IS" without warranty of any kind.

---

## 🇪🇸 Español

Plugin de integración nativa para dispositivos **Amazon Echo y Alexa** en **Jeedom v4.2+**, basado en la librería asíncrona moderna [`aioamazondevices`](https://github.com/chemelli74/aioamazondevices) con soporte para eventos push en tiempo real **HTTP/2 de Amazon AVS** e interfaz moderna Slate oscuro + acento cyan (`#00CAFA`).

### 🚀 Características principales

- **Pantalla principal modular en 2 niveles**: barra de estado en vivo (demonio, HTTP/2 Push, dispositivos en línea, versión de `aioamazondevices`), buscador instantáneo, filtros rápidos (Altavoces Echo, Grupos WHA, Sensores, Sin conexión) y tarjetas agrupadas por sección.
- **Gestor de Rutinas Alexa**: tabla con búsqueda, filtro Activas/Inactivas, disparadores legibles, ejecución directa en cualquier Echo y copia rápida para Escenarios.
- **Centro de Historial y Actividad**: cola circular de los últimos 200 eventos en tiempo real (voz, multimedia, No Molestar, alarmas/temporizadores, sistema) con copia de frases vocales para disparadores de Escenarios.
- **Panel de Alarmas, Temporizadores y Recordatorios**: vista cronológica unificada con etiquetas (`next_*_label`) y creación/eliminación de recordatorios.
- **Estudio TTS / SSML**: selector de dispositivo y modo (Normal, Susurro, Anuncio), botones rápidos SSML, prueba en vivo y bloque de código listo para Escenarios Jeedom.
- **Panel de Salud y Diagnóstico**: estado del demonio, puerto REST, sesión Amazon, estado del stream HTTP/2 Push y últimas advertencias/errores sin salir de la pantalla.
- **Comandos ordenados y Modo Ask**: comandos agrupados por bloques lógicos, ficha técnica del equipo con copia de serie y chips de capacidades, control de pantalla Echo Show (`display_on`/`display_off`), volumen de notificaciones, `last_response` y modo interactivo `ask`.

### 🛠️ Instalación desde GitHub en Jeedom

1. En Jeedom, ve a **Plugins → Gestión de plugins → Añadir un plugin desde GitHub**:
   - **ID lógico del plugin**: `jeealexa`
   - **Usuario u organización**: `FranciscoJoseLeon`
   - **Nombre del repositorio**: `plugin-jeealexa`
   - **Rama**: `beta` (o `main`)
2. Activa el plugin e instala las **Dependencias** (Python 3 + entorno virtual).
3. Elige tu dominio de Amazon, inicia sesión con **Conectar con Amazon**, arranca el **Demonio** y pulsa **Sincronizar**.

### ⚖️ Exención de responsabilidad

Este plugin es un proyecto comunitario de código abierto bajo licencia **GPL**, sin afiliación ni respaldo oficial de Amazon.com, Inc. ni de Jeedom SAS. Se entrega «tal cual», sin garantías.

---

Developed by **Francisco José León** ([@FranciscoJoseLeon](https://github.com/FranciscoJoseLeon))
