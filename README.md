# Trainforfree<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Ready, Lincoln?</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <link
      href="https://fonts.googleapis.com/css2?family=Oswald:wght@200;300;400;500;600;700&display=swap"
      rel="stylesheet"
    />
    <link
      href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@100;200;300;400;500;600;700;800&display=swap"
      rel="stylesheet"
    />
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://code.iconify.design/iconify-icon/3.0.0/iconify-icon.min.js"></script>
    <style type="text/tailwindcss">
      @theme inline {
        --color-background: var(--background);
        --color-foreground: var(--foreground);
        --color-primary: var(--primary);
        --color-primary-foreground: var(--primary-foreground);
        --color-secondary: var(--secondary);
        --color-secondary-foreground: var(--secondary-foreground);
        --color-muted: var(--muted);
        --color-muted-foreground: var(--muted-foreground);
        --color-accent: var(--accent);
        --color-accent-foreground: var(--accent-foreground);
        --color-destructive: var(--destructive);
        --color-card: var(--card);
        --color-card-foreground: var(--card-foreground);
        --color-border: var(--border);
        --color-ball: var(--ball);
        --font-font-sans: var(--font-sans);
        --font-font-heading: var(--font-heading);
        --font-font-mono: var(--font-mono);
      }
      :root {
        --background: #0d0d0d;
        --foreground: #f4f4f5;
        --primary: #ccff00;
        --primary-foreground: #0d0d0d;
        --secondary: #1e293b;
        --secondary-foreground: #f8fafc;
        --muted: #18181b;
        --muted-foreground: #71717a;
        --accent: #ccff00;
        --accent-foreground: #0d0d0d;
        --destructive: #ef4444;
        --card: #121212;
        --card-foreground: #f4f4f5;
        --border: #27272a;
        --ball: #ff7a1a;
        --font-sans: "Space Grotesk";
        --font-heading: "Oswald";
        --font-mono: "JetBrains Mono";
        --radius: 0rem;
      }
      * { corner-shape: round; }
      iconify-icon:not([width]):not([height]) { display: inline-block; width: 1em; height: 1em; }
      *, *::before, *::after { scrollbar-width: none; -ms-overflow-style: none; }
      *::-webkit-scrollbar { display: none; }
      .view { display: none; }
      .view.active { display: block; }
      .tab-btn.active { color: var(--primary); background: var(--card); border-color: var(--border); }
      .tab-btn { color: var(--muted-foreground); }
      @keyframes pop { 0% { transform: scale(1); } 40% { transform: scale(1.15); } 100% { transform: scale(1); } }
      .pop { animation: pop 0.25s ease; }
      @keyframes slideUp { from { transform: translateY(16px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }
      .slide-up { animation: slideUp 0.35s ease; }
      input[type="text"], input[type="number"], select {
        background: var(--input, #18181b);
        border: 1px solid var(--border);
        color: var(--foreground);
      }
      input:focus, select:focus, button:focus-visible { outline: 2px solid var(--primary); outline-offset: 2px; }
    </style>
  </head>
  <body class="bg-background text-foreground font-sans">
    <div class="min-h-screen max-w-md mx-auto pb-28 selection:bg-primary selection:text-primary-foreground">

      <!-- ============ HEADER ============ -->
      <header class="p-6 pb-4 flex items-center justify-between">
        <div>
          <p id="header-date" class="text-sm font-mono text-muted-foreground uppercase tracking-widest"></p>
          <h1 id="header-title" class="text-4xl font-heading uppercase tracking-tight mt-1">Ready, Lincoln?</h1>
        </div>
        <div class="size-14 border border-border overflow-hidden shrink-0 bg-card flex items-center justify-center">
          <iconify-icon icon="ph:user-bold" class="text-2xl text-muted-foreground"></iconify-icon>
        </div>
      </header>

      <!-- ============ HOME VIEW ============ -->
      <main id="view-home" class="view active">
        <section class="px-6 py-2">
          <div class="grid grid-cols-3 gap-3">
            <div class="bg-card border border-border p-4 flex flex-col justify-between aspect-square">
              <iconify-icon icon="ph:fire" class="text-2xl text-primary"></iconify-icon>
              <div class="mt-4">
                <p id="stat-kcal" class="text-2xl font-mono font-bold tracking-tight">850</p>
                <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">KCAL</p>
              </div>
            </div>
            <div class="bg-card border border-border p-4 flex flex-col justify-between aspect-square">
              <iconify-icon icon="ph:timer" class="text-2xl text-primary"></iconify-icon>
              <div class="mt-4">
                <p id="stat-min" class="text-2xl font-mono font-bold tracking-tight">45</p>
                <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">MIN</p>
              </div>
            </div>
            <div class="bg-card border border-border p-4 flex flex-col justify-between aspect-square">
              <iconify-icon icon="ph:steps" class="text-2xl text-primary"></iconify-icon>
              <div class="mt-4">
                <p id="stat-steps" class="text-2xl font-mono font-bold tracking-tight">6.2k</p>
                <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">STEPS</p>
              </div>
            </div>
          </div>
        </section>

        <section class="px-6 py-4 mt-2">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Up Next</h2>
          <div class="bg-card border border-border border-t-[3px] border-t-[#d946ef] p-5 relative overflow-hidden">
            <div class="flex justify-between items-start mb-6">
              <div>
                <h3 class="text-3xl font-heading uppercase tracking-tight">Heavy Push Day</h3>
                <p class="text-sm text-muted-foreground mt-1 flex items-center gap-2 font-mono">
                  <iconify-icon icon="ph:barbell" class="text-lg"></iconify-icon> STR • 60 MIN
                </p>
              </div>
              <button onclick="completeUpNext()" class="bg-primary text-primary-foreground font-heading text-lg uppercase tracking-wider px-6 py-2 hover:bg-primary/90 transition-colors">
                Start
              </button>
            </div>
            <div class="flex flex-wrap gap-2">
              <span class="text-xs font-mono bg-background border border-border px-2 py-1">BENCH PRESS</span>
              <span class="text-xs font-mono bg-background border border-border px-2 py-1">OHP</span>
              <span class="text-xs font-mono bg-background border border-border px-2 py-1 text-muted-foreground">+3 MORE</span>
            </div>
          </div>
        </section>

        <section class="px-6 py-4">
          <button onclick="switchTab('ball')" class="w-full text-left bg-card border border-border border-t-[3px] p-5 flex items-center justify-between" style="border-top-color: var(--ball);">
            <div>
              <p class="text-xs font-mono text-muted-foreground uppercase tracking-widest mb-1">Basketball</p>
              <h3 class="text-2xl font-heading uppercase tracking-tight">Log a Game</h3>
              <p id="home-ball-summary" class="text-sm text-muted-foreground font-mono mt-1">No games logged yet</p>
            </div>
            <iconify-icon icon="ph:basketball-fill" class="text-4xl" style="color: var(--ball);"></iconify-icon>
          </button>
        </section>

        <section class="px-6 py-4">
          <div class="flex justify-between items-end mb-3">
            <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground">Weekly Target</h2>
            <span id="week-progress-label" class="text-xs font-mono text-primary">3 / 5 DAYS</span>
          </div>
          <div id="week-bars" class="flex gap-2"></div>
        </section>

        <section class="px-6 py-4">
          <div class="flex justify-between items-end mb-3">
            <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground">Reminders</h2>
            <button onclick="addReminder()" class="text-xs font-mono text-primary uppercase tracking-widest">+ Add</button>
          </div>
          <div id="reminders-list" class="space-y-2"></div>
          <p class="text-[9px] font-mono text-muted-foreground mt-2 leading-relaxed">Notifies while this tab is open — it can't wake your phone once the browser is closed.</p>
        </section>

        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Recent Logs</h2>
          <div id="recent-logs" class="space-y-3"></div>
        </section>

        <section class="px-6 py-4 mt-2">
          <div class="bg-secondary/20 border border-border p-5 relative overflow-hidden">
            <div class="absolute top-0 left-0 w-1 h-full bg-primary"></div>
            <p class="text-xs font-mono text-secondary-foreground leading-relaxed uppercase tracking-wide">
              "Consistency outperforms intensity. Show up, even when you don't want to."
            </p>
          </div>
        </section>
      </main>

      <!-- ============ TRAIN VIEW ============ -->
      <main id="view-train" class="view">
        <section class="px-6 py-2">
          <div class="grid grid-cols-2 gap-3">
            <div class="bg-card border border-border p-4">
              <p id="train-streak" class="text-2xl font-mono font-bold">0</p>
              <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">Sessions Logged</p>
            </div>
            <div class="bg-card border border-border p-4">
              <p id="train-week-count" class="text-2xl font-mono font-bold">0/0</p>
              <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">Weekly Progress</p>
            </div>
          </div>
        </section>
        <section class="px-6 py-4 space-y-3">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-1">Workout Templates</h2>
          <div id="train-list" class="space-y-3"></div>
          <button onclick="addCustomWorkout()" class="w-full border border-dashed border-border py-3 font-mono text-xs uppercase tracking-widest text-muted-foreground hover:border-primary hover:text-primary transition-colors">+ Add Custom Workout</button>
        </section>
      </main>

      <!-- ============ BALL VIEW ============ -->
      <main id="view-ball" class="view">
        <!-- Season summary -->
        <section class="px-6 py-2">
          <div class="grid grid-cols-4 gap-2">
            <div class="bg-card border border-border p-3 text-center">
              <p id="ball-ppg" class="text-xl font-mono font-bold">0.0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">PPG</p>
            </div>
            <div class="bg-card border border-border p-3 text-center">
              <p id="ball-rpg" class="text-xl font-mono font-bold">0.0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">RPG</p>
            </div>
            <div class="bg-card border border-border p-3 text-center">
              <p id="ball-apg" class="text-xl font-mono font-bold">0.0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">APG</p>
            </div>
            <div class="bg-card border border-border p-3 text-center">
              <p id="ball-fgpct" class="text-xl font-mono font-bold">0%</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">FG%</p>
            </div>
          </div>
        </section>

        <!-- Rolling average -->
        <section class="px-6 py-1">
          <div class="bg-card border border-border p-3 flex items-center justify-between">
            <p class="text-[10px] font-mono text-muted-foreground uppercase tracking-widest">Last 5 Games Avg</p>
            <p id="ball-last5" class="text-sm font-mono font-bold" style="color: var(--ball);">— PTS · — AST</p>
          </div>
        </section>

        <!-- Custom practice log -->
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Log Practice</h2>
          <div class="bg-card border border-border p-4 space-y-3">
            <div class="grid grid-cols-2 gap-3">
              <select id="practice-type" class="px-3 py-2 text-sm font-mono w-full">
                <option>Shooting</option>
                <option>Scrimmage</option>
                <option>Conditioning</option>
                <option>Skills</option>
                <option>Other</option>
              </select>
              <input id="practice-min" type="number" min="5" step="5" value="30" class="px-3 py-2 text-sm font-mono w-full" placeholder="Minutes" />
            </div>
            <input id="practice-notes" type="text" class="w-full px-3 py-2 text-sm font-mono" placeholder="Notes (optional)" />
            <button onclick="logPractice()" class="w-full bg-primary text-primary-foreground font-heading text-sm uppercase tracking-widest py-2.5 hover:bg-primary/90 transition-colors">Save Practice</button>
          </div>
        </section>

        <!-- Skill training -->
        <section class="px-6 py-4">
          <div class="flex justify-between items-end mb-3">
            <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground">Skill Training</h2>
            <span id="ball-training-count" class="text-xs font-mono" style="color: var(--ball);">0 SESSIONS</span>
          </div>
          <div id="ball-training-list" class="space-y-3"></div>
        </section>

        <!-- Start live game -->
        <section id="ball-start-section" class="px-6 py-4">
          <button onclick="startLiveGame()" class="w-full flex items-center justify-center gap-3 bg-primary text-primary-foreground font-heading text-xl uppercase tracking-wider px-6 py-4 hover:bg-primary/90 transition-colors">
            <iconify-icon icon="ph:basketball-fill" class="text-2xl"></iconify-icon> Start Live Game
          </button>
        </section>

        <!-- Live game tracker -->
        <section id="ball-live-section" class="px-6 py-4 hidden">
          <div class="bg-card border border-border border-t-[3px] p-5" style="border-top-color: var(--ball);">
            <div class="flex justify-between items-center mb-4">
              <div>
                <p class="text-xs font-mono text-muted-foreground uppercase tracking-widest">Live Game</p>
                <h3 class="text-3xl font-heading uppercase tracking-tight">vs <span id="live-opponent">Opponent</span></h3>
              </div>
              <p id="live-clock" class="text-sm font-mono text-muted-foreground">00:00</p>
            </div>

            <div class="text-center mb-6">
              <p id="live-points" class="text-6xl font-mono font-bold tracking-tight pop">0</p>
              <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">Points</p>
            </div>

            <div class="grid grid-cols-3 gap-2 mb-4">
              <button onclick="addShot('fg2', true)" class="bg-background border border-border py-3 font-mono text-sm hover:border-primary transition-colors">+2 MAKE</button>
              <button onclick="addShot('fg3', true)" class="bg-background border border-border py-3 font-mono text-sm hover:border-primary transition-colors">+3 MAKE</button>
              <button onclick="addShot('ft', true)" class="bg-background border border-border py-3 font-mono text-sm hover:border-primary transition-colors">+1 FT</button>
              <button onclick="addShot('fg2', false)" class="bg-background border border-border py-3 font-mono text-xs text-muted-foreground hover:border-destructive transition-colors">2PT MISS</button>
              <button onclick="addShot('fg3', false)" class="bg-background border border-border py-3 font-mono text-xs text-muted-foreground hover:border-destructive transition-colors">3PT MISS</button>
              <button onclick="addShot('ft', false)" class="bg-background border border-border py-3 font-mono text-xs text-muted-foreground hover:border-destructive transition-colors">FT MISS</button>
            </div>

            <div class="grid grid-cols-5 gap-2 mb-5">
              <button onclick="addStat('reb')" class="bg-background border border-border py-2 flex flex-col items-center gap-1">
                <span id="live-reb" class="font-mono font-bold text-sm">0</span>
                <span class="text-[9px] text-muted-foreground uppercase">REB</span>
              </button>
              <button onclick="addStat('ast')" class="bg-background border border-border py-2 flex flex-col items-center gap-1">
                <span id="live-ast" class="font-mono font-bold text-sm">0</span>
                <span class="text-[9px] text-muted-foreground uppercase">AST</span>
              </button>
              <button onclick="addStat('stl')" class="bg-background border border-border py-2 flex flex-col items-center gap-1">
                <span id="live-stl" class="font-mono font-bold text-sm">0</span>
                <span class="text-[9px] text-muted-foreground uppercase">STL</span>
              </button>
              <button onclick="addStat('blk')" class="bg-background border border-border py-2 flex flex-col items-center gap-1">
                <span id="live-blk" class="font-mono font-bold text-sm">0</span>
                <span class="text-[9px] text-muted-foreground uppercase">BLK</span>
              </button>
              <button onclick="addStat('to')" class="bg-background border border-border py-2 flex flex-col items-center gap-1">
                <span id="live-to" class="font-mono font-bold text-sm">0</span>
                <span class="text-[9px] text-muted-foreground uppercase">TO</span>
              </button>
            </div>

            <p id="live-shooting-line" class="text-xs font-mono text-muted-foreground mb-4 text-center">FG 0/0 · 3PT 0/0 · FT 0/0</p>

            <div class="flex gap-2">
              <button onclick="cancelLiveGame()" class="flex-1 border border-border py-3 font-mono text-xs uppercase tracking-widest text-muted-foreground hover:text-foreground transition-colors">Cancel</button>
              <button onclick="endLiveGame()" class="flex-[2] bg-primary text-primary-foreground py-3 font-heading uppercase tracking-widest hover:bg-primary/90 transition-colors">End Game &amp; Save</button>
            </div>
          </div>
        </section>

        <!-- Game history -->
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Game Log</h2>
          <div id="ball-history" class="space-y-3"></div>
        </section>
      </main>

      <!-- ============ DATA VIEW ============ -->
      <main id="view-data" class="view">
        <section class="px-6 py-2">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">This Week</h2>
          <div class="bg-card border border-border p-5">
            <p class="text-xs font-mono text-muted-foreground uppercase tracking-widest mb-4">Calories Burned</p>
            <div id="data-chart" class="flex items-end gap-2 h-32"></div>
            <div id="data-chart-labels" class="flex gap-2 mt-2"></div>
          </div>
        </section>
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Basketball Trend</h2>
          <div class="bg-card border border-border p-5">
            <p id="data-ball-empty" class="text-xs font-mono text-muted-foreground uppercase tracking-widest">No games logged yet</p>
            <div id="data-ball-chart" class="flex items-end gap-2 h-32"></div>
            <div id="data-ball-labels" class="flex gap-2 mt-2 text-[9px] font-mono text-muted-foreground"></div>
          </div>
        </section>
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Totals</h2>
          <div class="grid grid-cols-2 gap-3">
            <div class="bg-card border border-border p-4">
              <p id="total-workouts" class="text-2xl font-mono font-bold">0</p>
              <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">Workouts Logged</p>
            </div>
            <div class="bg-card border border-border p-4">
              <p id="total-games" class="text-2xl font-mono font-bold">0</p>
              <p class="text-[10px] text-muted-foreground uppercase tracking-widest mt-1">Games Played</p>
            </div>
          </div>
        </section>
      </main>

      <!-- ============ PROFILE VIEW ============ -->
      <main id="view-profile" class="view">
        <section class="px-6 py-2">
          <div class="bg-card border border-border p-5 flex items-center gap-4">
            <div class="size-16 border border-border overflow-hidden shrink-0 bg-background flex items-center justify-center">
              <iconify-icon icon="ph:user-bold" class="text-3xl text-muted-foreground"></iconify-icon>
            </div>
            <div class="flex-1">
              <label class="text-[10px] text-muted-foreground uppercase tracking-widest">Name</label>
              <input id="profile-name-input" type="text" value="Lincoln" class="w-full mt-1 px-3 py-2 font-heading text-lg uppercase tracking-tight" oninput="updateName(this.value)" />
            </div>
          </div>
        </section>
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Career</h2>
          <div class="grid grid-cols-3 gap-3">
            <div class="bg-card border border-border p-3 text-center">
              <p id="career-pts" class="text-xl font-mono font-bold">0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">PTS</p>
            </div>
            <div class="bg-card border border-border p-3 text-center">
              <p id="career-games" class="text-xl font-mono font-bold">0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">Games</p>
            </div>
            <div class="bg-card border border-border p-3 text-center">
              <p id="career-workouts" class="text-xl font-mono font-bold">0</p>
              <p class="text-[9px] text-muted-foreground uppercase tracking-widest mt-1">Workouts</p>
            </div>
          </div>
        </section>
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Achievements</h2>
          <div id="achievements-grid" class="grid grid-cols-3 gap-2"></div>
        </section>
        <section class="px-6 py-4">
          <h2 class="text-sm font-heading uppercase tracking-widest text-muted-foreground mb-3">Weekly Goal</h2>
          <div class="bg-card border border-border p-5 flex items-center justify-between">
            <p class="font-mono text-sm">Training days / week</p>
            <div class="flex items-center gap-3">
              <button onclick="changeGoal(-1)" class="size-8 border border-border flex items-center justify-center hover:border-primary">−</button>
              <span id="goal-value" class="font-mono font-bold w-4 text-center">5</span>
              <button onclick="changeGoal(1)" class="size-8 border border-border flex items-center justify-center hover:border-primary">+</button>
            </div>
          </div>
        </section>
      </main>

      <!-- ============ BOTTOM NAV ============ -->
      <nav class="fixed bottom-6 left-6 right-6 max-w-md mx-auto bg-background/95 backdrop-blur-md border border-border p-1 flex justify-between items-center z-50">
        <button onclick="switchTab('home')" data-tab="home" class="tab-btn active flex flex-col items-center justify-center w-1/5 py-3 border border-transparent transition-colors">
          <iconify-icon icon="ph:house-bold" class="text-2xl mb-1"></iconify-icon>
          <span class="text-[9px] font-heading tracking-widest uppercase">Home</span>
        </button>
        <button onclick="switchTab('train')" data-tab="train" class="tab-btn flex flex-col items-center justify-center w-1/5 py-3 border border-transparent transition-colors">
          <iconify-icon icon="ph:barbell" class="text-2xl mb-1"></iconify-icon>
          <span class="text-[9px] font-heading tracking-widest uppercase">Train</span>
        </button>
        <button onclick="switchTab('ball')" data-tab="ball" class="tab-btn flex flex-col items-center justify-center w-1/5 py-3 border border-transparent transition-colors">
          <iconify-icon icon="ph:basketball-fill" class="text-2xl mb-1"></iconify-icon>
          <span class="text-[9px] font-heading tracking-widest uppercase">Ball</span>
        </button>
        <button onclick="switchTab('data')" data-tab="data" class="tab-btn flex flex-col items-center justify-center w-1/5 py-3 border border-transparent transition-colors">
          <iconify-icon icon="ph:chart-line-up" class="text-2xl mb-1"></iconify-icon>
          <span class="text-[9px] font-heading tracking-widest uppercase">Data</span>
        </button>
        <button onclick="switchTab('profile')" data-tab="profile" class="tab-btn flex flex-col items-center justify-center w-1/5 py-3 border border-transparent transition-colors">
          <iconify-icon icon="ph:user"></iconify-icon>
          <span class="text-[9px] font-heading tracking-widest uppercase">Profile</span>
        </button>
      </nav>
    </div>

    <script>
      // ---------------- STATE (in-memory only) ----------------
      const DAY_NAMES = ["SUN","MON","TUE","WED","THU","FRI","SAT"];

      const state = {
        name: "Lincoln",
        today: { kcal: 850, min: 45, steps: 6200 },
        weeklyGoal: 5,
        weekDone: 3,
        sessionLogCount: 0,
        reminders: [
          { text: "Shooting warm-up", time: "07:00", notifiedToday: false },
        ],
        recentLogs: [
          { title: "Recovery Run", sub: "Yesterday", value: "5.02 KM", meta: "32:14", color: "#38bdf8" },
          { title: "Legs & Core", sub: "Oct 22", value: "12,400 KG", meta: "VOL", color: "#d946ef" },
        ],
        weekCalories: [620, 780, 0, 850, 0, 0, 0], // Mon..Sun-ish, index-free demo data
        trainTemplates: [
          { name: "Heavy Push Day", type: "STR", min: 60, tags: ["BENCH PRESS", "OHP", "+3 MORE"], color: "#d946ef" },
          { name: "Pull & Back", type: "STR", min: 50, tags: ["DEADLIFT", "PULL-UPS", "+2 MORE"], color: "#38bdf8" },
          { name: "Leg Day", type: "STR", min: 55, tags: ["SQUAT", "LUNGES", "+2 MORE"], color: "#fbbf24" },
          { name: "Vertical & Explosiveness", type: "BALL", min: 30, tags: ["BOX JUMPS", "DEPTH JUMPS"], color: "#ff7a1a" },
          { name: "Ball Handling Circuit", type: "BALL", min: 25, tags: ["CONE DRIBBLES", "2-BALL"], color: "#ff7a1a" },
        ],
        basketball: {
          games: [], // {opponent, date, pts, reb, ast, stl, blk, to, fgm, fga, tpm, tpa, ftm, fta}
          live: null,
          trainingCount: 0,
          drills: [
            { name: "Form Shooting", detail: "5 spots × 10 reps", min: 20, icon: "ph:basketball-fill" },
            { name: "Free Throw Reps", detail: "100 attempts", min: 25, icon: "ph:target" },
            { name: "Ball Handling Circuit", detail: "Cone dribbles + 2-ball", min: 20, icon: "ph:hand-fist" },
            { name: "Vertical & Explosiveness", detail: "Box jumps + depth jumps", min: 30, icon: "ph:arrow-fat-lines-up" },
            { name: "Defensive Slides", detail: "Lateral shuffle ladder", min: 15, icon: "ph:footprints" },
            { name: "Full Court Conditioning", detail: "17s / suicides", min: 20, icon: "ph:lightning" },
          ],
        },
      };

      // ---------------- HELPERS ----------------
      function pct(m, a) { return a > 0 ? Math.round((m / a) * 100) : 0; }
      function avg(arr) { return arr.length ? arr.reduce((a, b) => a + b, 0) / arr.length : 0; }
      function fmt1(n) { return (Math.round(n * 10) / 10).toFixed(1); }

      function setHeader() {
        const now = new Date();
        document.getElementById("header-date").textContent = now.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" }).toUpperCase();
        const titles = { home: `Ready, ${state.name}?`, train: "Train", ball: "Basketball", data: "Your Data", profile: "Profile" };
        document.getElementById("header-title").textContent = titles[currentTab] || `Ready, ${state.name}?`;
      }

      // ---------------- TAB SWITCHING ----------------
      let currentTab = "home";
      function switchTab(tab) {
        currentTab = tab;
        document.querySelectorAll(".view").forEach((v) => v.classList.remove("active"));
        document.getElementById("view-" + tab).classList.add("active");
        document.getElementById("view-" + tab).classList.add("slide-up");
        document.querySelectorAll(".tab-btn").forEach((b) => b.classList.toggle("active", b.dataset.tab === tab));
        setHeader();
        if (tab === "data") renderData();
      }

      // ---------------- HOME RENDER ----------------
      function renderHome() {
        document.getElementById("stat-kcal").textContent = state.today.kcal;
        document.getElementById("stat-min").textContent = state.today.min;
        document.getElementById("stat-steps").textContent = (state.today.steps / 1000).toFixed(1) + "k";

        document.getElementById("week-progress-label").textContent = `${state.weekDone} / ${state.weeklyGoal} DAYS`;
        const bars = document.getElementById("week-bars");
        bars.innerHTML = "";
        for (let i = 0; i < state.weeklyGoal; i++) {
          const done = i < state.weekDone;
          const div = document.createElement("div");
          div.className = `h-12 flex-1 relative overflow-hidden ${done ? "bg-primary" : "bg-card border border-border"}`;
          if (done) div.innerHTML = `<div class="absolute inset-0 bg-gradient-to-t from-black/20 to-transparent"></div>`;
          bars.appendChild(div);
        }

        const logs = document.getElementById("recent-logs");
        logs.innerHTML = "";
        state.recentLogs.slice(0, 5).forEach((log) => {
          logs.innerHTML += `
            <div class="bg-card border border-border p-4 flex justify-between items-center border-l-[3px]" style="border-left-color:${log.color}">
              <div>
                <h4 class="font-heading text-xl uppercase tracking-tight">${log.title}</h4>
                <p class="text-[11px] text-muted-foreground mt-0.5 font-mono uppercase">${log.sub}</p>
              </div>
              <div class="text-right">
                <p class="font-mono text-base font-bold">${log.value}</p>
                <p class="text-[11px] text-muted-foreground font-mono mt-0.5">${log.meta}</p>
              </div>
            </div>`;
        });

        const g = state.basketball.games;
        document.getElementById("home-ball-summary").textContent = g.length
          ? `${g.length} games · ${fmt1(avg(g.map((x) => x.pts)))} PPG · ${fmt1(avg(g.map((x) => x.ast)))} APG`
          : "No games logged yet";

        renderReminders();
      }

      function completeUpNext() {
        state.weekDone = Math.min(state.weeklyGoal, state.weekDone + 1);
        state.today.kcal += 320;
        state.today.min += 60;
        state.sessionLogCount++;
        state.recentLogs.unshift({ title: "Heavy Push Day", sub: "Today", value: "9,800 KG", meta: "VOL", color: "#d946ef" });
        renderHome();
        renderTrainStats();
      }

      // ---------------- REMINDERS ----------------
      function renderReminders() {
        const wrap = document.getElementById("reminders-list");
        if (!wrap) return;
        wrap.innerHTML = "";
        if (!state.reminders.length) {
          wrap.innerHTML = `<p class="text-xs font-mono text-muted-foreground uppercase tracking-widest">No reminders set</p>`;
          return;
        }
        state.reminders.forEach((r, i) => {
          wrap.innerHTML += `
            <div class="bg-card border border-border p-3 flex items-center justify-between">
              <div>
                <p class="font-mono text-sm">${r.text}</p>
                <p class="text-[10px] text-muted-foreground font-mono uppercase mt-0.5">${r.time} daily</p>
              </div>
              <button onclick="removeReminder(${i})" class="text-muted-foreground hover:text-destructive text-xs font-mono uppercase tracking-widest">Remove</button>
            </div>`;
        });
      }

      function addReminder() {
        const text = prompt("Reminder text?", "Time to train");
        if (!text) return;
        const time = prompt("Time (24h, e.g. 18:00)?", "18:00");
        if (!time || !/^\d{1,2}:\d{2}$/.test(time)) return;
        state.reminders.push({ text, time, notifiedToday: false });
        renderReminders();
        if ("Notification" in window && Notification.permission === "default") {
          Notification.requestPermission();
        }
      }

      function removeReminder(i) {
        state.reminders.splice(i, 1);
        renderReminders();
      }

      function checkReminders() {
        if (!state.reminders.length) return;
        const now = new Date();
        const current = `${String(now.getHours()).padStart(2, "0")}:${String(now.getMinutes()).padStart(2, "0")}`;
        state.reminders.forEach((r) => {
          if (r.time === current && !r.notifiedToday) {
            r.notifiedToday = true;
            if ("Notification" in window && Notification.permission === "granted") {
              new Notification(r.text);
            }
          }
          if (current === "00:00") r.notifiedToday = false;
        });
      }
      setInterval(checkReminders, 30000);

      // ---------------- TRAIN RENDER ----------------
      function renderTrain() {
        const list = document.getElementById("train-list");
        list.innerHTML = "";
        state.trainTemplates.forEach((t, i) => {
          list.innerHTML += `
            <div class="bg-card border border-border border-t-[3px] p-5" style="border-top-color:${t.color}">
              <div class="flex justify-between items-start mb-4">
                <div>
                  <h3 class="text-2xl font-heading uppercase tracking-tight">${t.name}</h3>
                  <p class="text-sm text-muted-foreground mt-1 font-mono">${t.type} • ${t.min} MIN</p>
                </div>
                <button onclick="logWorkout(${i})" class="bg-primary text-primary-foreground font-heading text-sm uppercase tracking-wider px-4 py-2 hover:bg-primary/90 transition-colors">Log</button>
              </div>
              <div class="flex flex-wrap gap-2">
                ${t.tags.map((tag) => `<span class="text-xs font-mono bg-background border border-border px-2 py-1">${tag}</span>`).join("")}
              </div>
            </div>`;
        });
        renderTrainStats();
      }

      function renderTrainStats() {
        const streakEl = document.getElementById("train-streak");
        const weekEl = document.getElementById("train-week-count");
        if (streakEl) streakEl.textContent = state.sessionLogCount;
        if (weekEl) weekEl.textContent = `${state.weekDone}/${state.weeklyGoal}`;
      }

      function logWorkout(i) {
        const t = state.trainTemplates[i];
        state.weekDone = Math.min(state.weeklyGoal, state.weekDone + 1);
        state.today.min += t.min;
        state.today.kcal += Math.round(t.min * 6);
        state.sessionLogCount++;
        state.recentLogs.unshift({ title: t.name, sub: "Today", value: t.type === "BALL" ? "COMPLETE" : Math.round(t.min * 6) + " KCAL", meta: t.min + " MIN", color: t.color });
        renderHome();
        renderTrainStats();
      }

      function addCustomWorkout() {
        const name = prompt("Workout name?");
        if (!name) return;
        const min = parseInt(prompt("Duration in minutes?", "30"), 10) || 30;
        state.trainTemplates.push({ name, type: "CUSTOM", min, tags: ["CUSTOM"], color: "#94a3b8" });
        renderTrain();
      }

      // ---------------- BALL: SEASON STATS ----------------
      function renderBallSummary() {
        const g = state.basketball.games;
        document.getElementById("ball-ppg").textContent = fmt1(avg(g.map((x) => x.pts)));
        document.getElementById("ball-rpg").textContent = fmt1(avg(g.map((x) => x.reb)));
        document.getElementById("ball-apg").textContent = fmt1(avg(g.map((x) => x.ast)));
        const fgm = g.reduce((a, x) => a + x.fgm, 0), fga = g.reduce((a, x) => a + x.fga, 0);
        document.getElementById("ball-fgpct").textContent = pct(fgm, fga) + "%";

        const last5 = g.slice(-5);
        const last5El = document.getElementById("ball-last5");
        if (last5El) {
          last5El.textContent = last5.length
            ? `${fmt1(avg(last5.map((x) => x.pts)))} PTS · ${fmt1(avg(last5.map((x) => x.ast)))} AST`
            : "— PTS · — AST";
        }
      }

      function logPractice() {
        const type = document.getElementById("practice-type").value;
        const min = parseInt(document.getElementById("practice-min").value, 10) || 30;
        const notes = document.getElementById("practice-notes").value.trim();
        state.basketball.trainingCount++;
        state.sessionLogCount++;
        state.today.min += min;
        state.today.kcal += Math.round(min * 5);
        state.weekDone = Math.min(state.weeklyGoal, state.weekDone + 1);
        state.recentLogs.unshift({ title: `Practice: ${type}`, sub: "Today", value: notes || type, meta: min + " MIN", color: "#ff7a1a" });
        document.getElementById("practice-notes").value = "";
        renderBallTraining();
        renderHome();
        renderTrainStats();
        renderAchievements();
      }

      function renderBallHistory() {
        const wrap = document.getElementById("ball-history");
        const g = state.basketball.games;
        if (!g.length) {
          wrap.innerHTML = `<p class="text-xs font-mono text-muted-foreground uppercase tracking-widest">No games yet — start a live game above.</p>`;
          return;
        }
        wrap.innerHTML = "";
        [...g].reverse().forEach((game, idx) => {
          const realIdx = g.length - 1 - idx;
          wrap.innerHTML += `
            <div class="bg-card border border-border p-4 border-l-[3px]" style="border-left-color: var(--ball)">
              <div class="flex justify-between items-start">
                <div>
                  <h4 class="font-heading text-xl uppercase tracking-tight">vs ${game.opponent}</h4>
                  <p class="text-[11px] text-muted-foreground mt-0.5 font-mono uppercase">${game.date}</p>
                </div>
                <div class="text-right">
                  <p class="font-mono text-2xl font-bold">${game.pts}</p>
                  <p class="text-[10px] text-muted-foreground font-mono">PTS</p>
                </div>
              </div>
              <div class="grid grid-cols-5 gap-2 mt-3 text-center">
                <div><p class="font-mono text-sm font-bold">${game.reb}</p><p class="text-[9px] text-muted-foreground uppercase">REB</p></div>
                <div><p class="font-mono text-sm font-bold">${game.ast}</p><p class="text-[9px] text-muted-foreground uppercase">AST</p></div>
                <div><p class="font-mono text-sm font-bold">${game.stl}</p><p class="text-[9px] text-muted-foreground uppercase">STL</p></div>
                <div><p class="font-mono text-sm font-bold">${game.blk}</p><p class="text-[9px] text-muted-foreground uppercase">BLK</p></div>
                <div><p class="font-mono text-sm font-bold">${game.to}</p><p class="text-[9px] text-muted-foreground uppercase">TO</p></div>
              </div>
              <p class="text-[10px] font-mono text-muted-foreground mt-3">
                FG ${game.fgm}/${game.fga} (${pct(game.fgm, game.fga)}%) · 3PT ${game.tpm}/${game.tpa} (${pct(game.tpm, game.tpa)}%) · FT ${game.ftm}/${game.fta} (${pct(game.ftm, game.fta)}%)
              </p>
              <button onclick="deleteGame(${realIdx})" class="mt-3 text-[10px] font-mono text-muted-foreground hover:text-destructive transition-colors uppercase tracking-widest">Delete</button>
            </div>`;
        });
      }

      function deleteGame(i) {
        state.basketball.games.splice(i, 1);
        renderBall();
        renderHome();
      }

      function renderBall() {
        renderBallSummary();
        renderBallTraining();
        renderBallHistory();
      }

      // ---------------- BALL: SKILL TRAINING ----------------
      function renderBallTraining() {
        document.getElementById("ball-training-count").textContent = `${state.basketball.trainingCount} SESSIONS`;
        const list = document.getElementById("ball-training-list");
        list.innerHTML = "";
        state.basketball.drills.forEach((d, i) => {
          list.innerHTML += `
            <div class="bg-card border border-border p-4 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3">
                <div class="size-10 border border-border flex items-center justify-center shrink-0" style="color: var(--ball);">
                  <iconify-icon icon="${d.icon}" class="text-xl"></iconify-icon>
                </div>
                <div>
                  <h4 class="font-heading text-lg uppercase tracking-tight leading-none">${d.name}</h4>
                  <p class="text-[11px] text-muted-foreground mt-1 font-mono">${d.detail} · ${d.min} MIN</p>
                </div>
              </div>
              <button onclick="logDrill(${i})" class="border border-border px-4 py-2 font-heading text-xs uppercase tracking-widest hover:border-primary hover:text-primary transition-colors shrink-0">Log</button>
            </div>`;
        });
      }

      function logDrill(i) {
        const d = state.basketball.drills[i];
        state.basketball.trainingCount++;
        state.sessionLogCount++;
        state.today.min += d.min;
        state.today.kcal += Math.round(d.min * 5);
        state.weekDone = Math.min(state.weeklyGoal, state.weekDone + 1);
        state.recentLogs.unshift({ title: d.name, sub: "Today", value: d.detail, meta: d.min + " MIN", color: "#ff7a1a" });
        renderBallTraining();
        renderHome();
        renderTrainStats();
        renderAchievements();
      }

      // ---------------- BALL: LIVE GAME ----------------
      let liveTimerHandle = null;

      function startLiveGame() {
        const opponent = prompt("Opponent name?", "Rivals") || "Opponent";
        state.basketball.live = {
          opponent, startedAt: Date.now(),
          pts: 0, reb: 0, ast: 0, stl: 0, blk: 0, to: 0,
          fgm: 0, fga: 0, tpm: 0, tpa: 0, ftm: 0, fta: 0,
        };
        document.getElementById("live-opponent").textContent = opponent;
        document.getElementById("ball-start-section").classList.add("hidden");
        document.getElementById("ball-live-section").classList.remove("hidden");
        renderLive();
        if (liveTimerHandle) clearInterval(liveTimerHandle);
        liveTimerHandle = setInterval(updateLiveClock, 1000);
      }

      function updateLiveClock() {
        const live = state.basketball.live;
        if (!live) return;
        const secs = Math.floor((Date.now() - live.startedAt) / 1000);
        const m = String(Math.floor(secs / 60)).padStart(2, "0");
        const s = String(secs % 60).padStart(2, "0");
        document.getElementById("live-clock").textContent = `${m}:${s}`;
      }

      function addShot(type, made) {
        const live = state.basketball.live;
        if (!live) return;
        if (type === "fg2") { live.fga++; if (made) { live.fgm++; live.pts += 2; } }
        if (type === "fg3") { live.fga++; live.tpa++; if (made) { live.fgm++; live.tpm++; live.pts += 3; } }
        if (type === "ft") { live.fta++; if (made) { live.ftm++; live.pts += 1; } }
        renderLive(true);
      }

      function addStat(key) {
        const live = state.basketball.live;
        if (!live) return;
        live[key]++;
        renderLive();
      }

      function renderLive(pointsChanged) {
        const live = state.basketball.live;
        if (!live) return;
        const ptsEl = document.getElementById("live-points");
        ptsEl.textContent = live.pts;
        if (pointsChanged) { ptsEl.classList.remove("pop"); void ptsEl.offsetWidth; ptsEl.classList.add("pop"); }
        document.getElementById("live-reb").textContent = live.reb;
        document.getElementById("live-ast").textContent = live.ast;
        document.getElementById("live-stl").textContent = live.stl;
        document.getElementById("live-blk").textContent = live.blk;
        document.getElementById("live-to").textContent = live.to;
        document.getElementById("live-shooting-line").textContent =
          `FG ${live.fgm}/${live.fga} · 3PT ${live.tpm}/${live.tpa} · FT ${live.ftm}/${live.fta}`;
      }

      function endLiveGame() {
        const live = state.basketball.live;
        if (!live) return;
        const now = new Date();
        state.basketball.games.push({
          opponent: live.opponent,
          date: now.toLocaleDateString("en-US", { month: "short", day: "numeric" }).toUpperCase(),
          pts: live.pts, reb: live.reb, ast: live.ast, stl: live.stl, blk: live.blk, to: live.to,
          fgm: live.fgm, fga: live.fga, tpm: live.tpm, tpa: live.tpa, ftm: live.ftm, fta: live.fta,
        });
        state.recentLogs.unshift({
          title: `vs ${live.opponent}`, sub: "Today",
          value: `${live.pts} PTS`, meta: `${live.reb}R ${live.ast}A`, color: "#ff7a1a",
        });
        state.weekDone = Math.min(state.weeklyGoal, state.weekDone + 1);
        state.sessionLogCount++;
        stopLiveGame();
        renderBall();
        renderHome();
        renderTrainStats();
        renderAchievements();
      }

      function cancelLiveGame() {
        if (confirm("Discard this live game?")) stopLiveGame();
      }

      function stopLiveGame() {
        state.basketball.live = null;
        if (liveTimerHandle) { clearInterval(liveTimerHandle); liveTimerHandle = null; }
        document.getElementById("ball-start-section").classList.remove("hidden");
        document.getElementById("ball-live-section").classList.add("hidden");
      }

      // ---------------- DATA RENDER ----------------
      function renderData() {
        const cal = state.weekCalories;
        const max = Math.max(...cal, 1);
        const chart = document.getElementById("data-chart");
        const labels = document.getElementById("data-chart-labels");
        chart.innerHTML = ""; labels.innerHTML = "";
        cal.forEach((v, i) => {
          const h = Math.max(4, Math.round((v / max) * 100));
          chart.innerHTML += `<div class="flex-1 flex flex-col justify-end h-full">
            <div class="w-full ${v > 0 ? "bg-primary" : "bg-border"}" style="height:${h}%"></div>
          </div>`;
          labels.innerHTML += `<span class="flex-1 text-center text-[9px] font-mono text-muted-foreground">${DAY_NAMES[i][0]}</span>`;
        });

        const games = state.basketball.games;
        const emptyMsg = document.getElementById("data-ball-empty");
        const ballChart = document.getElementById("data-ball-chart");
        const ballLabels = document.getElementById("data-ball-labels");
        ballChart.innerHTML = ""; ballLabels.innerHTML = "";
        if (!games.length) {
          emptyMsg.classList.remove("hidden");
        } else {
          emptyMsg.classList.add("hidden");
          const maxPts = Math.max(...games.map((g) => g.pts), 1);
          games.slice(-8).forEach((g) => {
            const h = Math.max(4, Math.round((g.pts / maxPts) * 100));
            ballChart.innerHTML += `<div class="flex-1 flex flex-col justify-end h-full">
              <div class="w-full" style="height:${h}%; background: var(--ball)"></div>
            </div>`;
            ballLabels.innerHTML += `<span class="flex-1 text-center">${g.date}</span>`;
          });
        }

        document.getElementById("total-workouts").textContent = state.recentLogs.length;
        document.getElementById("total-games").textContent = games.length;
      }

      // ---------------- PROFILE ----------------
      function updateName(v) {
        state.name = v || "Athlete";
        setHeader();
      }
      function changeGoal(delta) {
        state.weeklyGoal = Math.min(7, Math.max(1, state.weeklyGoal + delta));
        document.getElementById("goal-value").textContent = state.weeklyGoal;
        renderHome();
      }
      function renderProfile() {
        document.getElementById("goal-value").textContent = state.weeklyGoal;
        const games = state.basketball.games;
        document.getElementById("career-pts").textContent = games.reduce((a, g) => a + g.pts, 0);
        document.getElementById("career-games").textContent = games.length;
        document.getElementById("career-workouts").textContent = state.recentLogs.length;
        renderAchievements();
      }

      function renderAchievements() {
        const grid = document.getElementById("achievements-grid");
        if (!grid) return;
        const games = state.basketball.games;
        const totalPts = games.reduce((a, g) => a + g.pts, 0);
        const badges = [
          { icon: "ph:basketball-fill", label: "First Game", unlocked: games.length >= 1 },
          { icon: "ph:fire", label: "5 Games", unlocked: games.length >= 5 },
          { icon: "ph:trophy", label: "100 Career Pts", unlocked: totalPts >= 100 },
          { icon: "ph:barbell", label: "5 Workouts", unlocked: state.recentLogs.length >= 5 },
          { icon: "ph:target", label: "50% FG Game", unlocked: games.some((g) => g.fga >= 5 && pct(g.fgm, g.fga) >= 50) },
          { icon: "ph:lightning", label: "Practice Pro", unlocked: state.basketball.trainingCount >= 5 },
        ];
        grid.innerHTML = badges
          .map(
            (b) => `
          <div class="bg-card border border-border p-3 flex flex-col items-center text-center gap-1 ${b.unlocked ? "" : "opacity-30"}">
            <iconify-icon icon="${b.icon}" class="text-2xl" style="color: ${b.unlocked ? "var(--primary)" : "var(--muted-foreground)"}"></iconify-icon>
            <p class="text-[9px] font-mono uppercase tracking-widest">${b.label}</p>
          </div>`
          )
          .join("");
      }

      // ---------------- INIT ----------------
      function renderAll() {
        setHeader();
        renderHome();
        renderTrain();
        renderTrainStats();
        renderBall();
        renderProfile();
        renderReminders();
      }
      renderAll();
    </script>
  </body>
</html>
