<p align="center">
  <img src="assets/logo.png" alt="ZIEGLER Campus Offline" width="128" />
</p>

<h1 align="center">ZIEGLER Campus Offline</h1>

<p align="center">A single HTML file that opens a local workplace map for Albert Ziegler GmbH, Werk Giengen. No build step is in this repository.</p>

<p align="center">
  <a href="#readme-en"><img alt="English" src="https://img.shields.io/badge/English-EN-0F766E?style=for-the-badge" /></a>
  <a href="#readme-de"><img alt="Deutsch" src="https://img.shields.io/badge/Deutsch-DE-0F766E?style=for-the-badge" /></a>
  <a href="#readme-zh"><img alt="中文" src="https://img.shields.io/badge/%E4%B8%AD%E6%96%87-ZH-0F766E?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img alt="version" src="https://img.shields.io/badge/version-offline-0F172A?style=flat-square" />
  <img alt="status" src="https://img.shields.io/badge/status-internal-B45309?style=flat-square" />
</p>

<a id="readme-en"></a>

## English

### Overview

`ziegler-campus-offline.html` is a self-contained page. The document title is `ZIEGLER Campus · Offline`, and the page language is German. Styles and the application script are inlined. The stylesheet header identifies Tailwind CSS v4.3.3. The script is a bundled React application mounted on `#root`.

`window.__CAMPUS_BOOTSTRAP__` is set to `null` before the bundle runs. There is no `package.json`, no separate source tree, and no `LICENSE` file. The Tailwind notice inside the stylesheet is the library’s own MIT header, not a license for this repository.

The file includes sample workplace records (names and contact fields). Treat that content as internal sample data. This document does not repeat those values.

### What it does

The visible application, taken from strings in the bundle, is a German campus planner:

- A schematic site plan (`Lageplan`) of buildings. Buildings can be opened, renamed, and removed. A short code must be unique.
- Floors (`Etage`), including names such as Erdgeschoss, Obergeschoss, and Keller. Floors can be added, duplicated, deleted, and moved onto another building. A site-plan preview can show a small floor drawing.
- Floor objects are desks (`Tisch`), rooms (`Raum`), and areas (`Bereich`). Desks support a person (name, e-mail, phone, team), place kind (`Festplatz`, `Flexplatz`, shared), capacity, drag, 90-degree rotation, resize, copy, and delete. Multi-select alignment includes horizontal and vertical centering.
- Search covers person, phone, and building. Empty results use the label `Keine Treffer`.
- Floor canvas size can be changed (the dialog accepts 300–6000). Presets in the bundle are Klein 800×600, Standard 1200×800, Groß 1800×1200, and Hochformat 800×1200. Content can be scaled with the canvas or left at its previous size.
- A sample plan can replace the plan stored on the device (`Beispieldaten laden`). The dialog states that the current plan on this device is replaced.
- The page can print (`window.print()`).
- Four background styles are offered, with Chinese labels in the control (`灰蓝`, `蓝图`, `暖纸`, `深色`). The choice is stored in `localStorage` under `campus-bg-style`.
- Saving: the page writes to browser storage and can link a local HTML file through `showSaveFilePicker`, suggested name `ziegler-campus-offline.html`. The in-page text says direct file saving works only in Edge or Chrome, and that the embedded Teams view cannot do it. Ctrl+S (or Cmd+S) requests a save. A download path writes `ziegler-campus-offline.html`. The bundle also contains the filenames `ziegler-campus.json` and `ziegler-campus.html`.
- Status copy covers unsaved state, saving, file linked, file permission paused, and browser storage blocked.

This description stops at strings and calls present in the file. It does not add a server, accounts, or a booking engine.

### Repository layout

| Path | Role |
| --- | --- |
| `ziegler-campus-offline.html` | The whole application: markup, CSS, and the bundled script. |
| `README.md` | This file. |

### Requirements

A current browser that can open a local HTML file. Linking the page back to a file on disk uses the File System Access API; the page itself says that path is for Edge or Chrome. Other browsers can still use the download.

No Node.js toolchain is required to open the file, and none is provided.

### Quick start

Open `ziegler-campus-offline.html` in the browser (double-click, or File → Open). Edits stay in that browser profile unless you link a file or download a copy.

Do not commit or publish the file after it has been filled with real employee data. The download and the linked file are the same HTML document with plan data embedded.

### Notes

- There is no install command, port, or package script in this repository.
- If the browser blocks storage, the page tells the user to link a file or keep an offline copy. Closing the tab does not sync to a server; nothing in the file calls a backend.
- Sample people are already in the bundle. Review them before sharing the file.
- No `LICENSE` file is present.

<a id="readme-de"></a>

## Deutsch

### Überblick

`ziegler-campus-offline.html` ist eine in sich geschlossene Seite. Der Dokumenttitel lautet `ZIEGLER Campus · Offline`, die Seitensprache ist Deutsch. Stile und Anwendungsskript sind eingebettet. Der Stylesheet-Kopf nennt Tailwind CSS v4.3.3. Das Skript ist eine gebündelte React-Anwendung und hängt sich an `#root`.

Vor dem Bundle setzt die Seite `window.__CAMPUS_BOOTSTRAP__` auf `null`. Es gibt keine `package.json`, keinen getrennten Quellbaum und keine `LICENSE`-Datei. Der MIT-Hinweis im Stylesheet gehört zur Tailwind-Bibliothek und ist keine Lizenz für dieses Repository.

Die Datei enthält Beispielarbeitsplätze mit Namen und Kontaktdaten. Das sind interne Beispieldaten. Diese Beschreibung wiederholt die Werte nicht.

### Funktionsumfang

Die Oberfläche ist ein Campus-Planer auf Deutsch. Belegt ist, was als Text oder Aufruf im Bundle steht:

- Schematischer Lageplan der Gebäude. Gebäude lassen sich öffnen, umbenennen und entfernen. Das Kürzel muss eindeutig sein.
- Etagen, unter anderem mit Bezeichnungen wie Erdgeschoss, Obergeschoss und Keller. Etagen lassen sich anlegen, duplizieren, löschen und auf ein anderes Gebäude ziehen. Eine Vorschau kann einen kleinen Etagenplan im Lageplan zeigen.
- Objekte einer Etage sind Tische, Räume und Bereiche. An einem Tisch können Person (Name, E-Mail, Telefon, Team), Platzart (`Festplatz`, `Flexplatz`, shared) und Kapazität stehen. Tische lassen sich ziehen, in 90-Grad-Schritten drehen, in der Größe ändern, kopieren und löschen. Die Mehrfachauswahl kann unter anderem horizontal und vertikal zentrieren.
- Die Suche umfasst Person, Telefon und Gebäude. Ohne Treffer erscheint `Keine Treffer`.
- Die Planfläche einer Etage ist änderbar (der Dialog akzeptiert 300–6000). Voreinstellungen im Bundle: Klein 800×600, Standard 1200×800, Groß 1800×1200, Hochformat 800×1200. Der Inhalt kann mit skaliert oder in der bisherigen Größe belassen werden.
- Ein Beispielplan kann den auf diesem Gerät gespeicherten Plan ersetzen (`Beispieldaten laden`). Der Dialog sagt, dass der aktuelle Plan auf diesem Gerät ersetzt wird.
- Die Seite kann drucken (`window.print()`).
- Vier Hintergrundstile, in der Schaltfläche auf Chinesisch beschriftet (`灰蓝`, `蓝图`, `暖纸`, `深色`). Die Wahl liegt in `localStorage` unter `campus-bg-style`.
- Speichern: Die Seite schreibt in den Browserspeicher und kann über `showSaveFilePicker` eine lokale HTML-Datei verknüpfen, Vorschlagsname `ziegler-campus-offline.html`. Der Seitentext sagt, dass direktes Speichern in Dateien nur in Edge oder Chrome funktioniert und in der eingebetteten Teams-Ansicht nicht möglich ist. Strg+S bzw. Cmd+S löst das Speichern aus. Der Download schreibt `ziegler-campus-offline.html`. Im Bundle stehen außerdem die Dateinamen `ziegler-campus.json` und `ziegler-campus.html`.
- Statustexte decken ungespeichert, speichert, in Datei gespeichert, Dateiberechtigung pausiert und blockierten Browserspeicher ab.

Ein Server, Benutzerkonten oder eine Buchungslogik werden daraus nicht abgeleitet.

### Repository-Aufbau

| Pfad | Aufgabe |
| --- | --- |
| `ziegler-campus-offline.html` | Die gesamte Anwendung: Markup, CSS und das gebündelte Skript. |
| `README.md` | Diese Datei. |

### Voraussetzungen

Ein aktueller Browser, der eine lokale HTML-Datei öffnet. Das Zurückschreiben in eine Datei nutzt die File System Access API; die Seite selbst nennt dafür Edge oder Chrome. Andere Browser können den Download verwenden.

Node.js ist zum Öffnen nicht nötig und wird hier nicht mitgeliefert.

### Schnellstart

`ziegler-campus-offline.html` im Browser öffnen (Doppelklick oder Datei → Öffnen). Änderungen bleiben in diesem Browserprofil, bis eine Datei verknüpft oder eine Kopie heruntergeladen wird.

Die Datei nicht committen oder veröffentlichen, nachdem echte Personaldaten eingetragen wurden. Download und verknüpfte Datei sind dasselbe HTML-Dokument mit eingebetteten Plandaten.

### Hinweise

- In diesem Repository gibt es keinen Installationsbefehl, keinen Port und kein Paketskript.
- Blockiert der Browser den Speicher, weist die Seite auf eine Dateiverknüpfung oder eine Offline-Kopie hin. Beim Schließen des Tabs gibt es keinen Serverabgleich; die Datei ruft kein Backend auf.
- Beispielpersonen stecken bereits im Bundle. Vor dem Weitergeben prüfen.
- Eine `LICENSE`-Datei fehlt.

<a id="readme-zh"></a>

## 中文

### 概述

`ziegler-campus-offline.html` 是一份自包含页面。文档标题为 `ZIEGLER Campus · Offline`，页面语言为德语。样式和应用脚本都内联在文件中。样式表头部标明 Tailwind CSS v4.3.3。脚本是打包后的 React 应用，挂载到 `#root`。

打包脚本运行前，`window.__CAMPUS_BOOTSTRAP__` 被设为 `null`。仓库没有 `package.json`、独立源码目录或 `LICENSE` 文件。样式表里的 MIT 声明属于 Tailwind 库本身，不是本仓库的许可证。

文件内含示例工位记录（姓名和联系字段）。这些内容应视为内部示例数据。本文不抄录这些值。

### 功能说明

界面是德语的园区规划器。以下内容以打包文件中的文字和调用为依据：

- 建筑物的示意总平面（`Lageplan`）。可以打开、重命名和删除建筑。建筑缩写必须唯一。
- 楼层（`Etage`），名称包括底层、上层和地下室等。楼层可以新增、复制、删除，以及拖到另一栋建筑。总平面可以显示楼层缩略图。
- 楼层对象包括桌子（`Tisch`）、房间（`Raum`）和区域（`Bereich`）。桌子可填写人员（姓名、电子邮件、电话、团队）、位置类型（`Festplatz`、`Flexplatz`、shared）和容量，并支持拖动、每次 90 度旋转、缩放、复制和删除。多选对齐包含水平和垂直居中。
- 搜索范围为人、电话和建筑。无结果时显示 `Keine Treffer`。
- 楼层画布尺寸可改（对话框接受 300–6000）。包内预设为 Klein 800×600、Standard 1200×800、Groß 1800×1200、Hochformat 800×1200。内容可以随画布缩放，也可以保持原来的尺寸。
- 可以载入示例平面并替换本机已保存的平面（`Beispieldaten laden`）。对话框写明将替换此设备上的当前平面。
- 页面可以打印（`window.print()`）。
- 提供四种背景样式，控件上的标签是中文（`灰蓝`、`蓝图`、`暖纸`、`深色`）。选择保存在 `localStorage` 的 `campus-bg-style`。
- 保存：页面写入浏览器存储，并可通过 `showSaveFilePicker` 关联本地 HTML 文件，建议文件名为 `ziegler-campus-offline.html`。页面文字说明，直接写入文件仅适用于 Edge 或 Chrome，嵌入的 Teams 视图中不可用。Ctrl+S 或 Cmd+S 触发保存。下载会写出 `ziegler-campus-offline.html`。包内还有文件名 `ziegler-campus.json` 和 `ziegler-campus.html`。
- 状态文案覆盖未保存、正在保存、已写入文件、文件权限暂停，以及浏览器存储被阻止。

本文不据此推断服务器、账户或预订系统。

### 仓库结构

| 路径 | 作用 |
| --- | --- |
| `ziegler-campus-offline.html` | 整个应用：标记、CSS 和打包脚本。 |
| `README.md` | 本文件。 |

### 环境要求

能打开本地 HTML 的当前浏览器。把页面写回磁盘使用 File System Access API；页面自己说明该路径用于 Edge 或 Chrome。其他浏览器仍可使用下载。

打开文件不需要 Node.js，仓库也没有提供工具链。

### 快速开始

在浏览器中打开 `ziegler-campus-offline.html`（双击，或通过“打开文件”）。除非关联文件或下载副本，否则修改留在该浏览器配置中。

填入真实员工数据后，不要提交或公开发布该文件。下载文件和关联文件是嵌入了平面数据的同一份 HTML。

### 说明

- 本仓库没有安装命令、端口或包脚本。
- 若浏览器阻止存储，页面会提示关联文件或保留离线副本。关闭标签页不会同步到服务器；文件中没有后端调用。
- 示例人员已经在包内。分发前需要自行检查。
- 没有 `LICENSE` 文件。
