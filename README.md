<div align="center">
 
🌎 **Language / Idioma:** <a href="#en"><img src="https://flagcdn.com/16x12/us.png" width="16" height="12" alt="English"> <b>English</b></a> | <a href="#pt"><img src="https://flagcdn.com/16x12/br.png" width="16" height="12" alt="Português"> <b>Português</b></a>

</div>

---

<a name="en"></a>
<h2 align="center">
  🎯 Quest Manager (Discord Quest Automator) <img src="https://flagcdn.com/24x18/us.png" width="24" height="18" alt="English">
</h2>
An automation script with a sleek, integrated floating UI for Discord to map, manage, and complete <b>Quests</b> quickly and efficiently.

> [!CAUTION]
> **Warning:** As of August 26th, 2026, Discord has started suspending quest access for accounts detected using automation. Use this script at your own risk, as your account **will be flagged** by doing so.
>
> <img width="1091" height="238" alt="image" src="https://i.imgur.com/XVvjcvD.png" />

> [!NOTE]
> This does not work in the browser for quests that require you to play a game! Use the [Discord Desktop App](https://discord.com/download) to complete those.

### ✨ Features
* **Floating Overlay UI:** Compact (`320px`) Discord Dark Mode window that doesn't obstruct your screen.
* **Live Status Indicator:** Dynamic header LED showing idle (red) or active (green) execution status.
* **Window & Script Controls:**
  * `−` **Minimize Menu:** Collapses the UI while running in the background.
  * `❌` **Shutdown & Close:** Immediately stops the script, restores Discord hooks, and cleans the screen.
* **Auto-Mapping:** Detects and displays pending tasks (or alerts when no active quests are found).
* **Two Execution Modes:**
  * 🟢 **1. Simultaneous Mode:** Runs all mapped quests at once for faster completion.
  * 🔵 **2. Sequential Mode:** Processes one quest at a time in order.

<div id="codigo-script"><br></div>

### 🚀 How to Use
1. Accept a quest under the **Quests** tab in Discord.
2. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> (or <kbd>F12</kbd>) to open **DevTools**.
3. Go to the `Console` tab.
4. Expand the code below, copy everything, paste it into the console, and hit <kbd>Enter</kbd>:

<div align="center">
<details>
  <summary>
    👇 👇 👇 👇 👇<br>
    👉 <kbd><b>CLICK TO EXPAND CODE</b></kbd> 👈<br>
    👆 👆 👆 👆 👆
  </summary>

  <div align="left">


  ```js
(async function () {
    'use strict';

    try { delete window.$; } catch (e) {}

    let idiomaAtual = (navigator.language || "en").toLowerCase().startsWith("pt") ? "pt" : "en";

    const textos = {
        pt: {
            btnLang: "🇧🇷 PT",
            erroInjecao: "[Q-SCRIPT] Falha ao injetar barramento de missões do Discord.",
            titulo: "Gerenciador de Missões",
            minimizar: "Minimizar Menu",
            fechar: "Desligar e Fechar Script",
            maximizar: "Maximizar Painel",
            oculta: (n) => `Automação Oculta (${n} ativas)`,
            semTarefasTitulo: "⚠️ Sistema Sem Tarefas",
            semTarefasDesc: "Nenhuma nova missão ativa foi encontrada no ecossistema.",
            tarefasPendentes: "Tarefas pendentes mapeadas:",
            modoSim: "1. Modo Simultâneo (Tudo Junto)",
            modoSeq: "2. Modo Sequencial (1 por 1)",
            progresso: "Progresso:",
            statusCarregando: "Carregando...",
            statusAssistindo: "Assistindo",
            statusEmJogo: "Em Jogo",
            statusTransmitindo: "Transmitindo",
            statusAtividade: "Atividade Ativa",
            statusConcluido: "Concluído",
            erroUsarApp: "Erro: Usar App",
            erroSemId: "Erro: Sem ID",
            erroNetwork: "Erro Network",
            erroSemVoz: "Erro: Sem Voz",
            modalTitulo: "Missões Concluídas",
            modalParabens: "✅ Todas as tarefas finalizadas!",
            modalPergunta: "Deseja encerrar o script automaticamente e restaurar os hooks do Discord?",
            modalSim: "Sim, encerrar",
            modalNao: "Manter aberto"
        },
        en: {
            btnLang: "🇺🇸 EN",
            erroInjecao: "[Q-SCRIPT] Failed to inject Discord quests store.",
            titulo: "Quest Manager",
            minimizar: "Minimize Menu",
            fechar: "Shutdown & Close Script",
            maximizar: "Maximize Panel",
            oculta: (n) => `Hidden Automation (${n} active)`,
            semTarefasTitulo: "⚠️ No Tasks Found",
            semTarefasDesc: "No new active quests were found in the ecosystem.",
            tarefasPendentes: "Pending mapped tasks:",
            modoSim: "1. Simultaneous Mode (All at Once)",
            modoSeq: "2. Sequential Mode (1 by 1)",
            progresso: "Progress:",
            statusCarregando: "Loading...",
            statusAssistindo: "Watching",
            statusEmJogo: "Playing",
            statusTransmitindo: "Streaming",
            statusAtividade: "Active Activity",
            statusConcluido: "Completed",
            erroUsarApp: "Error: Use App",
            erroSemId: "Error: No ID",
            erroNetwork: "Network Error",
            erroSemVoz: "Error: No Voice",
            modalTitulo: "Quests Completed",
            modalParabens: "✅ All tasks finished!",
            modalPergunta: "Do you want to automatically close the script and restore Discord hooks?",
            modalSim: "Yes, close",
            modalNao: "Keep open"
        }
    };

    const t = () => textos[idiomaAtual];

    const wpRequire = webpackChunkdiscord_app.push([[Symbol()], {}, r => r]);
    webpackChunkdiscord_app.pop();

    const getModule = (predicate) => {
        return Object.values(wpRequire.c).find(x => {
            try { return predicate(x); } catch { return false; }
        })?.exports;
    };

    const ApplicationStreamingStore = getModule(x => x?.exports?.A?.__proto__?.getStreamerActiveStreamMetadata)?.A;
    const RunningGameStore = getModule(x => x?.exports?.Ay?.getRunningGames)?.Ay;
    const QuestsStore = getModule(x => x?.exports?.A?.__proto__?.getQuest)?.A;
    const ChannelStore = getModule(x => x?.exports?.A?.__proto__?.getAllThreadsForParent)?.A;
    const GuildChannelStore = getModule(x => x?.exports?.Ay?.getSFWDefaultChannel)?.Ay;
    const FluxDispatcher = getModule(x => x?.exports?.h?.__proto__?.flushWaitQueue)?.h;
    const api = getModule(x => x?.exports?.Bo?.get)?.Bo;

    const supportedTasks = ["WATCH_VIDEO", "PLAY_ON_DESKTOP", "STREAM_ON_DESKTOP", "PLAY_ACTIVITY", "WATCH_VIDEO_ON_MOBILE"];
    
    if (!QuestsStore || !QuestsStore.quests) {
        console.error(t().erroInjecao);
        return;
    }

    let quests = [...QuestsStore.quests.values()].filter(x => {
        const status = x.userStatus;
        const taskConfig = x.config.taskConfig ?? x.config.taskConfigV2;
        const taskName = supportedTasks.find(y => Object.keys(taskConfig?.tasks || {}).includes(y));
        const taskData = taskConfig?.tasks?.[taskName];
        
        const secondsDone = status?.progress?.[taskName]?.value ?? 0;
        const secondsNeeded = taskData?.target ?? 999999;
        return status?.enrolledAt && !status?.completedAt && secondsDone < secondsNeeded && new Date(x.config.expiresAt).getTime() > Date.now();
    });

    const estadoMissoes = {};
    let totalMissoesIniciais = quests.length;
    const isApp = typeof DiscordNative !== "undefined";

    let posMinimizada = { x: null, y: null };
    let arrastando = false;
    let offsetMouse = { x: 0, y: 0 };

    function atualizarInterfacePainel() {
        const container = document.getElementById("qs-lista-missoes");
        if (!container) return;

        if (Object.keys(estadoMissoes).length === 0) {
            container.innerHTML = "";
            return;
        }

        container.innerHTML = Object.values(estadoMissoes).map(m => {
            let badgeCor = '#5865f2';
            if (m.statusKey === 'statusConcluido') badgeCor = '#23a55a';
            if (m.statusKey.startsWith('erro')) badgeCor = '#f23f43';

            return `
                <div style="background: #2b2d31; padding: 10px; border-radius: 6px; margin-bottom: 8px; border-left: 4px solid ${badgeCor}; box-shadow: 0 1px 4px rgba(0,0,0,0.2);">
                    <div style="font-weight: bold; font-size: 13px; color: #f2f3f5; margin-bottom: 4px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap;" title="${m.nome}">${m.nome}</div>
                    <div style="display: flex; justify-content: space-between; font-size: 11px; color: #b5bac1;">
                        <span>${t().progresso} <b>${m.progresso}/${m.total}s</b></span>
                        <span style="color: ${badgeCor}; font-weight: bold; letter-spacing: 0.3px;">${t()[m.statusKey]}</span>
                    </div>
                </div>
            `;
        }).join('');
    }
    const fakeGamesList = [];
    const originalGetRunningGames = RunningGameStore?.getRunningGames;
    const originalGetGameForPID = RunningGameStore?.getGameForPID;
    const originalGetStreamerMetadata = ApplicationStreamingStore?.getStreamerActiveStreamMetadata;
    const activeStreamApplications = new Set();

    if (RunningGameStore) {
        RunningGameStore.getRunningGames = () => fakeGamesList;
        RunningGameStore.getGameForPID = (pid) => fakeGamesList.find(x => x.pid === pid);
    }
    if (ApplicationStreamingStore) {
        ApplicationStreamingStore.getStreamerActiveStreamMetadata = () => {
            if (activeStreamApplications.size === 0) return null;
            return { id: Array.from(activeStreamApplications), pid: Math.floor(Math.random() * 30000) + 1000, sourceName: null };
        };
    }

    let executarMissaoIndividual = function(quest) {
        return new Promise((resolveEnd) => {
            if (!quest) return resolveEnd();

            const pid = Math.floor(Math.random() * 30000) + 1000;
            const questName = quest.config.messages.questName;
            const taskConfig = quest.config.taskConfig ?? quest.config.taskConfigV2;
            const taskName = supportedTasks.find(x => taskConfig?.tasks?.[x] != null);
            const taskData = taskConfig?.tasks?.[taskName] || {};
            const applicationId = quest.config.application?.id ?? taskData.applications?.[0]?.id ?? null;
            const secondsNeeded = taskData.target ?? 0;
            let secondsDone = quest.userStatus?.progress?.[taskName]?.value ?? 0;

            estadoMissoes[quest.id] = {
                nome: questName, tipo: taskName, progresso: Math.floor(secondsDone), total: secondsNeeded, statusKey: "statusCarregando"
            };
            atualizarInterfacePainel();

            if (taskName === "WATCH_VIDEO" || taskName === "WATCH_VIDEO_ON_MOBILE") {
                const speed = 7;
                let completed = false;
                let fn = async () => {			
                    while (true) {
                        const remaining = Math.min(speed, secondsNeeded - secondsDone);
                        await new Promise(res => setTimeout(res, remaining * 1000));
                        const timestamp = secondsDone + speed;
                        
                        try {
                            const res = await api.post({url: `/quests/${quest.id}/video-progress`, body: {timestamp: Math.min(secondsNeeded, timestamp + Math.random())}});
                            completed = res.body.completed_at != null;
                        } catch(e) {}

                        secondsDone = Math.min(secondsNeeded, timestamp);
                        estadoMissoes[quest.id].progresso = Math.floor(secondsDone);
                        estadoMissoes[quest.id].statusKey = "statusAssistindo";
                        atualizarInterfacePainel();
                        if (timestamp >= secondsNeeded) break;
                    }
                    if (!completed) {
                        try { await api.post({url: `/quests/${quest.id}/video-progress`, body: {timestamp: secondsNeeded}}); } catch(e){}
                    }
                    estadoMissoes[quest.id].progresso = secondsNeeded;
                    estadoMissoes[quest.id].statusKey = "statusConcluido";
                    atualizarInterfacePainel();
                    resolveEnd();
                };
                fn();

            } else if (taskName === "PLAY_ON_DESKTOP") {
                if (!isApp) {
                    estadoMissoes[quest.id].statusKey = "erroUsarApp";
                    atualizarInterfacePainel(); resolveEnd(); return;
                }
                if (!applicationId) {
                    estadoMissoes[quest.id].statusKey = "erroSemId";
                    atualizarInterfacePainel(); resolveEnd(); return;
                }

                api.get({url: `/applications/public?application_ids=${applicationId}`}).then(res => {
                    const appData = res.body?.[0] || {};
                    const safeAppName = appData.name ? appData.name.replace(/[\/\\:*?"<>|]/g, "") : "DiscordGame";
                    const exeName = appData.executables?.find(x => x?.os === "win32")?.name?.replace(">","") || `${safeAppName}.exe`;

                    const fakeGame = {
                        id: applicationId, name: safeAppName, pid: pid, pidPath: [pid], start: Date.now(),
                        cmdLine: `C:\\Program Files\\${safeAppName}\\${exeName}`, exeName: exeName,
                        exePath: `c:/program files/${safeAppName.toLowerCase()}/${exeName.toLowerCase()}`,
                        processName: safeAppName.toLowerCase(), hidden: false, isLauncher: false
                    };

                    fakeGamesList.push(fakeGame);
                    FluxDispatcher.dispatch({type: "RUNNING_GAMES_CHANGE", removed: [], added: [fakeGame], games: fakeGamesList});
                    
                    let fn = data => {
                        if (data.userStatus.questId !== quest.id) return;
                        let progress = quest.config.configVersion === 1 ? data.userStatus.streamProgressSeconds : Math.floor(data.userStatus.progress.PLAY_ON_DESKTOP.value);
                        
                        estadoMissoes[quest.id].progresso = Math.min(secondsNeeded, progress);
                        estadoMissoes[quest.id].statusKey = "statusEmJogo";
                        atualizarInterfacePainel();
                        
                        if (progress >= secondsNeeded) {
                            estadoMissoes[quest.id].progresso = secondsNeeded;
                            estadoMissoes[quest.id].statusKey = "statusConcluido";
                            atualizarInterfacePainel();
                            
                            const index = fakeGamesList.findIndex(x => x.pid === pid);
                            if (index > -1) fakeGamesList.splice(index, 1);
                            
                            FluxDispatcher.dispatch({type: "RUNNING_GAMES_CHANGE", removed: [fakeGame], added: [], games: fakeGamesList});
                            FluxDispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);
                            resolveEnd();
                        }
                    };
                    FluxDispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);
                }).catch(() => {
                    estadoMissoes[quest.id].statusKey = "erroNetwork";
                    atualizarInterfacePainel(); resolveEnd();
                });

            } else if (taskName === "STREAM_ON_DESKTOP") {
                if (!isApp) {
                    estadoMissoes[quest.id].statusKey = "erroUsarApp";
                    atualizarInterfacePainel(); resolveEnd(); return;
                }
                activeStreamApplications.add(applicationId);
                
                let fn = data => {
                    if (data.userStatus.questId !== quest.id) return;
                    let progress = quest.config.configVersion === 1 ? data.userStatus.streamProgressSeconds : Math.floor(data.userStatus.progress.STREAM_ON_DESKTOP.value);
                    
                    estadoMissoes[quest.id].progresso = Math.min(secondsNeeded, progress);
                    estadoMissoes[quest.id].statusKey = "statusTransmitindo";
                    atualizarInterfacePainel();
                    
                    if (progress >= secondsNeeded) {
                        estadoMissoes[quest.id].progresso = secondsNeeded;
                        estadoMissoes[quest.id].statusKey = "statusConcluido";
                        atualizarInterfacePainel();
                        
                        activeStreamApplications.delete(applicationId);
                        FluxDispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);
                        resolveEnd();
                    }
                };
                FluxDispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);

            } else if (taskName === "PLAY_ACTIVITY") {
                const channels = ChannelStore?.getSortedPrivateChannels?.();
                const channelId = channels?.[0]?.id ?? Object.values(GuildChannelStore?.getAllGuilds?.() || {}).find(x => x != null && x.VOCAL?.length > 0)?.VOCAL?.[0]?.channel?.id;
                
                if (!channelId) {
                    estadoMissoes[quest.id].statusKey = "erroSemVoz";
                    atualizarInterfacePainel(); resolveEnd(); return;
                }
                const streamKey = `call:${channelId}:1`;
                
                let fn = async () => {
                    while (true) {
                        try {
                            const res = await api.post({url: `/quests/${quest.id}/heartbeat`, body: {stream_key: streamKey, terminal: false}});
                            const progress = res.body.progress.PLAY_ACTIVITY.value;
                            estadoMissoes[quest.id].progresso = Math.floor(Math.min(secondsNeeded, progress));
                            estadoMissoes[quest.id].statusKey = "statusAtividade";
                            atualizarInterfacePainel();
                            if (progress >= secondsNeeded) {
                                await api.post({url: `/quests/${quest.id}/heartbeat`, body: {stream_key: streamKey, terminal: true}});
                                break;
                            }
                        } catch(e) {}
                        await new Promise(res => setTimeout(res, 20 * 1000));
                    }
                    estadoMissoes[quest.id].progresso = secondsNeeded;
                    estadoMissoes[quest.id].statusKey = "statusConcluido";
                    atualizarInterfacePainel();
                    resolveEnd();
                };
                fn();
            } else {
                resolveEnd();
            }
        });
    };

    if (document.getElementById("qs-app-container")) {
        document.getElementById("qs-app-container").remove();
    }

    const mainWrapper = document.createElement("div");
    mainWrapper.id = "qs-app-container";
    mainWrapper.style.cssText = "position:fixed;bottom:74px;right:20px;z-index:999999;font-family:'gg sans','Noto Sans',sans-serif;display:flex;flex-direction:column;";

    let conteudoAbas = '';
    if (quests.length === 0) {
        conteudoAbas = [
            '<div style="background:rgba(242,63,67,0.1);border:1px solid #f23f43;padding:12px;border-radius:6px;text-align:center;margin:5px 0;">',
                `<div id="qs-empty-title" style="color:#f23f43;font-weight:bold;font-size:13px;margin-bottom:4px;">${t().semTarefasTitulo}</div>`,
                `<div id="qs-empty-desc" style="color:#b5bac1;font-size:12px;line-height:1.4;">${t().semTarefasDesc}</div>`,
            '</div>'
        ].join('');
    } else {
        conteudoAbas = [
            '<div id="qs-setup-actions" style="margin-bottom:14px;">',
                `<p style="margin:0 0 12px 0;font-size:12px;color:#b5bac1;text-align:center;"><span id="qs-pending-label">${t().tarefasPendentes}</span> <b style="color:#5865f2;">${quests.length}</b></p>`,
                `<button id="qs-start-sim" style="width:100%;background:#23a55a;color:white;border:none;padding:9px;margin-bottom:8px;border-radius:4px;font-weight:bold;font-size:12px;cursor:pointer;transition:background 0.2s;">${t().modoSim}</button>`,
                `<button id="qs-start-seq" style="width:100%;background:#5865f2;color:white;border:none;padding:9px;border-radius:4px;font-weight:bold;font-size:12px;cursor:pointer;transition:background 0.2s;">${t().modoSeq}</button>`,
            '</div>'
        ].join('');
    }

    mainWrapper.innerHTML = [
        '<div id="qs-main-box" style="width:320px;background:#1e1f22;border-radius:8px;box-shadow:0 8px 24px rgba(0,0,0,0.6);border:1px solid #2b2d31;display:flex;flex-direction:column;overflow:hidden;">',
            '<div style="background:#111214;padding:12px;display:flex;justify-content:space-between;align-items:center;border-bottom:1px solid #2b2d31;user-select:none;">',
                '<div style="display:flex;align-items:center;gap:8px;">',
                    '<div id="qs-status-indicator" style="width:10px;height:10px;background:#f23f43;border-radius:50%;box-shadow:0 0 6px #f23f43;"></div>',
                    `<span id="qs-header-title" style="color:#f2f3f5;font-weight:bold;font-size:13px;letter-spacing:0.2px;">${t().titulo}</span>`,
                '</div>',
                '<div style="display:flex;gap:10px;align-items:center;">',
                    `<button id="qs-btn-lang" style="background:#2b2d31;color:#f2f3f5;border:1px solid #3f4147;border-radius:4px;padding:2px 6px;font-size:11px;font-weight:bold;cursor:pointer;" title="Switch Language / Mudar Idioma">${t().btnLang}</button>`,
                    `<span id="qs-btn-minimizar" style="color:#b5bac1;cursor:pointer;font-weight:bold;font-size:18px;padding:0 2px;line-height:1;" title="${t().minimizar}">−</span>`,
                    `<span id="qs-btn-fechar" style="color:#b5bac1;cursor:pointer;font-weight:bold;font-size:14px;padding:0 2px;line-height:1;transition:color 0.2s;" title="${t().fechar}">❌</span>`,
                '</div>',
            '</div>',
            '<div style="padding:14px;max-height:360px;overflow-y:auto;background:#1e1f22;">',
                conteudoAbas,
                '<div id="qs-lista-missoes"></div>',
            '</div>',
        '</div>',
        '<div id="qs-minimized-tab" style="display:none;background:#111214;border:1px solid #5865f2;border-radius:20px;padding:8px 14px;box-shadow:0 4px 16px rgba(0,0,0,0.6);align-items:center;gap:14px;cursor:move;user-select:none;white-space:nowrap;width:max-content;min-width:210px;">',
            '<div style="display:flex;align-items:center;gap:8px;pointer-events:none;">',
                '<div id="qs-status-indicator-min" style="width:8px;height:8px;background:#f23f43;border-radius:50%;"></div>',
                `<span id="qs-min-text" style="color:#f2f3f5;font-size:12px;font-weight:bold;white-space:nowrap;display:inline-block;">${t().oculta(quests.length)}</span>`,
            '</div>',
            `<span id="qs-btn-maximizar" style="color:#b5bac1;cursor:pointer;font-weight:bold;font-size:13px;transition:color 0.2s;padding:0 4px;display:inline-block;" title="${t().maximizar}">⛶</span>`,
        '</div>'
    ].join('');

    document.body.appendChild(mainWrapper);

    const mainBox = document.getElementById("qs-main-box");
    const minimizedTab = document.getElementById("qs-minimized-tab");
    const statusInd = document.getElementById("qs-status-indicator");
    const statusIndMin = document.getElementById("qs-status-indicator-min");
    const btnFechar = document.getElementById("qs-btn-fechar");
    const btnMaximizar = document.getElementById("qs-btn-maximizar");
    const btnLang = document.getElementById("qs-btn-lang");

    btnLang.onclick = (e) => {
        e.stopPropagation();
        idiomaAtual = idiomaAtual === "pt" ? "en" : "pt";
        btnLang.textContent = t().btnLang;
        document.getElementById("qs-header-title").textContent = t().titulo;
        document.getElementById("qs-btn-minimizar").title = t().minimizar;
        btnFechar.title = t().fechar;
        btnMaximizar.title = t().maximizar;
        document.getElementById("qs-min-text").textContent = t().oculta(quests.length);

        const emptyTitle = document.getElementById("qs-empty-title");
        const emptyDesc = document.getElementById("qs-empty-desc");
        if (emptyTitle) emptyTitle.textContent = t().semTarefasTitulo;
        if (emptyDesc) emptyDesc.textContent = t().semTarefasDesc;

        const pendingLabel = document.getElementById("qs-pending-label");
        const btnSim = document.getElementById("qs-start-sim");
        const btnSeq = document.getElementById("qs-start-seq");
        if (pendingLabel) pendingLabel.textContent = t().tarefasPendentes;
        if (btnSim) btnSim.textContent = t().modoSim;
        if (btnSeq) btnSeq.textContent = t().modoSeq;

        atualizarInterfacePainel();
    };

    if (quests.length === 0) {
        statusInd.style.background = "#23a55a";
        statusInd.style.boxShadow = "0 0 6px #23a55a";
    }

    minimizedTab.addEventListener('mousedown', (e) => {
        if (e.button !== 0 || e.target === btnMaximizar) return; 
        arrastando = true;
        
        const rect = mainWrapper.getBoundingClientRect();
        offsetMouse.x = e.clientX - rect.left;
        offsetMouse.y = e.clientY - rect.top;
    });

    document.addEventListener('mousemove', (e) => {
        if (!arrastando) return;
        
        let x = e.clientX - offsetMouse.x;
        let y = e.clientY - offsetMouse.y;

        x = Math.max(10, Math.min(window.innerWidth - minimizedTab.offsetWidth - 10, x));
        y = Math.max(10, Math.min(window.innerHeight - minimizedTab.offsetHeight - 10, y));

        posMinimizada.x = x;
        posMinimizada.y = y;

        mainWrapper.style.left = `${x}px`;
        mainWrapper.style.top = `${y}px`;
        mainWrapper.style.bottom = "auto";
        mainWrapper.style.right = "auto";
    });

    document.addEventListener('mouseup', () => {
        if (arrastando) arrastando = false;
    });

    document.getElementById("qs-btn-minimizar").onclick = (e) => { 
        e.stopPropagation(); 
        mainBox.style.display = "none"; 
        minimizedTab.style.display = "flex"; 

        if (posMinimizada.x !== null && posMinimizada.y !== null) {
            mainWrapper.style.left = `${posMinimizada.x}px`;
            mainWrapper.style.top = `${posMinimizada.y}px`;
        } else {
            mainWrapper.style.left = "auto";
            mainWrapper.style.top = "auto";
            mainWrapper.style.right = "20px";
            mainWrapper.style.bottom = "20px";
        }
    };

    btnMaximizar.onmouseover = () => btnMaximizar.style.color = "#fff";
    btnMaximizar.onmouseout = () => btnMaximizar.style.color = "#b5bac1";

    btnMaximizar.onclick = (e) => {
        e.stopPropagation();
        minimizedTab.style.display = "none"; 
        mainBox.style.display = "flex"; 
        
        mainWrapper.style.left = "auto";
        mainWrapper.style.top = "auto";
        mainWrapper.style.right = "20px";
        mainWrapper.style.bottom = "74px";
    };

    function desligarEFecharScript() {
        if (RunningGameStore) {
            RunningGameStore.getRunningGames = originalGetRunningGames;
            RunningGameStore.getGameForPID = originalGetGameForPID;
        }
        if (ApplicationStreamingStore) {
            ApplicationStreamingStore.getStreamerActiveStreamMetadata = originalGetStreamerMetadata;
        }
        const modal = document.getElementById("qs-modal-concluido");
        if (modal) modal.remove();
        mainWrapper.remove();
    }

    btnFechar.onmouseover = () => btnFechar.style.color = "#f23f43";
    btnFechar.onmouseout = () => btnFechar.style.color = "#b5bac1";
    btnFechar.onclick = (e) => { e.stopPropagation(); desligarEFecharScript(); };

    function inicializarRotinaDeCores() {
        statusInd.style.background = "#23a55a";
        statusInd.style.boxShadow = "0 0 6px #23a55a";
        statusIndMin.style.background = "#23a55a";
        statusIndMin.style.boxShadow = "0 0 6px #23a55a";
        if (document.getElementById("qs-setup-actions")) {
            document.getElementById("qs-setup-actions").style.display = "none";
        }
    }

    function checarFilaFinalizada() {
        const itens = Object.values(estadoMissoes);
        if (itens.length > 0 && itens.every(m => m.statusKey === "statusConcluido")) {
            setTimeout(() => {
                if (document.getElementById("qs-modal-concluido")) return;

                const overlay = document.createElement("div");
                overlay.id = "qs-modal-concluido";
                overlay.style.cssText = "position:fixed;top:0;left:0;width:100vw;height:100vh;background:rgba(0,0,0,0.72);backdrop-filter:blur(2px);display:flex;align-items:center;justify-content:center;z-index:999999;font-family:'gg sans','Noto Sans','Helvetica Neue',Helvetica,Arial,sans-serif;";

                const box = document.createElement("div");
                box.style.cssText = "width:340px;background:#1e1f22;border-radius:8px;box-shadow:0 8px 24px rgba(0,0,0,0.75);border:1px solid #2b2d31;overflow:hidden;color:#f2f3f5;";

                const header = document.createElement("div");
                header.style.cssText = "background:#111214;padding:12px 14px;display:flex;align-items:center;gap:8px;border-bottom:1px solid #2b2d31;";
                header.innerHTML = `<div style="width:10px;height:10px;background:#23a55a;border-radius:50%;box-shadow:0 0 6px #23a55a;"></div><span style="font-weight:bold;font-size:13px;letter-spacing:0.2px;">${t().modalTitulo}</span>`;

                const body = document.createElement("div");
                body.style.cssText = "padding:16px;text-align:center;";

                const alertBox = document.createElement("div");
                alertBox.style.cssText = "background:rgba(35,165,90,0.12);border:1px solid rgba(35,165,90,0.4);border-radius:6px;padding:12px;margin-bottom:14px;";
                alertBox.innerHTML = `<p style="margin:0 0 6px 0;font-size:13px;font-weight:bold;color:#23a55a;">${t().modalParabens}</p><p style="margin:0;font-size:12px;color:#b5bac1;line-height:1.4;">${t().modalPergunta}</p>`;

                const btnRow = document.createElement("div");
                btnRow.style.cssText = "display:flex;gap:8px;";

                const btnSim = document.createElement("button");
                btnSim.textContent = t().modalSim;
                btnSim.style.cssText = "flex:1;background:#23a55a;color:white;border:none;padding:9px;border-radius:4px;font-weight:bold;font-size:12px;cursor:pointer;";
                btnSim.onclick = () => {
                    overlay.remove();
                    desligarEFecharScript();
                };

                const btnNao = document.createElement("button");
                btnNao.textContent = t().modalNao;
                btnNao.style.cssText = "flex:1;background:#2b2d31;color:#f2f3f5;border:none;padding:9px;border-radius:4px;font-weight:bold;font-size:12px;cursor:pointer;";
                btnNao.onclick = () => {
                    overlay.remove();
                };

                btnRow.append(btnSim, btnNao);
                body.append(alertBox, btnRow);
                box.append(header, body);
                overlay.appendChild(box);
                document.body.appendChild(overlay);
            }, 1000);
        }
    }

    const originalAtualizarPainel = atualizarInterfacePainel;
    atualizarInterfacePainel = function() {
        originalAtualizarPainel();
        checarFilaFinalizada();
    };

    const bSim = document.getElementById("qs-start-sim");
    const bSeq = document.getElementById("qs-start-seq");
    
    if (bSim && bSeq) {
        bSim.onmouseover = () => bSim.style.background = "#1a7f43"; 
        bSim.onmouseout = () => bSim.style.background = "#23a55a";
        bSeq.onmouseover = () => bSeq.style.background = "#4752c4"; 
        bSeq.onmouseout = () => bSeq.style.background = "#5865f2";

        bSim.onclick = () => {
            if (quests.length === 0) return;
            inicializarRotinaDeCores();
            quests.forEach(q => executarMissaoIndividual(q));
        };

        bSeq.onclick = async () => {
            if (quests.length === 0) return;
            inicializarRotinaDeCores();
            for (const q of quests) {
                await executarMissaoIndividual(q);
            }
            if (RunningGameStore) {
                RunningGameStore.getRunningGames = originalGetRunningGames;
                RunningGameStore.getGameForPID = originalGetGameForPID;
            }
            if (ApplicationStreamingStore) {
                ApplicationStreamingStore.getStreamerActiveStreamMetadata = originalGetStreamerMetadata;
            }
        };
    }

    atualizarInterfacePainel();
})();
  ```

  </div>
</details>
</div>

*(If you're unable to paste into the console, type `allow pasting` and hit <kbd>Enter</kbd> first).*

5. Choose between **Simultaneous Mode** or **Sequential Mode** in the floating window. You can track the progress directly in the **Quest Manager** overlay, in the Console tab, or in Discord's Quests tab.

### ❓ FAQ

* **Q: Can I get banned for using this?**
  * **A:** There is always a risk, though so far nobody has been permanently banned from Discord for this—only temporary Quest access suspensions as shown in the caution notice above.
* **Q: `Ctrl + Shift + I` doesn't work on the Desktop app.**
  * **A:** Either download the [Discord PTB client](https://discord.com/api/downloads/distributions/app/installers/latest?channel=ptb&platform=win&arch=x64), or follow [this guide](https://www.reddit.com/r/discordapp/comments/sc61n3/comment/hu4fw5x/) to enable DevTools on the stable client.
* **Q: Can I complete expired quests with this?**
  * **A:** No, there is no way to do that.
* **Q: Can you make the script auto-accept the quest or claim the reward?**
  * **A:** No. Both actions can trigger a captcha, so automating them is unsafe. Just do those two clicks yourself.

---

<a name="pt"></a>
<h2 align="center">
  🎯 Gerenciador de Missões (Discord Quest Automator) <img src="https://flagcdn.com/24x18/br.png" width="24" height="18" alt="Português">
</h2>

Este projeto é um script de automação com interface gráfica flutuante integrada ao Discord para mapear, gerenciar e concluir missões (**Quests**) de forma rápida e organizada.

> [!CAUTION]
> **Aviso:** Desde 26 de agosto de 2026, o Discord começou a suspender o acesso às missões (*Quests*) de contas detectadas utilizando automação. Use este script por sua conta e risco, pois sua conta **será marcada** ao utilizá-lo.
> 
> <img width="1091" height="238" alt="image" src="https://i.imgur.com/XVvjcvD.png" />

> [!NOTE]
> O navegador **não funciona** para missões que exigem jogar um jogo! Use o [aplicativo Desktop do Discord](https://discord.com/download) para concluir essas missões.

### ✨ Funcionalidades
* **Interface Flutuante (Overlay):** Janela compacta (`320px`) no padrão visual escuro (*Dark Mode*) do Discord que não atrapalha a navegação.
* **Indicador de Status em Tempo Real:** LED dinâmico no cabeçalho que sinaliza quando o sistema está em espera (vermelho) ou em execução (verde).
* **Controles de Janela e Encerramento:**
  * `−` **Minimizar Menu:** Recolhe a interface enquanto o script trabalha em segundo plano.
  * `❌` **Desligar e Fechar:** Encerra imediatamente a execução do script, restaura os hooks do Discord e limpa a tela.
* **Mapeamento Automático:** Detecta e exibe a contagem exata de tarefas pendentes (ou exibe o alerta *"Sistema Sem Tarefas"* quando não há missões ativas).
* **Dois Modos de Execução:**
  * 🟢 **1. Modo Simultâneo (Tudo Junto):** Executa todas as missões mapeadas ao mesmo tempo para conclusão rápida.
  * 🔵 **2. Modo Sequencial (1 por 1):** Processa uma missão de cada vez de forma ordenada.

### 🚀 Como Usar
1. Aceite uma missão na aba **Missões** (*Quests*) do Discord.
2. Pressione <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd> (ou <kbd>F12</kbd>) para abrir o **DevTools**.
3. Vá até a aba `Console`.
4. Clique no botão abaixo para ir até o código, copie tudo, cole no console e pressione <kbd>Enter</kbd>:

<div align="center">
  ▶&#xFE0E; 👇 👇 👇 👇 👇<br>
  👉 <a href="#codigo-script"><kbd><b>IR PARA O CÓDIGO DO SCRIPT</b></kbd></a> 👈<br>
  👆 👆 👆 👆 👆
</div>

*(Se o navegador impedir você de colar no console, digite `allow pasting` e aperte <kbd>Enter</kbd> antes).*

5. Na janela do **Gerenciador de Missões**, escolha entre o **Modo Simultâneo** ou **Modo Sequencial**. Você pode acompanhar o progresso direto na janela flutuante, no Console ou na aba de Missões do Discord.

### ❓ Perguntas Frequentes (FAQ)

* **P: Posso ser banido por usar isso?**
  * **R:** Sempre existe risco, embora até o momento ninguém tenha sido banido permanentemente do Discord por isso — apenas suspensões temporárias da aba de Missões, como mostrado no aviso no topo da página.
* **P: `Ctrl + Shift + I` não funciona no aplicativo Desktop.**
  * **R:** Baixe o [cliente Discord PTB](https://discord.com/api/downloads/distributions/app/installers/latest?channel=ptb&platform=win&arch=x64) ou siga [este tutorial](https://www.reddit.com/r/discordapp/comments/sc61n3/comment/hu4fw5x/) para ativar o DevTools no Discord padrão.
* **P: Consigo completar missões expiradas com esse script?**
  * **R:** Não, não há como fazer isso.
* **P: Você pode fazer o script aceitar a missão ou resgatar a recompensa sozinho?**
  * **R:** Não. Ambas as ações podem ativar um *captcha*, então automatizá-las não é seguro. Faça esses dois cliques manualmente.

---
## ⚖️ Disclaimer / Aviso Legal

- **EN:** This project is for educational purposes only and is not affiliated with, endorsed, or sponsored by Discord Inc. Use at your own risk.
- **PT-BR:** Este projeto tem fins estritamente educacionais e não é afiliado, endossado ou patrocinado pela Discord Inc. Use por sua conta e risco.
