---
title: Studium Autopilot
wide: true
---

<section class="hero">
  <span class="hero-eyebrow">Universität Tübingen · 50+ Studiengänge</span>
  <h1>Dein Studium an einem Ort.</h1>
  <p class="hero-lead">
    Mit einem Uni-Login bringt Studium Autopilot deine ILIAS-Unterlagen, Stundenplan, Fristen, Prüfungen, Noten,
    Karteikarten, Mensa und Uni-Mail zusammen — für iPhone, iPad, Mac und Windows (mit Android aus demselben Code).
  </p>
  <div class="cta-row">
    <a class="btn btn-primary" href="https://apps.apple.com/de/app/studium-autopilot/id6833452900">App Store (iPhone, iPad, Mac)</a>
    <a class="btn btn-primary" href="https://apps.microsoft.com/detail/9N57V0SJNNWD">Microsoft Store (Windows)</a>
    <a class="btn btn-secondary" href="https://github.com/studium-autopilot/app">Quellcode auf GitHub</a>
  </div>
  <p class="hero-note">
    Kein Konto, keine Werbung, kein Tracking. Ohne Uni-Login ausprobieren: Benutzername <code>demo</code>, beliebiges Passwort.
  </p>
</section>

<div class="media-frame">
  <img src="{{ '/assets/screens.png' | relative_url }}" alt="Vier iPhone-Bildschirme der App: Heute mit Frist, Pr�fung, ECTS und Stundenplan; KI-Assistent �ber MCP; Pr�fungen mit Zeitachse und Mitteilungen; Studienverlauf bis zum Abschluss" />
</div>

<section class="section">
  <div class="section-head">
    <h2>Was die App kann</h2>
    <p>
      Enthält Modulhandbücher und Prüfungsordnungen für über 50 Studiengänge aus 16 Fachbereichen (Bachelor, Master,
      Lehramt, Nebenfach) — und funktioniert auch für jeden weiteren Studiengang an der Universität Tübingen.
    </p>
  </div>
  <div class="grid">
    <article class="card">
      <h3>Unterlagen aus ILIAS</h3>
      <p>Lädt alle Kursdateien in genau derselben Ordnerstruktur wie in ILIAS in deine Dateien-App oder deinen Explorer. Bearbeitungen in GoodNotes &amp; Co. bleiben erhalten; neue Fassungen zeigen, welche Seiten sich geändert haben.</p>
    </article>
    <article class="card">
      <h3>Termine &amp; Woche</h3>
      <p>Stundenplan aus Alma, Abgabefristen aus ILIAS, Prüfungsphasen, Ausfälle und Raumwechsel auf einen Blick — mit lokalen Erinnerungen und Sperrbildschirm-Widgets.</p>
    </article>
    <article class="card">
      <h3>Studium, Noten &amp; ECTS</h3>
      <p>Dein kompletter Studienverlauf mit Prüfungsordnungs-Bereichen, Orientierungsprüfung, ECTS-Fortschritt und Zielnoten-Rechner.</p>
    </article>
    <article class="card">
      <h3>Lernen mit FSRS-6</h3>
      <p>Karteikarten mit wissenschaftlicher Wiederholungsplanung (FSRS-6) und ein Lernplan pro Modul, der zeigt, was heute dran ist.</p>
    </article>
    <article class="card">
      <h3>Postfach, Mensa &amp; Campus</h3>
      <p>Dein Uni-Postfach direkt per IMAP/SMTP lesen, beantworten und Anhänge öffnen — dazu die aktuellen Mensa-Speisepläne sowie Anlaufstellen und Kontakte.</p>
    </article>
    <article class="card">
      <h3>Optional, nur nach Zustimmung</h3>
      <p>Verbinde deinen eigenen KI-Assistenten (Claude, ChatGPT &amp; Co.) über MCP, gleiche deine Geräte Ende-zu-Ende-verschlüsselt ab oder spiegle Unterlagen auf deinen eigenen WebDAV-Server.</p>
    </article>
  </div>
</section>

<section class="section">
  <div class="section-head">
    <h2>So funktioniert es</h2>
    <p>
      Öffentliche Uni-Termine prüft stündlich eine automatische Pipeline und veröffentlicht sie offen als JSON in
      <a href="https://github.com/studium-autopilot/ecoba-daten">ecoba-daten</a>. Alles Persönliche (ILIAS, Alma,
      Uni-Mail) holt die App direkt auf deinem Gerät — ohne Server dazwischen und ohne KI.
    </p>
  </div>
  <div class="media-frame">
    <img src="{{ '/assets/quellen.png' | relative_url }}" alt="Architektur-Diagramm: Öffentliche Uni-Quellen laufen über einen stündlichen Abgleich mit KI-, Regel- und Datenschutzprüfung als offenes JSON in die App; ILIAS, Alma und Uni-Mail kommen direkt vom Gerät ohne KI." />
  </div>
  <div class="promises">
    <article class="card">
      <h3>Nichts geht verloren</h3>
      <p>Alles, was eine ILIAS- oder Alma-Seite anbietet, erscheint in der App oder als direkter Link dorthin — nie still verschluckt.</p>
    </article>
    <article class="card">
      <h3>Echte Dateien an ihrem Ort</h3>
      <p>Deine Unterlagen liegen als echte Dateien in der Dateien-App bzw. im Explorer. Änderungen anderer Apps werden beim Abgleich nie überschrieben.</p>
    </article>
    <article class="card">
      <h3>Dein Passwort bleibt bei der Uni</h3>
      <p>Es liegt verschlüsselt im Schlüsselbund bzw. Windows-Tresor und geht ausschließlich über geprüfte TLS-Verbindungen an die Server der Universität.</p>
    </article>
  </div>
</section>
