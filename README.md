# yasso-site-info  <div style="display:flex;align-items:center;gap:16px">
    <div class="equalizer" aria-hidden>
      <div class="bar"></div><div class="bar"></div><div class="bar"></div><div class="bar"></div>
    </div>
    <button class="neon-btn" onclick="downloadCard()">Download Card</button>
  </div>
</header>

<main>
  <div>
    <div class="card">
      <div style="display:flex;gap:18px;align-items:flex-start;flex-wrap:wrap">
        <div class="glow photo" style="flex:0 0 360px">
          <img src="st.jpg" alt="Yassin Photo" />
        </div>

        <div style="flex:1;min-width:220px">
          <div class="info-list">
            <div class="info-item">
              <div class="icon">N</div>
              <div>
                <div class="big">Yassin Ali Abdelgaffar</div>
                <div class="muted">Student - Second Preparatory (2D)</div>
              </div>
            </div>

            <div class="info-item">
              <div class="icon">📅</div>
              <div>
                <div class="big">5 November 2011</div>
                <div class="muted">Date of Birth</div>
              </div>
            </div>

            <div class="info-item">
              <div class="icon">🏫</div>
              <div>
                <div class="big">Misr Language School</div>
                <div class="muted">School</div>
              </div>
            </div>

            <div class="info-item">
              <div class="icon">📞</div>
              <div>
                <div class="big">01125480207</div>
                <div class="muted">Guardian Phone</div>
              </div>
            </div>

            <div class="info-item">
              <div class="icon">✉️</div>
              <div>
                <div class="big">yassinali100100@gmail.com</div>
                <div class="muted">Email</div>
              </div>
            </div>

          </div>
        </div>
      </div>

      <hr style="margin:18px 0;border:none;border-top:1px solid rgba(255,255,255,0.04)"/>

      <div style="display:flex;gap:14px;flex-wrap:wrap;align-items:center">
        <span class="pill">Hobbies: Robotics • Coding • Gaming</span>
        <span class="pill">Goals: Robotics Engineer</span>
        <span class="pill">Projects: Bluetooth Car • Snake Game</span>
      </div>
    </div>

    <!-- floating badge -->
    <div class="badge-float" style="pointer-events:none">
      <div class="badge" style="width:54px;height:54px"></div>
    </div>
  </div>

  <aside>
    <div class="quick-actions">
      <button class="neon-btn">Show Projects</button>
      <button class="neon-btn ghost">Contact Guardian</button>
      <button class="neon-btn" onclick="revealSecret()">Activate YASSO.EXE</button>
      <div class="card" style="padding:14px;text-align:center">
        <div style="font-weight:700;margin-bottom:6px">Fun Fact</div>
        <div class="muted">Yassin can build a robot faster than most people can make a sandwich 😎🤖</div>
      </div>
    </div>
  </aside>
</main>

<footer>
  Student Data 2025 &copy; — Built with ❤️ for presentation mode
</footer>
