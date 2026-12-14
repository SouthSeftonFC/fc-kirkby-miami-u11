<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FC Kirkby Miami U11 - 12-Week Interactive Training Sheet</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f4f5;
        }
        .pitch-bg {
            background: linear-gradient(180deg, #166534 0%, #15803d 50%, #166534 100%);
            background-size: 100% 40px;
        }
        @media print {
            .no-print { display: none !important; }
            body { background: white !important; }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col text-zinc-900">

    <!-- Top Header -->
    <header class="bg-black text-white shadow-md sticky top-0 z-30 no-print border-b border-pink-500/30">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3.5 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div class="flex items-center gap-3">
                <!-- FC Kirkby Miami Official Vector Crest -->
                <div class="w-14 h-14 shrink-0 rounded-full shadow-md border border-amber-400/50 bg-[#0b3b18] flex items-center justify-center overflow-hidden" title="FC Kirkby Miami EST 2020">
                    <svg viewBox="0 0 200 200" class="w-full h-full">
                        <defs>
                            <path id="crest-top-arc" d="M 32,100 A 68,68 0 1,1 168,100" />
                            <path id="crest-bot-arc" d="M 30,108 A 70,70 0 0,0 170,108" />
                            <path id="inner-top-arc" d="M 60,100 A 40,40 0 1,1 140,100" />
                        </defs>
                        <!-- Outer Green & Gold Rings -->
                        <circle cx="100" cy="100" r="97" fill="#0b3b18" stroke="#d4af37" stroke-width="3" />
                        <circle cx="100" cy="100" r="90" fill="none" stroke="#d4af37" stroke-width="2" />
                        <circle cx="100" cy="100" r="54" fill="#09090b" stroke="#d4af37" stroke-width="3" />

                        <!-- Arched Outer Club Text -->
                        <text fill="#e5c158" font-size="19" font-weight="800" letter-spacing="2.5" font-family="Inter, sans-serif">
                            <textPath href="#crest-top-arc" startOffset="50%" text-anchor="middle">FC KIRKBY</textPath>
                        </text>
                        <text fill="#e5c158" font-size="18" font-weight="800" letter-spacing="2.5" font-family="Inter, sans-serif">
                            <textPath href="#crest-bot-arc" startOffset="50%" text-anchor="middle">EST 2020</textPath>
                        </text>

                        <!-- Inner Miami Black & Pink Crest -->
                        <circle cx="100" cy="100" r="46" fill="none" stroke="#f472b6" stroke-width="1.5" />
                        <text fill="#ffffff" font-size="6.3" font-weight="700" letter-spacing="0.8" font-family="Inter, sans-serif">
                            <textPath href="#inner-top-arc" startOffset="50%" text-anchor="middle">CLUB INTERNACIONAL DE FÚTBOL</textPath>
                        </text>
                        <!-- Inner Shield -->
                        <path d="M 78,80 L 122,80 L 122,104 C 122,118 100,127 100,127 C 100,127 78,118 78,104 Z" fill="#09090b" stroke="#f472b6" stroke-width="1.8" />
                        <text x="100" y="92" text-anchor="middle" fill="#f472b6" font-size="10.5" font-weight="800" letter-spacing="0.8" font-family="Inter, sans-serif">MIAMI</text>
                        <!-- Stylized Herons & Sun Emblem -->
                        <circle cx="100" cy="99" r="3.5" fill="none" stroke="#f472b6" stroke-width="1.5" />
                        <path d="M 86,105 C 90,99 95,103 99,112 M 114,105 C 110,99 105,103 101,112" stroke="#ffffff" stroke-width="2" fill="none" stroke-linecap="round" />
                        <path d="M 94,110 L 94,121 M 106,110 L 106,121 M 94,113 L 100,118 L 106,113" stroke="#f472b6" stroke-width="1.5" fill="none" />
                        <text x="100" y="137" text-anchor="middle" fill="#ffffff" font-size="7" font-weight="800" letter-spacing="1.5" font-family="Inter, sans-serif">MMXX</text>
                    </svg>
                </div>

                <div>
                    <div class="flex flex-wrap items-center gap-2">
                        <h1 class="text-lg sm:text-xl font-bold tracking-tight">FC Kirkby Miami U11</h1>
                        <span id="role-status-pill" class="px-2 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-pink-500/20 text-pink-300 border border-pink-400/30">
                            Parent View
                        </span>
                    </div>
                    <p id="header-subtitle" class="text-xs text-zinc-400">12-Week Progressive Block &bull; 60-Min Sessions &bull; Max 10 Players</p>
                </div>
            </div>

            <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                <!-- Coach / Parent Mode Switch -->
                <button id="mode-switch-btn" onclick="toggleCoachMode()" class="px-3 py-1.5 rounded-xl text-xs font-bold border transition flex items-center gap-1.5 bg-zinc-900 hover:bg-zinc-800 text-pink-300 border-pink-500/40" title="Switch between Read-Only Parent View and Editable Coach Mode">
                    <span id="mode-lock-icon">🔒</span>
                    <span id="mode-switch-label">Parent View (Unlock Coach)</span>
                </button>

                <!-- View Switcher: Plan vs Squad Roster -->
                <div class="flex bg-zinc-900 p-1 rounded-xl border border-zinc-800">
                    <button id="view-plan-btn" onclick="switchView('plan')" class="px-3 py-1 rounded-lg text-xs font-bold bg-pink-500 text-white transition">
                        Session Plan
                    </button>
                    <button id="view-squad-btn" onclick="switchView('squad')" class="px-3 py-1 rounded-lg text-xs font-bold text-zinc-300 hover:text-white transition flex items-center gap-1.5">
                        <span>Squad (Max 10)</span>
                        <span id="squad-count-badge" class="px-1.5 py-0.2 rounded-full bg-zinc-800 text-pink-400 text-[10px]">0/10</span>
                    </button>
                </div>

                <!-- Live Session Timer Widget -->
                <div class="flex items-center bg-zinc-900 rounded-xl px-3 py-1.5 border border-zinc-800">
                    <span class="text-xs text-zinc-400 mr-2 font-medium hidden md:inline">Block Timer:</span>
                    <span id="timer-display" class="font-mono font-bold text-pink-400 text-sm sm:text-base mr-2">10:00</span>
                    <button id="timer-toggle" class="p-1.5 rounded-lg bg-pink-600 hover:bg-pink-500 text-white text-xs font-semibold transition" title="Start/Pause Timer">
                        Start
                    </button>
                    <button id="timer-reset" class="ml-1 p-1.5 rounded-lg bg-zinc-800 hover:bg-zinc-700 text-zinc-300 text-xs transition" title="Reset Timer">
                        Reset
                    </button>
                </div>

                <button onclick="window.print()" class="p-2 sm:px-3 sm:py-2 rounded-xl bg-zinc-900 hover:bg-zinc-800 text-zinc-200 text-xs font-medium border border-zinc-800 transition flex items-center gap-1.5">
                    <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z"></path></svg>
                    <span class="hidden sm:inline">Print Sheet</span>
                </button>
            </div>
        </div>

        <!-- Week Selector Tabs -->
        <div id="week-tabs-bar" class="bg-zinc-950/95 border-t border-zinc-800 overflow-x-auto">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex space-x-2 py-2.5" id="week-tabs"></div>
        </div>
    </header>

    <!-- Main Content: Session Plan View -->
    <main id="plan-view" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">

        <!-- Parent Read-Only Notice Banner -->
        <div id="parent-readonly-banner" class="bg-pink-50 border border-pink-200 rounded-2xl px-4 py-3 flex flex-wrap items-center justify-between gap-2 text-xs text-zinc-900 no-print">
            <div class="flex items-center gap-2">
                <span class="text-base">👋</span>
                <span><strong>Welcome FC Kirkby Miami Parents!</strong> You are viewing the live read-only training hub. Watch the animated drills and check your child's weekly progress below.</span>
            </div>
            <button onclick="toggleCoachMode()" class="font-bold text-pink-700 hover:text-pink-900 underline">
                Coach Login
            </button>
        </div>

        <!-- Week Overview Banner -->
        <section class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-zinc-200/80 flex flex-col lg:flex-row lg:items-center justify-between gap-4">
            <div class="space-y-1">
                <div class="flex items-center gap-2">
                    <span id="week-badge" class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-black text-pink-400">WEEK 1</span>
                    <span class="text-xs font-medium text-zinc-500">FC Kirkby Miami U11 &bull; 60 Mins &bull; Max 10 Players</span>
                </div>
                <h2 id="week-title" class="text-2xl sm:text-3xl font-extrabold text-zinc-950">First Touch & Cushion Control</h2>
                <p id="week-goal" class="text-sm text-zinc-600 max-w-2xl">Focus on taking the pace off the ball with a relaxed ankle and pushing the first touch into open space away from pressure.</p>
            </div>

            <!-- Equipment Checklist -->
            <div class="bg-zinc-50 rounded-xl p-3.5 border border-zinc-200/80 lg:min-w-[270px]">
                <h3 class="text-xs font-bold uppercase tracking-wider text-zinc-500 mb-2 flex items-center gap-1.5">
                    <svg class="w-4 h-4 text-pink-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2"></path></svg>
                    Kit & Setup Checklist
                </h3>
                <ul id="equipment-list" class="space-y-1.5 text-xs text-zinc-700"></ul>
            </div>
        </section>

        <!-- Phase Selector Pills -->
        <section class="grid grid-cols-2 lg:grid-cols-4 gap-3 no-print" id="phase-cards"></section>

        <!-- Interactive Pitch Board & Coaching Details -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

            <!-- Left/Top: Tactical Pitch Diagram (7 cols) -->
            <div class="lg:col-span-7 bg-white rounded-2xl p-4 sm:p-5 shadow-sm border border-zinc-200/80 space-y-4">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <span id="diagram-phase-tag" class="text-xs font-bold uppercase tracking-wider text-pink-600">Phase 1 &bull; 0–10 Mins</span>
                        <h3 id="diagram-drill-name" class="text-lg font-bold text-zinc-950">Gates & Touches</h3>
                    </div>
                    <div class="flex items-center gap-2">
                        <button id="replay-anim-btn" onclick="restartDrillSimulation()" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-pink-50 hover:bg-pink-100 text-pink-800 border border-pink-200 transition flex items-center gap-1">
                            <span>↻ Replay</span>
                        </button>
                        <button id="speed-anim-btn" onclick="toggleSimSpeed()" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-zinc-100 hover:bg-zinc-200 text-zinc-800 border border-zinc-200 transition">
                            Speed: 1x
                        </button>
                        <button id="toggle-anim-btn" class="px-3 py-1.5 rounded-xl text-xs font-semibold bg-zinc-100 hover:bg-zinc-200 text-zinc-800 transition flex items-center gap-1.5">
                            <span id="anim-dot" class="w-2 h-2 rounded-full bg-pink-500 animate-ping"></span>
                            <span id="anim-label">Motion: ON</span>
                        </button>
                    </div>
                </div>

                <!-- Live Kid-Friendly Step-by-Step Action Bar -->
                <div class="bg-zinc-950 text-white rounded-xl px-3.5 py-2.5 border border-pink-500/40 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <span id="sim-step-badge" class="px-2.5 py-0.5 rounded-lg bg-pink-500 text-white text-[11px] font-extrabold uppercase tracking-wider shrink-0">
                            Step 1
                        </span>
                        <p id="sim-step-caption" class="text-xs sm:text-sm font-semibold text-zinc-100 truncate">
                            Watch the players move and follow the numbered arrows!
                        </p>
                    </div>
                    <div id="sim-step-dots" class="flex items-center gap-1.5 shrink-0"></div>
                </div>

                <!-- SVG Tactical Board (Focused Training Grid Zoom) -->
                <div class="relative w-full aspect-[16/10] rounded-xl overflow-hidden shadow-inner border-4 border-black pitch-bg select-none">
                    <svg id="tactical-svg" viewBox="80 35 640 430" class="w-full h-full">
                        <!-- Training Grid Markings -->
                        <g stroke="rgba(255,255,255,0.4)" stroke-width="3" fill="none">
                            <rect x="92" y="45" width="616" height="410" rx="10" />
                            <line x1="400" y1="45" x2="400" y2="455" stroke-dasharray="10 10" stroke-opacity="0.45" />
                            <line x1="92" y1="250" x2="708" y2="250" stroke-dasharray="10 10" stroke-opacity="0.3" />
                        </g>

                        <!-- Subtle Center Training Grid Club Watermark -->
                        <g transform="translate(400, 250)" opacity="0.2">
                            <circle r="46" fill="#0b3b18" stroke="#d4af37" stroke-width="2.5" />
                            <circle r="28" fill="#09090b" stroke="#f472b6" stroke-width="2" />
                            <text y="4" text-anchor="middle" fill="#f472b6" font-size="9" font-weight="800" font-family="Inter, sans-serif">FCKM</text>
                        </g>

                        <!-- Arrow Markers Definition -->
                        <defs>
                            <marker id="arrow-pass" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
                                <path d="M 0 1 L 10 5 L 0 9 z" fill="#ffffff" />
                            </marker>
                            <marker id="arrow-dribble" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
                                <path d="M 0 1 L 10 5 L 0 9 z" fill="#facc15" />
                            </marker>
                            <marker id="arrow-run" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6.5" markerHeight="6.5" orient="auto-start-reverse">
                                <path d="M 0 1 L 10 5 L 0 9 z" fill="#f472b6" />
                            </marker>
                        </defs>

                        <!-- Dynamic Drill Layer -->
                        <g id="drill-layer"></g>
                    </svg>
                </div>

                <!-- Legend -->
                <div class="flex flex-wrap items-center justify-between gap-3 pt-1 text-xs text-zinc-600 bg-zinc-50 px-3.5 py-2.5 rounded-xl border border-zinc-200/70">
                    <div class="flex flex-wrap items-center gap-4">
                        <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded-full bg-pink-500 border-2 border-white shadow-sm inline-block"></span> FC Kirkby Player</span>
                        <span class="flex items-center gap-1.5"><span class="w-3.5 h-3.5 rounded-full bg-zinc-950 border-2 border-pink-400 shadow-sm inline-block"></span> Bibs / Defender</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rotate-45 bg-amber-400 border border-amber-700 inline-block"></span> Cones / Gates</span>
                        <span class="flex items-center gap-1.5"><span class="w-3 h-3 rounded-full bg-white border-2 border-zinc-900 inline-block"></span> Ball</span>
                    </div>
                    <div class="flex items-center gap-3 font-medium">
                        <span class="flex items-center gap-1"><span class="w-5 border-t-2 border-dashed border-zinc-700 inline-block"></span> Pass</span>
                        <span class="flex items-center gap-1"><span class="w-5 border-t-2 border-dotted border-amber-600 inline-block"></span> Dribble</span>
                        <span class="flex items-center gap-1"><span class="w-5 border-t-2 border-pink-500 inline-block"></span> Run/Move</span>
                    </div>
                </div>
            </div>

            <!-- Right/Bottom: Drill Instructions, Coaching Points & Progressions (5 cols) -->
            <div class="lg:col-span-5 space-y-4">
                <!-- Setup & How It Works -->
                <div class="bg-white rounded-2xl p-5 shadow-sm border border-zinc-200/80 space-y-4">
                    <div class="flex items-center justify-between border-b border-zinc-100 pb-3">
                        <h4 class="font-bold text-zinc-950 flex items-center gap-2">
                            <span class="w-2 h-6 rounded-full bg-pink-500"></span>
                            Setup & Organization
                        </h4>
                        <span id="area-size-badge" class="px-2.5 py-1 rounded-lg bg-zinc-900 text-pink-300 text-xs font-semibold">20x20 yds</span>
                    </div>

                    <p id="drill-description" class="text-sm text-zinc-700 leading-relaxed">
                        Players dribble freely inside a 20x20 yard grid filled with 2-yard cone gates. On the coach's whistle, players stop the ball dead with the sole of their foot and sprint to a new gate.
                    </p>

                    <!-- Coaching Cues -->
                    <div class="bg-pink-50/80 rounded-xl p-4 border border-pink-200/80 space-y-2">
                        <h5 class="text-xs font-extrabold uppercase tracking-wider text-zinc-950 flex items-center gap-1.5">
                            <svg class="w-4 h-4 text-pink-600" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"></path></svg>
                            U11 Key Coaching Cues (Keep under 30s)
                        </h5>
                        <ul id="coaching-cues" class="space-y-1.5 text-xs sm:text-sm text-zinc-900 list-disc pl-4"></ul>
                    </div>

                    <!-- Step Up / Step Down -->
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-1">
                        <div class="bg-zinc-100 rounded-xl p-3 border border-zinc-200">
                            <span class="text-[11px] font-bold uppercase tracking-wider text-zinc-800 block mb-1">Make It Easier</span>
                            <p id="step-down" class="text-xs text-zinc-700">Allow players two touches to control before stopping the ball.</p>
                        </div>
                        <div class="bg-pink-50 rounded-xl p-3 border border-pink-200">
                            <span class="text-[11px] font-bold uppercase tracking-wider text-pink-800 block mb-1">Challenge Them</span>
                            <p id="step-up" class="text-xs text-zinc-700">Use weak foot only through gates or add two taggers without balls.</p>
                        </div>
                    </div>
                </div>

                <!-- Session Completion Tracker -->
                <div class="bg-white rounded-2xl p-4 shadow-sm border border-zinc-200/80 flex items-center justify-between no-print">
                    <div>
                        <p class="text-xs font-bold text-zinc-900">FC Kirkby Miami Progress</p>
                        <p id="progress-summary" class="text-xs text-zinc-500">0 of 48 session blocks completed</p>
                    </div>
                    <button id="mark-complete-btn" class="px-4 py-2 rounded-xl text-xs font-bold transition shadow-sm bg-black text-pink-400 hover:bg-zinc-900">
                        Mark Block Done
                    </button>
                </div>
            </div>

        </section>

        <!-- Quick Weekly Player Check-In Strip -->
        <section class="bg-white rounded-2xl p-5 shadow-sm border border-zinc-200/80 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
                <div>
                    <h4 id="quick-checkin-title" class="text-sm font-bold text-zinc-950">Week 1 Squad Attendance</h4>
                    <p id="quick-checkin-subtitle" class="text-xs text-zinc-500">View who trained this week and open individual progress cards.</p>
                </div>
                <button onclick="switchView('squad')" class="text-xs font-bold text-pink-700 hover:text-pink-800 bg-pink-50 px-3 py-1.5 rounded-xl border border-pink-200/80 transition">
                    Open Squad Progress &rarr;
                </button>
            </div>
            <div id="quick-player-strip" class="grid grid-cols-2 sm:grid-cols-5 gap-2.5"></div>
        </section>
    </main>

    <!-- Squad Roster & Individual Player Records View (Max 10 Players) -->
    <main id="squad-view" class="hidden flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-6">
        <!-- Squad Header & Add Player Bar -->
        <section class="bg-white rounded-2xl p-5 sm:p-6 shadow-sm border border-zinc-200/80 flex flex-col md:flex-row md:items-center justify-between gap-4">
            <div>
                <div class="flex items-center gap-2">
                    <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-black text-pink-400">FC KIRKBY MIAMI U11</span>
                    <span id="roster-capacity-label" class="text-xs font-semibold text-zinc-500">0 of 10 Squad Spots Used</span>
                </div>
                <h2 class="text-2xl font-extrabold text-zinc-950 mt-1">Squad Roster & Individual Progress</h2>
                <p id="squad-header-desc" class="text-xs sm:text-sm text-zinc-600">Select any player card to view their 12-week attendance, skill ratings, and coach feedback.</p>
            </div>

            <form id="add-player-form" class="hidden flex-wrap sm:flex-nowrap items-center gap-2 no-print">
                <input type="text" id="new-player-name" maxlength="24" placeholder="Player name (e.g. Leo M.)" required
                    class="px-3.5 py-2 rounded-xl border border-zinc-300 text-sm focus:outline-none focus:ring-2 focus:ring-pink-500 w-full sm:w-48">
                <select id="new-player-pos" class="px-3 py-2 rounded-xl border border-zinc-300 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-pink-500">
                    <option value="All-Rounder">All-Rounder</option>
                    <option value="Goalkeeper">Goalkeeper</option>
                    <option value="Defender">Defender</option>
                    <option value="Midfielder">Midfielder</option>
                    <option value="Forward">Forward</option>
                </select>
                <button type="submit" id="add-player-btn" class="px-4 py-2 rounded-xl bg-pink-600 hover:bg-pink-500 text-white text-xs font-bold whitespace-nowrap transition shadow-sm">
                    + Add Player
                </button>
            </form>
        </section>

        <!-- Squad Grid + Individual Player Detail Drawer -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
            <!-- Left: 10-Player Roster Cards (7 cols) -->
            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-3.5" id="squad-cards-grid"></div>

            <!-- Right: Selected Player Individual Record Card (5 cols) -->
            <div class="lg:col-span-5 bg-white rounded-2xl p-5 shadow-sm border border-zinc-200/80 space-y-5 sticky top-24" id="player-detail-panel"></div>
        </div>
    </main>

    <!-- Coach Mode Unlock Modal -->
    <div id="coach-modal" class="fixed inset-0 z-50 hidden bg-black/75 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl max-w-sm w-full p-6 shadow-2xl border border-zinc-200 space-y-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <span class="w-8 h-8 rounded-xl bg-black text-pink-400 flex items-center justify-center font-bold">🔐</span>
                    <h3 class="text-base font-extrabold text-zinc-950">FC Kirkby Miami Coach Access</h3>
                </div>
                <button onclick="closeCoachModal()" class="text-zinc-400 hover:text-zinc-600 text-lg font-bold px-1">&times;</button>
            </div>
            <p class="text-xs text-zinc-600 leading-relaxed">
                Parents view this hub in <strong>Read-Only Mode</strong>. Enter your 4-digit Coach PIN to unlock editing for player names, attendance, ratings, and notes.
                <span class="block mt-1 text-zinc-500">(Default Coach PIN: <strong class="font-mono text-zinc-900">2011</strong> — you can change it once unlocked)</span>
            </p>
            <form id="coach-pin-form" class="space-y-3">
                <input type="password" id="coach-pin-input" inputmode="numeric" maxlength="8" placeholder="Enter Coach PIN"
                    class="w-full px-3.5 py-2.5 rounded-xl border border-zinc-300 text-sm font-mono tracking-widest text-center focus:outline-none focus:ring-2 focus:ring-pink-500" required>
                <p id="coach-pin-error" class="hidden text-xs font-semibold text-pink-600 text-center">Incorrect Coach PIN. Try again.</p>
                <div class="flex items-center gap-2 pt-1">
                    <button type="button" onclick="closeCoachModal()" class="flex-1 py-2.5 rounded-xl border border-zinc-300 text-xs font-bold text-zinc-700 hover:bg-zinc-50 transition">
                        Stay in Parent View
                    </button>
                    <button type="submit" class="flex-1 py-2.5 rounded-xl bg-black hover:bg-zinc-900 text-pink-400 text-xs font-bold transition shadow-sm">
                        Unlock Coach Mode
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- Custom Toast Notification -->
    <div id="toast-msg" class="fixed bottom-5 right-5 z-50 hidden bg-black text-pink-300 text-xs font-semibold px-4 py-3 rounded-xl shadow-lg border border-pink-500/40 transition-opacity"></div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // 12-Week Back-to-Basics U11 Training Plan Data
        const trainingPlan = [
            {
                week: 1,
                title: "First Touch & Cushion Control",
                goal: "Take the pace off the ball with a relaxed ankle and push the first touch into open space away from pressure.",
                equipment: ["10x Size 4 Footballs", "16x Flat Cones", "4x Bibs", "Stopwatch / Whistle"],
                phases: [
                    {
                        id: "w1p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Gates & Touches",
                        area: "20x20 yds",
                        desc: "All players dribble with a ball inside a 20x20 yard grid filled with 2-yard cone gates. Dribble cleanly through gates using inside/outside touches; on the whistle, cushion-stop the ball dead with the sole.",
                        cues: [
                            "Keep head up between touches to spot open gates",
                            "Soft ankle on the whistle — trap the ball under your sole",
                            "Accelerate into space right after stopping"
                        ],
                        stepDown: "Allow two touches to stop the ball on the whistle.",
                        stepUp: "Weak foot only through gates, or add two taggers without balls.",
                        diagram: {
                            boxes: [[130, 60, 540, 380]],
                            gates: [[220, 130, 260, 130], [520, 140, 560, 140], [360, 240, 400, 240], [230, 350, 270, 350], [510, 340, 550, 340]],
                            players: [
                                { x: 180, y: 180, team: "blue", label: "P1", ball: true },
                                { x: 470, y: 110, team: "blue", label: "P2", ball: true },
                                { x: 320, y: 290, team: "blue", label: "P3", ball: true },
                                { x: 580, y: 280, team: "blue", label: "P4", ball: true }
                            ],
                            arrows: [
                                { type: "dribble", x1: 180, y1: 180, x2: 240, y2: 130 },
                                { type: "dribble", x1: 240, y1: 130, x2: 330, y2: 165 },
                                { type: "dribble", x1: 470, y1: 110, x2: 540, y2: 140 },
                                { type: "dribble", x1: 320, y1: 290, x2: 380, y2: 240 },
                                { type: "dribble", x1: 580, y1: 280, x2: 530, y2: 340 }
                            ]
                        }
                    },
                    {
                        id: "w1p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Pass, Cushion & Touch Out",
                        area: "10x15 yds per pair",
                        desc: "In pairs 8–10 yards apart across a middle cone gate, server plays a firm ground pass. Receiver cushions the ball across their body past the center cone and passes back.",
                        cues: [
                            "Get on your toes and behind the line of the ball",
                            "Withdraw your foot slightly on impact like catching an egg",
                            "Push the first touch 1 yard to the side, not stuck under your feet"
                        ],
                        stepDown: "Shorten distance to 6 yards and allow two touches to set.",
                        stepUp: "Server calls 'Left' or 'Right' just before the ball arrives.",
                        diagram: {
                            gates: [[390, 140, 410, 140], [390, 340, 410, 340]],
                            players: [
                                { x: 240, y: 140, team: "blue", label: "P1", ball: true },
                                { x: 560, y: 140, team: "red", label: "P2", ball: false },
                                { x: 240, y: 340, team: "blue", label: "P3", ball: true },
                                { x: 560, y: 340, team: "red", label: "P4", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 240, y1: 140, x2: 545, y2: 140 },
                                { type: "dribble", x1: 560, y1: 140, x2: 530, y2: 185 },
                                { type: "pass", x1: 530, y1: 185, x2: 255, y2: 150 },
                                { type: "pass", x1: 240, y1: 340, x2: 545, y2: 340 },
                                { type: "dribble", x1: 560, y1: 340, x2: 530, y2: 295 }
                            ]
                        }
                    },
                    {
                        id: "w1p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Two-Touch Possession Box",
                        area: "18x18 yds",
                        desc: "4v2 or 5v2 possession square. Outside attackers must take two touches (cushion + pass) to connect 5 passes for a point. Defenders swap in when they win or force the ball out.",
                        cues: [
                            "Angle your body open before the ball arrives",
                            "First touch takes you away from the closing defender",
                            "Support angles left and right of the ball carrier"
                        ],
                        stepDown: "Unlimited touches for attackers; 4 passes equals a point.",
                        stepUp: "Add a 3rd defender or require first touch to cross an imaginary line.",
                        diagram: {
                            boxes: [[220, 90, 360, 320]],
                            players: [
                                { x: 245, y: 120, team: "blue", label: "A1", ball: true },
                                { x: 555, y: 120, team: "blue", label: "A2", ball: false },
                                { x: 555, y: 380, team: "blue", label: "A3", ball: false },
                                { x: 245, y: 380, team: "blue", label: "A4", ball: false },
                                { x: 380, y: 210, team: "red", label: "D1", ball: false },
                                { x: 430, y: 290, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 245, y1: 120, x2: 540, y2: 120 },
                                { type: "run", x1: 555, y1: 120, x2: 525, y2: 155 },
                                { type: "pass", x1: 540, y1: 120, x2: 550, y2: 365 },
                                { type: "run", x1: 380, y1: 210, x2: 470, y2: 165 }
                            ]
                        }
                    },
                    {
                        id: "w1p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Knockout Shield & Control",
                        area: "22x22 yds",
                        desc: "Every player dribbles their own ball inside the square while trying to poke other players' balls out of bounds. Knocked-out players do 5 toe-taps and jump right back in!",
                        cues: [
                            "Keep your ball close with small, soft touches",
                            "Place your body between your ball and opponents",
                            "Scan over your shoulder before poking someone else's ball"
                        ],
                        stepDown: "Create a 'safe island' circle in the center for 3 seconds.",
                        stepUp: "Shrink the grid every 2 minutes for a final champion round.",
                        diagram: {
                            boxes: [[170, 70, 460, 360]],
                            players: [
                                { x: 260, y: 160, team: "blue", label: "P1", ball: true },
                                { x: 340, y: 195, team: "red", label: "P2", ball: true },
                                { x: 500, y: 210, team: "blue", label: "P3", ball: true },
                                { x: 310, y: 330, team: "red", label: "P4", ball: true },
                                { x: 520, y: 340, team: "blue", label: "P5", ball: true }
                            ],
                            arrows: [
                                { type: "dribble", x1: 260, y1: 160, x2: 315, y2: 185 },
                                { type: "dribble", x1: 340, y1: 195, x2: 410, y2: 140 },
                                { type: "dribble", x1: 500, y1: 210, x2: 455, y2: 285 },
                                { type: "dribble", x1: 310, y1: 330, x2: 230, y2: 280 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 2,
                title: "Short Passing Weight & Accuracy",
                goal: "Lock the ankle, plant the non-kicking foot beside the ball, and strike through the middle so passes stay flat.",
                equipment: ["10x Size 4 Footballs", "18x Cones", "5x Bibs", "2x Mini Goals"],
                phases: [
                    {
                        id: "w2p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Shadow & Mirror",
                        area: "22x22 yds",
                        desc: "In pairs, the leader dribbles and changes speed/direction while the shadow keeps their ball under control 3 yards behind. Swap roles every 90 seconds.",
                        cues: [
                            "Quick peeks up so you don't lose your partner",
                            "Use inside and outside of both feet to change direction",
                            "Match your partner's bursts of speed"
                        ],
                        stepDown: "Shadow runs without a ball for the first 2 minutes.",
                        stepUp: "On coach's clap, shadow passes their ball through leader's legs.",
                        diagram: {
                            boxes: [[150, 65, 500, 370]],
                            players: [
                                { x: 240, y: 160, team: "blue", label: "L1", ball: true },
                                { x: 200, y: 200, team: "red", label: "S1", ball: true },
                                { x: 510, y: 310, team: "blue", label: "L2", ball: true },
                                { x: 555, y: 345, team: "red", label: "S2", ball: true }
                            ],
                            arrows: [
                                { type: "dribble", x1: 240, y1: 160, x2: 390, y2: 140 },
                                { type: "dribble", x1: 200, y1: 200, x2: 345, y2: 175 },
                                { type: "dribble", x1: 510, y1: 310, x2: 380, y2: 340 },
                                { type: "dribble", x1: 555, y1: 345, x2: 430, y2: 365 }
                            ]
                        }
                    },
                    {
                        id: "w2p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Target Gate Passing",
                        area: "25x20 yds",
                        desc: "Pairs move around the grid passing through 2-yard cone gates to each other. Score 1 point for every clean pass through a gate without touching a cone.",
                        cues: [
                            "Non-kicking foot points straight at your partner",
                            "Lock ankle, toes slightly up, strike center of ball with inside foot",
                            "Follow through smoothly toward the target"
                        ],
                        stepDown: "Widen gates to 3 yards.",
                        stepUp: "Limit to two touches max and forbid passing through the same gate twice in a row.",
                        diagram: {
                            boxes: [[140, 60, 520, 380]],
                            gates: [[290, 150, 320, 180], [480, 140, 510, 170], [380, 250, 420, 250], [270, 330, 300, 360], [500, 320, 530, 350]],
                            players: [
                                { x: 230, y: 130, team: "blue", label: "P1", ball: true },
                                { x: 370, y: 200, team: "blue", label: "P2", ball: false },
                                { x: 450, y: 370, team: "red", label: "P3", ball: true },
                                { x: 560, y: 290, team: "red", label: "P4", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 230, y1: 130, x2: 360, y2: 195 },
                                { type: "run", x1: 230, y1: 130, x2: 330, y2: 270 },
                                { type: "pass", x1: 450, y1: 370, x2: 550, y2: 300 },
                                { type: "run", x1: 450, y1: 370, x2: 460, y2: 240 }
                            ]
                        }
                    },
                    {
                        id: "w2p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "3-Pass Gate & Goal Game",
                        area: "30x22 yds",
                        desc: "5v5 small-sided match with two wide cone gates in midfield and mini-goals at each end. Teams earn 1 bonus point for passing through a midfield gate before scoring.",
                        cues: [
                            "Look for the early forward pass when a gate is open",
                            "Move into space immediately after you pass",
                            "Communicate with your teammate's name"
                        ],
                        stepDown: "Any 3 consecutive passes anywhere earns a bonus point.",
                        stepUp: "Goals only count after passing through at least one midfield gate.",
                        diagram: {
                            boxes: [[100, 55, 600, 390]],
                            goals: [[95, 215, 95, 285], [705, 215, 705, 285]],
                            gates: [[390, 120, 410, 120], [390, 380, 410, 380]],
                            players: [
                                { x: 220, y: 240, team: "blue", label: "B1", ball: true },
                                { x: 340, y: 130, team: "blue", label: "B2", ball: false },
                                { x: 520, y: 150, team: "blue", label: "B3", ball: false },
                                { x: 360, y: 230, team: "red", label: "R1", ball: false },
                                { x: 560, y: 260, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 220, y1: 240, x2: 335, y2: 135 },
                                { type: "pass", x1: 340, y1: 130, x2: 505, y2: 145 },
                                { type: "run", x1: 520, y1: 150, x2: 610, y2: 225 }
                            ]
                        }
                    },
                    {
                        id: "w2p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Rapid Pairs Wembley",
                        area: "24x20 yds",
                        desc: "Pairs compete against each other in fast 90-second 2v2 rounds to a single goal with a rotating keeper. Scoring pair stays on; next pair sprints in immediately!",
                        cues: [
                            "Quick wall-passes (1-2s) to beat the defender",
                            "Follow every shot in for rebounds",
                            "High energy and positive encouragement"
                        ],
                        stepDown: "Allow 3 passes max before shooting.",
                        stepUp: "First-time finishes count as double wins.",
                        diagram: {
                            boxes: [[200, 70, 440, 360]],
                            goals: [[640, 200, 640, 300]],
                            players: [
                                { x: 270, y: 180, team: "blue", label: "B1", ball: true },
                                { x: 280, y: 310, team: "blue", label: "B2", ball: false },
                                { x: 450, y: 245, team: "red", label: "R1", ball: false },
                                { x: 615, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 270, y1: 180, x2: 285, y2: 300 },
                                { type: "run", x1: 270, y1: 180, x2: 430, y2: 165 },
                                { type: "pass", x1: 285, y1: 300, x2: 425, y2: 170 },
                                { type: "pass", x1: 430, y1: 165, x2: 625, y2: 225 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 3,
                title: "Dribbling & Close Control Under Pressure",
                goal: "Use small pinky-toe touches at speed, sell a convincing body feint, and burst past defenders into space.",
                equipment: ["10x Size 4 Footballs", "16x Cones", "5x Bibs"],
                phases: [
                    {
                        id: "w3p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Traffic Lights & Skill Moves",
                        area: "22x22 yds",
                        desc: "Players dribble in a grid responding to coach commands: Green (laces sprint), Amber (inside-outside ticks), Red (sole stop), Blue (outside hook turn).",
                        cues: [
                            "Push the ball ahead with your laces when sprinting in space",
                            "Keep knees bent and low center of gravity on turns",
                            "Eyes up to avoid traffic"
                        ],
                        stepDown: "Give players 2 seconds to react to each color call.",
                        stepUp: "Hold up colored cones silently so players must scan to see the signal.",
                        diagram: {
                            boxes: [[150, 65, 500, 370]],
                            players: [
                                { x: 220, y: 140, team: "blue", label: "P1", ball: true },
                                { x: 480, y: 150, team: "blue", label: "P2", ball: true },
                                { x: 260, y: 340, team: "blue", label: "P3", ball: true },
                                { x: 520, y: 320, team: "blue", label: "P4", ball: true }
                            ],
                            arrows: [
                                { type: "dribble", x1: 220, y1: 140, x2: 360, y2: 210 },
                                { type: "dribble", x1: 480, y1: 150, x2: 390, y2: 110 },
                                { type: "dribble", x1: 260, y1: 340, x2: 350, y2: 280 },
                                { type: "dribble", x1: 520, y1: 320, x2: 430, y2: 365 }
                            ]
                        }
                    },
                    {
                        id: "w3p2",
                        type: "Core Block",
                        duration: 20,
                        name: "1v1 Feint & Burst Channels",
                        area: "15x10 yds per channel",
                        desc: "Attacker dribbles at a defender starting on the halfway cone. Attacker drops their shoulder one way and explodes past with the outside of the foot across the end line.",
                        cues: [
                            "Attack the defender at speed to make them commit",
                            "Big step/drop of the shoulder to sell the fake",
                            "Big touch past the defender and accelerate into the space behind"
                        ],
                        stepDown: "Defender starts passive (jockeying only without tackling).",
                        stepUp: "Add two end gates so the attacker must pick the open side.",
                        diagram: {
                            boxes: [[170, 90, 460, 140], [170, 270, 460, 140]],
                            players: [
                                { x: 210, y: 160, team: "blue", label: "A1", ball: true },
                                { x: 410, y: 160, team: "red", label: "D1", ball: false },
                                { x: 210, y: 340, team: "blue", label: "A2", ball: true },
                                { x: 410, y: 340, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 210, y1: 160, x2: 355, y2: 160 },
                                { type: "dribble", x1: 355, y1: 160, x2: 435, y2: 115 },
                                { type: "dribble", x1: 435, y1: 115, x2: 590, y2: 125 },
                                { type: "dribble", x1: 210, y1: 340, x2: 355, y2: 340 },
                                { type: "dribble", x1: 355, y1: 340, x2: 440, y2: 385 }
                            ]
                        }
                    },
                    {
                        id: "w3p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "2v2 / 3v3 End-Zone Dribble Match",
                        area: "28x20 yds",
                        desc: "Instead of shooting at goals, teams score by dribbling the ball under control across the opponent's 2-yard end zone.",
                        cues: [
                            "Recognize when you have a 1v1 and be brave to take them on",
                            "Use a pass to isolate your teammate 1v1 on the wing",
                            "Stop the ball inside the zone to score"
                        ],
                        stepDown: "Make the end zone 3 yards deep.",
                        stepUp: "Award 2 points if you beat a defender 1v1 right before entering the zone.",
                        diagram: {
                            boxes: [[120, 60, 560, 380], [120, 60, 45, 380], [635, 60, 45, 380]],
                            players: [
                                { x: 260, y: 170, team: "blue", label: "B1", ball: true },
                                { x: 310, y: 330, team: "blue", label: "B2", ball: false },
                                { x: 460, y: 190, team: "red", label: "R1", ball: false },
                                { x: 520, y: 310, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 260, y1: 170, x2: 415, y2: 175 },
                                { type: "dribble", x1: 415, y1: 175, x2: 500, y2: 120 },
                                { type: "dribble", x1: 500, y1: 120, x2: 650, y2: 130 }
                            ]
                        }
                    },
                    {
                        id: "w3p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Treasure Island Raid",
                        area: "25x25 yds",
                        desc: "Two teams of 5 start at opposite corners. All 10 footballs sit in the center circle. On 'Go!', players sprint in, steal one ball at a time, and dribble it back to their home base!",
                        cues: [
                            "Quick turns out of the middle with the ball under control",
                            "Accelerate home using your laces",
                            "Once center is empty, teams can raid each other's bases for 45 seconds!"
                        ],
                        stepDown: "No raiding other bases — just collect from the middle.",
                        stepUp: "Players must perform a drag-back or step-over before leaving the center circle.",
                        diagram: {
                            boxes: [[130, 55, 110, 110], [560, 335, 110, 110]],
                            players: [
                                { x: 185, y: 110, team: "blue", label: "B1", ball: false },
                                { x: 225, y: 145, team: "blue", label: "B2", ball: false },
                                { x: 400, y: 250, team: "blue", label: "B3", ball: true },
                                { x: 615, y: 390, team: "red", label: "R1", ball: false },
                                { x: 575, y: 355, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 185, y1: 110, x2: 375, y2: 230 },
                                { type: "dribble", x1: 400, y1: 250, x2: 205, y2: 125 },
                                { type: "run", x1: 615, y1: 390, x2: 425, y2: 270 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 4,
                title: "1v1 Defending & Body Positioning",
                goal: "Close down fast, slow down early, stay low and side-on to force the attacker wide, and stay on your feet.",
                equipment: ["8x Size 4 Footballs", "16x Cones", "5x Bibs", "2x Mini Goals"],
                phases: [
                    {
                        id: "w4p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Jockey & Shadow Footwork",
                        area: "20x20 yds",
                        desc: "In pairs without a ball first (then with attacker dribbling), defender mirrors lateral movement staying arm's length away, knees bent, on the balls of their feet.",
                        cues: [
                            "Fast feet on approach, slow down 2 yards before the attacker",
                            "Side-on surf stance — don't stand flat-footed with square hips",
                            "Watch the ball, not the attacker's shoulders"
                        ],
                        stepDown: "Attacker jogs laterally without a ball so defender practices footwork.",
                        stepUp: "Attacker tries to touch either side cone while defender blocks the path.",
                        diagram: {
                            boxes: [[180, 70, 440, 360]],
                            players: [
                                { x: 280, y: 170, team: "blue", label: "A1", ball: true },
                                { x: 350, y: 190, team: "red", label: "D1", ball: false },
                                { x: 470, y: 310, team: "blue", label: "A2", ball: true },
                                { x: 530, y: 290, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 280, y1: 170, x2: 280, y2: 310 },
                                { type: "run", x1: 350, y1: 190, x2: 350, y2: 325 },
                                { type: "dribble", x1: 470, y1: 310, x2: 470, y2: 170 },
                                { type: "run", x1: 530, y1: 290, x2: 530, y2: 165 }
                            ]
                        }
                    },
                    {
                        id: "w4p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Delay, Force Wide & Win",
                        area: "18x12 yds per grid",
                        desc: "Defender passes across to attacker and closes down immediately. Defender angles their run to block the central gate and force the attacker toward the wide sidelines.",
                        cues: [
                            "Arc your run as you close down to block the inside lane",
                            "Stay patient — don't dive in until the attacker takes a heavy touch",
                            "Step in with a strong, low block tackle when the ball is exposed"
                        ],
                        stepDown: "Defender starts halfway up the channel so they don't have to sprint far.",
                        stepUp: "If defender wins the ball, they transition to score through the attacker's gate.",
                        diagram: {
                            boxes: [[180, 80, 440, 340]],
                            gates: [[590, 120, 590, 170], [590, 330, 590, 380]],
                            players: [
                                { x: 220, y: 250, team: "blue", label: "A1", ball: true },
                                { x: 540, y: 250, team: "red", label: "D1", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 540, y1: 250, x2: 370, y2: 230 },
                                { type: "dribble", x1: 220, y1: 250, x2: 340, y2: 260 },
                                { type: "dribble", x1: 340, y1: 260, x2: 565, y2: 355 }
                            ]
                        }
                    },
                    {
                        id: "w4p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "2v2 Cover & Balance Mini-Goals",
                        area: "26x20 yds",
                        desc: "2v2 small-sided game with two mini-goals at each end. First defender presses the ball; second defender drops slightly behind to cover the second goal.",
                        cues: [
                            "Nearest player presses ('I've got ball!'), partner covers ('I've got cover!')",
                            "Keep tight distance between the two defenders so attackers can't split you",
                            "Counter-attack quickly as soon as you win possession"
                        ],
                        stepDown: "Play 3v2 in favor of defenders for 5 minutes to build confidence.",
                        stepUp: "Award 2 points to defenders if they win the ball inside the attacking half.",
                        diagram: {
                            boxes: [[130, 65, 540, 370]],
                            goals: [[125, 115, 125, 175], [125, 325, 125, 385], [675, 115, 675, 175], [675, 325, 675, 385]],
                            players: [
                                { x: 470, y: 170, team: "blue", label: "A1", ball: true },
                                { x: 490, y: 320, team: "blue", label: "A2", ball: false },
                                { x: 350, y: 185, team: "red", label: "D1", ball: false },
                                { x: 270, y: 260, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 470, y1: 170, x2: 375, y2: 175 },
                                { type: "run", x1: 350, y1: 185, x2: 390, y2: 180 },
                                { type: "run", x1: 270, y1: 260, x2: 295, y2: 225 }
                            ]
                        }
                    },
                    {
                        id: "w4p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Football Bulldog Crossing",
                        area: "30x20 yds",
                        desc: "Two defenders start in the middle zone. Attackers dribble from one end line to the other. If a defender kicks a player's ball out, that player joins the defenders for the next wave!",
                        cues: [
                            "Defenders work together to trap dribblers near the sidelines",
                            "Time your tackle cleanly — no sliding",
                            "Attackers use changes of pace to burst through gaps"
                        ],
                        stepDown: "Defenders must hold a bib between them for the first round.",
                        stepUp: "Attackers only get 8 seconds to cross once the coach shouts 'Go!'.",
                        diagram: {
                            boxes: [[120, 60, 560, 380]],
                            players: [
                                { x: 165, y: 130, team: "blue", label: "P1", ball: true },
                                { x: 165, y: 250, team: "blue", label: "P2", ball: true },
                                { x: 165, y: 370, team: "blue", label: "P3", ball: true },
                                { x: 400, y: 185, team: "red", label: "D1", ball: false },
                                { x: 400, y: 315, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 165, y1: 130, x2: 635, y2: 120 },
                                { type: "dribble", x1: 165, y1: 250, x2: 635, y2: 265 },
                                { type: "dribble", x1: 165, y1: 370, x2: 635, y2: 380 },
                                { type: "run", x1: 400, y1: 185, x2: 370, y2: 135 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 5,
                title: "Receiving on the Half-Turn & Scanning",
                goal: "Check over your shoulder before the ball arrives, open your hips, and play forward on your second touch.",
                equipment: ["10x Size 4 Footballs", "16x Cones (Multi-Color)", "5x Bibs", "4x Mini Goals"],
                phases: [
                    {
                        id: "w5p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Color Scan Calls",
                        area: "20x20 yds",
                        desc: "In pairs 8 yards apart, server passes while coach or a 3rd player behind the receiver holds up a colored cone. Receiver scans over shoulder, shouts the color, and turns out.",
                        cues: [
                            "Look over your shoulder while the ball is travelling to you",
                            "Receive with your back foot so your body faces forward",
                            "Shout the color clearly before touching the ball"
                        ],
                        stepDown: "Hold the cone up before the pass is kicked.",
                        stepUp: "Shout the color AND turn toward the matching colored cone gate.",
                        diagram: {
                            players: [
                                { x: 220, y: 250, team: "blue", label: "P1", ball: true },
                                { x: 450, y: 250, team: "blue", label: "P2", ball: false },
                                { x: 600, y: 170, team: "red", label: "C1", ball: false }
                            ],
                            gates: [[590, 145, 610, 145], [590, 355, 610, 355]],
                            arrows: [
                                { type: "pass", x1: 220, y1: 250, x2: 435, y2: 250 },
                                { type: "run", x1: 450, y1: 250, x2: 530, y2: 205 }
                            ]
                        }
                    },
                    {
                        id: "w5p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Check Away & Turn Out",
                        area: "22x16 yds",
                        desc: "Middle player checks toward a mannequin/cone, peels off into space, scans, receives on the half-turn from End Player 1, and passes forward to End Player 2.",
                        cues: [
                            "Two movements: fake short, then check away into space",
                            "Open your hips so you can see both ends of the pitch",
                            "Take your first touch forward with the inside of your back foot"
                        ],
                        stepDown: "Remove the passive defender cone until players nail the footwork.",
                        stepUp: "Add a live shadow defender who tracks behind the middle player.",
                        diagram: {
                            gates: [[390, 220, 410, 220]],
                            players: [
                                { x: 180, y: 250, team: "blue", label: "E1", ball: true },
                                { x: 395, y: 250, team: "blue", label: "M1", ball: false },
                                { x: 620, y: 250, team: "blue", label: "E2", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 395, y1: 250, x2: 395, y2: 310 },
                                { type: "pass", x1: 180, y1: 250, x2: 385, y2: 310 },
                                { type: "dribble", x1: 395, y1: 310, x2: 455, y2: 300 },
                                { type: "pass", x1: 455, y1: 300, x2: 605, y2: 255 }
                            ]
                        }
                    },
                    {
                        id: "w5p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Four-Goal Switch Match",
                        area: "32x24 yds",
                        desc: "5v5 game with two mini-goals at each end (wide left and wide right) to reward scanning and switching play away from crowded areas.",
                        cues: [
                            "Scan before receiving: if one side is blocked, switch to the open goal",
                            "Central players stay on the half-turn to connect left to right",
                            "Spread out wide when your team wins the ball"
                        ],
                        stepDown: "Allow unlimited touches and widen all 4 mini-goals.",
                        stepUp: "Bonus point if a central player receives on the half-turn and assists a goal.",
                        diagram: {
                            boxes: [[100, 55, 600, 390]],
                            goals: [[95, 100, 95, 165], [95, 335, 95, 400], [705, 100, 705, 165], [705, 335, 705, 400]],
                            players: [
                                { x: 240, y: 150, team: "blue", label: "B1", ball: true },
                                { x: 390, y: 250, team: "blue", label: "B2", ball: false },
                                { x: 530, y: 350, team: "blue", label: "B3", ball: false },
                                { x: 330, y: 165, team: "red", label: "R1", ball: false },
                                { x: 480, y: 220, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 240, y1: 150, x2: 380, y2: 245 },
                                { type: "pass", x1: 390, y1: 250, x2: 520, y2: 345 },
                                { type: "pass", x1: 530, y1: 350, x2: 690, y2: 365 }
                            ]
                        }
                    },
                    {
                        id: "w5p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Miami Champions League Cup",
                        area: "30x22 yds",
                        desc: "Split the 10 players into two 5-a-side squads (or three fast-rotating teams) for high-tempo 3-minute World Cup finals matches with golden-goal tiebreakers.",
                        cues: [
                            "Put everything together: scan, first touch, pass, and move",
                            "Celebrate great teamwork and passes just as much as goals",
                            "Quick restarts so the ball stays rolling"
                        ],
                        stepDown: "Coach feeds a new ball in immediately whenever one goes out.",
                        stepUp: "Last minute of each match counts double!",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 205, 105, 295], [695, 205, 695, 295]],
                            players: [
                                { x: 240, y: 250, team: "blue", label: "B1", ball: true },
                                { x: 370, y: 140, team: "blue", label: "B2", ball: false },
                                { x: 510, y: 270, team: "blue", label: "B3", ball: false },
                                { x: 360, y: 255, team: "red", label: "R1", ball: false },
                                { x: 560, y: 185, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 240, y1: 250, x2: 360, y2: 145 },
                                { type: "pass", x1: 370, y1: 140, x2: 500, y2: 260 },
                                { type: "pass", x1: 510, y1: 270, x2: 685, y2: 250 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 6,
                title: "Shooting Technique & Composure",
                goal: "Take a clean preparation touch out of your feet, plant beside the ball, keep your knee over the ball, and hit the target.",
                equipment: ["10x Size 4 Footballs", "12x Cones", "5x Bibs", "1x 9v9 Goal + Cones"],
                phases: [
                    {
                        id: "w6p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Cone Sniper Target Hit",
                        area: "18x16 yds",
                        desc: "Players dribble to a shooting line 12 yards from a goal line lined with tall cones and strike low, accurate passes/shots to knock down as many cones as possible.",
                        cues: [
                            "Pick your target before you strike",
                            "Keep your head steady and knee over the ball so it stays low",
                            "Use inside of foot for accuracy, laces for power"
                        ],
                        stepDown: "Move shooting line to 9 yards.",
                        stepUp: "Must take a prep touch sideways before striking.",
                        diagram: {
                            gates: [[620, 130, 620, 130], [620, 190, 620, 190], [620, 250, 620, 250], [620, 310, 620, 310], [620, 370, 620, 370]],
                            players: [
                                { x: 300, y: 160, team: "blue", label: "P1", ball: true },
                                { x: 300, y: 250, team: "blue", label: "P2", ball: true },
                                { x: 300, y: 340, team: "blue", label: "P3", ball: true }
                            ],
                            arrows: [
                                { type: "dribble", x1: 300, y1: 160, x2: 410, y2: 160 },
                                { type: "pass", x1: 410, y1: 160, x2: 615, y2: 135 },
                                { type: "dribble", x1: 300, y1: 250, x2: 410, y2: 250 },
                                { type: "pass", x1: 410, y1: 250, x2: 615, y2: 250 },
                                { type: "dribble", x1: 300, y1: 340, x2: 410, y2: 340 },
                                { type: "pass", x1: 410, y1: 340, x2: 615, y2: 365 }
                            ]
                        }
                    },
                    {
                        id: "w6p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Set, Strike & Follow In",
                        area: "24x20 yds",
                        desc: "Server plays a pass to shooter at the edge of the box. Shooter takes one directional touch out of their feet, strikes cleanly at goal, and sprints in for any rebound.",
                        cues: [
                            "First touch pushes the ball 1 yard ahead at a slight angle",
                            "Plant your non-kicking foot firmly beside the ball pointing at the corner",
                            "Land on your kicking foot and follow every shot in"
                        ],
                        stepDown: "Shooter starts with the ball at their feet (self-set) before shooting.",
                        stepUp: "Add a recovering defender chasing from 3 yards behind.",
                        diagram: {
                            goals: [[680, 175, 680, 325]],
                            players: [
                                { x: 320, y: 140, team: "blue", label: "S1", ball: true },
                                { x: 430, y: 250, team: "blue", label: "A1", ball: false },
                                { x: 660, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 320, y1: 140, x2: 425, y2: 240 },
                                { type: "dribble", x1: 430, y1: 250, x2: 485, y2: 265 },
                                { type: "pass", x1: 485, y1: 265, x2: 675, y2: 205 },
                                { type: "run", x1: 485, y1: 265, x2: 590, y2: 255 }
                            ]
                        }
                    },
                    {
                        id: "w6p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Double-Point Shot Zone Match",
                        area: "34x24 yds",
                        desc: "5v5 match with goalkeepers. Any goal scored first-time or from inside the marked attacking shooting zone counts as 2 goals to encourage positive, composed finishing.",
                        cues: [
                            "Look up quickly before shooting — placement beats pure power",
                            "Attack the back post when a teammate shoots or crosses",
                            "Keep play fast with quick throw-ins and goal kicks"
                        ],
                        stepDown: "Every shot on target earns 1 point even if the keeper saves it.",
                        stepUp: "Two-touch limit inside the shooting zone.",
                        diagram: {
                            boxes: [[110, 60, 580, 380], [530, 60, 160, 380]],
                            goals: [[105, 190, 105, 310], [695, 190, 695, 310]],
                            players: [
                                { x: 410, y: 210, team: "blue", label: "B1", ball: true },
                                { x: 565, y: 310, team: "blue", label: "B2", ball: false },
                                { x: 495, y: 235, team: "red", label: "R1", ball: false },
                                { x: 675, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 410, y1: 210, x2: 555, y2: 305 },
                                { type: "pass", x1: 565, y1: 310, x2: 685, y2: 220 }
                            ]
                        }
                    },
                    {
                        id: "w6p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Crossbar Challenge & Penalty Shootout",
                        area: "Penalty Box",
                        desc: "Finish the mid-block with a team Crossbar Challenge from 12 yards (3 points for hitting the bar, 1 for the post), followed by an all-squad penalty shootout!",
                        cues: [
                            "Take a deep breath, pick your corner, and stick to your decision",
                            "Big cheers and encouragement for every taker and goalkeeper",
                            "Celebrate 6 weeks of hard work!"
                        ],
                        stepDown: "Move closer to 10 yards for the crossbar challenge.",
                        stepUp: "Weak-foot bonus round!",
                        diagram: {
                            goals: [[680, 165, 680, 335]],
                            players: [
                                { x: 460, y: 250, team: "blue", label: "P1", ball: true },
                                { x: 340, y: 170, team: "blue", label: "P2", ball: false },
                                { x: 340, y: 330, team: "blue", label: "P3", ball: false },
                                { x: 660, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 460, y1: 250, x2: 675, y2: 185 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 7,
                title: "Combination Play & Give-and-Go (1-2s)",
                goal: "Pass firmly into a teammate's front foot and immediately sprint into space behind the defender to receive the return pass.",
                equipment: ["10x Size 4 Footballs", "16x Cones", "5x Bibs", "2x Mini Goals"],
                phases: [
                    {
                        id: "w7p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Wall-Pass Cone Triangle Tag",
                        area: "22x22 yds",
                        desc: "Pairs move around a grid of cone triangles. One player passes around a cone to their partner and sprints around the other side to collect the return pass.",
                        cues: [
                            "Pass and sprint — never stand still admiring your pass",
                            "Wall player cushions the ball into the runner's path",
                            "Keep knees bent and accelerate off your first step"
                        ],
                        stepDown: "Allow the wall player two touches to set the return pass.",
                        stepUp: "One-touch wall passes only!",
                        diagram: {
                            boxes: [[150, 65, 500, 370]],
                            gates: [[300, 180, 300, 180], [490, 300, 490, 300]],
                            players: [
                                { x: 220, y: 150, team: "blue", label: "P1", ball: true },
                                { x: 350, y: 140, team: "blue", label: "P2", ball: false },
                                { x: 420, y: 330, team: "red", label: "P3", ball: true },
                                { x: 540, y: 340, team: "red", label: "P4", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 220, y1: 150, x2: 345, y2: 140 },
                                { type: "run", x1: 220, y1: 150, x2: 340, y2: 220 },
                                { type: "pass", x1: 350, y1: 140, x2: 345, y2: 215 },
                                { type: "pass", x1: 420, y1: 330, x2: 535, y2: 340 },
                                { type: "run", x1: 420, y1: 330, x2: 535, y2: 260 }
                            ]
                        }
                    },
                    {
                        id: "w7p2",
                        type: "Core Block",
                        duration: 20,
                        name: "2v1 Give-and-Go Bypass",
                        area: "20x14 yds",
                        desc: "Two attackers combine against one recovering defender. Attacker 1 dribbles at the defender, plays a crisp 1-2 around them with Attacker 2, and finishes through the end gate.",
                        cues: [
                            "Dribble close enough to freeze the defender before passing",
                            "Angle your sprint into the blind side behind the defender",
                            "Return pass must be weighted ahead of the runner, not behind"
                        ],
                        stepDown: "Defender can only move laterally along a central cone line.",
                        stepUp: "Add a second recovering defender if the 1-2 takes more than 3 seconds.",
                        diagram: {
                            boxes: [[160, 85, 480, 330]],
                            gates: [[615, 215, 615, 285]],
                            players: [
                                { x: 210, y: 210, team: "blue", label: "A1", ball: true },
                                { x: 360, y: 330, team: "blue", label: "A2", ball: false },
                                { x: 390, y: 210, team: "red", label: "D1", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 210, y1: 210, x2: 315, y2: 210 },
                                { type: "pass", x1: 315, y1: 210, x2: 360, y2: 320 },
                                { type: "run", x1: 315, y1: 210, x2: 475, y2: 195 },
                                { type: "pass", x1: 360, y1: 320, x2: 470, y2: 200 }
                            ]
                        }
                    },
                    {
                        id: "w7p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Double-Point Wall-Pass Match",
                        area: "30x22 yds",
                        desc: "5v5 small-sided game. Any goal scored after a give-and-go combination (Passer A -> Passer B -> Passer A) counts as 2 goals!",
                        cues: [
                            "Create triangles around the ball so there is always a wall option",
                            "Call '1-2!' or 'Hold!' to trigger the combination",
                            "Follow up the 1-2 with a quick shot or final pass"
                        ],
                        stepDown: "Any successful 1-2 in the attacking half earns 1 bonus point.",
                        stepUp: "Wall player is limited to one touch.",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 205, 105, 295], [695, 205, 695, 295]],
                            players: [
                                { x: 310, y: 200, team: "blue", label: "B1", ball: true },
                                { x: 430, y: 310, team: "blue", label: "B2", ball: false },
                                { x: 420, y: 205, team: "red", label: "R1", ball: false },
                                { x: 560, y: 250, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 310, y1: 200, x2: 425, y2: 305 },
                                { type: "run", x1: 310, y1: 200, x2: 505, y2: 185 },
                                { type: "pass", x1: 430, y1: 310, x2: 500, y2: 190 },
                                { type: "pass", x1: 505, y1: 185, x2: 685, y2: 245 }
                            ]
                        }
                    },
                    {
                        id: "w7p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Pinball Bounce-Man Arena",
                        area: "24x20 yds",
                        desc: "3v3 inside the pitch with 4 neutral 'Bounce Players' standing outside the sidelines. Attackers can bounce 1-2s off any outside player at any time!",
                        cues: [
                            "Use the outside bounce players to escape tight corners",
                            "Bounce players have 2 touches max and can't score",
                            "Swap outside and inside teams every 3 minutes"
                        ],
                        stepDown: "Outside bounce players have unlimited touches.",
                        stepUp: "Outside bounce players must play one-touch!",
                        diagram: {
                            boxes: [[160, 80, 480, 340]],
                            goals: [[155, 210, 155, 290], [645, 210, 645, 290]],
                            players: [
                                { x: 290, y: 170, team: "blue", label: "B1", ball: true },
                                { x: 400, y: 60, team: "pink", label: "W1", ball: false },
                                { x: 400, y: 440, team: "pink", label: "W2", ball: false },
                                { x: 370, y: 210, team: "red", label: "R1", ball: false },
                                { x: 480, y: 270, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 290, y1: 170, x2: 395, y2: 68 },
                                { type: "run", x1: 290, y1: 170, x2: 495, y2: 150 },
                                { type: "pass", x1: 400, y1: 60, x2: 490, y2: 150 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 8,
                title: "Width & Creating 2v1 Overloads",
                goal: "Stretch the pitch wide when in possession, recognize a 2v1 overload, and decide whether to pass or dribble.",
                equipment: ["10x Size 4 Footballs", "18x Cones", "5x Bibs", "2x Mini Goals"],
                phases: [
                    {
                        id: "w8p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Wide Wing Channel Relay",
                        area: "28x20 yds",
                        desc: "Players work in pairs down wide wing lanes: central player switches a crisp pass out to the winger, who dribbles at speed down the line and cuts back across.",
                        cues: [
                            "Winger hugs the touchline with open hips",
                            "Central passer leads the winger into space ahead",
                            "Burst down the flank using your laces"
                        ],
                        stepDown: "Winger stops the ball before dribbling down the line.",
                        stepUp: "Winger takes their first touch forward at full sprint.",
                        diagram: {
                            boxes: [[130, 60, 540, 380]],
                            players: [
                                { x: 240, y: 250, team: "blue", label: "C1", ball: true },
                                { x: 320, y: 95, team: "blue", label: "W1", ball: false },
                                { x: 240, y: 310, team: "red", label: "C2", ball: true },
                                { x: 320, y: 405, team: "red", label: "W2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 240, y1: 250, x2: 315, y2: 102 },
                                { type: "dribble", x1: 320, y1: 95, x2: 590, y2: 95 },
                                { type: "pass", x1: 240, y1: 310, x2: 315, y2: 398 },
                                { type: "dribble", x1: 320, y1: 405, x2: 590, y2: 405 }
                            ]
                        }
                    },
                    {
                        id: "w8p2",
                        type: "Core Block",
                        duration: 20,
                        name: "2v1 Overlap & Underlap Decision",
                        area: "24x16 yds",
                        desc: "Ball carrier drives toward a single defender while a wide teammate makes an overlapping run. Ball carrier decides: commit the defender and slip the overlap, or fake the pass and cut inside.",
                        cues: [
                            "Drive straight at the defender to force them to pick one player",
                            "Overlapper sprints around the outside calling 'Overlap!'",
                            "If defender steps wide to block the pass, dribble inside!"
                        ],
                        stepDown: "Defender must commit to the ball carrier once they cross the halfway cone.",
                        stepUp: "Add a goalkeeper at the end of the channel to finish on goal.",
                        diagram: {
                            boxes: [[160, 75, 480, 350]],
                            gates: [[615, 195, 615, 305]],
                            players: [
                                { x: 220, y: 260, team: "blue", label: "B1", ball: true },
                                { x: 230, y: 150, team: "blue", label: "B2", ball: false },
                                { x: 430, y: 240, team: "red", label: "D1", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 220, y1: 260, x2: 375, y2: 245 },
                                { type: "run", x1: 230, y1: 150, x2: 485, y2: 130 },
                                { type: "pass", x1: 375, y1: 245, x2: 480, y2: 135 }
                            ]
                        }
                    },
                    {
                        id: "w8p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Wide Wing-Zone Overload Game",
                        area: "34x26 yds",
                        desc: "5v5 match with 4-yard wide wing channels marked down both sides. Wingers have 3 seconds unopposed inside the wing channel to cross or combine into the middle.",
                        cues: [
                            "Make the pitch big — get wide as soon as our team wins the ball",
                            "Look to switch from a crowded wing to the open opposite wing",
                            "Support the winger with a central runner"
                        ],
                        stepDown: "Defenders cannot enter the wide wing channels at all.",
                        stepUp: "One defender may enter the wing channel after the winger takes their first touch.",
                        diagram: {
                            boxes: [[110, 55, 580, 390], [110, 55, 580, 65], [110, 380, 580, 65]],
                            goals: [[105, 205, 105, 295], [695, 205, 695, 295]],
                            players: [
                                { x: 330, y: 250, team: "blue", label: "B1", ball: true },
                                { x: 460, y: 88, team: "blue", label: "B2", ball: false },
                                { x: 520, y: 230, team: "blue", label: "B3", ball: false },
                                { x: 410, y: 230, team: "red", label: "R1", ball: false },
                                { x: 570, y: 250, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 330, y1: 250, x2: 455, y2: 92 },
                                { type: "dribble", x1: 460, y1: 88, x2: 590, y2: 95 },
                                { type: "pass", x1: 590, y1: 95, x2: 525, y2: 225 }
                            ]
                        }
                    },
                    {
                        id: "w8p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Attack vs Defense Wave Overload",
                        area: "30x22 yds",
                        desc: "Fast-paced 3v2 waves! Three attackers attack two defenders; as soon as a shot goes in or defenders win it, two new attackers join the defenders to counter the other way!",
                        cues: [
                            "Use the extra player (3v2) — pass around the two defenders",
                            "Attack at speed before extra defenders recover",
                            "High tempo and non-stop action"
                        ],
                        stepDown: "Start each wave from the halfway line on coach's call.",
                        stepUp: "Attackers have 10 seconds to finish their 3v2 overload!",
                        diagram: {
                            boxes: [[120, 65, 560, 370]],
                            goals: [[115, 205, 115, 295], [685, 205, 685, 295]],
                            players: [
                                { x: 340, y: 250, team: "blue", label: "B1", ball: true },
                                { x: 410, y: 120, team: "blue", label: "B2", ball: false },
                                { x: 410, y: 380, team: "blue", label: "B3", ball: false },
                                { x: 510, y: 205, team: "red", label: "R1", ball: false },
                                { x: 510, y: 295, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 340, y1: 250, x2: 405, y2: 125 },
                                { type: "run", x1: 410, y1: 380, x2: 560, y2: 340 },
                                { type: "pass", x1: 410, y1: 120, x2: 555, y2: 335 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 9,
                title: "Transition & Quick Counter-Attacks",
                goal: "React the split-second possession changes: look forward immediately when winning the ball, or sprint back goal-side when losing it.",
                equipment: ["10x Size 4 Footballs", "16x Cones", "5x Bibs", "2x Mini Goals"],
                phases: [
                    {
                        id: "w9p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Switch & Sprint Reaction Gates",
                        area: "22x22 yds",
                        desc: "Players dribble in pairs sharing one ball. On coach's whistle ('Switch!'), the player without the ball sprints through the nearest cone gate while their partner passes to meet them.",
                        cues: [
                            "First reaction is eyes up to spot the open gate",
                            "Sprint into space as soon as the whistle blows",
                            "Firm lead pass so the runner doesn't break stride"
                        ],
                        stepDown: "Player dribbles through the gate themselves before passing to partner.",
                        stepUp: "Coach points left or right silently instead of blowing the whistle.",
                        diagram: {
                            boxes: [[150, 65, 500, 370]],
                            gates: [[250, 140, 290, 140], [510, 140, 550, 140], [250, 360, 290, 360], [510, 360, 550, 360]],
                            players: [
                                { x: 310, y: 230, team: "blue", label: "P1", ball: true },
                                { x: 360, y: 200, team: "blue", label: "P2", ball: false },
                                { x: 470, y: 280, team: "red", label: "P3", ball: true },
                                { x: 430, y: 310, team: "red", label: "P4", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 360, y1: 200, x2: 270, y2: 140 },
                                { type: "pass", x1: 310, y1: 230, x2: 270, y2: 145 },
                                { type: "run", x1: 430, y1: 310, x2: 530, y2: 360 },
                                { type: "pass", x1: 470, y1: 280, x2: 530, y2: 355 }
                            ]
                        }
                    },
                    {
                        id: "w9p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Rondo Break-Out Counter",
                        area: "24x20 yds",
                        desc: "4v2 possession box in one half with two mini-goals at the far end. If the 2 defenders win the ball, they immediately break out to counter-attack and score before the 4 recover!",
                        cues: [
                            "Defenders: first look is forward as soon as you win the ball",
                            "Dribble fast into open space or pass ahead to your partner",
                            "Attackers: 3-second counter-press to win it back before they escape"
                        ],
                        stepDown: "Defenders only need to dribble across the halfway line to score a point.",
                        stepUp: "Defenders must score within 6 seconds of winning the ball.",
                        diagram: {
                            boxes: [[130, 80, 290, 340], [130, 80, 540, 340]],
                            goals: [[670, 140, 670, 200], [670, 300, 670, 360]],
                            players: [
                                { x: 165, y: 120, team: "blue", label: "B1", ball: false },
                                { x: 385, y: 120, team: "blue", label: "B2", ball: false },
                                { x: 165, y: 380, team: "blue", label: "B3", ball: false },
                                { x: 260, y: 230, team: "red", label: "D1", ball: true },
                                { x: 340, y: 310, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 260, y1: 230, x2: 455, y2: 210 },
                                { type: "run", x1: 340, y1: 310, x2: 545, y2: 325 },
                                { type: "pass", x1: 455, y1: 210, x2: 540, y2: 320 }
                            ]
                        }
                    },
                    {
                        id: "w9p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "6-Second Counter-Attack Match",
                        area: "32x24 yds",
                        desc: "5v5 small-sided match. Whenever a team wins possession from the opposition, any goal scored within 6 seconds counts as 2 goals!",
                        cues: [
                            "Play forward early when you win the ball — don't turn back into trouble",
                            "Forwards make diagonal runs as soon as a teammate makes a tackle",
                            "If you lose the ball, sprint back to protect the middle"
                        ],
                        stepDown: "Extend counter-attack bonus window to 8 seconds.",
                        stepUp: "Must complete at least one forward pass during the counter-attack.",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 205, 105, 295], [695, 205, 695, 295]],
                            players: [
                                { x: 260, y: 260, team: "blue", label: "B1", ball: true },
                                { x: 450, y: 140, team: "blue", label: "B2", ball: false },
                                { x: 490, y: 330, team: "blue", label: "B3", ball: false },
                                { x: 330, y: 250, team: "red", label: "R1", ball: false },
                                { x: 540, y: 220, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 260, y1: 260, x2: 445, y2: 145 },
                                { type: "run", x1: 490, y1: 330, x2: 605, y2: 275 },
                                { type: "pass", x1: 450, y1: 140, x2: 600, y2: 270 }
                            ]
                        }
                    },
                    {
                        id: "w9p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "End-to-End Lightning Ladder",
                        area: "30x20 yds",
                        desc: "Continuous 2v2 / 3v3 transition game: Team A attacks Team B. Whether Team A scores or misses, Team C immediately sprints on from behind the goal to counter Team A!",
                        cues: [
                            "Instant reaction — celebrate for 1 second, then defend!",
                            "Communicate who presses the new ball carrier",
                            "Non-stop fun and high-speed transitions"
                        ],
                        stepDown: "2-second countdown before the next team enters.",
                        stepUp: "Winning team stays on to defend up to 3 waves in a row!",
                        diagram: {
                            boxes: [[120, 65, 560, 370]],
                            goals: [[115, 205, 115, 295], [685, 205, 685, 295]],
                            players: [
                                { x: 530, y: 250, team: "blue", label: "A1", ball: false },
                                { x: 470, y: 170, team: "blue", label: "A2", ball: false },
                                { x: 645, y: 250, team: "red", label: "C1", ball: true },
                                { x: 620, y: 340, team: "red", label: "C2", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 645, y1: 250, x2: 455, y2: 265 },
                                { type: "run", x1: 620, y1: 340, x2: 410, y2: 355 },
                                { type: "run", x1: 530, y1: 250, x2: 390, y2: 245 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 10,
                title: "Pressing Together & Winning the Ball High",
                goal: "Hunt in pairs: one player presses the ball while teammates block passing lanes and trap opponents near the touchline.",
                equipment: ["8x Size 4 Footballs", "16x Cones", "5x Bibs", "4x Mini Goals"],
                phases: [
                    {
                        id: "w10p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Pairs Tag & Trap",
                        area: "22x22 yds",
                        desc: "Two pairs of 'Hunters' work together without a ball to corner dribblers and force them to stop their ball on a sideline cone within 15 seconds.",
                        cues: [
                            "One hunter approaches fast, second hunter cuts off the escape route",
                            "Talk constantly: 'I press, you cover!'",
                            "Stay on your feet — force a mistake rather than diving in"
                        ],
                        stepDown: "Hunters hold a bib together while herding dribblers.",
                        stepUp: "Time each pair to see who traps 3 balls the fastest.",
                        diagram: {
                            boxes: [[150, 65, 500, 370]],
                            players: [
                                { x: 250, y: 170, team: "blue", label: "P1", ball: true },
                                { x: 500, y: 320, team: "blue", label: "P2", ball: true },
                                { x: 340, y: 210, team: "red", label: "H1", ball: false },
                                { x: 270, y: 270, team: "red", label: "H2", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 340, y1: 210, x2: 275, y2: 185 },
                                { type: "run", x1: 270, y1: 270, x2: 215, y2: 210 },
                                { type: "dribble", x1: 250, y1: 170, x2: 195, y2: 120 }
                            ]
                        }
                    },
                    {
                        id: "w10p2",
                        type: "Core Block",
                        duration: 20,
                        name: "2v3 Pressing Trap Box",
                        area: "22x18 yds",
                        desc: "Three attackers try to pass out from their end line through two wide gates while two defenders press together to block the middle and win the ball.",
                        cues: [
                            "Trigger the press on a slow pass or bad first touch",
                            "Curved run by first defender blocks the switch pass across",
                            "Second defender steps tight to intercept the pressured pass"
                        ],
                        stepDown: "Play 2v2 so defenders don't have an extra attacker to track.",
                        stepUp: "If defenders win the ball inside the box, they score immediately in the mini-goal.",
                        diagram: {
                            boxes: [[170, 75, 460, 350]],
                            gates: [[620, 115, 620, 175], [620, 325, 620, 385]],
                            players: [
                                { x: 215, y: 150, team: "blue", label: "A1", ball: true },
                                { x: 215, y: 250, team: "blue", label: "A2", ball: false },
                                { x: 215, y: 350, team: "blue", label: "A3", ball: false },
                                { x: 380, y: 190, team: "red", label: "D1", ball: false },
                                { x: 410, y: 295, team: "red", label: "D2", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 380, y1: 190, x2: 265, y2: 175 },
                                { type: "run", x1: 410, y1: 295, x2: 310, y2: 255 },
                                { type: "pass", x1: 215, y1: 150, x2: 295, y2: 245 }
                            ]
                        }
                    },
                    {
                        id: "w10p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "High-Press Halfway Bonus Match",
                        area: "32x24 yds",
                        desc: "5v5 match with a clear halfway line. Any ball won cleanly in the opponent's half earns 1 point immediately, and scoring from that high regain counts as 2 goals!",
                        cues: [
                            "Push up together as a unit — don't leave big gaps behind",
                            "Press on back-passes and goal kicks",
                            "Once you win it high, shoot or combine quickly"
                        ],
                        stepDown: "Opponents must make 2 passes in their own half before crossing halfway.",
                        stepUp: "Add a 5-second shot clock after winning the ball high.",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 205, 105, 295], [695, 205, 695, 295]],
                            players: [
                                { x: 580, y: 170, team: "blue", label: "B1", ball: true },
                                { x: 570, y: 330, team: "blue", label: "B2", ball: false },
                                { x: 495, y: 190, team: "red", label: "R1", ball: false },
                                { x: 470, y: 270, team: "red", label: "R2", ball: false },
                                { x: 410, y: 220, team: "red", label: "R3", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 495, y1: 190, x2: 550, y2: 175 },
                                { type: "run", x1: 470, y1: 270, x2: 545, y2: 295 },
                                { type: "pass", x1: 580, y1: 170, x2: 550, y2: 280 }
                            ]
                        }
                    },
                    {
                        id: "w10p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Keep-Ball Jailbreak",
                        area: "24x24 yds",
                        desc: "7 players pass and keep possession inside a square while 3 'Pressers' hunt as a pack to win the ball and pass it out of bounds. Fastest trio to win 3 balls wins!",
                        cues: [
                            "Hunt together — never press alone while teammates watch",
                            "Celebration high-fives every time the trio wins a ball",
                            "Rotate the pressing trio every 90 seconds"
                        ],
                        stepDown: "4 Pressers vs 6 Keepers.",
                        stepUp: "Keepers can score bonus points by splitting two pressers with a pass.",
                        diagram: {
                            boxes: [[170, 70, 460, 360]],
                            players: [
                                { x: 240, y: 130, team: "blue", label: "K1", ball: true },
                                { x: 540, y: 140, team: "blue", label: "K2", ball: false },
                                { x: 530, y: 370, team: "blue", label: "K3", ball: false },
                                { x: 250, y: 360, team: "blue", label: "K4", ball: false },
                                { x: 350, y: 200, team: "red", label: "P1", ball: false },
                                { x: 420, y: 250, team: "red", label: "P2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 240, y1: 130, x2: 525, y2: 140 },
                                { type: "run", x1: 350, y1: 200, x2: 475, y2: 165 },
                                { type: "run", x1: 420, y1: 250, x2: 495, y2: 245 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 11,
                title: "Crossing, Cut-Backs & Box Movement",
                goal: "Look up before crossing, pick out a teammate with a driven pass or cut-back, and time staggered runs into the penalty box.",
                equipment: ["10x Size 4 Footballs", "14x Cones", "5x Bibs", "1x 9v9 Goal + Goalkeeper"],
                phases: [
                    {
                        id: "w11p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Cut-Back & First-Time Finish",
                        area: "22x18 yds",
                        desc: "Winger dribbles to the byline cone, looks up, and plays a firm ground cut-back to the penalty spot where a runner arrives on time to finish.",
                        cues: [
                            "Peek up just before your crossing touch to spot the runner",
                            "Pull the cut-back slightly behind the rushing defenders",
                            "Time your run — arrive as the ball arrives, don't stand waiting"
                        ],
                        stepDown: "Finisher takes two touches (control + finish).",
                        stepUp: "First-time inside-foot finishes only!",
                        diagram: {
                            goals: [[680, 175, 680, 325]],
                            players: [
                                { x: 450, y: 100, team: "blue", label: "W1", ball: true },
                                { x: 440, y: 260, team: "blue", label: "S1", ball: false },
                                { x: 660, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 450, y1: 100, x2: 635, y2: 105 },
                                { type: "run", x1: 440, y1: 260, x2: 565, y2: 245 },
                                { type: "pass", x1: 635, y1: 105, x2: 570, y2: 240 },
                                { type: "pass", x1: 565, y1: 245, x2: 675, y2: 215 }
                            ]
                        }
                    },
                    {
                        id: "w11p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Near-Post, Back-Post & Penalty Spot",
                        area: "28x24 yds",
                        desc: "Central midfielder plays wide to left or right winger. Two strikers cross their runs (one front post, one back post) while the midfielder trails at the penalty spot for a cut-back.",
                        cues: [
                            "Never make two identical runs into the same spot",
                            "Front-post runner attacks across the keeper; back-post runner holds width",
                            "Midfielder holds at the penalty spot for the pulled-back pass"
                        ],
                        stepDown: "Unopposed delivery first so players master the timing of runs.",
                        stepUp: "Add one live center-back defending the box.",
                        diagram: {
                            goals: [[680, 165, 680, 335]],
                            players: [
                                { x: 360, y: 250, team: "blue", label: "M1", ball: true },
                                { x: 470, y: 95, team: "blue", label: "W1", ball: false },
                                { x: 450, y: 205, team: "blue", label: "F1", ball: false },
                                { x: 450, y: 315, team: "blue", label: "F2", ball: false },
                                { x: 660, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 360, y1: 250, x2: 465, y2: 100 },
                                { type: "dribble", x1: 470, y1: 95, x2: 630, y2: 100 },
                                { type: "run", x1: 450, y1: 205, x2: 615, y2: 200 },
                                { type: "run", x1: 450, y1: 315, x2: 610, y2: 305 },
                                { type: "pass", x1: 630, y1: 100, x2: 615, y2: 295 }
                            ]
                        }
                    },
                    {
                        id: "w11p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Wide Delivery Double-Goal Match",
                        area: "34x26 yds",
                        desc: "5v5 match with goalkeepers. Any goal scored directly from a wide cross or cut-back inside the box counts as 2 goals!",
                        cues: [
                            "Stretch the defense wide to open crossing lanes",
                            "Attack the box with hunger when a teammate gets into a wide area",
                            "Keep crosses low and driven for U11s (no heading!)"
                        ],
                        stepDown: "Wide wingers cannot be tackled once they cross the attacking cone line.",
                        stepUp: "First-time finishes from crosses count as 3 goals!",
                        diagram: {
                            boxes: [[110, 55, 580, 390]],
                            goals: [[105, 190, 105, 310], [695, 190, 695, 310]],
                            players: [
                                { x: 560, y: 90, team: "blue", label: "B1", ball: true },
                                { x: 520, y: 220, team: "blue", label: "B2", ball: false },
                                { x: 510, y: 320, team: "blue", label: "B3", ball: false },
                                { x: 575, y: 255, team: "red", label: "R1", ball: false },
                                { x: 675, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "dribble", x1: 560, y1: 90, x2: 645, y2: 95 },
                                { type: "run", x1: 510, y1: 320, x2: 615, y2: 295 },
                                { type: "pass", x1: 645, y1: 95, x2: 615, y2: 290 }
                            ]
                        }
                    },
                    {
                        id: "w11p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "Golden Volley & One-Touch Derby",
                        area: "Penalty Box",
                        desc: "Coach serves driven ground passes and low bounces from left and right wings while two teams compete in a rapid-fire finishing derby!",
                        cues: [
                            "Adjust your feet quickly to meet the ball cleanly",
                            "Keep your chest over the ball so low volleys stay under the bar",
                            "Big team energy and goalkeeper saves count for points too!"
                        ],
                        stepDown: "Players get one cushion touch before shooting.",
                        stepUp: "Keeper save earns 2 points for the defending team!",
                        diagram: {
                            goals: [[680, 165, 680, 335]],
                            players: [
                                { x: 540, y: 95, team: "pink", label: "C1", ball: true },
                                { x: 460, y: 215, team: "blue", label: "B1", ball: false },
                                { x: 460, y: 295, team: "blue", label: "B2", ball: false },
                                { x: 660, y: 250, team: "red", label: "GK", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 540, y1: 95, x2: 565, y2: 245 },
                                { type: "run", x1: 460, y1: 215, x2: 560, y2: 245 },
                                { type: "pass", x1: 565, y1: 245, x2: 675, y2: 290 }
                            ]
                        }
                    }
                ]
            },
            {
                week: 12,
                title: "Set Pieces, Composure & Miami Finals",
                goal: "Organize quickly on throw-ins, corners, and goal kicks, stay composed under pressure, and apply all 12 weeks of skills.",
                equipment: ["10x Size 4 Footballs", "16x Cones", "5x Bibs", "2x Goals + Trophy/Medals"],
                phases: [
                    {
                        id: "w12p1",
                        type: "Warm-Up",
                        duration: 10,
                        name: "Quick Throw-In & Set Movement",
                        area: "22x20 yds",
                        desc: "In trios along the touchline, thrower looks for two teammates making opposite movements: one checks short to feet while the second spins down the line into space.",
                        cues: [
                            "Both feet on the ground behind the line, two hands over head",
                            "Never stand still on a throw-in — create two angles",
                            "First touch protects the ball away from the marker"
                        ],
                        stepDown: "Unopposed throw-in patterns to feet and into space.",
                        stepUp: "Add one live defender trying to intercept the throw.",
                        diagram: {
                            boxes: [[150, 75, 500, 350]],
                            players: [
                                { x: 350, y: 60, team: "blue", label: "T1", ball: true },
                                { x: 310, y: 170, team: "blue", label: "B1", ball: false },
                                { x: 440, y: 160, team: "blue", label: "B2", ball: false },
                                { x: 390, y: 195, team: "red", label: "D1", ball: false }
                            ],
                            arrows: [
                                { type: "run", x1: 310, y1: 170, x2: 280, y2: 115 },
                                { type: "run", x1: 440, y1: 160, x2: 525, y2: 110 },
                                { type: "pass", x1: 350, y1: 60, x2: 520, y2: 108 }
                            ]
                        }
                    },
                    {
                        id: "w12p2",
                        type: "Core Block",
                        duration: 20,
                        name: "Playing Out from Goal Kicks & Short Corners",
                        area: "30x24 yds",
                        desc: "Practice two smart U11 set-piece routines: splitting center-backs wide on goal kicks to play through midfield, and short 2v1 corner routines for a driven cut-back.",
                        cues: [
                            "Goal kicks: split wide early and open your hips to see the pitch",
                            "Corners: short 2v1 option drags a defender out and opens the box",
                            "Keep the ball on the ground and play with confidence"
                        ],
                        stepDown: "Walk through each routine twice before adding passive pressure.",
                        stepUp: "Live 5v5 game restarts from goal kicks and corners.",
                        diagram: {
                            boxes: [[130, 60, 540, 380]],
                            goals: [[125, 195, 125, 305]],
                            players: [
                                { x: 155, y: 250, team: "blue", label: "GK", ball: true },
                                { x: 245, y: 115, team: "blue", label: "B1", ball: false },
                                { x: 245, y: 385, team: "blue", label: "B2", ball: false },
                                { x: 380, y: 250, team: "blue", label: "M1", ball: false },
                                { x: 340, y: 165, team: "red", label: "R1", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 155, y1: 250, x2: 240, y2: 380 },
                                { type: "dribble", x1: 245, y1: 385, x2: 335, y2: 365 },
                                { type: "pass", x1: 335, y1: 365, x2: 380, y2: 258 }
                            ]
                        }
                    },
                    {
                        id: "w12p3",
                        type: "Conditioned Game",
                        duration: 15,
                        name: "Scenario Match: 1-0 Down with 5 Mins Left",
                        area: "34x24 yds",
                        desc: "5v5 match scenarios! Play two 7-minute halves with real match challenges (e.g. 'Pink starts 1-0 up and must stay compact' vs 'Black needs a goal and presses high').",
                        cues: [
                            "Manage the game: when ahead, keep the ball and protect the middle",
                            "When chasing a goal, move the ball quickly and take shots",
                            "Encourage teammates under pressure"
                        ],
                        stepDown: "Coach calls a 15-second team huddle halfway through to adjust tactics.",
                        stepUp: "Every dead ball is played as a real throw-in, corner, or goal kick.",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 195, 105, 305], [695, 195, 695, 305]],
                            players: [
                                { x: 250, y: 250, team: "blue", label: "B1", ball: true },
                                { x: 400, y: 130, team: "blue", label: "B2", ball: false },
                                { x: 520, y: 290, team: "blue", label: "B3", ball: false },
                                { x: 370, y: 245, team: "red", label: "R1", ball: false },
                                { x: 560, y: 210, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 250, y1: 250, x2: 395, y2: 135 },
                                { type: "pass", x1: 400, y1: 130, x2: 515, y2: 285 },
                                { type: "pass", x1: 520, y1: 290, x2: 685, y2: 245 }
                            ]
                        }
                    },
                    {
                        id: "w12p4",
                        type: "Fun Reward",
                        duration: 15,
                        name: "FC Kirkby Miami Super Cup & Awards",
                        area: "Full Training Pitch",
                        desc: "Finish the 12-week curriculum with the FC Kirkby Miami Super Cup Final (with golden-goal sudden death) followed by Player of the Block awards and team cheer!",
                        cues: [
                            "Play with bravery, creativity, and sportsmanship",
                            "Show off everything learned across all 12 weeks",
                            "Big FC Kirkby Miami team huddle to celebrate!"
                        ],
                        stepDown: "Equal playing time and rotating captains for both squads.",
                        stepUp: "Golden-goal tiebreaker and celebratory penalty shootout!",
                        diagram: {
                            boxes: [[110, 60, 580, 380]],
                            goals: [[105, 195, 105, 305], [695, 195, 695, 305]],
                            players: [
                                { x: 280, y: 250, team: "blue", label: "B1", ball: true },
                                { x: 420, y: 145, team: "blue", label: "B2", ball: false },
                                { x: 540, y: 260, team: "blue", label: "B3", ball: false },
                                { x: 380, y: 255, team: "red", label: "R1", ball: false },
                                { x: 570, y: 185, team: "red", label: "R2", ball: false }
                            ],
                            arrows: [
                                { type: "pass", x1: 280, y1: 250, x2: 415, y2: 150 },
                                { type: "pass", x1: 420, y1: 145, x2: 535, y2: 255 },
                                { type: "pass", x1: 540, y1: 260, x2: 685, y2: 250 }
                            ]
                        }
                    }
                ]
            }
        ];

        // App State
        let currentWeekIdx = 0;
        let currentPhaseIdx = 0;
        let currentView = "plan";
        let isCoachMode = false;
        let coachPin = "2011";
        let showMotion = true;
        let completedBlocks = {};
        let players = [];
        let selectedPlayerId = null;

        // Timer State
        let timerSeconds = 600;
        let timerRunning = false;
        let timerInterval = null;

        // Tactical Animation State
        let animFrameId = null;
        let simStartTime = performance.now();
        let activeSim = null;
        let simSpeedMultiplier = 1;

        // Firebase References
        let db = null;
        let auth = null;
        let hubDocRef = null;

        function createDefaultWeeksMap() {
            const weeks = {};
            trainingPlan.forEach(w => {
                weeks[w.week] = { attended: w.week === 1, rating: 3 };
            });
            return weeks;
        }

        function createDefaultSquad() {
            const sampleNames = [
                "Player 1", "Player 2", "Player 3", "Player 4", "Player 5",
                "Player 6", "Player 7", "Player 8", "Player 9", "Player 10"
            ];
            return sampleNames.map((name, idx) => ({
                id: `p_${idx + 1}`,
                name,
                position: idx === 0 ? "Goalkeeper" : "All-Rounder",
                notes: "",
                weeks: createDefaultWeeksMap()
            }));
        }

        players = createDefaultSquad();
        selectedPlayerId = players[0].id;

        function showToast(message) {
            const toast = document.getElementById("toast-msg");
            if (!toast) return;
            toast.textContent = message;
            toast.classList.remove("hidden");
            clearTimeout(toast._hideTimer);
            toast._hideTimer = setTimeout(() => {
                toast.classList.add("hidden");
            }, 3000);
        }

        async function persistHubState() {
            if (!hubDocRef) return;
            try {
                await setDoc(hubDocRef, {
                    players,
                    completedBlocks,
                    coachPin,
                    updatedAt: Date.now()
                }, { merge: true });
            } catch (err) {
                console.error("Failed to sync hub state:", err);
            }
        }

        function initCloudSync() {
            try {
                if (typeof __firebase_config === "undefined" || !__firebase_config) return;
                const firebaseConfig = JSON.parse(__firebase_config);
                const app = initializeApp(firebaseConfig);
                auth = getAuth(app);
                db = getFirestore(app);
                const appId = typeof __app_id !== "undefined" ? __app_id : "default-app-id";
                hubDocRef = doc(db, "artifacts", appId, "public", "data", "fckirkby_u11_hub", "main");

                onAuthStateChanged(auth, (user) => {
                    if (!user) return;
                    onSnapshot(hubDocRef, (snap) => {
                        if (snap.exists()) {
                            const data = snap.data();
                            if (Array.isArray(data.players) && data.players.length > 0) {
                                players = data.players;
                                if (!players.some(p => p.id === selectedPlayerId)) {
                                    selectedPlayerId = players[0]?.id || null;
                                }
                            }
                            if (data.completedBlocks && typeof data.completedBlocks === "object") {
                                completedBlocks = data.completedBlocks;
                            }
                            if (typeof data.coachPin === "string" && data.coachPin.length >= 4) {
                                coachPin = data.coachPin;
                            }
                            renderAll();
                        }
                    });
                });

                if (typeof __initial_auth_token !== "undefined" && __initial_auth_token) {
                    signInWithCustomToken(auth, __initial_auth_token).catch(() => signInAnonymously(auth));
                } else {
                    signInAnonymously(auth).catch(console.error);
                }
            } catch (err) {
                console.warn("Running in standalone mode:", err);
            }
        }

        function escapeHtml(str) {
            return String(str ?? "")
                .replace(/&/g, "&amp;")
                .replace(/</g, "&lt;")
                .replace(/>/g, "&gt;")
                .replace(/"/g, "&quot;");
        }

        // Coach / Parent Mode Controls
        window.toggleCoachMode = function () {
            if (isCoachMode) {
                isCoachMode = false;
                renderAll();
                showToast("Switched back to Read-Only Parent View");
            } else {
                const modal = document.getElementById("coach-modal");
                const input = document.getElementById("coach-pin-input");
                const err = document.getElementById("coach-pin-error");
                err.classList.add("hidden");
                input.value = "";
                modal.classList.remove("hidden");
                setTimeout(() => input.focus(), 50);
            }
        };

        window.closeCoachModal = function () {
            document.getElementById("coach-modal").classList.add("hidden");
        };

        document.getElementById("coach-pin-form").addEventListener("submit", (e) => {
            e.preventDefault();
            const entered = document.getElementById("coach-pin-input").value.trim();
            if (entered === coachPin) {
                isCoachMode = true;
                closeCoachModal();
                renderAll();
                showToast("Coach Mode Unlocked — Editing Enabled");
            } else {
                document.getElementById("coach-pin-error").classList.remove("hidden");
            }
        });

        window.updateCoachPin = function () {
            if (!isCoachMode) return;
            const input = document.getElementById("new-coach-pin-input");
            const val = input ? input.value.trim() : "";
            if (val.length < 4) {
                showToast("PIN must be at least 4 digits.");
                return;
            }
            coachPin = val;
            persistHubState();
            showToast("Coach PIN updated!");
        };

        // View Switching
        window.switchView = function (view) {
            currentView = view;
            const planView = document.getElementById("plan-view");
            const squadView = document.getElementById("squad-view");
            const planBtn = document.getElementById("view-plan-btn");
            const squadBtn = document.getElementById("view-squad-btn");
            const weekBar = document.getElementById("week-tabs-bar");

            if (view === "plan") {
                planView.classList.remove("hidden");
                squadView.classList.add("hidden");
                weekBar.classList.remove("hidden");
                planBtn.className = "px-3 py-1 rounded-lg text-xs font-bold bg-pink-500 text-white transition";
                squadBtn.className = "px-3 py-1 rounded-lg text-xs font-bold text-zinc-300 hover:text-white transition flex items-center gap-1.5";
            } else {
                planView.classList.add("hidden");
                squadView.classList.remove("hidden");
                weekBar.classList.add("hidden");
                squadBtn.className = "px-3 py-1 rounded-lg text-xs font-bold bg-pink-500 text-white transition flex items-center gap-1.5";
                planBtn.className = "px-3 py-1 rounded-lg text-xs font-bold text-zinc-300 hover:text-white transition";
                renderSquadView();
            }
        };

        function updateRoleChrome() {
            const pill = document.getElementById("role-status-pill");
            const lockIcon = document.getElementById("mode-lock-icon");
            const switchLabel = document.getElementById("mode-switch-label");
            const parentBanner = document.getElementById("parent-readonly-banner");
            const addForm = document.getElementById("add-player-form");
            const squadBadge = document.getElementById("squad-count-badge");
            const capLabel = document.getElementById("roster-capacity-label");

            squadBadge.textContent = `${players.length}/10`;
            if (capLabel) capLabel.textContent = `${players.length} of 10 Squad Spots Used`;

            if (isCoachMode) {
                pill.textContent = "Coach Mode (Editing)";
                pill.className = "px-2 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-pink-500 text-white border border-pink-400";
                lockIcon.textContent = "🔓";
                switchLabel.textContent = "Lock to Parent View";
                parentBanner.classList.add("hidden");
                if (players.length < 10) {
                    addForm.classList.remove("hidden");
                    addForm.classList.add("flex");
                } else {
                    addForm.classList.add("hidden");
                }
            } else {
                pill.textContent = "Parent View";
                pill.className = "px-2 py-0.5 rounded-full text-[10px] font-bold uppercase tracking-wider bg-pink-500/20 text-pink-300 border border-pink-400/30";
                lockIcon.textContent = "🔒";
                switchLabel.textContent = "Parent View (Unlock Coach)";
                parentBanner.classList.remove("hidden");
                addForm.classList.add("hidden");
                addForm.classList.remove("flex");
            }
        }

        function renderWeekTabs() {
            const container = document.getElementById("week-tabs");
            container.innerHTML = trainingPlan.map((w, idx) => {
                const isActive = idx === currentWeekIdx;
                const doneCount = w.phases.filter(p => completedBlocks[p.id]).length;
                return `
                    <button onclick="selectWeek(${idx})"
                        class="px-3.5 py-2 rounded-xl text-xs font-bold whitespace-nowrap transition flex items-center gap-2 border ${
                            isActive
                                ? "bg-pink-500 text-white border-pink-400 shadow-sm"
                                : "bg-zinc-900 text-zinc-300 border-zinc-800 hover:bg-zinc-800 hover:text-white"
                        }">
                        <span>Week ${w.week}</span>
                        <span class="px-1.5 py-0.2 rounded-full text-[10px] ${
                            isActive ? "bg-black/30 text-white" : "bg-zinc-800 text-pink-400"
                        }">${doneCount}/4</span>
                    </button>
                `;
            }).join("");
        }

        window.selectWeek = function (idx) {
            currentWeekIdx = idx;
            currentPhaseIdx = 0;
            const phase = trainingPlan[currentWeekIdx].phases[0];
            resetTimerTo(phase.duration * 60);
            renderAll();
        };

        window.selectPhase = function (idx) {
            currentPhaseIdx = idx;
            const phase = trainingPlan[currentWeekIdx].phases[idx];
            resetTimerTo(phase.duration * 60);
            renderAll();
        };

        function renderPlanView() {
            const weekObj = trainingPlan[currentWeekIdx];
            const phase = weekObj.phases[currentPhaseIdx];

            document.getElementById("week-badge").textContent = `WEEK ${weekObj.week}`;
            document.getElementById("week-title").textContent = weekObj.title;
            document.getElementById("week-goal").textContent = weekObj.goal;

            document.getElementById("equipment-list").innerHTML = weekObj.equipment.map(item => `
                <li class="flex items-center gap-2">
                    <span class="w-1.5 h-1.5 rounded-full bg-pink-500"></span>
                    <span>${escapeHtml(item)}</span>
                </li>
            `).join("");

            // Phase Cards
            document.getElementById("phase-cards").innerHTML = weekObj.phases.map((p, idx) => {
                const isSelected = idx === currentPhaseIdx;
                const isDone = !!completedBlocks[p.id];
                return `
                    <button onclick="selectPhase(${idx})"
                        class="text-left p-3.5 rounded-2xl border transition flex flex-col justify-between gap-2 ${
                            isSelected
                                ? "bg-black text-white border-pink-500 shadow-md"
                                : "bg-white text-zinc-900 border-zinc-200/80 hover:border-pink-300"
                        }">
                        <div class="flex items-center justify-between w-full">
                            <span class="text-[11px] font-bold uppercase tracking-wider ${isSelected ? "text-pink-400" : "text-pink-600"}">
                                ${escapeHtml(p.type)} &bull; ${p.duration}m
                            </span>
                            ${isDone ? `<span class="text-xs font-bold px-1.5 py-0.5 rounded-md ${isSelected ? "bg-pink-500 text-white" : "bg-pink-100 text-pink-800"}">✓</span>` : ""}
                        </div>
                        <p class="font-bold text-xs sm:text-sm line-clamp-1">${escapeHtml(p.name)}</p>
                    </button>
                `;
            }).join("");

            // Phase Details
            document.getElementById("diagram-phase-tag").textContent = `Phase ${currentPhaseIdx + 1} (${phase.type}) • ${phase.duration} Mins`;
            document.getElementById("diagram-drill-name").textContent = phase.name;
            document.getElementById("area-size-badge").textContent = phase.area;
            document.getElementById("drill-description").textContent = phase.desc;
            document.getElementById("step-down").textContent = phase.stepDown;
            document.getElementById("step-up").textContent = phase.stepUp;

            document.getElementById("coaching-cues").innerHTML = phase.cues.map(c => `<li>${escapeHtml(c)}</li>`).join("");

            // Progress Summary
            const totalBlocks = trainingPlan.reduce((sum, w) => sum + w.phases.length, 0);
            const totalCompleted = Object.values(completedBlocks).filter(Boolean).length;
            document.getElementById("progress-summary").textContent = `${totalCompleted} of ${totalBlocks} session blocks completed`;

            const completeBtn = document.getElementById("mark-complete-btn");
            const isPhaseDone = !!completedBlocks[phase.id];
            if (!isCoachMode) {
                completeBtn.classList.add("hidden");
            } else {
                completeBtn.classList.remove("hidden");
                completeBtn.textContent = isPhaseDone ? "✓ Completed (Undo)" : "Mark Block Done";
                completeBtn.className = isPhaseDone
                    ? "px-4 py-2 rounded-xl text-xs font-bold transition shadow-sm bg-pink-600 text-white hover:bg-pink-500"
                    : "px-4 py-2 rounded-xl text-xs font-bold transition shadow-sm bg-black text-pink-400 hover:bg-zinc-900";
            }

            // Quick Weekly Attendance Strip
            const weekNum = weekObj.week;
            document.getElementById("quick-checkin-title").textContent = `Week ${weekNum} Squad Attendance`;
            document.getElementById("quick-checkin-subtitle").textContent = isCoachMode
                ? "Click a player's badge to toggle Week " + weekNum + " attendance, or click their name to rename."
                : "View who trained in Week " + weekNum + " and tap any player to view their full record.";

            const strip = document.getElementById("quick-player-strip");
            strip.innerHTML = players.map(p => {
                const attended = !!p.weeks?.[weekNum]?.attended;
                return `
                    <div class="flex items-center justify-between gap-2 p-2.5 rounded-xl border ${
                        attended ? "bg-pink-50/80 border-pink-300" : "bg-zinc-50 border-zinc-200/80"
                    }">
                        <div class="min-w-0 flex-1">
                            ${isCoachMode
                                ? `<input type="text" value="${escapeHtml(p.name)}" maxlength="24"
                                     onchange="renamePlayer('${p.id}', this.value)"
                                     class="w-full bg-transparent text-xs font-bold text-zinc-950 focus:bg-white focus:px-1.5 focus:rounded border-b border-transparent focus:border-pink-500 focus:outline-none truncate">`
                                : `<button onclick="openPlayerRecord('${p.id}')" class="text-left w-full text-xs font-bold text-zinc-950 hover:text-pink-600 truncate">${escapeHtml(p.name)}</button>`
                            }
                            <span class="block text-[10px] text-zinc-500 truncate">${escapeHtml(p.position)}</span>
                        </div>
                        <button onclick="${isCoachMode ? `togglePlayerAttendance('${p.id}', ${weekNum})` : `openPlayerRecord('${p.id}')`}"
                            class="shrink-0 px-2 py-1 rounded-lg text-[10px] font-bold transition ${
                                attended
                                    ? "bg-pink-600 text-white"
                                    : "bg-zinc-200 text-zinc-700"
                            }">
                            ${attended ? "Here ✓" : "Absent"}
                        </button>
                    </div>
                `;
            }).join("");

            buildDrillSimulation(phase.diagram);
        }

        document.getElementById("mark-complete-btn").addEventListener("click", () => {
            if (!isCoachMode) return;
            const phase = trainingPlan[currentWeekIdx].phases[currentPhaseIdx];
            completedBlocks[phase.id] = !completedBlocks[phase.id];
            persistHubState();
            renderAll();
            showToast(completedBlocks[phase.id] ? "Block marked complete!" : "Block marked incomplete");
        });

        // Squad Management & Individual Player Records
        document.getElementById("add-player-form").addEventListener("submit", (e) => {
            e.preventDefault();
            if (!isCoachMode) return;
            if (players.length >= 10) {
                showToast("Squad is full (Max 10 players).");
                return;
            }
            const nameEl = document.getElementById("new-player-name");
            const posEl = document.getElementById("new-player-pos");
            const name = nameEl.value.trim();
            if (!name) return;

            const newPlayer = {
                id: `p_${Date.now()}`,
                name,
                position: posEl.value,
                notes: "",
                weeks: createDefaultWeeksMap()
            };
            players.push(newPlayer);
            selectedPlayerId = newPlayer.id;
            nameEl.value = "";
            persistHubState();
            renderAll();
            showToast(`Added ${name} to FC Kirkby Miami U11`);
        });

        window.openPlayerRecord = function (playerId) {
            selectedPlayerId = playerId;
            switchView("squad");
        };

        window.selectPlayer = function (playerId) {
            selectedPlayerId = playerId;
            renderSquadView();
        };

        window.renamePlayer = function (playerId, newName) {
            if (!isCoachMode) return;
            const trimmed = newName.trim();
            if (!trimmed) return;
            const player = players.find(p => p.id === playerId);
            if (!player || player.name === trimmed) return;
            player.name = trimmed;
            persistHubState();
            renderAll();
            showToast(`Renamed player to ${trimmed}`);
        };

        window.togglePlayerAttendance = function (playerId, weekNum) {
            if (!isCoachMode) return;
            const player = players.find(p => p.id === playerId);
            if (!player) return;
            if (!player.weeks) player.weeks = createDefaultWeeksMap();
            if (!player.weeks[weekNum]) player.weeks[weekNum] = { attended: false, rating: 3 };
            player.weeks[weekNum].attended = !player.weeks[weekNum].attended;
            persistHubState();
            renderAll();
        };

        window.setPlayerWeekRating = function (playerId, weekNum, rating) {
            if (!isCoachMode) return;
            const player = players.find(p => p.id === playerId);
            if (!player) return;
            if (!player.weeks) player.weeks = createDefaultWeeksMap();
            if (!player.weeks[weekNum]) player.weeks[weekNum] = { attended: true, rating: 3 };
            player.weeks[weekNum].rating = rating;
            persistHubState();
            renderSquadView();
        };

        window.savePlayerDetails = function (playerId) {
            if (!isCoachMode) return;
            const player = players.find(p => p.id === playerId);
            if (!player) return;
            const nameVal = document.getElementById("detail-player-name").value.trim();
            const posVal = document.getElementById("detail-player-pos").value;
            const notesVal = document.getElementById("detail-player-notes").value;
            if (nameVal) player.name = nameVal;
            player.position = posVal;
            player.notes = notesVal;
            persistHubState();
            renderAll();
            showToast(`Saved ${player.name}'s record!`);
        };

        window.removePlayer = function (playerId) {
            if (!isCoachMode) return;
            players = players.filter(p => p.id !== playerId);
            if (selectedPlayerId === playerId) {
                selectedPlayerId = players[0]?.id || null;
            }
            persistHubState();
            renderAll();
            showToast("Player removed from squad");
        };

        function renderSquadView() {
            const grid = document.getElementById("squad-cards-grid");
            const detailPanel = document.getElementById("player-detail-panel");
            if (!grid || !detailPanel) return;

            if (players.length === 0) {
                grid.innerHTML = `<div class="col-span-2 bg-white rounded-2xl p-8 text-center text-sm text-zinc-500 border border-zinc-200">No players in the squad yet.</div>`;
                detailPanel.innerHTML = `<p class="text-sm text-zinc-500 text-center py-8">Add a player in Coach Mode to start tracking their 12-week progress.</p>`;
                return;
            }

            grid.innerHTML = players.map((p, idx) => {
                const isSelected = p.id === selectedPlayerId;
                const weekEntries = Object.values(p.weeks || {});
                const attendedCount = weekEntries.filter(w => w.attended).length;
                const avgRating = weekEntries.length
                    ? (weekEntries.reduce((sum, w) => sum + (w.rating || 0), 0) / weekEntries.length).toFixed(1)
                    : "3.0";

                return `
                    <div onclick="selectPlayer('${p.id}')"
                        class="cursor-pointer rounded-2xl p-4 border transition flex flex-col justify-between gap-3 ${
                            isSelected
                                ? "bg-black text-white border-pink-500 shadow-md"
                                : "bg-white text-zinc-900 border-zinc-200/80 hover:border-pink-300"
                        }">
                        <div class="flex items-start justify-between gap-2">
                            <div class="flex items-center gap-2.5 min-w-0">
                                <span class="w-8 h-8 rounded-full flex items-center justify-center text-xs font-extrabold shrink-0 ${
                                    isSelected ? "bg-pink-500 text-white" : "bg-zinc-900 text-pink-400"
                                }">#${idx + 1}</span>
                                <div class="min-w-0">
                                    ${isCoachMode
                                        ? `<input type="text" value="${escapeHtml(p.name)}" maxlength="24"
                                             onclick="event.stopPropagation()"
                                             onchange="renamePlayer('${p.id}', this.value)"
                                             class="w-full bg-transparent font-bold text-sm focus:outline-none border-b border-transparent focus:border-pink-400 truncate">`
                                        : `<h4 class="font-bold text-sm truncate">${escapeHtml(p.name)}</h4>`
                                    }
                                    <span class="text-[11px] ${isSelected ? "text-zinc-400" : "text-zinc-500"}">${escapeHtml(p.position)}</span>
                                </div>
                            </div>
                            <span class="px-2 py-0.5 rounded-lg text-[11px] font-bold shrink-0 ${
                                isSelected ? "bg-pink-500/20 text-pink-300" : "bg-pink-50 text-pink-700"
                            }">★ ${avgRating}</span>
                        </div>

                        <div class="flex items-center justify-between text-[11px] pt-2 border-t ${
                            isSelected ? "border-zinc-800 text-zinc-300" : "border-zinc-100 text-zinc-600"
                        }">
                            <span>Attendance: <strong>${attendedCount}/12</strong> wks</span>
                            <span class="font-semibold ${isSelected ? "text-pink-400" : "text-pink-600"}">View Record &rarr;</span>
                        </div>
                    </div>
                `;
            }).join("");

            const selected = players.find(p => p.id === selectedPlayerId) || players[0];
            if (!selected) return;

            const weeksHtml = trainingPlan.map(w => {
                const entry = selected.weeks?.[w.week] || { attended: false, rating: 3 };
                const stars = [1, 2, 3, 4, 5].map(star => `
                    <button type="button" ${isCoachMode ? `onclick="setPlayerWeekRating('${selected.id}', ${w.week}, ${star})"` : "disabled"}
                        class="text-xs px-1 transition ${
                            star <= (entry.rating || 0) ? "text-amber-400" : "text-zinc-300"
                        } ${isCoachMode ? "hover:scale-125 cursor-pointer" : "cursor-default"}">
                        ★
                    </button>
                `).join("");

                return `
                    <div class="flex items-center justify-between gap-2 py-1.5 px-2.5 rounded-xl bg-zinc-50 border border-zinc-200/70 text-xs">
                        <div class="min-w-0 flex-1">
                            <span class="font-bold text-zinc-900">Wk ${w.week}:</span>
                            <span class="text-zinc-600 truncate">${escapeHtml(w.title)}</span>
                        </div>
                        <div class="flex items-center gap-2 shrink-0">
                            <div class="flex items-center">${stars}</div>
                            <button type="button" ${isCoachMode ? `onclick="togglePlayerAttendance('${selected.id}', ${w.week})"` : "disabled"}
                                class="px-2 py-0.5 rounded-md text-[10px] font-bold ${
                                    entry.attended ? "bg-pink-600 text-white" : "bg-zinc-200 text-zinc-600"
                                }">
                                ${entry.attended ? "✓" : "—"}
                            </button>
                        </div>
                    </div>
                `;
            }).join("");

            detailPanel.innerHTML = `
                <div class="flex items-center justify-between border-b border-zinc-100 pb-3">
                    <div>
                        <span class="text-[11px] font-bold uppercase tracking-wider text-pink-600">Individual Player Record</span>
                        <h3 class="text-lg font-extrabold text-zinc-950">${escapeHtml(selected.name)}</h3>
                    </div>
                    ${isCoachMode ? `
                        <button type="button" onclick="removePlayer('${selected.id}')" class="text-xs font-semibold text-red-600 hover:text-red-700 px-2.5 py-1 rounded-lg hover:bg-red-50 transition">
                            Remove
                        </button>
                    ` : ""}
                </div>

                ${isCoachMode ? `
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                        <div>
                            <label class="block text-[11px] font-bold text-zinc-500 uppercase mb-1">Player Name</label>
                            <input type="text" id="detail-player-name" value="${escapeHtml(selected.name)}" maxlength="24"
                                class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-pink-500">
                        </div>
                        <div>
                            <label class="block text-[11px] font-bold text-zinc-500 uppercase mb-1">Primary Role</label>
                            <select id="detail-player-pos" class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs font-semibold bg-white focus:outline-none focus:ring-2 focus:ring-pink-500">
                                ${["All-Rounder", "Goalkeeper", "Defender", "Midfielder", "Forward"].map(pos =>
                                    `<option value="${pos}" ${selected.position === pos ? "selected" : ""}>${pos}</option>`
                                ).join("")}
                            </select>
                        </div>
                    </div>
                ` : `
                    <div class="text-xs text-zinc-600 bg-zinc-50 px-3 py-2 rounded-xl border border-zinc-200/70">
                        Primary Role: <strong class="text-zinc-900">${escapeHtml(selected.position)}</strong>
                    </div>
                `}

                <div class="space-y-1.5 max-h-64 overflow-y-auto pr-1">
                    <span class="block text-[11px] font-bold text-zinc-500 uppercase">12-Week Attendance & Skill Progress</span>
                    ${weeksHtml}
                </div>

                <div>
                    <label class="block text-[11px] font-bold text-zinc-500 uppercase mb-1">Coach Development Notes</label>
                    ${isCoachMode ? `
                        <textarea id="detail-player-notes" rows="3" placeholder="Add strengths, focus areas, or encouragement..."
                            class="w-full px-3 py-2 rounded-xl border border-zinc-300 text-xs focus:outline-none focus:ring-2 focus:ring-pink-500">${escapeHtml(selected.notes || "")}</textarea>
                        <div class="flex items-center justify-between gap-2 mt-3 pt-3 border-t border-zinc-100">
                            <div class="flex items-center gap-1.5">
                                <input type="text" id="new-coach-pin-input" value="${escapeHtml(coachPin)}" maxlength="8"
                                    class="w-20 px-2 py-1.5 rounded-lg border border-zinc-300 text-xs font-mono text-center" title="Coach PIN">
                                <button type="button" onclick="updateCoachPin()" class="px-2.5 py-1.5 rounded-lg bg-zinc-100 hover:bg-zinc-200 text-[11px] font-bold text-zinc-800">
                                    Set PIN
                                </button>
                            </div>
                            <button type="button" onclick="savePlayerDetails('${selected.id}')"
                                class="px-4 py-2 rounded-xl bg-pink-600 hover:bg-pink-500 text-white text-xs font-bold shadow-sm transition">
                                Save Player Record
                            </button>
                        </div>
                    ` : `
                        <p class="text-xs text-zinc-700 bg-pink-50/60 p-3 rounded-xl border border-pink-200/70 min-h-[54px]">
                            ${selected.notes ? escapeHtml(selected.notes) : "No coach notes added yet."}
                        </p>
                    `}
                </div>
            `;
        }

        // Build Live Animated Tactical Diagram
        function buildDrillSimulation(diagram) {
            const layer = document.getElementById("drill-layer");
            if (!layer || !diagram) return;

            let staticSvg = "";

            // Grid / Zone Boxes
            (diagram.boxes || []).forEach(([x, y, w, h]) => {
                staticSvg += `<rect x="${x}" y="${y}" width="${w}" height="${h}" rx="8" fill="rgba(255,255,255,0.06)" stroke="rgba(255,255,255,0.65)" stroke-width="2.5" stroke-dasharray="8 6" />`;
            });

            // Mini / Full Goals
            (diagram.goals || []).forEach(([x1, y1, x2, y2]) => {
                const isVertical = Math.abs(x1 - x2) < 5;
                if (isVertical) {
                    const top = Math.min(y1, y2);
                    const height = Math.abs(y2 - y1);
                    const depth = x1 < 400 ? -16 : 16;
                    const gx = depth < 0 ? x1 + depth : x1;
                    staticSvg += `<rect x="${gx}" y="${top}" width="16" height="${height}" fill="rgba(255,255,255,0.28)" stroke="#ffffff" stroke-width="3" rx="3" />`;
                } else {
                    staticSvg += `<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="#ffffff" stroke-width="6" stroke-linecap="round" />`;
                }
            });

            // Cones & Gates
            (diagram.gates || []).forEach(([x1, y1, x2, y2]) => {
                const pts = x1 === x2 && y1 === y2 ? [[x1, y1]] : [[x1, y1], [x2, y2]];
                if (pts.length === 2) {
                    staticSvg += `<line x1="${x1}" y1="${y1}" x2="${x2}" y2="${y2}" stroke="#facc15" stroke-width="2.5" stroke-dasharray="4 4" opacity="0.7" />`;
                }
                pts.forEach(([cx, cy]) => {
                    staticSvg += `<polygon points="${cx},${cy - 8} ${cx + 8},${cy} ${cx},${cy + 8} ${cx - 8},${cy}" fill="#facc15" stroke="#78350f" stroke-width="2" />`;
                });
            });

            // Static Tactical Arrows with Step Numbers so U11s can follow sequence
            (diagram.arrows || []).forEach((a, idx) => {
                const mx = (a.x1 + a.x2) / 2;
                const my = (a.y1 + a.y2) / 2;
                let badgeFill = "#ec4899";
                let badgeText = "#ffffff";
                if (a.type === "pass") {
                    staticSvg += `<line x1="${a.x1}" y1="${a.y1}" x2="${a.x2}" y2="${a.y2}" stroke="#ffffff" stroke-width="3.5" stroke-dasharray="8 6" marker-end="url(#arrow-pass)" opacity="0.85" />`;
                    badgeFill = "#ffffff";
                    badgeText = "#09090b";
                } else if (a.type === "dribble") {
                    staticSvg += `<line x1="${a.x1}" y1="${a.y1}" x2="${a.x2}" y2="${a.y2}" stroke="#facc15" stroke-width="4" stroke-dasharray="4 6" marker-end="url(#arrow-dribble)" opacity="0.9" />`;
                    badgeFill = "#facc15";
                    badgeText = "#09090b";
                } else {
                    staticSvg += `<line x1="${a.x1}" y1="${a.y1}" x2="${a.x2}" y2="${a.y2}" stroke="#f472b6" stroke-width="3.5" marker-end="url(#arrow-run)" opacity="0.9" />`;
                    badgeFill = "#f472b6";
                    badgeText = "#09090b";
                }
                staticSvg += `
                    <g transform="translate(${mx}, ${my})">
                        <circle r="10.5" fill="${badgeFill}" stroke="#09090b" stroke-width="2" />
                        <text y="3.8" text-anchor="middle" fill="${badgeText}" font-size="10" font-weight="800" font-family="Inter, sans-serif">${idx + 1}</text>
                    </g>
                `;
            });

            // Build Sequential Timeline Events + Player Movement Paths
            const basePlayers = diagram.players || [];
            const simPlayers = basePlayers.map((p, idx) => ({
                ...p,
                idx,
                curX: p.x,
                curY: p.y,
                segments: []
            }));

            const arrows = diagram.arrows || [];
            const timelineSteps = [];
            const totalActions = Math.max(arrows.length, 1);

            arrows.forEach((a, idx) => {
                const startT = idx / totalActions;
                const endT = (idx + 1) / totalActions;
                let matchedPlayer = null;
                let bestDist = 75;

                simPlayers.forEach(sp => {
                    const d = Math.hypot(sp.curX - a.x1, sp.curY - a.y1);
                    if (d < bestDist) {
                        bestDist = d;
                        matchedPlayer = sp;
                    }
                });

                let caption = "";
                if (a.type === "dribble") {
                    if (matchedPlayer) {
                        matchedPlayer.segments.push({
                            startT,
                            endT,
                            x1: matchedPlayer.curX,
                            y1: matchedPlayer.curY,
                            x2: a.x2,
                            y2: a.y2
                        });
                        matchedPlayer.curX = a.x2;
                        matchedPlayer.curY = a.y2;
                    }
                    const who = matchedPlayer ? matchedPlayer.label : "Player";
                    caption = `${who} dribbles with close touches into space`;
                } else if (a.type === "run") {
                    if (matchedPlayer) {
                        matchedPlayer.segments.push({
                            startT,
                            endT,
                            x1: matchedPlayer.curX,
                            y1: matchedPlayer.curY,
                            x2: a.x2,
                            y2: a.y2
                        });
                        matchedPlayer.curX = a.x2;
                        matchedPlayer.curY = a.y2;
                    }
                    const who = matchedPlayer ? matchedPlayer.label : "Player";
                    caption = `${who} sprints off the ball into position`;
                } else {
                    let receiver = null;
                    let recDist = 75;
                    simPlayers.forEach(sp => {
                        const d = Math.hypot(sp.curX - a.x2, sp.curY - a.y2);
                        if (d < recDist && sp !== matchedPlayer) {
                            recDist = d;
                            receiver = sp;
                        }
                    });
                    const fromLabel = matchedPlayer ? matchedPlayer.label : "Player";
                    const toLabel = receiver ? receiver.label : "target";
                    caption = `${fromLabel} plays a crisp pass to ${toLabel}`;
                }

                timelineSteps.push({
                    stepNum: idx + 1,
                    type: a.type,
                    x1: a.x1,
                    y1: a.y1,
                    x2: a.x2,
                    y2: a.y2,
                    startT,
                    endT,
                    actorIdx: matchedPlayer ? matchedPlayer.idx : -1,
                    caption
                });
            });

            let dynamicSvg = `<g id="sim-entities">`;

            // Active Ball Trail & Impact Ripple Layer
            dynamicSvg += `
                <line id="sim-ball-trail" x1="0" y1="0" x2="0" y2="0" stroke="#ffffff" stroke-width="4" stroke-linecap="round" opacity="0" />
                <circle id="sim-action-ripple" cx="0" cy="0" r="12" fill="none" stroke="#facc15" stroke-width="2.5" opacity="0" />
            `;

            // Compact, Crisp Player Tokens with Animated Feet & Active Glow Ring
            simPlayers.forEach((sp, idx) => {
                const fill = sp.team === "red" ? "#09090b" : sp.team === "pink" ? "#be185d" : "#ec4899";
                const stroke = sp.team === "red" ? "#f472b6" : "#ffffff";
                dynamicSvg += `
                    <g id="sim-player-${idx}" transform="translate(${sp.x}, ${sp.y})">
                        <circle id="sim-glow-${idx}" r="21" fill="none" stroke="#facc15" stroke-width="2.5" stroke-dasharray="5 3" opacity="0" />
                        <ellipse id="sim-foot-l-${idx}" cx="-6" cy="14" rx="4" ry="2.5" fill="#18181b" stroke="#ffffff" stroke-width="1" />
                        <ellipse id="sim-foot-r-${idx}" cx="6" cy="14" rx="4" ry="2.5" fill="#18181b" stroke="#ffffff" stroke-width="1" />
                        <circle r="15" fill="${fill}" stroke="${stroke}" stroke-width="2.8" />
                        <text y="3.8" text-anchor="middle" fill="#ffffff" font-size="10.5" font-weight="800" font-family="Inter, sans-serif">${escapeHtml(sp.label)}</text>
                    </g>
                `;
            });

            // Detailed Footballs (with pentagon spot pattern & spin)
            const ballOwners = simPlayers.filter(sp => sp.ball);
            const passSteps = timelineSteps.filter(s => s.type === "pass");
            const ballSteps = timelineSteps.filter(s => s.type === "pass" || s.type === "dribble");
            if (ballSteps.length > 0 && ballOwners.length <= 1) {
                const startBall = ballOwners[0] || { x: ballSteps[0].x1, y: ballSteps[0].y1 };
                dynamicSvg += `
                    <g id="sim-main-ball" transform="translate(${startBall.x + 12}, ${startBall.y + 10})">
                        <circle r="8.5" fill="#ffffff" stroke="#09090b" stroke-width="2.4" />
                        <polygon points="0,-3.6 3.4,-1.1 2.1,2.9 -2.1,2.9 -3.4,-1.1" fill="#09090b" />
                    </g>
                `;
            } else {
                ballOwners.forEach((bo, bIdx) => {
                    dynamicSvg += `
                        <g id="sim-ball-${bIdx}" transform="translate(${bo.x + 12}, ${bo.y + 10})">
                            <circle r="8.5" fill="#ffffff" stroke="#09090b" stroke-width="2.4" />
                            <polygon points="0,-3.6 3.4,-1.1 2.1,2.9 -2.1,2.9 -3.4,-1.1" fill="#09090b" />
                        </g>
                    `;
                });
            }
            dynamicSvg += `</g>`;

            layer.innerHTML = staticSvg + dynamicSvg;

            // Render Step Dots in Live Action Bar
            const dotsEl = document.getElementById("sim-step-dots");
            if (dotsEl) {
                dotsEl.innerHTML = timelineSteps.map(s => `
                    <span id="sim-dot-${s.stepNum}" class="w-2.5 h-2.5 rounded-full bg-zinc-700 transition"></span>
                `).join("");
            }

            activeSim = {
                players: simPlayers,
                timelineSteps,
                passSteps,
                ballSteps,
                ballOwners,
                baseCycleDuration: Math.max(2400, timelineSteps.length * 950),
                lastStepNum: -1
            };
            simStartTime = performance.now();
            startAnimationLoop();
        }

        function evalPlayerPos(sp, rawT) {
            const segs = sp.segments;
            if (!segs || segs.length === 0) return { x: sp.x, y: sp.y, moving: false };
            const t = Math.max(0, Math.min(1, Number.isFinite(rawT) ? rawT : 0));
            if (t <= segs[0].startT) {
                return { x: segs[0].x1, y: segs[0].y1, moving: false };
            }
            for (let i = 0; i < segs.length; i++) {
                const seg = segs[i];
                if (t >= seg.startT && t <= seg.endT) {
                    const span = Math.max(0.0001, seg.endT - seg.startT);
                    const localT = (t - seg.startT) / span;
                    const easedLocal = localT < 0.5
                        ? 2 * localT * localT
                        : 1 - Math.pow(-2 * localT + 2, 2) / 2;
                    return {
                        x: seg.x1 + (seg.x2 - seg.x1) * easedLocal,
                        y: seg.y1 + (seg.y2 - seg.y1) * easedLocal,
                        moving: localT > 0.02 && localT < 0.98
                    };
                }
                if (i < segs.length - 1 && t > seg.endT && t < segs[i + 1].startT) {
                    return { x: seg.x2, y: seg.y2, moving: false };
                }
            }
            const last = segs[segs.length - 1];
            return { x: last.x2, y: last.y2, moving: false };
        }

        function startAnimationLoop() {
            if (animFrameId) cancelAnimationFrame(animFrameId);

            function tick(now) {
                if (activeSim) {
                    const duration = activeSim.baseCycleDuration / simSpeedMultiplier;
                    const elapsed = Math.max(0, now - simStartTime);
                    const rawCycle = showMotion ? (elapsed % duration) / duration : 0;
                    // Linear progression across the drill steps with a brief hold at the end
                    const movePhase = Math.max(0, Math.min(rawCycle / 0.86, 1));

                    // Determine current active step
                    const steps = activeSim.timelineSteps;
                    let activeStep = steps[0] || null;
                    for (let i = 0; i < steps.length; i++) {
                        if (movePhase >= steps[i].startT && movePhase <= steps[i].endT + 0.001) {
                            activeStep = steps[i];
                            break;
                        }
                    }

                    if (activeStep && activeStep.stepNum !== activeSim.lastStepNum) {
                        activeSim.lastStepNum = activeStep.stepNum;
                        const badgeEl = document.getElementById("sim-step-badge");
                        const capEl = document.getElementById("sim-step-caption");
                        if (badgeEl) {
                            badgeEl.textContent = `Step ${activeStep.stepNum} of ${steps.length}`;
                            badgeEl.className = activeStep.type === "pass"
                                ? "px-2.5 py-0.5 rounded-lg bg-white text-black text-[11px] font-extrabold uppercase tracking-wider shrink-0"
                                : activeStep.type === "dribble"
                                    ? "px-2.5 py-0.5 rounded-lg bg-amber-400 text-black text-[11px] font-extrabold uppercase tracking-wider shrink-0"
                                    : "px-2.5 py-0.5 rounded-lg bg-pink-500 text-white text-[11px] font-extrabold uppercase tracking-wider shrink-0";
                        }
                        if (capEl) capEl.textContent = activeStep.caption;
                        steps.forEach(s => {
                            const dot = document.getElementById(`sim-dot-${s.stepNum}`);
                            if (dot) {
                                dot.className = s.stepNum === activeStep.stepNum
                                    ? "w-3 h-3 rounded-full bg-pink-500 scale-110 transition"
                                    : s.stepNum < activeStep.stepNum
                                        ? "w-2.5 h-2.5 rounded-full bg-pink-300/60 transition"
                                        : "w-2.5 h-2.5 rounded-full bg-zinc-700 transition";
                            }
                        });
                    }

                    // Update Players, Active Glow Rings & Striding Feet
                    const stride = showMotion ? Math.sin(elapsed * 0.036 * simSpeedMultiplier) * 4.5 : 0;
                    activeSim.players.forEach((sp, idx) => {
                        const pos = evalPlayerPos(sp, movePhase);
                        const el = document.getElementById(`sim-player-${idx}`);
                        if (el) el.setAttribute("transform", `translate(${pos.x.toFixed(1)}, ${pos.y.toFixed(1)})`);

                        const glow = document.getElementById(`sim-glow-${idx}`);
                        if (glow) {
                            const isActor = activeStep && activeStep.actorIdx === idx && showMotion;
                            glow.setAttribute("opacity", isActor ? "0.95" : "0");
                            if (isActor) {
                                glow.setAttribute("transform", `rotate(${((elapsed * 0.12) % 360).toFixed(0)})`);
                            }
                        }

                        const footL = document.getElementById(`sim-foot-l-${idx}`);
                        const footR = document.getElementById(`sim-foot-r-${idx}`);
                        if (footL && footR) {
                            const offset = pos.moving && showMotion ? stride : 0;
                            footL.setAttribute("cy", (14 + offset).toFixed(1));
                            footR.setAttribute("cy", (14 - offset).toFixed(1));
                        }
                    });

                    // Update Main Ball & Passing/Dribbling Trail synchronized with exact step times
                    const trailEl = document.getElementById("sim-ball-trail");
                    const rippleEl = document.getElementById("sim-action-ripple");

                    if (activeSim.ballSteps.length > 0 && activeSim.ballOwners.length <= 1) {
                        const ballEl = document.getElementById("sim-main-ball");
                        if (ballEl) {
                            const seq = activeSim.ballSteps;
                            let currentBallStep = seq[0];
                            let bx = seq[0].x1;
                            let by = seq[0].y1;
                            let localT = 0;

                            if (movePhase <= seq[0].startT) {
                                bx = seq[0].x1;
                                by = seq[0].y1;
                            } else {
                                for (let i = 0; i < seq.length; i++) {
                                    const s = seq[i];
                                    if (movePhase >= s.startT && movePhase <= s.endT) {
                                        currentBallStep = s;
                                        const span = Math.max(0.0001, s.endT - s.startT);
                                        localT = (movePhase - s.startT) / span;
                                        const easedBall = localT < 0.5
                                            ? 2 * localT * localT
                                            : 1 - Math.pow(-2 * localT + 2, 2) / 2;
                                        bx = s.x1 + (s.x2 - s.x1) * easedBall;
                                        by = s.y1 + (s.y2 - s.y1) * easedBall;
                                        break;
                                    }
                                    if (i < seq.length - 1 && movePhase > s.endT && movePhase < seq[i + 1].startT) {
                                        currentBallStep = s;
                                        bx = s.x2;
                                        by = s.y2;
                                        break;
                                    }
                                    if (i === seq.length - 1 && movePhase > s.endT) {
                                        currentBallStep = s;
                                        bx = s.x2;
                                        by = s.y2;
                                    }
                                }
                            }

                            const spin = showMotion ? (elapsed * 0.45 * simSpeedMultiplier) % 360 : 0;
                            ballEl.setAttribute("transform", `translate(${bx.toFixed(1)}, ${by.toFixed(1)}) rotate(${spin.toFixed(0)})`);

                            if (trailEl && showMotion && localT > 0.05 && localT < 0.96) {
                                trailEl.setAttribute("x1", currentBallStep.x1.toFixed(1));
                                trailEl.setAttribute("y1", currentBallStep.y1.toFixed(1));
                                trailEl.setAttribute("x2", bx.toFixed(1));
                                trailEl.setAttribute("y2", by.toFixed(1));
                                trailEl.setAttribute("stroke", currentBallStep.type === "dribble" ? "#facc15" : "#ffffff");
                                trailEl.setAttribute("opacity", "0.55");
                            } else if (trailEl) {
                                trailEl.setAttribute("opacity", "0");
                            }

                            if (rippleEl && showMotion && localT > 0.85) {
                                const rProgress = (localT - 0.85) / 0.15;
                                rippleEl.setAttribute("cx", currentBallStep.x2.toFixed(1));
                                rippleEl.setAttribute("cy", currentBallStep.y2.toFixed(1));
                                rippleEl.setAttribute("r", (10 + rProgress * 18).toFixed(1));
                                rippleEl.setAttribute("opacity", (1 - rProgress).toFixed(2));
                            } else if (rippleEl) {
                                rippleEl.setAttribute("opacity", "0");
                            }
                        }
                    } else {
                        if (trailEl) trailEl.setAttribute("opacity", "0");
                        if (rippleEl) rippleEl.setAttribute("opacity", "0");
                        const spin = showMotion ? (elapsed * 0.45 * simSpeedMultiplier) % 360 : 0;
                        activeSim.ballOwners.forEach((bo, bIdx) => {
                            const ballEl = document.getElementById(`sim-ball-${bIdx}`);
                            if (ballEl) {
                                const pos = evalPlayerPos(bo, movePhase);
                                const tapOffset = pos.moving && showMotion ? Math.sin(elapsed * 0.03) * 2.5 : 0;
                                ballEl.setAttribute("transform", `translate(${(pos.x + 13 + tapOffset).toFixed(1)}, ${(pos.y + 11).toFixed(1)}) rotate(${spin.toFixed(0)})`);
                            }
                        });
                    }
                }
                animFrameId = requestAnimationFrame(tick);
            }

            animFrameId = requestAnimationFrame(tick);
        }

        window.toggleSimSpeed = function () {
            const btn = document.getElementById("speed-anim-btn");
            if (simSpeedMultiplier === 1) {
                simSpeedMultiplier = 1.6;
                if (btn) btn.textContent = "Speed: Turbo (1.6x)";
            } else if (simSpeedMultiplier === 1.6) {
                simSpeedMultiplier = 0.65;
                if (btn) btn.textContent = "Speed: Slow (0.65x)";
            } else {
                simSpeedMultiplier = 1;
                if (btn) btn.textContent = "Speed: 1x";
            }
            simStartTime = performance.now();
        };

        window.restartDrillSimulation = function () {
            simStartTime = performance.now();
            if (!showMotion) {
                showMotion = true;
                updateMotionButton();
            }
        };

        function updateMotionButton() {
            const dot = document.getElementById("anim-dot");
            const label = document.getElementById("anim-label");
            if (showMotion) {
                dot.className = "w-2 h-2 rounded-full bg-pink-500 animate-ping";
                label.textContent = "Motion: ON";
            } else {
                dot.className = "w-2 h-2 rounded-full bg-zinc-400";
                label.textContent = "Motion: OFF";
            }
        }

        document.getElementById("toggle-anim-btn").addEventListener("click", () => {
            showMotion = !showMotion;
            simStartTime = performance.now();
            updateMotionButton();
        });

        // Session Block Timer
        function formatTime(secs) {
            const m = Math.floor(secs / 60);
            const s = secs % 60;
            return `${String(m).padStart(2, "0")}:${String(s).padStart(2, "0")}`;
        }

        function updateTimerDisplay() {
            document.getElementById("timer-display").textContent = formatTime(timerSeconds);
            document.getElementById("timer-toggle").textContent = timerRunning ? "Pause" : "Start";
        }

        function resetTimerTo(secs) {
            clearInterval(timerInterval);
            timerRunning = false;
            timerSeconds = secs;
            updateTimerDisplay();
        }

        document.getElementById("timer-toggle").addEventListener("click", () => {
            if (timerRunning) {
                clearInterval(timerInterval);
                timerRunning = false;
            } else {
                timerRunning = true;
                timerInterval = setInterval(() => {
                    if (timerSeconds > 0) {
                        timerSeconds--;
                        updateTimerDisplay();
                    } else {
                        clearInterval(timerInterval);
                        timerRunning = false;
                        updateTimerDisplay();
                        showToast("Block time is up! Rotate to the next phase.");
                    }
                }, 1000);
            }
            updateTimerDisplay();
        });

        document.getElementById("timer-reset").addEventListener("click", () => {
            const phase = trainingPlan[currentWeekIdx].phases[currentPhaseIdx];
            resetTimerTo(phase.duration * 60);
        });

        function renderAll() {
            updateRoleChrome();
            renderWeekTabs();
            renderPlanView();
            if (currentView === "squad") {
                renderSquadView();
            }
        }

        // Boot Application
        renderAll();
        initCloudSync();
    </script>
</body>
</html>
