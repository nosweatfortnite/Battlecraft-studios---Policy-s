<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Battlecraft-Studios | Policies</title>

  <style>
    * { margin:0; padding:0; box-sizing:border-box; font-family: "Segoe UI", Tahoma, sans-serif; }
    body{
      background: linear-gradient(135deg, #0f0f1a, #1a1a2e);
      color:#fff;
      line-height:1.6;
    }

    header{
      background: rgba(0,0,0,0.6);
      padding: 70px 20px;
      text-align:center;
      border-bottom: 2px solid #5da9ff;
    }
    header h1{ font-size: 3rem; letter-spacing: 2px; margin-bottom: 10px; }
    header p{ font-size: 1.2rem; color:#bcdcff; }

    main{
      max-width: 1100px;
      margin: 0 auto;
      padding: 50px 20px 70px;
    }

    .card{
      background: rgba(255,255,255,0.05);
      padding: 28px;
      border-radius: 15px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
    }

    .tabs{
      display:flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 18px;
    }

    .tab-btn{
      background: rgba(255,255,255,0.06);
      color: #dbeaff;
      border: 1px solid rgba(93,169,255,0.35);
      padding: 10px 14px;
      border-radius: 12px;
      cursor:pointer;
      transition: transform 0.15s ease, background 0.15s ease;
      font-weight: 600;
      user-select:none;
    }
    .tab-btn:hover{ transform: translateY(-1px); background: rgba(93,169,255,0.12); }
    .tab-btn[aria-selected="true"]{
      background: #5da9ff;
      color:#0a0a14;
      border-color: #5da9ff;
    }

    .panel{
      display:none;
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid rgba(255,255,255,0.08);
    }
    .panel.active{ display:block; }

    h2{
      color:#5da9ff;
      font-size: 2rem;
      margin: 10px 0 12px;
    }
    h3{
      color:#cfe6ff;
      font-size: 1.25rem;
      margin: 18px 0 10px;
    }
    p{ color:#e7f2ff; margin: 10px 0; }
    ul{ margin: 10px 0 10px 20px; }
    li{ margin: 8px 0; color:#e7f2ff; }
    .muted{ color:#bcdcff; }

    .pill{
      display:inline-block;
      padding: 3px 10px;
      border-radius: 999px;
      background: rgba(93,169,255,0.15);
      border: 1px solid rgba(93,169,255,0.35);
      color:#dbeaff;
      font-size: 0.9rem;
      margin-right: 8px;
      margin-top: 6px;
    }

    .table-wrap{
      overflow-x:auto;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.08);
      margin-top: 12px;
    }
    table{
      width:100%;
      border-collapse: collapse;
      min-width: 720px;
      background: rgba(0,0,0,0.18);
    }
    th, td{
      padding: 12px 12px;
      border-bottom: 1px solid rgba(255,255,255,0.08);
      vertical-align: top;
    }
    th{
      text-align:left;
      color:#cfe6ff;
      background: rgba(93,169,255,0.10);
      font-weight: 700;
    }
    td{ color:#e7f2ff; }
    tr:last-child td{ border-bottom:none; }

    .note{
      margin-top: 14px;
      padding: 12px 14px;
      border-radius: 12px;
      border: 1px solid rgba(255,255,255,0.10);
      background: rgba(255,255,255,0.04);
      color:#dbeaff;
    }

    footer{
      background:#0a0a14;
      text-align:center;
      padding: 25px;
      font-size: 0.9rem;
      color:#aaa;
    }
    footer span{ color:#5da9ff; }

    @media (max-width: 768px){
      header h1{ font-size: 2.2rem; }
      h2{ font-size: 1.6rem; }
      .tab-btn{ width: 100%; text-align:center; }
    }
  </style>
</head>

<body>
  <header>
    <h1>Battlecraft-Studios</h1>
    <p>Creative Gaming Filming & Production</p>
  </header>

  <main>
    <div class="card">
      <div class="tabs" role="tablist" aria-label="Policies tabs">
        <button class="tab-btn" role="tab" id="tab-community" aria-controls="panel-community" aria-selected="true" data-tab="community">
          Community Policy
        </button>
        <button class="tab-btn" role="tab" id="tab-sanctions" aria-controls="panel-sanctions" aria-selected="false" data-tab="sanctions">
          Sanction Policy
        </button>
        <button class="tab-btn" role="tab" id="tab-privacy" aria-controls="panel-privacy" aria-selected="false" data-tab="privacy">
          Privacy Policy
        </button>
      </div>

      <!-- COMMUNITY POLICY -->
      <section class="panel active" id="panel-community" role="tabpanel" aria-labelledby="tab-community">
        <h2>📜 Community Policy</h2>
        <p class="muted">
          These rules apply across Battlecraft-Studios spaces (Discord, ERLC sessions, Fortnite/Roblox filming, and related community areas).
          By participating, you agree to follow this policy.
        </p>

        <h3>1) Respect & Conduct</h3>
        <ul>
          <li>Be respectful. No harassment, bullying, intimidation, or targeted abuse.</li>
          <li>No hate speech, discrimination, or slurs (race, ethnicity, nationality, religion, gender, sexuality, disability, etc.).</li>
          <li>No threats, doxxing, or encouraging harm.</li>
        </ul>

        <h3>2) Appropriate Content</h3>
        <ul>
          <li>No NSFW/sexual content, extreme gore, or disturbing content.</li>
          <li>No illegal content, fraud/scams, or instructions for wrongdoing.</li>
          <li>Keep topics appropriate for a gaming & production community.</li>
        </ul>

        <h3>3) Cheating, Exploits & Disruption</h3>
        <ul>
          <li>No cheating, exploiting, or bypassing rules in ERLC/Fortnite/Roblox.</li>
          <li>No griefing, trolling, or intentionally ruining filming sessions.</li>
          <li>No sharing or requesting hacks, exploits, or unauthorized tools.</li>
        </ul>

        <h3>4) Spam & Advertising</h3>
        <ul>
          <li>No spam, mass mentions, or disruptive message flooding.</li>
          <li>No advertising/self-promo without staff permission.</li>
        </ul>

        <h3>5) Staff Direction</h3>
        <ul>
          <li>Follow staff instructions during events and filming.</li>
          <li>Trying to evade punishments (alts, rejoining to bypass a mute/ban) may escalate sanctions.</li>
        </ul>

        <h3>6) Safety & Privacy</h3>
        <ul>
          <li>Don’t share personal information (yours or others).</li>
          <li>If you’re unsure whether something is allowed, ask staff.</li>
        </ul>

        <div class="note">
          <span class="pill">Tip</span>
          If you believe a staff action was unfair, use your official appeal process.
        </div>
      </section>

      <!-- SANCTION POLICY -->
      <section class="panel" id="panel-sanctions" role="tabpanel" aria-labelledby="tab-sanctions">
        <h2>⚖️ Sanction Policy</h2>
        <p class="muted">
          Sanctions are applied to keep the community safe and fair. Staff may skip steps for severe behavior (e.g., hate speech, threats, doxxing).
        </p>

        <div class="table-wrap" role="region" aria-label="Sanction table">
          <table>
            <thead>
              <tr>
                <th style="width:160px;">Level</th>
                <th>Action</th>
                <th>Typical Reasons</th>
                <th>Typical Duration</th>
              </tr>
            </thead>
            <tbody>
              <tr>
                <td><strong>Sanction 1</strong><br><span class="muted">Warning 1</span></td>
                <td>Formal warning + guidance</td>
                <td>Minor spam, minor disrespect, off-topic disruption, first-time rule break</td>
                <td>Recorded for staff review</td>
              </tr>
              <tr>
                <td><strong>Sanction 2</strong><br><span class="muted">Warning 2</span></td>
                <td>Final warning + possible temporary restrictions</td>
                <td>Repeated minor issues, ignoring staff instructions, continued disruption</td>
                <td>Recorded + may include short cooldown</td>
              </tr>
              <tr>
                <td><strong>Sanction 3</strong><br><span class="muted">Mute</span></td>
                <td>Temporary mute</td>
                <td>Harassment-lite, persistent spam, toxicity, repeated rule breaks</td>
                <td>30 minutes – 7 days (based on severity)</td>
              </tr>
              <tr>
                <td><strong>Sanction 4</strong><br><span class="muted">Kick/Removal</span></td>
                <td>Removal from session/server</td>
                <td>Disrupting filming, refusing staff direction, escalating conflict</td>
                <td>Immediate; may be paired with mute</td>
              </tr>
              <tr>
                <td><strong>Sanction 5</strong><br><span class="muted">Temporary Ban</span></td>
                <td>Temporary community/server ban</td>
                <td>Serious harassment, hate speech (non-extreme), threats, ban evasion attempts</td>
                <td>1 day – 30 days</td>
              </tr>
              <tr>
                <td><strong>Sanction 6</strong><br><span class="muted">Permanent Ban</span></td>
                <td>Permanent removal</td>
                <td>Doxxing, serious threats, extreme hate speech, repeated severe violations</td>
                <td>Permanent (appeal may be available)</td>
              </tr>
            </tbody>
          </table>
        </div>

        <h3>How Staff Decide Sanctions</h3>
        <ul>
          <li>Severity and impact of the behavior</li>
          <li>Intent and cooperation with staff</li>
          <li>Prior history (warnings, mutes, bans)</li>
          <li>Evidence quality (logs, screenshots, clips)</li>
        </ul>

        <div class="note">
          <span class="pill">Note</span>
          Staff may apply immediate higher sanctions for serious incidents. Appeals can be submitted using your community appeal process.
        </div>
      </section>

      <!-- PRIVACY POLICY -->
      <section class="panel" id="panel-privacy" role="tabpanel" aria-labelledby="tab-privacy">
        <h2>🔒 Privacy Policy</h2>
        <p class="muted">
          This policy explains what information Battlecraft-Studios may collect, how it’s used, and your choices.
          This is a community policy (not legal advice).
        </p>

        <h3>What We Collect</h3>
        <ul>
          <li><strong>Discord information:</strong> username, user ID, messages you send in our server (as stored by Discord), and moderation logs.</li>
          <li><strong>Forms you submit:</strong> support tickets, staff applications, and appeals (including evidence links you provide).</li>
          <li><strong>Production/filming content:</strong> clips, screenshots, or recordings created during sessions (when applicable).</li>
        </ul>

        <h3>How We Use It</h3>
        <ul>
          <li>To provide support, handle tickets, and respond to enquiries.</li>
          <li>To moderate the community and enforce rules fairly.</li>
          <li>To improve community safety and event/filming coordination.</li>
        </ul>

        <h3>Sharing</h3>
        <ul>
          <li>We do <strong>not</strong> sell your personal information.</li>
          <li>We may share relevant info with staff for moderation, support, or investigations.</li>
          <li>We may disclose info if required to comply with applicable laws or platform rules.</li>
        </ul>

        <h3>Your Responsibilities</h3>
        <ul>
          <li>Do not submit sensitive personal information (real name, address, phone number, passwords).</li>
          <li>Only share evidence you have the right to share.</li>
        </ul>

        <h3>Retention</h3>
        <ul>
          <li>Tickets/appeals may be retained as long as needed for moderation and record-keeping.</li>
          <li>We may delete older records when no longer necessary, but some logs may remain in Discord records.</li>
        </ul>

        <h3>Your Choices</h3>
        <ul>
          <li>You can request clarification about what’s stored related to your tickets/appeals.</li>
          <li>You can request removal of certain submitted information where feasible (some moderation logs may be required for safety).</li>
        </ul>

        <div class="note">
          <span class="pill">Contact</span>
          For privacy questions, contact staff through your official support/ticket channel.
        </div>
      </section>
    </div>
  </main>

  <footer>
    © 2026 <span>Battlecraft-Studios</span> • All Rights Reserved
  </footer>

  <script>
    // Tab logic + URL hash support (e.g., #sanctions)
    const buttons = Array.from(document.querySelectorAll(".tab-btn"));
    const panels = {
      community: document.getElementById("panel-community"),
      sanctions: document.getElementById("panel-sanctions"),
      privacy: document.getElementById("panel-privacy"),
    };

    function setActive(tabName, pushHash = true){
      buttons.forEach(btn => {
        const isActive = btn.dataset.tab === tabName;
        btn.setAttribute("aria-selected", isActive ? "true" : "false");
      });
      Object.entries(panels).forEach(([name, el]) => {
        el.classList.toggle("active", name === tabName);
      });
      if (pushHash) location.hash = tabName;
    }

    buttons.forEach(btn => {
      btn.addEventListener("click", () => setActive(btn.dataset.tab));
    });

    // Load tab from URL hash if present
    const initial = (location.hash || "").replace("#","").trim();
    if (initial && panels[initial]) setActive(initial, false);
  </script>
</body>
</html>
