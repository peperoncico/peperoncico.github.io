# peperoncico.github.io

<!DOCTYPE html>
<html lang="it" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>GymTracker Pro — Scheda Pesi & Cardio</title>
    <meta name="theme-color" content="#090d16">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        gym: {
                            bg: '#090d16',
                            card: '#111827',
                            surface: '#161f33',
                            border: '#1f2937',
                            accent: '#10b981',
                            accentHover: '#059669',
                            cyan: '#06b6d4',
                            amber: '#f59e0b',
                            danger: '#ef4444'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #090d16;
            color: #f3f4f6;
            -webkit-tap-highlight-color: transparent;
            overscroll-behavior-y: contain;
        }
        input[type=number]::-webkit-inner-spin-button,
        input[type=number]::-webkit-outer-spin-button {
            -webkit-appearance: none;
            margin: 0;
        }
        input[type=number] {
            -moz-appearance: textfield;
        }
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        @keyframes pulse-ring {
            0%, 100% { box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.35); }
            50% { box-shadow: 0 0 0 6px rgba(16, 185, 129, 0); }
        }
        .timer-glow {
            animation: pulse-ring 2s infinite;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col pb-28 select-none">

    <!-- Header Minimale e Pulito -->
    <header class="sticky top-0 z-30 bg-gym-bg/95 backdrop-blur-md border-b border-gym-border px-4 py-3">
        <div class="max-w-lg mx-auto flex items-center justify-between">
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-emerald-500/25 to-cyan-500/20 border border-emerald-500/40 flex items-center justify-center text-emerald-400">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M6.5 6.5h11"></path><path d="M6.5 17.5h11"></path><path d="M3 10v4"></path><path d="M21 10v4"></path><path d="M6.5 4v16"></path><path d="M17.5 4v16"></path>
                    </svg>
                </div>
                <div>
                    <h1 class="text-base font-extrabold tracking-tight text-white leading-none">GymTracker <span class="text-emerald-400">Pro</span></h1>
                    <p id="header-status-text" class="text-[11px] text-gray-400 font-medium mt-1">Salvataggio automatico attivo</p>
                </div>
            </div>

            <!-- Azione Rapida Contestuale -->
            <button onclick="openAddExerciseModal()" class="px-3 py-2 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/35 text-xs font-extrabold flex items-center gap-1.5 active:scale-95 transition">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                    <line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line>
                </svg>
                <span>Aggiungi</span>
            </button>
        </div>
    </header>

    <!-- Toast Notifiche -->
    <div id="toast-container" class="fixed top-16 left-1/2 -translate-x-1/2 z-50 pointer-events-none transition-all duration-300 opacity-0 -translate-y-2 w-[90%] max-w-sm">
        <div id="toast-message" class="bg-emerald-600 text-white text-xs font-bold px-4 py-3 rounded-2xl shadow-2xl border border-emerald-400/30 text-center">
            Salvato!
        </div>
    </div>

    <!-- Contenuto Principale -->
    <main class="flex-1 max-w-lg w-full mx-auto px-4 pt-4">

        <!-- ==========================================
             SCHEDA 1: ALLENAMENTO
             ========================================== -->
        <section id="view-workout" class="space-y-4">
            <!-- Selettore Giorni a Pillole Grandi -->
            <div class="flex items-center gap-2">
                <div id="workout-day-pills" class="flex-1 flex items-center gap-2 overflow-x-auto no-scrollbar py-0.5">
                    <!-- Popolato via JS -->
                </div>
                <button onclick="openDayModal(activeDayId)" class="p-2.5 rounded-2xl bg-gray-900 hover:bg-gray-800 border border-gray-800 text-gray-300 hover:text-emerald-400 shrink-0 active:scale-95 transition" title="Rinomina giorno attivo">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                        <path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path>
                    </svg>
                </button>
            </div>

            <!-- Card Riepilogo Giorno & Barra Avanzamento -->
            <div class="bg-gradient-to-br from-gray-900 via-gray-900 to-gray-800/80 border border-gray-800 rounded-3xl p-4 shadow-sm">
                <div class="flex items-start justify-between gap-2 mb-3">
                    <div class="min-w-0">
                        <span id="active-day-tag" class="text-[10px] font-extrabold uppercase tracking-wider text-emerald-400">GIORNO 1</span>
                        <h2 id="active-day-focus" class="text-base font-extrabold text-white leading-snug mt-0.5">Spinta: Petto, Spalle, Tricipiti</h2>
                    </div>
                    <span id="progress-badge" class="text-xs font-extrabold px-2.5 py-1 rounded-xl bg-gray-950 border border-gray-800 text-gray-300 shrink-0">
                        0 / 8
                    </span>
                </div>

                <!-- Barra Avanzamento -->
                <div class="w-full h-2.5 bg-gray-950 rounded-full overflow-hidden border border-gray-800/80">
                    <div id="progress-bar-fill" class="h-full bg-gradient-to-r from-emerald-500 to-cyan-400 rounded-full transition-all duration-300" style="width: 0%"></div>
                </div>
                <p id="progress-label" class="text-[11px] font-medium text-gray-400 mt-2">0 di 8 esercizi completati</p>
            </div>

            <!-- Lista Card Esercizi -->
            <div id="workout-exercises-list" class="space-y-3.5">
                <!-- Popolato via JS -->
            </div>

            <!-- Bottone Completa e Salva Seduta -->
            <div id="finish-workout-box" class="pt-2 pb-4">
                <button onclick="completeAndSaveWorkout()" class="w-full py-4 px-5 rounded-2xl bg-gradient-to-r from-emerald-500 to-emerald-400 hover:from-emerald-400 hover:to-emerald-300 text-gray-950 font-black text-sm shadow-xl shadow-emerald-500/20 flex items-center justify-center gap-2 active:scale-[0.98] transition">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round">
                        <polyline points="20 6 9 17 4 12"></polyline>
                    </svg>
                    <span>Completa e Salva Seduta</span>
                </button>
                <p class="text-[11px] text-center text-gray-500 mt-2">Registra i carichi nello Storico e azzera le spunte per la prossima volta</p>
            </div>
        </section>

        <!-- ==========================================
             SCHEDA 2: STORICO
             ========================================== -->
        <section id="view-history" class="hidden space-y-4 pb-4">
            <div class="bg-gray-900 border border-gray-800 rounded-3xl p-4">
                <div class="flex items-center justify-between mb-3">
                    <div>
                        <h2 class="text-base font-extrabold text-white">Storico Sedute</h2>
                        <p class="text-xs text-gray-400">I tuoi allenamenti completati</p>
                    </div>
                    <span id="history-count-badge" class="text-xs font-extrabold bg-emerald-500/15 text-emerald-400 border border-emerald-500/30 px-3 py-1 rounded-xl">
                        0 sedute
                    </span>
                </div>

                <div>
                    <label class="block text-[11px] font-bold uppercase tracking-wider text-gray-400 mb-1.5">Filtra per esercizio</label>
                    <select id="history-filter-select" onchange="renderHistoryView()" class="w-full bg-gray-950 border border-gray-700 text-white text-sm rounded-xl px-3.5 py-2.5 focus:outline-none focus:border-emerald-500">
                        <option value="ALL">Tutte le sedute registrate</option>
                    </select>
                </div>
            </div>

            <div id="history-entries-list" class="space-y-3">
                <!-- Popolato via JS -->
            </div>
        </section>

        <!-- ==========================================
             SCHEDA 3: SCHEDA & GIORNI
             ========================================== -->
        <section id="view-manage" class="hidden space-y-5 pb-6">
            <!-- Gestione Giorni -->
            <div class="bg-gray-900 border border-gray-800 rounded-3xl p-4 space-y-3">
                <div class="flex items-center justify-between">
                    <div>
                        <h2 class="text-base font-extrabold text-white">Giorni della Scheda</h2>
                        <p class="text-xs text-gray-400">Rinomina, sposta, aggiungi o elimina giorni</p>
                    </div>
                    <button onclick="openDayModal(null)" class="px-3 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-gray-950 font-extrabold text-xs flex items-center gap-1 active:scale-95 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.6">
                            <line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line>
                        </svg>
                        <span>Nuovo Giorno</span>
                    </button>
                </div>

                <div id="manage-days-list" class="space-y-2">
                    <!-- Popolato via JS -->
                </div>
            </div>

            <!-- Gestione Esercizi per Giorno -->
            <div class="bg-gray-900 border border-gray-800 rounded-3xl p-4 space-y-3">
                <div class="flex items-center justify-between gap-2">
                    <div>
                        <h2 class="text-base font-extrabold text-white">Esercizi & Ordine</h2>
                        <p class="text-xs text-gray-400">Modifica, sposta o aggiungi pesi e cardio</p>
                    </div>
                </div>

                <!-- Selettore giorno da modificare -->
                <select id="manage-day-selector" onchange="renderManageExercisesList()" class="w-full bg-gray-950 border border-gray-700 text-white text-sm font-semibold rounded-xl px-3.5 py-2.5 focus:outline-none focus:border-emerald-500">
                    <!-- Popolato via JS -->
                </select>

                <div class="grid grid-cols-2 gap-2">
                    <button onclick="openAddExerciseModal('weights', document.getElementById('manage-day-selector').value)" class="py-2.5 px-3 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-500/35 text-emerald-300 font-extrabold text-xs flex items-center justify-center gap-1.5 active:scale-95 transition">
                        <span>+ Aggiungi Pesi</span>
                    </button>
                    <button onclick="openAddExerciseModal('cardio', document.getElementById('manage-day-selector').value)" class="py-2.5 px-3 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 border border-cyan-500/35 text-cyan-300 font-extrabold text-xs flex items-center justify-center gap-1.5 active:scale-95 transition">
                        <span>+ Aggiungi Cardio</span>
                    </button>
                </div>

                <div id="manage-exercises-list" class="space-y-2 pt-1">
                    <!-- Popolato via JS -->
                </div>
            </div>

            <!-- Backup Dati & Reset Scheda -->
            <div class="bg-gray-900 border border-gray-800 rounded-3xl p-4 space-y-3">
                <div>
                    <h2 class="text-base font-extrabold text-white">Backup & Nuova Scheda</h2>
                    <p class="text-xs text-gray-400">Esporta i progressi o riparti da zero</p>
                </div>

                <div class="grid grid-cols-2 gap-2">
                    <button onclick="exportJsonBackup()" class="py-3 px-3 rounded-xl bg-gray-800 hover:bg-gray-700 border border-gray-700 text-white font-bold text-xs flex items-center justify-center gap-1.5 active:scale-95 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-emerald-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line>
                        </svg>
                        <span>Esporta JSON</span>
                    </button>
                    <label class="py-3 px-3 rounded-xl bg-gray-800 hover:bg-gray-700 border border-gray-700 text-white font-bold text-xs flex items-center justify-center gap-1.5 cursor-pointer active:scale-95 transition">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 text-cyan-400" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line>
                        </svg>
                        <span>Importa JSON</span>
                        <input type="file" accept=".json" onchange="importJsonBackup(event)" class="hidden">
                    </label>
                </div>

                <div class="pt-2 border-t border-gray-800 space-y-2">
                    <button id="btn-create-blank" onclick="handleCreateBlankPlan()" class="w-full py-2.5 px-4 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/30 text-amber-300 font-bold text-xs transition">
                        Crea Nuova Scheda Vuota (1 Giorno)
                    </button>
                    <button id="btn-restore-default" onclick="handleRestoreDefaultPlan()" class="w-full py-2.5 px-4 rounded-xl bg-red-500/10 hover:bg-red-500/20 border border-red-500/30 text-red-400 font-semibold text-xs transition">
                        Ripristina Scheda Predefinita (3 Giorni)
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- ==========================================
         TIMER FLOATING (SOPRA LA BOTTOM BAR)
         ========================================== -->
    <div id="floating-timer" class="fixed bottom-20 left-3 right-3 z-40 max-w-lg mx-auto transition-all duration-300 translate-y-28 opacity-0 pointer-events-none">
        <div id="floating-timer-card" class="bg-gray-900/95 backdrop-blur-xl border-2 border-emerald-500 rounded-2xl p-3 shadow-2xl flex items-center justify-between gap-2 timer-glow">
            <div class="flex items-center gap-3 min-w-0">
                <div id="timer-clock-box" class="px-3 h-11 rounded-xl bg-emerald-500/20 flex items-center justify-center font-mono font-black text-lg text-emerald-400 shrink-0">
                    01:30
                </div>
                <div class="min-w-0">
                    <p id="timer-mode-label" class="text-[10px] font-extrabold uppercase tracking-wider text-emerald-400 truncate">Recupero in corso</p>
                    <p id="timer-target-name" class="text-xs font-bold text-white truncate">Esercizio</p>
                </div>
            </div>

            <div class="flex items-center gap-1.5 shrink-0">
                <button onclick="adjustTimer(-15)" class="px-2.5 py-2 rounded-xl bg-gray-800 hover:bg-gray-700 text-xs font-extrabold text-gray-200 border border-gray-700 active:scale-95">-15s</button>
                <button onclick="adjustTimer(15)" class="px-2.5 py-2 rounded-xl bg-gray-800 hover:bg-gray-700 text-xs font-extrabold text-gray-200 border border-gray-700 active:scale-95">+15s</button>
                <button onclick="toggleTimerPause()" class="p-2 rounded-xl bg-amber-500/20 hover:bg-amber-500/30 text-amber-300 border border-amber-500/35 active:scale-95" title="Pausa / Riprendi">
                    <svg id="timer-icon-pause" xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                        <rect x="6" y="4" width="4" height="16"></rect><rect x="14" y="4" width="4" height="16"></rect>
                    </svg>
                    <svg id="timer-icon-play" xmlns="http://www.w3.org/2000/svg" class="w-4 h-4 hidden" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                        <polygon points="5 3 19 12 5 21 5 3"></polygon>
                    </svg>
                </button>
                <button onclick="stopTimer()" class="p-2 rounded-xl bg-red-500/20 hover:bg-red-500/30 text-red-400 border border-red-500/35 active:scale-95" title="Chiudi timer">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                        <line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line>
                    </svg>
                </button>
            </div>
        </div>
    </div>

    <!-- ==========================================
         BOTTOM NAVIGATION BAR (3 SCHEDE PER IL POLLICE)
         ========================================== -->
    <nav class="fixed bottom-0 left-0 right-0 z-30 bg-gym-bg/95 backdrop-blur-lg border-t border-gray-800 px-2 py-1.5">
        <div class="max-w-lg mx-auto grid grid-cols-3 gap-1">
            <button onclick="switchMainView('workout')" id="nav-btn-workout" class="py-2 px-2 rounded-2xl flex flex-col items-center justify-center gap-1 transition active:scale-95 text-emerald-400 bg-emerald-500/10">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M6.5 6.5h11"></path><path d="M6.5 17.5h11"></path><path d="M3 10v4"></path><path d="M21 10v4"></path><path d="M6.5 4v16"></path><path d="M17.5 4v16"></path>
                </svg>
                <span class="text-[11px] font-extrabold">Allenamento</span>
            </button>

            <button onclick="switchMainView('history')" id="nav-btn-history" class="py-2 px-2 rounded-2xl flex flex-col items-center justify-center gap-1 transition active:scale-95 text-gray-400 hover:text-gray-200">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                    <circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline>
                </svg>
                <span class="text-[11px] font-bold">Storico</span>
            </button>

            <button onclick="switchMainView('manage')" id="nav-btn-manage" class="py-2 px-2 rounded-2xl flex flex-col items-center justify-center gap-1 transition active:scale-95 text-gray-400 hover:text-gray-200">
                <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                    <line x1="8" y1="6" x2="21" y2="6"></line><line x1="8" y1="12" x2="21" y2="12"></line><line x1="8" y1="18" x2="21" y2="18"></line><line x1="3" y1="6" x2="3.01" y2="6"></line><line x1="3" y1="12" x2="3.01" y2="12"></line><line x1="3" y1="18" x2="3.01" y2="18"></line>
                </svg>
                <span class="text-[11px] font-bold">Scheda & Giorni</span>
            </button>
        </div>
    </nav>

    <!-- ==========================================
         MODAL AGGIUNGI / MODIFICA ESERCIZIO
         ========================================== -->
    <div id="exercise-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-gray-900 border-t sm:border border-gray-700 rounded-t-3xl sm:rounded-3xl w-full max-w-md p-5 shadow-2xl max-h-[90vh] overflow-y-auto">
            <div class="flex items-center justify-between mb-4">
                <h3 id="ex-modal-title" class="text-lg font-extrabold text-white">Nuovo Esercizio</h3>
                <button onclick="closeExerciseModal()" class="p-1.5 rounded-xl bg-gray-800 text-gray-400 hover:text-white">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
                        <line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line>
                    </svg>
                </button>
            </div>

            <form onsubmit="handleSaveExercise(event)" class="space-y-3.5">
                <input type="hidden" id="ex-form-id">
                <input type="hidden" id="ex-form-type" value="weights">

                <!-- Toggle Tipo: Pesi / Cardio -->
                <div class="grid grid-cols-2 gap-1.5 bg-gray-950 p-1 rounded-2xl border border-gray-800">
                    <button type="button" id="ex-type-weights" onclick="setModalExerciseType('weights')" class="py-2.5 rounded-xl text-xs font-extrabold transition bg-emerald-500 text-gray-950">
                        Pesi / Corpo Libero
                    </button>
                    <button type="button" id="ex-type-cardio" onclick="setModalExerciseType('cardio')" class="py-2.5 rounded-xl text-xs font-extrabold transition text-gray-400 hover:text-white">
                        Cardio
                    </button>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-300 mb-1">Giorno</label>
                    <select id="ex-form-day" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                        <!-- Popolato via JS -->
                    </select>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-300 mb-1">Nome Esercizio</label>
                    <input type="text" id="ex-form-name" required placeholder="Es. Panca piana manubri" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                </div>

                <!-- Campi Pesi -->
                <div id="ex-fields-weights" class="grid grid-cols-3 gap-2">
                    <div>
                        <label class="block text-xs font-bold text-gray-300 mb-1">Serie x Rip.</label>
                        <input type="text" id="ex-form-sets" placeholder="3x10" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-300 mb-1">Peso (kg)</label>
                        <input type="number" step="0.5" min="0" id="ex-form-weight" placeholder="20" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-gray-300 mb-1">Recupero</label>
                        <select id="ex-form-rest" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-2.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                            <option value="30">0'30"</option>
                            <option value="45">0'45"</option>
                            <option value="60">1'00"</option>
                            <option value="75">1'15"</option>
                            <option value="90" selected>1'30"</option>
                            <option value="120">2'00"</option>
                            <option value="150">2'30"</option>
                            <option value="180">3'00"</option>
                        </select>
                    </div>
                </div>

                <!-- Campi Cardio -->
                <div id="ex-fields-cardio" class="hidden grid grid-cols-2 gap-2.5">
                    <div>
                        <label class="block text-xs font-bold text-cyan-300 mb-1">Durata (minuti)</label>
                        <input type="number" step="1" min="1" id="ex-form-duration" placeholder="10" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-cyan-300 mb-1">Intensità / Livello</label>
                        <input type="text" id="ex-form-intensity" placeholder="Es. Liv. 6, Pend. 4%" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3 py-2.5 text-sm text-white focus:border-cyan-500 focus:outline-none">
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-gray-300 mb-1">Note tecniche (opzionale)</label>
                    <input type="text" id="ex-form-note" placeholder="Es. Controllo lento, attenzione ginocchio" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                </div>

                <div class="pt-2 flex gap-2">
                    <button type="button" id="ex-btn-delete" onclick="deleteExerciseFromModal()" class="hidden px-4 py-3 rounded-xl bg-red-500/15 text-red-400 border border-red-500/30 font-extrabold text-xs">
                        Elimina
                    </button>
                    <button type="submit" class="flex-1 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-gray-950 font-extrabold text-sm transition">
                        Salva Esercizio
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ==========================================
         MODAL AGGIUNGI / MODIFICA GIORNO
         ========================================== -->
    <div id="day-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-sm hidden items-end sm:items-center justify-center p-0 sm:p-4">
        <div class="bg-gray-900 border-t sm:border border-gray-700 rounded-t-3xl sm:rounded-3xl w-full max-w-md p-5 shadow-2xl">
            <div class="flex items-center justify-between mb-4">
                <h3 id="day-modal-heading" class="text-lg font-extrabold text-white">Modifica Giorno</h3>
                <button onclick="closeDayModal()" class="p-1.5 rounded-xl bg-gray-800 text-gray-400 hover:text-white">
                    <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
                        <line x1="18" y1="6" x2="6" y2="18"></line><line x1="6" y1="6" x2="18" y2="18"></line>
                    </svg>
                </button>
            </div>

            <form onsubmit="handleSaveDay(event)" class="space-y-3.5">
                <input type="hidden" id="day-form-id">
                <div>
                    <label class="block text-xs font-bold text-gray-300 mb-1">Nome Giorno (es. Giorno 1, Push, Upper)</label>
                    <input type="text" id="day-form-name" required maxlength="22" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-bold text-gray-300 mb-1">Gruppi Muscolari / Descrizione</label>
                    <input type="text" id="day-form-focus" required maxlength="60" placeholder="Es. Petto, Spalle, Tricipiti" class="w-full bg-gray-950 border border-gray-700 rounded-xl px-3.5 py-2.5 text-sm text-white focus:border-emerald-500 focus:outline-none">
                </div>

                <div class="pt-2 flex gap-2">
                    <button type="button" onclick="closeDayModal()" class="px-4 py-3 rounded-xl bg-gray-800 text-gray-300 font-bold text-xs">
                        Annulla
                    </button>
                    <button type="submit" class="flex-1 py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-gray-950 font-extrabold text-sm transition">
                        Salva Giorno
                    </button>
                </div>
            </form>
        </div>
    </div>

    <script>
        // ==========================================
        // DATI PRECOMPILATI SU 3 GIORNI
        // ==========================================
        const DEFAULT_STATE = {
            days: [
                { id: 'day1', name: 'Giorno 1', focus: 'Spinta: Petto, Spalle, Tricipiti' },
                { id: 'day2', name: 'Giorno 2', focus: 'Tirata: Dorso, Deltoidi Post., Bicipiti' },
                { id: 'day3', name: 'Giorno 3', focus: 'Gambe e Addome (Sicuro Ginocchio Dx)' }
            ],
            exercises: [
                // GIORNO 1
                { id: 'd1_c1', day: 'day1', type: 'cardio', name: 'Riscaldamento Cardio (Tapis Roulant / Ellittica)', durationMin: 8, intensity: 'Ritmo leggero / Pend. 4%', note: 'Attivazione generale prima dei pesi', completed: false, lastSummary: null, lastDate: null },
                { id: 'd1_1', day: 'day1', type: 'weights', name: 'Panca piana bilanciere', setsReps: '4x6-8', weight: 55, restSec: 120, note: 'Fai 2 serie leggere di avvicinamento prima', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_2', day: 'day1', type: 'weights', name: 'Distensioni manubri panca inclinata', setsReps: '3x8-10', weight: 18, restSec: 90, note: 'Peso per singolo manubrio, panca 30°/45°', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_3', day: 'day1', type: 'weights', name: 'Pectoral Machine / Croci', setsReps: '3x12', weight: 40, restSec: 75, note: 'Controlla l’apertura senza forzare la spalla', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_4', day: 'day1', type: 'weights', name: 'Shoulder Press manubri', setsReps: '3x8-10', weight: 14, restSec: 90, note: 'Schiena ben appoggiata allo schienale', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_5', day: 'day1', type: 'weights', name: 'Alzate laterali', setsReps: '4x12-15', weight: 8, restSec: 60, note: 'Esecuzione pulita senza slancio', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_6', day: 'day1', type: 'weights', name: 'French Press EZ', setsReps: '3x10', weight: 22, restSec: 90, note: 'Gomiti stretti e stabili', completed: false, lastWeight: null, lastDate: null },
                { id: 'd1_7', day: 'day1', type: 'weights', name: 'Push Down cavi', setsReps: '3x12-15', weight: 20, restSec: 60, note: 'Con corda o barra dritta', completed: false, lastWeight: null, lastDate: null },

                // GIORNO 2
                { id: 'd2_c1', day: 'day2', type: 'cardio', name: 'Riscaldamento Vogatore / Cardio', durationMin: 8, intensity: 'Ritmo moderato', note: 'Mobilità spalle e scapole prima di tirare', completed: false, lastSummary: null, lastDate: null },
                { id: 'd2_1', day: 'day2', type: 'weights', name: 'Trazioni sbarra presa prona', setsReps: '4xMax', weight: 0, restSec: 120, note: '0 kg = corpo libero; segnati eventuali kg di zavorra', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_2', day: 'day2', type: 'weights', name: 'Rematore manubrio', setsReps: '3x8-10', weight: 20, restSec: 90, note: 'Per singolo lato, tira verso il fianco', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_3', day: 'day2', type: 'weights', name: 'Lat Machine avanti', setsReps: '3x10-12', weight: 45, restSec: 90, note: 'Petto alto, porta la sbarra al petto', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_4', day: 'day2', type: 'weights', name: 'Pulley basso', setsReps: '3x12', weight: 40, restSec: 75, note: 'Chiudi bene le scapole senza dondolare', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_5', day: 'day2', type: 'weights', name: 'Alzate a 90° / Reverse Fly', setsReps: '3x12-15', weight: 6, restSec: 60, note: 'Focus deltoidi posteriori', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_6', day: 'day2', type: 'weights', name: 'Curl panca Scott bilanciere EZ', setsReps: '3x8-10', weight: 24, restSec: 90, note: 'Controlla la discesa senza strappare', completed: false, lastWeight: null, lastDate: null },
                { id: 'd2_7', day: 'day2', type: 'weights', name: 'Hammer Curl manubri', setsReps: '3x10-12', weight: 12, restSec: 60, note: 'Presa neutra a martello', completed: false, lastWeight: null, lastDate: null },

                // GIORNO 3
                { id: 'd3_c1', day: 'day3', type: 'cardio', name: 'Riscaldamento Bike / Ellittica', durationMin: 8, intensity: 'Basso impatto - Liv. 5', note: 'Scalda bene le ginocchia senza sforzo eccessivo', completed: false, lastSummary: null, lastDate: null },
                { id: 'd3_1', day: 'day3', type: 'weights', name: 'Leg Press 45°', setsReps: '4x8-10', weight: 100, restSec: 120, note: 'Piedi leggermente alti sulla pedana, nessun dolore al ginocchio destro', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_2', day: 'day3', type: 'weights', name: 'Stacchi rumeni bilanciere/manubri', setsReps: '3x8-10', weight: 50, restSec: 90, note: 'Fermarsi prima che tiri dietro al ginocchio; ginocchia quasi ferme', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_3', day: 'day3', type: 'weights', name: 'Hip Thrust', setsReps: '3x10-12', weight: 60, restSec: 90, note: 'Sostituto sicuro del leg curl per femorali e glutei', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_4', day: 'day3', type: 'weights', name: 'Affondi o Step-Up manubri', setsReps: '3x8-10', weight: 12, restSec: 90, note: 'Passo lungo o step-up basso se il ginocchio destro dà fastidio', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_5', day: 'day3', type: 'weights', name: 'Leg Extension', setsReps: '3x12-15', weight: 30, restSec: 75, note: 'Solo se totalmente indolore sul ginocchio destro', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_6', day: 'day3', type: 'weights', name: 'Calf Raise seduto/pressa', setsReps: '4x15', weight: 40, restSec: 60, note: 'Preferisci da seduto se in piedi tira dietro il ginocchio', completed: false, lastWeight: null, lastDate: null },
                { id: 'd3_7', day: 'day3', type: 'weights', name: 'Circuito Addome (Crunch cavi + Plank + Side Plank)', setsReps: '3 giri', weight: 20, restSec: 60, note: '12-15 crunch + 45s plank + 30s side plank per lato', completed: false, lastWeight: null, lastDate: null }
            ],
            history: []
        };

        const STORAGE_KEY = 'gymtracker_pro_v4_mobile';
        let state = null;
        let currentView = 'workout';
        let activeDayId = 'day1';
        let expandedNotes = {};

        // Timer
        let timerInterval = null;
        let timerRemaining = 0;
        let timerPaused = false;
        let timerMode = 'rest';

        // Conferme a doppio tocco
        let blankConfirmTimer = null;
        let resetConfirmTimer = null;

        // ==========================================
        // PERSISTENZA DATI
        // ==========================================
        function loadState() {
            try {
                const raw = localStorage.getItem(STORAGE_KEY);
                if (raw) {
                    const parsed = JSON.parse(raw);
                    if (parsed && Array.isArray(parsed.days) && parsed.days.length > 0 && Array.isArray(parsed.exercises)) {
                        state = parsed;
                        if (!Array.isArray(state.history)) state.history = [];
                        return;
                    }
                }
            } catch (e) {
                console.error('Errore caricamento dati:', e);
            }
            state = JSON.parse(JSON.stringify(DEFAULT_STATE));
            saveState();
        }

        function saveState() {
            try {
                localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            } catch (e) {
                showToast('Errore salvataggio memoria', true);
            }
        }

        // ==========================================
        // NAVIGAZIONE BOTTOM BAR
        // ==========================================
        function switchMainView(view) {
            currentView = view;

            ['workout', 'history', 'manage'].forEach(v => {
                const sec = document.getElementById(`view-${v}`);
                const btn = document.getElementById(`nav-btn-${v}`);
                if (v === view) {
                    sec.classList.remove('hidden');
                    btn.classList.add('text-emerald-400', 'bg-emerald-500/10');
                    btn.classList.remove('text-gray-400');
                } else {
                    sec.classList.add('hidden');
                    btn.classList.remove('text-emerald-400', 'bg-emerald-500/10');
                    btn.classList.add('text-gray-400');
                }
            });

            if (view === 'workout') {
                renderWorkoutView();
            } else if (view === 'history') {
                populateHistoryFilter();
                renderHistoryView();
            } else if (view === 'manage') {
                renderManageView();
            }
        }

        // ==========================================
        // VISTA 1: ALLENAMENTO
        // ==========================================
        function selectWorkoutDay(dayId) {
            activeDayId = dayId;
            renderWorkoutView();
        }

        function renderWorkoutView() {
            if (!state.days.some(d => d.id === activeDayId)) {
                activeDayId = state.days[0].id;
            }

            // Pillole Giorni
            const pillsContainer = document.getElementById('workout-day-pills');
            pillsContainer.innerHTML = state.days.map(day => {
                const isSelected = day.id === activeDayId;
                return `
                    <button onclick="selectWorkoutDay('${day.id}')" class="px-4 py-2.5 rounded-2xl text-xs font-extrabold whitespace-nowrap transition active:scale-95 ${
                        isSelected
                            ? 'bg-emerald-500 text-gray-950 shadow-lg shadow-emerald-500/20'
                            : 'bg-gray-900 text-gray-300 border border-gray-800 hover:border-gray-700'
                    }">
                        ${escapeHtml(day.name)}
                    </button>
                `;
            }).join('');

            const dayObj = state.days.find(d => d.id === activeDayId);
            const dayExercises = state.exercises.filter(e => e.day === activeDayId);
            const completedCount = dayExercises.filter(e => e.completed).length;
            const totalCount = dayExercises.length;
            const pct = totalCount > 0 ? Math.round((completedCount / totalCount) * 100) : 0;

            document.getElementById('active-day-tag').textContent = dayObj.name.toUpperCase();
            document.getElementById('active-day-focus').textContent = dayObj.focus;
            document.getElementById('progress-badge').textContent = `${completedCount} / ${totalCount}`;
            document.getElementById('progress-bar-fill').style.width = `${pct}%`;
            document.getElementById('progress-label').textContent = totalCount > 0
                ? `${completedCount} di ${totalCount} esercizi completati (${pct}%)`
                : 'Nessun esercizio in questo giorno';

            const listEl = document.getElementById('workout-exercises-list');
            const finishBox = document.getElementById('finish-workout-box');

            if (totalCount === 0) {
                finishBox.classList.add('hidden');
                listEl.innerHTML = `
                    <div class="bg-gray-900/60 border border-dashed border-gray-800 rounded-3xl p-8 text-center">
                        <p class="text-sm font-bold text-gray-300 mb-1">Nessun esercizio in ${escapeHtml(dayObj.name)}</p>
                        <p class="text-xs text-gray-500 mb-4">Aggiungi esercizi con i pesi o cardio per iniziare.</p>
                        <button onclick="openAddExerciseModal('weights', '${dayObj.id}')" class="px-4 py-2.5 rounded-xl bg-emerald-500 text-gray-950 font-extrabold text-xs">
                            + Aggiungi Esercizio
                        </button>
                    </div>
                `;
                return;
            }

            finishBox.classList.remove('hidden');

            listEl.innerHTML = dayExercises.map((ex, idx) => {
                const isCardio = ex.type === 'cardio';
                const hasNote = ex.note && ex.note.trim().length > 0;
                const isKneeNote = hasNote && ex.note.toLowerCase().includes('ginocchio');
                const isNoteOpen = !!expandedNotes[ex.id] || isKneeNote;

                const cardStyle = ex.completed
                    ? (isCardio ? 'bg-cyan-950/20 border-cyan-500/45' : 'bg-emerald-950/20 border-emerald-500/45')
                    : (isCardio ? 'bg-gym-card border-cyan-900/50' : 'bg-gym-card border-gym-border');

                const checkButton = `
                    <button onclick="toggleExerciseDone('${ex.id}')" class="w-9 h-9 rounded-xl flex items-center justify-center border-2 transition active:scale-90 shrink-0 ${
                        ex.completed
                            ? (isCardio ? 'bg-cyan-500 border-cyan-400 text-gray-950' : 'bg-emerald-500 border-emerald-400 text-gray-950')
                            : 'bg-gray-950 border-gray-700 text-gray-600 hover:border-gray-500'
                    }" title="Segna completato">
                        <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round">
                            <polyline points="20 6 9 17 4 12"></polyline>
                        </svg>
                    </button>
                `;

                const noteBlock = hasNote ? `
                    <div class="mt-2.5">
                        <button onclick="toggleNote('${ex.id}')" class="inline-flex items-center gap-1.5 text-[11px] font-bold ${isKneeNote ? 'text-amber-400' : 'text-gray-400 hover:text-gray-200'}">
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                                <circle cx="12" cy="12" r="10"></circle><line x1="12" y1="16" x2="12" y2="12"></line><line x1="12" y1="8" x2="12.01" y2="8"></line>
                            </svg>
                            <span>${isKneeNote ? 'Attenzione Ginocchio Dx' : 'Nota tecnica'}</span>
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-3 h-3 transition-transform ${isNoteOpen ? 'rotate-180' : ''}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                                <polyline points="6 9 12 15 18 9"></polyline>
                            </svg>
                        </button>
                        ${isNoteOpen ? `
                            <p class="mt-1.5 text-xs leading-relaxed px-3 py-2 rounded-xl ${
                                isKneeNote
                                    ? 'bg-amber-500/10 border border-amber-500/25 text-amber-200'
                                    : 'bg-gray-950/90 border border-gray-800 text-gray-300'
                            }">${escapeHtml(ex.note)}</p>
                        ` : ''}
                    </div>
                ` : '';

                if (isCardio) {
                    const lastCardioBadge = ex.lastSummary
                        ? `<span class="text-[11px] font-semibold text-cyan-300 bg-cyan-500/10 border border-cyan-500/20 px-2 py-0.5 rounded-lg">Ultimo: ${escapeHtml(ex.lastSummary)}</span>`
                        : '';

                    return `
                    <article class="${cardStyle} border rounded-3xl p-4 shadow-sm transition">
                        <div class="flex items-start justify-between gap-2.5 mb-3">
                            <div class="flex items-start gap-3 min-w-0 flex-1">
                                ${checkButton}
                                <div class="min-w-0 flex-1">
                                    <div class="flex items-center gap-1.5 flex-wrap mb-1">
                                        <span class="text-[10px] font-black uppercase tracking-wider px-2 py-0.5 rounded-md bg-cyan-500/20 text-cyan-300 border border-cyan-500/30">Cardio</span>
                                        ${lastCardioBadge}
                                    </div>
                                    <h3 class="text-base font-extrabold text-white leading-snug ${ex.completed ? 'line-through text-gray-400' : ''}">${escapeHtml(ex.name)}</h3>
                                </div>
                            </div>

                            <!-- Chip Timer Cardio -->
                            <button onclick="startTimer(${(parseInt(ex.durationMin, 10) || 8) * 60}, '${escapeJs(ex.name)}', 'cardio')" class="px-3 py-2 rounded-xl bg-cyan-500/15 hover:bg-cyan-500/25 text-cyan-300 border border-cyan-500/35 font-extrabold text-xs flex items-center gap-1 shrink-0 active:scale-95 transition">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
                                    <polygon points="5 3 19 12 5 21 5 3"></polygon>
                                </svg>
                                <span>${ex.durationMin || 8}m</span>
                            </button>
                        </div>

                        <!-- Controlli Minuti Cardio (-5, -1, +1, +5) -->
                        <div class="bg-gray-950/90 border border-gray-800 rounded-2xl p-2.5 mb-2.5">
                            <div class="grid grid-cols-5 gap-1.5 items-center">
                                <button onclick="changeCardioMinutes('${ex.id}', -5)" class="h-11 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-800 text-xs font-extrabold text-gray-300 active:scale-95 transition">-5</button>
                                <button onclick="changeCardioMinutes('${ex.id}', -1)" class="h-11 rounded-xl bg-gray-800 hover:bg-gray-700 border border-gray-700 text-sm font-black text-white active:scale-95 transition">-1</button>
                                <div class="text-center">
                                    <input type="number" min="1" value="${ex.durationMin || 8}" id="cardio-min-${ex.id}"
                                        onchange="setCardioMinutes('${ex.id}', this.value)"
                                        class="w-full bg-transparent text-center text-xl font-black text-white focus:outline-none">
                                    <span class="block text-[9px] font-extrabold uppercase tracking-wider text-cyan-400 -mt-1">MINUTI</span>
                                </div>
                                <button onclick="changeCardioMinutes('${ex.id}', 1)" class="h-11 rounded-xl bg-cyan-500/20 hover:bg-cyan-500/30 border border-cyan-500/40 text-sm font-black text-cyan-300 active:scale-95 transition">+1</button>
                                <button onclick="changeCardioMinutes('${ex.id}', 5)" class="h-11 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-800 text-xs font-extrabold text-cyan-400 active:scale-95 transition">+5</button>
                            </div>
                        </div>

                        <!-- Campo Compatto Intensità / Velocità / Pendenza -->
                        <div class="flex items-center gap-2 bg-gray-950 border border-gray-800 rounded-xl px-3 py-2">
                            <span class="text-[10px] font-extrabold uppercase text-cyan-400 shrink-0">Intensità</span>
                            <input type="text" value="${escapeHtml(ex.intensity || '')}" placeholder="Livello / Velocità / Pendenza..."
                                oninput="updateExerciseField('${ex.id}', 'intensity', this.value)"
                                class="w-full bg-transparent text-xs font-semibold text-gray-200 focus:outline-none">
                        </div>

                        ${noteBlock}
                    </article>
                    `;
                }

                // CARD ESERCIZIO PESI
                const lastWeightBadge = (ex.lastWeight !== null && ex.lastWeight !== undefined)
                    ? `<span class="text-[11px] font-bold text-blue-300 bg-blue-500/15 border border-blue-500/25 px-2 py-0.5 rounded-lg">Ultimo: ${ex.lastWeight} kg</span>`
                    : `<span class="text-[11px] font-medium text-gray-500 bg-gray-800/80 px-2 py-0.5 rounded-lg">Nuovo</span>`;

                return `
                <article class="${cardStyle} border rounded-3xl p-4 shadow-sm transition">
                    <div class="flex items-start justify-between gap-2.5 mb-3">
                        <div class="flex items-start gap-3 min-w-0 flex-1">
                            ${checkButton}
                            <div class="min-w-0 flex-1">
                                <div class="flex items-center gap-1.5 flex-wrap mb-1">
                                    <span class="text-xs font-extrabold text-emerald-400 bg-emerald-500/15 border border-emerald-500/25 px-2 py-0.5 rounded-lg">${escapeHtml(ex.setsReps)}</span>
                                    ${lastWeightBadge}
                                </div>
                                <h3 class="text-base font-extrabold text-white leading-snug ${ex.completed ? 'line-through text-gray-400' : ''}">${escapeHtml(ex.name)}</h3>
                            </div>
                        </div>

                        <!-- Chip Avvio Timer Recupero -->
                        <button onclick="startTimer(${ex.restSec || 90}, '${escapeJs(ex.name)}', 'rest')" class="px-3 py-2 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 text-amber-300 border border-amber-500/35 font-extrabold text-xs flex items-center gap-1 shrink-0 active:scale-95 transition" title="Avvia recupero">
                            <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4">
                                <circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline>
                            </svg>
                            <span>${formatRestTime(ex.restSec || 90)}</span>
                        </button>
                    </div>

                    <!-- Display Grande Carico Kg + 4 Bottoni Comodi (-2.5, -1, +1, +2.5) -->
                    <div class="bg-gray-950/90 border border-gray-800 rounded-2xl p-2.5">
                        <div class="grid grid-cols-5 gap-1.5 items-center">
                            <button onclick="changeExerciseWeight('${ex.id}', -2.5)" class="h-12 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-800 text-xs font-extrabold text-gray-300 active:scale-95 transition">-2.5</button>
                            <button onclick="changeExerciseWeight('${ex.id}', -1)" class="h-12 rounded-xl bg-gray-800 hover:bg-gray-700 border border-gray-700 text-sm font-black text-white active:scale-95 transition">-1</button>
                            <div class="text-center">
                                <input type="number" step="0.5" min="0" value="${ex.weight}" id="weight-val-${ex.id}"
                                    onchange="setExerciseWeight('${ex.id}', this.value)"
                                    class="w-full bg-transparent text-center text-2xl font-black text-white focus:outline-none">
                                <span class="block text-[9px] font-extrabold uppercase tracking-wider text-emerald-400 -mt-1">KG</span>
                            </div>
                            <button onclick="changeExerciseWeight('${ex.id}', 1)" class="h-12 rounded-xl bg-emerald-500/20 hover:bg-emerald-500/30 border border-emerald-500/40 text-sm font-black text-emerald-300 active:scale-95 transition">+1</button>
                            <button onclick="changeExerciseWeight('${ex.id}', 2.5)" class="h-12 rounded-xl bg-gray-900 hover:bg-gray-800 border border-gray-800 text-xs font-extrabold text-emerald-400 active:scale-95 transition">+2.5</button>
                        </div>
                    </div>

                    ${noteBlock}
                </article>
                `;
            }).join('');
        }

        function toggleExerciseDone(exId) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            ex.completed = !ex.completed;
            saveState();
            renderWorkoutView();
        }

        function toggleNote(exId) {
            expandedNotes[exId] = !expandedNotes[exId];
            renderWorkoutView();
        }

        function changeExerciseWeight(exId, delta) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            const cur = parseFloat(ex.weight) || 0;
            const next = Math.max(0, Math.round((cur + delta) * 10) / 10);
            ex.weight = next;
            const inp = document.getElementById(`weight-val-${exId}`);
            if (inp) inp.value = next;
            saveState();
        }

        function setExerciseWeight(exId, val) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            const parsed = parseFloat(val);
            ex.weight = isNaN(parsed) ? 0 : Math.max(0, Math.round(parsed * 10) / 10);
            const inp = document.getElementById(`weight-val-${exId}`);
            if (inp) inp.value = ex.weight;
            saveState();
        }

        function changeCardioMinutes(exId, delta) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            const cur = parseInt(ex.durationMin, 10) || 0;
            const next = Math.max(1, cur + delta);
            ex.durationMin = next;
            const inp = document.getElementById(`cardio-min-${exId}`);
            if (inp) inp.value = next;
            saveState();
        }

        function setCardioMinutes(exId, val) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            const parsed = parseInt(val, 10);
            ex.durationMin = isNaN(parsed) ? 1 : Math.max(1, parsed);
            const inp = document.getElementById(`cardio-min-${exId}`);
            if (inp) inp.value = ex.durationMin;
            saveState();
        }

        function updateExerciseField(exId, field, value) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;
            ex[field] = value;
            saveState();
        }

        function completeAndSaveWorkout() {
            const dayObj = state.days.find(d => d.id === activeDayId);
            const dayExercises = state.exercises.filter(e => e.day === activeDayId);
            if (!dayObj || dayExercises.length === 0) return;

            const now = new Date();
            const shortDate = now.toLocaleDateString('it-IT', { day: '2-digit', month: '2-digit' });
            const fullDate = now.toLocaleDateString('it-IT', {
                weekday: 'short', day: '2-digit', month: 'short', year: 'numeric',
                hour: '2-digit', minute: '2-digit'
            });

            const completedCount = dayExercises.filter(e => e.completed).length;

            dayExercises.forEach(ex => {
                if (ex.type === 'cardio') {
                    ex.lastSummary = `${ex.durationMin || 8} min${ex.intensity ? ' • ' + ex.intensity : ''}`;
                    ex.lastDate = shortDate;
                } else {
                    ex.lastWeight = ex.weight;
                    ex.lastDate = shortDate;
                }
                ex.completed = false;
            });

            state.history.unshift({
                id: 'hist_' + Date.now(),
                dayId: dayObj.id,
                dayTitle: `${dayObj.name} — ${dayObj.focus}`,
                dateStr: fullDate,
                completedSummary: `${completedCount}/${dayExercises.length} completati`,
                entries: dayExercises.map(ex => ({
                    exerciseId: ex.id,
                    type: ex.type || 'weights',
                    name: ex.name,
                    setsReps: ex.setsReps || '',
                    weight: ex.weight ?? 0,
                    durationMin: ex.durationMin || 8,
                    intensity: ex.intensity || ''
                }))
            });

            saveState();
            renderWorkoutView();
            showToast(`Seduta "${dayObj.name}" salvata nello Storico!`);
        }

        // ==========================================
        // VISTA 2: STORICO
        // ==========================================
        function populateHistoryFilter() {
            const sel = document.getElementById('history-filter-select');
            const prev = sel.value;
            let html = `<option value="ALL">Tutte le sedute registrate</option>`;
            state.days.forEach(day => {
                const exs = state.exercises.filter(e => e.day === day.id);
                if (exs.length > 0) {
                    html += `<optgroup label="${escapeHtml(day.name)} — ${escapeHtml(day.focus)}">`;
                    exs.forEach(ex => {
                        html += `<option value="${ex.id}">${ex.type === 'cardio' ? '[Cardio] ' : ''}${escapeHtml(ex.name)}</option>`;
                    });
                    html += `</optgroup>`;
                }
            });
            sel.innerHTML = html;
            if (prev) sel.value = prev;
        }

        function renderHistoryView() {
            const listEl = document.getElementById('history-entries-list');
            const filter = document.getElementById('history-filter-select').value;
            document.getElementById('history-count-badge').textContent = `${state.history.length} ${state.history.length === 1 ? 'seduta' : 'sedute'}`;

            if (state.history.length === 0) {
                listEl.innerHTML = `
                    <div class="bg-gray-900/60 border border-gray-800 rounded-3xl p-8 text-center">
                        <p class="text-sm font-bold text-gray-300 mb-1">Nessuna seduta ancora registrata</p>
                        <p class="text-xs text-gray-500">Al termine di un allenamento tocca <strong class="text-emerald-400">"Completa e Salva Seduta"</strong> per vedere qui i tuoi progressi.</p>
                    </div>
                `;
                return;
            }

            if (filter === 'ALL') {
                listEl.innerHTML = state.history.map(item => `
                    <article class="bg-gym-card border border-gym-border rounded-3xl p-4">
                        <div class="flex items-start justify-between gap-2 pb-3 mb-2.5 border-b border-gray-800">
                            <div>
                                <div class="flex items-center gap-2">
                                    <span class="text-[11px] font-bold text-emerald-400">${escapeHtml(item.dateStr)}</span>
                                    ${item.completedSummary ? `<span class="text-[10px] font-bold text-gray-400 bg-gray-800 px-2 py-0.5 rounded-md">${escapeHtml(item.completedSummary)}</span>` : ''}
                                </div>
                                <h3 class="text-sm font-extrabold text-white mt-1">${escapeHtml(item.dayTitle)}</h3>
                            </div>
                            <button onclick="deleteHistoryItem('${item.id}')" class="p-1.5 rounded-xl bg-gray-800/80 hover:bg-red-500/20 text-gray-400 hover:text-red-400 transition" title="Elimina seduta">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2">
                                    <polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path>
                                </svg>
                            </button>
                        </div>

                        <div class="space-y-1.5">
                            ${item.entries.map(en => {
                                if (en.type === 'cardio') {
                                    return `
                                        <div class="flex items-center justify-between text-xs py-1 border-b border-gray-800/50 last:border-0">
                                            <span class="text-cyan-200 font-medium truncate pr-2">${escapeHtml(en.name)}</span>
                                            <span class="font-extrabold text-cyan-300 bg-cyan-500/15 px-2.5 py-0.5 rounded-lg shrink-0">${en.durationMin} min</span>
                                        </div>
                                    `;
                                }
                                return `
                                    <div class="flex items-center justify-between text-xs py-1 border-b border-gray-800/50 last:border-0">
                                        <span class="text-gray-300 font-medium truncate pr-2">${escapeHtml(en.name)}</span>
                                        <span class="font-extrabold text-emerald-400 bg-emerald-500/10 px-2.5 py-0.5 rounded-lg shrink-0">${en.weight} kg</span>
                                    </div>
                                `;
                            }).join('')}
                        </div>
                    </article>
                `).join('');
            } else {
                const matches = [];
                state.history.forEach(sess => {
                    const found = sess.entries.find(e => e.exerciseId === filter);
                    if (found) matches.push({ dateStr: sess.dateStr, ...found });
                });

                if (matches.length === 0) {
                    listEl.innerHTML = `<div class="bg-gray-900/60 border border-gray-800 rounded-2xl p-6 text-center text-xs text-gray-400">Nessun dato storico per questo esercizio.</div>`;
                    return;
                }

                listEl.innerHTML = matches.map((m, idx) => {
                    const prev = matches[idx + 1];
                    if (m.type === 'cardio') {
                        return `
                            <div class="bg-gym-card border border-cyan-900/50 rounded-2xl p-3.5 flex items-center justify-between">
                                <div>
                                    <p class="text-[11px] font-semibold text-gray-400">${escapeHtml(m.dateStr)}</p>
                                    <p class="text-xs text-cyan-200 mt-0.5">${escapeHtml(m.intensity || 'Cardio')}</p>
                                </div>
                                <span class="text-sm font-black text-cyan-300 bg-cyan-950 px-3 py-1 rounded-xl border border-cyan-700/50">${m.durationMin} min</span>
                            </div>
                        `;
                    }
                    let deltaHtml = '';
                    if (prev) {
                        const diff = Math.round((m.weight - prev.weight) * 10) / 10;
                        if (diff > 0) deltaHtml = `<span class="text-[11px] font-extrabold text-emerald-400">+${diff} kg</span>`;
                        else if (diff < 0) deltaHtml = `<span class="text-[11px] font-extrabold text-red-400">${diff} kg</span>`;
                        else deltaHtml = `<span class="text-[11px] font-semibold text-gray-500">=</span>`;
                    }
                    return `
                        <div class="bg-gym-card border border-gym-border rounded-2xl p-3.5 flex items-center justify-between">
                            <div>
                                <p class="text-[11px] font-semibold text-gray-400">${escapeHtml(m.dateStr)}</p>
                                <p class="text-xs text-gray-300 mt-0.5">${escapeHtml(m.setsReps)}</p>
                            </div>
                            <div class="text-right">
                                <span class="text-base font-black text-white bg-gray-800 px-3 py-1 rounded-xl border border-gray-700 inline-block">${m.weight} kg</span>
                                <div class="mt-0.5">${deltaHtml}</div>
                            </div>
                        </div>
                    `;
                }).join('');
            }
        }

        function deleteHistoryItem(histId) {
            state.history = state.history.filter(h => h.id !== histId);
            saveState();
            renderHistoryView();
            showToast('Seduta eliminata dallo storico');
        }

        // ==========================================
        // VISTA 3: SCHEDA & GIORNI
        // ==========================================
        function renderManageView() {
            // Lista giorni
            const daysListEl = document.getElementById('manage-days-list');
            daysListEl.innerHTML = state.days.map((day, idx) => {
                const count = state.exercises.filter(e => e.day === day.id).length;
                return `
                    <div class="bg-gray-950 border border-gray-800 rounded-2xl p-3 flex items-center justify-between gap-2">
                        <div class="min-w-0 flex-1">
                            <div class="flex items-center gap-2">
                                <span class="text-xs font-extrabold text-emerald-400">${escapeHtml(day.name)}</span>
                                <span class="text-[11px] text-gray-500">${count} esercizi</span>
                            </div>
                            <p class="text-xs text-gray-300 truncate mt-0.5">${escapeHtml(day.focus)}</p>
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            <button onclick="moveDayOrder(${idx}, -1)" ${idx === 0 ? 'disabled' : ''} class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 disabled:opacity-25 text-gray-300" title="Sposta prima">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="18 15 12 9 6 15"></polyline></svg>
                            </button>
                            <button onclick="moveDayOrder(${idx}, 1)" ${idx === state.days.length - 1 ? 'disabled' : ''} class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 disabled:opacity-25 text-gray-300" title="Sposta dopo">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"></polyline></svg>
                            </button>
                            <button onclick="openDayModal('${day.id}')" class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 text-amber-400" title="Rinomina">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path></svg>
                            </button>
                            ${state.days.length > 1 ? `
                            <button onclick="deleteDay('${day.id}')" class="p-2 rounded-xl bg-red-500/15 hover:bg-red-500/25 text-red-400" title="Elimina giorno">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                            </button>
                            ` : ''}
                        </div>
                    </div>
                `;
            }).join('');

            // Selettore giorno per esercizi
            const daySel = document.getElementById('manage-day-selector');
            const prevDay = daySel.value;
            daySel.innerHTML = state.days.map(d =>
                `<option value="${d.id}">${escapeHtml(d.name)} — ${escapeHtml(d.focus)}</option>`
            ).join('');
            if (prevDay && state.days.some(d => d.id === prevDay)) {
                daySel.value = prevDay;
            } else {
                daySel.value = activeDayId;
            }

            renderManageExercisesList();
        }

        function renderManageExercisesList() {
            const selectedDayId = document.getElementById('manage-day-selector').value;
            const listEl = document.getElementById('manage-exercises-list');
            const exs = state.exercises.filter(e => e.day === selectedDayId);

            if (exs.length === 0) {
                listEl.innerHTML = `<p class="text-xs text-center text-gray-500 py-4">Nessun esercizio in questo giorno.</p>`;
                return;
            }

            listEl.innerHTML = exs.map((ex, idx) => {
                const isCardio = ex.type === 'cardio';
                const subtitle = isCardio
                    ? `Cardio • ${ex.durationMin || 8} min ${ex.intensity ? '• ' + ex.intensity : ''}`
                    : `${ex.setsReps} • ${ex.weight} kg • Rec. ${formatRestTime(ex.restSec || 90)}`;

                return `
                    <div class="bg-gray-950 border border-gray-800 rounded-2xl p-3 flex items-center justify-between gap-2">
                        <div class="min-w-0 flex-1">
                            <p class="text-xs font-extrabold text-white truncate">${escapeHtml(ex.name)}</p>
                            <p class="text-[11px] ${isCardio ? 'text-cyan-400' : 'text-gray-400'} truncate mt-0.5">${escapeHtml(subtitle)}</p>
                        </div>
                        <div class="flex items-center gap-1 shrink-0">
                            <button onclick="moveExerciseOrder('${ex.id}', -1)" ${idx === 0 ? 'disabled' : ''} class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 disabled:opacity-25 text-gray-300" title="Sposta su">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="18 15 12 9 6 15"></polyline></svg>
                            </button>
                            <button onclick="moveExerciseOrder('${ex.id}', 1)" ${idx === exs.length - 1 ? 'disabled' : ''} class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 disabled:opacity-25 text-gray-300" title="Sposta giù">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="6 9 12 15 18 9"></polyline></svg>
                            </button>
                            <button onclick="openEditExerciseModal('${ex.id}')" class="p-2 rounded-xl bg-gray-900 hover:bg-gray-800 text-emerald-400" title="Modifica">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><path d="M11 4H4a2 2 0 0 0-2 2v14a2 2 0 0 0 2 2h14a2 2 0 0 0 2-2v-7"></path><path d="M18.5 2.5a2.121 2.121 0 0 1 3 3L12 15l-4 1 1-4 9.5-9.5z"></path></svg>
                            </button>
                            <button onclick="deleteExerciseById('${ex.id}')" class="p-2 rounded-xl bg-red-500/15 hover:bg-red-500/25 text-red-400" title="Elimina">
                                <svg xmlns="http://www.w3.org/2000/svg" class="w-3.5 h-3.5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><polyline points="3 6 5 6 21 6"></polyline><path d="M19 6v14a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V6m3 0V4a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2"></path></svg>
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function moveDayOrder(index, dir) {
            const target = index + dir;
            if (target < 0 || target >= state.days.length) return;
            const tmp = state.days[index];
            state.days[index] = state.days[target];
            state.days[target] = tmp;
            saveState();
            renderManageView();
        }

        function deleteDay(dayId) {
            if (state.days.length <= 1) {
                showToast('Deve restare almeno 1 giorno', true);
                return;
            }
            const day = state.days.find(d => d.id === dayId);
            state.days = state.days.filter(d => d.id !== dayId);
            state.exercises = state.exercises.filter(e => e.day !== dayId);
            if (activeDayId === dayId) activeDayId = state.days[0].id;
            saveState();
            renderManageView();
            showToast(`"${day ? day.name : 'Giorno'}" eliminato`);
        }

        function moveExerciseOrder(exId, dir) {
            const targetEx = state.exercises.find(e => e.id === exId);
            if (!targetEx) return;
            const dayExs = state.exercises.filter(e => e.day === targetEx.day);
            const localIdx = dayExs.findIndex(e => e.id === exId);
            const swapIdx = localIdx + dir;
            if (localIdx < 0 || swapIdx < 0 || swapIdx >= dayExs.length) return;

            const globalA = state.exercises.findIndex(e => e.id === dayExs[localIdx].id);
            const globalB = state.exercises.findIndex(e => e.id === dayExs[swapIdx].id);

            const tmp = state.exercises[globalA];
            state.exercises[globalA] = state.exercises[globalB];
            state.exercises[globalB] = tmp;

            saveState();
            renderManageExercisesList();
        }

        function deleteExerciseById(exId) {
            const ex = state.exercises.find(e => e.id === exId);
            state.exercises = state.exercises.filter(e => e.id !== exId);
            saveState();
            renderManageView();
            showToast(`"${ex ? ex.name : 'Esercizio'}" rimosso`);
        }

        // ==========================================
        // MODAL GIORNI
        // ==========================================
        function openDayModal(dayId = null) {
            const heading = document.getElementById('day-modal-heading');
            const idInput = document.getElementById('day-form-id');
            const nameInput = document.getElementById('day-form-name');
            const focusInput = document.getElementById('day-form-focus');

            if (dayId) {
                const day = state.days.find(d => d.id === dayId);
                if (!day) return;
                heading.textContent = 'Modifica Giorno';
                idInput.value = day.id;
                nameInput.value = day.name;
                focusInput.value = day.focus;
            } else {
                heading.textContent = 'Nuovo Giorno';
                idInput.value = '';
                nameInput.value = `Giorno ${state.days.length + 1}`;
                focusInput.value = '';
            }

            const modal = document.getElementById('day-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setTimeout(() => nameInput.focus(), 60);
        }

        function closeDayModal() {
            const modal = document.getElementById('day-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function handleSaveDay(e) {
            e.preventDefault();
            const id = document.getElementById('day-form-id').value;
            const name = document.getElementById('day-form-name').value.trim();
            const focus = document.getElementById('day-form-focus').value.trim();
            if (!name || !focus) return;

            if (id) {
                const day = state.days.find(d => d.id === id);
                if (day) {
                    day.name = name;
                    day.focus = focus;
                }
                showToast('Giorno aggiornato');
            } else {
                const newId = 'day_' + Date.now();
                state.days.push({ id: newId, name, focus });
                activeDayId = newId;
                showToast(`"${name}" aggiunto!`);
            }

            saveState();
            closeDayModal();
            if (currentView === 'workout') renderWorkoutView();
            if (currentView === 'manage') renderManageView();
        }

        // ==========================================
        // MODAL ESERCIZI (PESI & CARDIO)
        // ==========================================
        function setModalExerciseType(type) {
            document.getElementById('ex-form-type').value = type;
            const btnW = document.getElementById('ex-type-weights');
            const btnC = document.getElementById('ex-type-cardio');
            const fieldsW = document.getElementById('ex-fields-weights');
            const fieldsC = document.getElementById('ex-fields-cardio');
            const nameInp = document.getElementById('ex-form-name');

            if (type === 'cardio') {
                btnC.className = 'py-2.5 rounded-xl text-xs font-extrabold transition bg-cyan-500 text-gray-950';
                btnW.className = 'py-2.5 rounded-xl text-xs font-extrabold transition text-gray-400 hover:text-white';
                fieldsW.classList.add('hidden');
                fieldsC.classList.remove('hidden');
                nameInp.placeholder = 'Es. Tapis Roulant, Ellittica, Bike...';
            } else {
                btnW.className = 'py-2.5 rounded-xl text-xs font-extrabold transition bg-emerald-500 text-gray-950';
                btnC.className = 'py-2.5 rounded-xl text-xs font-extrabold transition text-gray-400 hover:text-white';
                fieldsC.classList.add('hidden');
                fieldsW.classList.remove('hidden');
                nameInp.placeholder = 'Es. Panca piana manubri, Leg Press...';
            }
        }

        function openAddExerciseModal(defaultType = 'weights', targetDayId = null) {
            const daySelect = document.getElementById('ex-form-day');
            daySelect.innerHTML = state.days.map(d =>
                `<option value="${d.id}">${escapeHtml(d.name)} — ${escapeHtml(d.focus)}</option>`
            ).join('');
            daySelect.value = (targetDayId && state.days.some(d => d.id === targetDayId)) ? targetDayId : activeDayId;

            setModalExerciseType(defaultType);
            document.getElementById('ex-modal-title').textContent = defaultType === 'cardio' ? 'Nuovo Esercizio Cardio' : 'Nuovo Esercizio';
            document.getElementById('ex-form-id').value = '';
            document.getElementById('ex-form-name').value = '';
            document.getElementById('ex-form-sets').value = '3x10';
            document.getElementById('ex-form-weight').value = '15';
            document.getElementById('ex-form-rest').value = '90';
            document.getElementById('ex-form-duration').value = '10';
            document.getElementById('ex-form-intensity').value = '';
            document.getElementById('ex-form-note').value = '';
            document.getElementById('ex-btn-delete').classList.add('hidden');

            const modal = document.getElementById('exercise-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function openEditExerciseModal(exId) {
            const ex = state.exercises.find(e => e.id === exId);
            if (!ex) return;

            const daySelect = document.getElementById('ex-form-day');
            daySelect.innerHTML = state.days.map(d =>
                `<option value="${d.id}">${escapeHtml(d.name)} — ${escapeHtml(d.focus)}</option>`
            ).join('');
            daySelect.value = ex.day;

            const type = ex.type || 'weights';
            setModalExerciseType(type);

            document.getElementById('ex-modal-title').textContent = 'Modifica Esercizio';
            document.getElementById('ex-form-id').value = ex.id;
            document.getElementById('ex-form-name').value = ex.name;
            document.getElementById('ex-form-sets').value = ex.setsReps || '3x10';
            document.getElementById('ex-form-weight').value = ex.weight ?? 0;
            document.getElementById('ex-form-rest').value = String(ex.restSec || 90);
            document.getElementById('ex-form-duration').value = ex.durationMin || 8;
            document.getElementById('ex-form-intensity').value = ex.intensity || '';
            document.getElementById('ex-form-note').value = ex.note || '';
            document.getElementById('ex-btn-delete').classList.remove('hidden');

            const modal = document.getElementById('exercise-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeExerciseModal() {
            const modal = document.getElementById('exercise-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function handleSaveExercise(e) {
            e.preventDefault();
            const id = document.getElementById('ex-form-id').value;
            const type = document.getElementById('ex-form-type').value;
            const day = document.getElementById('ex-form-day').value;
            const name = document.getElementById('ex-form-name').value.trim();
            const note = document.getElementById('ex-form-note').value.trim();
            if (!name) return;

            if (type === 'cardio') {
                const durationMin = Math.max(1, parseInt(document.getElementById('ex-form-duration').value, 10) || 10);
                const intensity = document.getElementById('ex-form-intensity').value.trim();

                if (id) {
                    const ex = state.exercises.find(x => x.id === id);
                    if (ex) {
                        Object.assign(ex, { type: 'cardio', day, name, durationMin, intensity, note });
                    }
                    showToast('Cardio aggiornato');
                } else {
                    state.exercises.push({
                        id: 'cardio_' + Date.now(),
                        type: 'cardio',
                        day,
                        name,
                        durationMin,
                        intensity,
                        note,
                        completed: false,
                        lastSummary: null,
                        lastDate: null
                    });
                    showToast('Cardio aggiunto');
                }
            } else {
                const setsReps = document.getElementById('ex-form-sets').value.trim() || '3x10';
                const weight = Math.max(0, parseFloat(document.getElementById('ex-form-weight').value) || 0);
                const restSec = parseInt(document.getElementById('ex-form-rest').value, 10) || 90;

                if (id) {
                    const ex = state.exercises.find(x => x.id === id);
                    if (ex) {
                        Object.assign(ex, { type: 'weights', day, name, setsReps, weight, restSec, note });
                    }
                    showToast('Esercizio aggiornato');
                } else {
                    state.exercises.push({
                        id: 'ex_' + Date.now(),
                        type: 'weights',
                        day,
                        name,
                        setsReps,
                        weight,
                        restSec,
                        note,
                        completed: false,
                        lastWeight: null,
                        lastDate: null
                    });
                    showToast('Esercizio aggiunto');
                }
            }

            activeDayId = day;
            saveState();
            closeExerciseModal();
            if (currentView === 'workout') renderWorkoutView();
            if (currentView === 'manage') renderManageView();
        }

        function deleteExerciseFromModal() {
            const id = document.getElementById('ex-form-id').value;
            if (!id) return;
            state.exercises = state.exercises.filter(e => e.id !== id);
            saveState();
            closeExerciseModal();
            if (currentView === 'workout') renderWorkoutView();
            if (currentView === 'manage') renderManageView();
            showToast('Esercizio eliminato');
        }

        // ==========================================
        // BACKUP JSON & NUOVA SCHEDA / RESET
        // ==========================================
        function exportJsonBackup() {
            const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `GymTracker_Backup_${new Date().toISOString().slice(0, 10)}.json`;
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
            showToast('Backup JSON esportato');
        }

        function importJsonBackup(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(ev) {
                try {
                    const data = JSON.parse(ev.target.result);
                    if (data && Array.isArray(data.days) && data.days.length > 0 && Array.isArray(data.exercises)) {
                        state = data;
                        if (!Array.isArray(state.history)) state.history = [];
                        activeDayId = state.days[0].id;
                        saveState();
                        renderManageView();
                        showToast('Dati importati con successo!');
                    } else {
                        showToast('File JSON non valido', true);
                    }
                } catch (err) {
                    showToast('Errore lettura file JSON', true);
                }
            };
            reader.readAsText(file);
            event.target.value = '';
        }

        function handleCreateBlankPlan() {
            const btn = document.getElementById('btn-create-blank');
            if (btn.dataset.armed !== 'true') {
                btn.dataset.armed = 'true';
                btn.textContent = 'Tocca ancora per confermare scheda vuota';
                btn.classList.add('bg-amber-500', 'text-gray-950');
                clearTimeout(blankConfirmTimer);
                blankConfirmTimer = setTimeout(() => {
                    btn.dataset.armed = 'false';
                    btn.textContent = 'Crea Nuova Scheda Vuota (1 Giorno)';
                    btn.classList.remove('bg-amber-500', 'text-gray-950');
                }, 3500);
            } else {
                const newDayId = 'day_' + Date.now();
                state.days = [{ id: newDayId, name: 'Giorno 1', focus: 'Nuovo Programma' }];
                state.exercises = [];
                activeDayId = newDayId;
                saveState();
                btn.dataset.armed = 'false';
                btn.textContent = 'Crea Nuova Scheda Vuota (1 Giorno)';
                btn.classList.remove('bg-amber-500', 'text-gray-950');
                switchMainView('workout');
                showToast('Nuova scheda vuota creata');
            }
        }

        function handleRestoreDefaultPlan() {
            const btn = document.getElementById('btn-restore-default');
            if (btn.dataset.armed !== 'true') {
                btn.dataset.armed = 'true';
                btn.textContent = 'Tocca ancora per confermare ripristino';
                btn.classList.add('bg-red-600', 'text-white');
                clearTimeout(resetConfirmTimer);
                resetConfirmTimer = setTimeout(() => {
                    btn.dataset.armed = 'false';
                    btn.textContent = 'Ripristina Scheda Predefinita (3 Giorni)';
                    btn.classList.remove('bg-red-600', 'text-white');
                }, 3500);
            } else {
                const keptHistory = state.history || [];
                state = JSON.parse(JSON.stringify(DEFAULT_STATE));
                state.history = keptHistory;
                activeDayId = state.days[0].id;
                saveState();
                btn.dataset.armed = 'false';
                btn.textContent = 'Ripristina Scheda Predefinita (3 Giorni)';
                btn.classList.remove('bg-red-600', 'text-white');
                switchMainView('workout');
                showToast('Scheda 3 giorni ripristinata');
            }
        }

        // ==========================================
        // TIMER FLOATING + SEGNALE ACUSTICO
        // ==========================================
        function playTimerBeep() {
            try {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (!AudioCtx) return;
                const ctx = new AudioCtx();
                [880, 880, 1318.5].forEach((freq, i) => {
                    const osc = ctx.createOscillator();
                    const gain = ctx.createGain();
                    osc.type = 'sine';
                    osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.18);
                    gain.gain.setValueAtTime(0.25, ctx.currentTime + i * 0.18);
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + i * 0.18 + 0.16);
                    osc.connect(gain);
                    gain.connect(ctx.destination);
                    osc.start(ctx.currentTime + i * 0.18);
                    osc.stop(ctx.currentTime + i * 0.18 + 0.17);
                });
            } catch (e) {}
        }

        function startTimer(seconds, name, mode = 'rest') {
            stopTimer(false);
            timerRemaining = Math.max(5, seconds);
            timerPaused = false;
            timerMode = mode;

            const bar = document.getElementById('floating-timer');
            const card = document.getElementById('floating-timer-card');
            const label = document.getElementById('timer-mode-label');
            const clock = document.getElementById('timer-clock-box');

            document.getElementById('timer-target-name').textContent = name;
            document.getElementById('timer-icon-pause').classList.remove('hidden');
            document.getElementById('timer-icon-play').classList.add('hidden');

            card.className = mode === 'cardio'
                ? 'bg-gray-900/95 backdrop-blur-xl border-2 border-cyan-500 rounded-2xl p-3 shadow-2xl flex items-center justify-between gap-2 timer-glow'
                : 'bg-gray-900/95 backdrop-blur-xl border-2 border-emerald-500 rounded-2xl p-3 shadow-2xl flex items-center justify-between gap-2 timer-glow';

            clock.className = mode === 'cardio'
                ? 'px-3 h-11 rounded-xl bg-cyan-500/20 flex items-center justify-center font-mono font-black text-lg text-cyan-300 shrink-0'
                : 'px-3 h-11 rounded-xl bg-emerald-500/20 flex items-center justify-center font-mono font-black text-lg text-emerald-400 shrink-0';

            label.textContent = mode === 'cardio' ? 'Cardio in corso' : 'Recupero in corso';
            label.className = mode === 'cardio'
                ? 'text-[10px] font-extrabold uppercase tracking-wider text-cyan-400 truncate'
                : 'text-[10px] font-extrabold uppercase tracking-wider text-emerald-400 truncate';

            renderTimerClock();
            bar.classList.remove('translate-y-28', 'opacity-0', 'pointer-events-none');

            timerInterval = setInterval(() => {
                if (timerPaused) return;
                timerRemaining--;
                if (timerRemaining <= 0) {
                    timerRemaining = 0;
                    renderTimerClock();
                    finishTimer();
                } else {
                    renderTimerClock();
                }
            }, 1000);
        }

        function adjustTimer(delta) {
            timerRemaining = Math.max(5, timerRemaining + delta);
            renderTimerClock();
        }

        function toggleTimerPause() {
            if (!timerInterval) return;
            timerPaused = !timerPaused;
            document.getElementById('timer-icon-pause').classList.toggle('hidden', timerPaused);
            document.getElementById('timer-icon-play').classList.toggle('hidden', !timerPaused);
            document.getElementById('timer-mode-label').textContent = timerPaused
                ? 'In pausa'
                : (timerMode === 'cardio' ? 'Cardio in corso' : 'Recupero in corso');
        }

        function renderTimerClock() {
            const m = Math.floor(timerRemaining / 60);
            const s = timerRemaining % 60;
            document.getElementById('timer-clock-box').textContent = `${m < 10 ? '0' : ''}${m}:${s < 10 ? '0' : ''}${s}`;
        }

        function finishTimer() {
            clearInterval(timerInterval);
            timerInterval = null;
            const card = document.getElementById('floating-timer-card');
            const label = document.getElementById('timer-mode-label');
            card.className = 'bg-red-950/95 backdrop-blur-xl border-2 border-red-500 rounded-2xl p-3 shadow-2xl flex items-center justify-between gap-2';
            label.textContent = timerMode === 'cardio' ? 'TEMPO CARDIO TERMINATO!' : 'RECUPERO FINITO! PROSSIMA SERIE!';
            label.className = 'text-[10px] font-black uppercase tracking-wider text-red-300 truncate';

            if (navigator.vibrate) navigator.vibrate([250, 100, 250, 100, 400]);
            playTimerBeep();
        }

        function stopTimer(hide = true) {
            if (timerInterval) {
                clearInterval(timerInterval);
                timerInterval = null;
            }
            timerPaused = false;
            if (hide) {
                const bar = document.getElementById('floating-timer');
                bar.classList.add('translate-y-28', 'opacity-0', 'pointer-events-none');
            }
        }

        // ==========================================
        // UTILITY
        // ==========================================
        function formatRestTime(sec) {
            const m = Math.floor(sec / 60);
            const s = sec % 60;
            return `${m}'${s < 10 ? '0' : ''}${s}"`;
        }

        function showToast(msg, isError = false) {
            const box = document.getElementById('toast-container');
            const text = document.getElementById('toast-message');
            text.textContent = msg;
            text.className = isError
                ? 'bg-red-600 text-white text-xs font-bold px-4 py-3 rounded-2xl shadow-2xl border border-red-400/30 text-center'
                : 'bg-emerald-600 text-white text-xs font-bold px-4 py-3 rounded-2xl shadow-2xl border border-emerald-400/30 text-center';
            box.classList.remove('opacity-0', '-translate-y-2');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => {
                box.classList.add('opacity-0', '-translate-y-2');
            }, 2500);
        }

        function escapeHtml(str) {
            if (str === null || str === undefined) return '';
            return String(str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#039;');
        }

        function escapeJs(str) {
            return String(str).replace(/\\/g, '\\\\').replace(/'/g, "\\'");
        }

        window.addEventListener('DOMContentLoaded', () => {
            loadState();
            switchMainView('workout');
        });
    </script>
</body>
</html>
