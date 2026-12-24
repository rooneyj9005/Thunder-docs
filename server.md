---
layout: default
title: Server Setup
description: Set up a Thunder server on Linux, Windows, or a Pterodactyl-compatible panel with the official scripts and published pack metadata.
---

<div class="container page-shell">
  <section class="card thunder-card page-intro mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Hosting</span>
      <h1 class="page-title mb-3">Server Setup</h1>
      <p class="page-lead mb-0">Want to host Thunder for your group? Here is how to get a server running without making a meal of it. Give the server at least 8 GB of memory, whichever route you take.</p>
    </div>
  </section>

  <section class="mb-4">
    <div class="row g-4">
      <div class="col-lg-4">
        <div class="card thunder-card h-100">
          <div class="card-body">
            <h2 class="card-title h4 mb-3">Panel hosting</h2>
            <p class="card-text mb-0">Use the published <code>pterodactyl.json</code> egg, keep the packwiz URL in place, and switch <code>Auto Update</code> on if you want the server to follow the published pack.</p>
          </div>
        </div>
      </div>
      <div class="col-lg-4">
        <div class="card thunder-card h-100">
          <div class="card-body">
            <h2 class="card-title h4 mb-3">Standalone Linux</h2>
            <p class="card-text mb-0">If you have <code>curl</code>, the Linux installer gets you most of the way there in one command and can fetch a local Temurin 21 runtime if Java is missing.</p>
          </div>
        </div>
      </div>
      <div class="col-lg-4">
        <div class="card thunder-card h-100">
          <div class="card-body">
            <h2 class="card-title h4 mb-3">Standalone Windows</h2>
            <p class="card-text mb-0">Run the PowerShell installer in an empty folder and it will even fetch Temurin 21 for you if Java is missing.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">The short version</span>
      <h2 class="section-title mb-3">The scripts do the boring bits for you</h2>
      <p class="page-lead mb-0">The official install and startup scripts fetch Forge, pull in <code>packwiz-installer-bootstrap</code>, and keep the server aligned with the published metadata. That means far less manual copying and far fewer "which mods do I need?" headaches.</p>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Pterodactyl and Pelican</span>
      <h2 class="section-title mb-4">Import the egg and let it get on with it</h2>
      <div class="row g-4">
        <div class="col-md-4">
          <div class="card thunder-card h-100">
            <div class="card-body">
              <span class="step-badge mb-3">1</span>
              <h3 class="card-title h4">Import the egg</h3>
              <p class="card-text mb-0">Download <code>pterodactyl.json</code> from the latest stable Thunder release and import it through your panel.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card thunder-card h-100">
            <div class="card-body">
              <span class="step-badge mb-3">2</span>
              <h3 class="card-title h4">Create the server</h3>
              <p class="card-text mb-0">Pick Java 21, keep the supplied packwiz URL, and allocate at least 8 GB of panel memory, with more if you expect a busy server. The startup script will derive a heap from that automatically unless you fill in <code>Exact JVM Memory</code>.</p>
            </div>
          </div>
        </div>
        <div class="col-md-4">
          <div class="card thunder-card h-100">
            <div class="card-body">
              <span class="step-badge mb-3">3</span>
              <h3 class="card-title h4">Start it</h3>
              <p class="card-text mb-0">The egg installs Forge and does the first pack sync. After that, startup leaves your mod set alone unless you switch <code>Auto Update</code> on.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Standalone Linux</span>
      <h2 class="section-title mb-3">Bootstrap a server with one command</h2>
      <p class="page-lead mb-3">You need <strong>curl</strong> and a normal Linux userspace with <strong>tar</strong> and <strong>gzip</strong>. If Java 17 or 21 is missing, the installer fetches a local Temurin 21 runtime for you.</p>
      <pre class="thunder-code mb-3"><code>mkdir thunder-server &amp;&amp; cd thunder-server &amp;&amp; curl -sSfL -O https://github.com/rooneyj9005/Thunder/releases/latest/download/install.sh -O https://github.com/rooneyj9005/Thunder/releases/latest/download/functions.sh &amp;&amp; bash install.sh</code></pre>
      <p class="muted-copy mb-0">Accept the EULA with <code>echo eula=true &gt; eula.txt</code>, then start the server with <code>bash startup.sh</code>. Left to itself the heap takes 75 per cent of whatever memory the script finds, and claims it at startup rather than creeping up on it over hours, so on a machine you share with anything else say what the server gets: <code>bash startup.sh --memory 8192</code> sizes the heap from a total allocation and holds back what the JVM needs outside it, while <code>bash startup.sh --jvm-memory 7168</code> pins the heap exactly.</p>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Standalone Windows</span>
      <h2 class="section-title mb-3">Run the PowerShell installer in an empty folder</h2>
      <p class="page-lead mb-3">If Java 17 or 21 is missing, the script downloads Temurin 21 automatically before installing the rest of the server.</p>
      <pre class="thunder-code mb-3"><code>Invoke-WebRequest -Uri https://github.com/rooneyj9005/Thunder/releases/latest/download/install.ps1 -OutFile install.ps1
Invoke-WebRequest -Uri https://github.com/rooneyj9005/Thunder/releases/latest/download/functions.ps1 -OutFile functions.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
Set-Content -LiteralPath eula.txt -Value "eula=true" -Encoding ASCII
powershell -ExecutionPolicy Bypass -File .\startup.ps1</code></pre>
      <p class="muted-copy mb-3">That gives you the same general flow as Linux without needing a separate Java install first. Memory behaves the same way, the same 75 per cent default included: put <code>-MemoryMiB 8192</code> on the end of the startup line to derive a heap from the total server allocation, or <code>-JvmMemoryMiB 7168</code> to pin the heap exactly.</p>
      <div class="thunder-callout">
        <p class="mb-0">A fresh Windows 10 or 11 refuses to run PowerShell scripts at all. That setting is yours and these commands leave it alone: <code>powershell -ExecutionPolicy Bypass -File</code> lets that one script run that one time. Without it each of them fails with "running scripts is disabled on this system".</p>
      </div>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Before you paste</span>
      <h2 class="section-title mb-3">What those commands actually run</h2>
      <p class="page-lead mb-3">Both standalone routes download a script and run it. It is the easy way, and anyone who takes security seriously will tell you not to do it: you would be running code you have not read, with whatever rights your shell has. For a modpack that is a fair trade as long as you can check what you are getting, here is all of it.</p>
      <ul class="list-copy mb-3">
        <li>The install script and the functions file beside it come from the latest Thunder release on GitHub. Both are copied straight out of <a href="{{ site.pack_repo_url }}">the pack repository</a>, where you can read them first. Nothing checks them on the way down beyond HTTPS.</li>
        <li><code>packwiz-installer-bootstrap</code>, the tool that fetches the pack, comes from its own GitHub release. It is pinned to one version and checked against a hash written into the script.</li>
        <li>Java is only fetched if the machine has neither 17 nor 21. It is Temurin 21 from Adoptium's GitHub releases, checked against the checksum Adoptium publishes for it.</li>
        <li>The Forge installer comes from Forge's own Maven, and nothing checks it. It goes on to fetch Minecraft from Mojang and its libraries from a mirror Forge picks, and checks each of those against its own list.</li>
        <li>The pack comes from <code>packwiz.thunder.john.rooney.scot</code>, which is GitHub Pages under its own domain. The mods come from Modrinth, three of them from CurseForge, and every file is checked against the hash the pack lists for it.</li>
      </ul>
      <p class="muted-copy mb-0">To read before you run, leave <code>&amp;&amp; bash install.sh</code> off the end of the Linux command: the two files download and nothing runs until you say so. On Windows, stop after the second line.</p>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Keeping up to date</span>
      <h2 class="section-title mb-3">Your server updates when you say so</h2>
      <p class="page-lead mb-3">Sync is off by default, so restarting will not change your mod set. No surprises mid-session.</p>
      <p class="muted-copy mb-3">To update once, run the bundled script from the server folder. On Linux that is <code>PACKWIZ_SIDE=server bash tools/update.sh</code>. On Windows it is <code>powershell -ExecutionPolicy Bypass -File .\tools\update.ps1 -PackwizSide server</code>.</p>
      <div class="thunder-callout">
        <p class="mb-0">To sync on every start instead, set <code>PACKWIZ_AUTO_UPDATE=true</code>, or switch <strong>Auto Update</strong> on in your panel. Players update separately: they download the new <code>.mrpack</code> and use <strong>Update from file</strong>.</p>
      </div>
    </div>
  </section>

  <section class="card thunder-card mb-4">
    <div class="card-body">
      <span class="section-eyebrow">Good to know</span>
      <h2 class="section-title mb-3">Where the metadata lives</h2>
      <p class="page-lead mb-0">The public docs live on <code>thunder.john.rooney.scot</code>, but the packwiz metadata itself is served separately from <code>packwiz.thunder.john.rooney.scot</code>. That split is deliberate. The docs explain things. The packwiz host keeps sync and update tooling pointed at a stable source.</p>
    </div>
  </section>

  <section class="card thunder-card">
    <div class="card-body">
      <span class="section-eyebrow">Packwiz behaviour</span>
      <h2 class="section-title mb-3">What it actually manages</h2>
      <p class="page-lead mb-3">Thunder uses exact indexed paths, not folder-wide management.</p>
      <ul class="list-copy mb-3">
        <li>If a specific path is listed in <code>index.toml</code>, packwiz can restore the pack version of that exact file on sync.</li>
        <li>If another file sits next to it but is not indexed, packwiz generally leaves that file alone.</li>
        <li>So "this folder contains managed files" is not the same thing as "everything in this folder belongs to the pack".</li>
        <li>Two indexed files are only ever written once: <code>servers.dat</code> and <code>config/logbegone.toml</code>. Sync leaves them alone after the first install, so your edits there survive updates.</li>
      </ul>
      <div class="thunder-callout">
        <p class="mb-0">If you disable updates and customise pack-managed files, you are effectively keeping a local fork. That can be perfectly reasonable, but it stops being the official pack state.</p>
      </div>
    </div>
  </section>
</div>
