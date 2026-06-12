<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PM 模擬器：你能順利結案還是拿到法院傳票？</title>
    <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="bg-zinc-950 text-zinc-100 font-sans min-h-screen flex flex-col justify-between">

    <header class="bg-zinc-900 border-b border-zinc-800 text-center py-5 shadow-lg">
        <h1 class="text-lg font-bold tracking-widest text-emerald-400">📊 PROJECT MANAGER SIMULATOR</h1>
        <p class="text-xs text-zinc-400 mt-1">時程 · 預算 · 品質 · 團隊的修羅場</p>
    </header>

    <main class="flex-1 flex items-center justify-center p-4">
        <div class="bg-zinc-900 border border-zinc-800 rounded-xl shadow-2xl p-6 w-full max-w-xl min-h-[450px] flex flex-col justify-between">
            
            <div id="quiz-box">
                <div class="flex justify-between items-center text-xs text-emerald-400 font-mono mb-6">
                    <span id="progress-text">STAGE: 01 / 10</span>
                    <span class="bg-zinc-800 px-2.5 py-1 rounded border border-zinc-700 animate-pulse text-amber-400">⚠️ CRITICAL SITUATION</span>
                </div>
                <h2 id="question-text" class="text-base font-bold text-zinc-200 mb-6 leading-relaxed">
                    專案情境載入中...
                </h2>
                <div id="options-container" class="space-y-3">
                    </div>
            </div>

            <div id="result-box" class="hidden text-left py-2">
                <div class="text-center mb-6">
                    <span class="text-xs bg-zinc-950 text-emerald-400 px-3 py-1 rounded font-mono border border-zinc-800 tracking-widest" id="result-type-label">FINAL PROJECT STATUS</span>
                    <h2 class="text-2xl font-extrabold text-zinc-100 mt-3" id="result-title">專案結局</h2>
                </div>
                
                <div class="bg-zinc-950 p-4 rounded-lg border border-zinc-800 text-sm leading-relaxed text-zinc-300 mb-4">
                    <p id="result-desc"></p>
                </div>

                <div class="bg-red-950/30 border border-red-900/40 p-4 rounded-lg text-sm mb-6">
                    <span class="text-xs font-bold text-red-400 tracking-wider">🎯 PM 職涯毒評：</span>
                    <p id="result-poison" class="text-red-200 mt-1 font-medium italic"></p>
                </div>

                <button onclick="restartQuiz()" class="w-full bg-emerald-600 hover:bg-emerald-500 text-zinc-950 font-bold py-3 rounded border border-emerald-400 transition shadow-lg active:scale-[0.99]">
                    接下一個新專案 (重來) 🔄
                </button>
            </div>

        </div>
    </main>

    <footer class="text-center py-4 text-[10px] text-zinc-600 bg-zinc-950 border-t border-zinc-900">
        © 2026 專案管理師命運精算盤 · 豆腐渣防範系統
    </footer>

    <script>
        // 1. 10 題專案經理地獄情境
        const quizData = [
            {
                question: "1. 專案啟動會議上，客戶提出想用「腳踏車的預算」做出「太空船的功能」，身為 PM 你第一步怎麼做？",
                options: [
                    { text: "專業分析時程與成本，據理力爭，砍掉不切實際的需求", type: "A" },
                    { text: "直接在會上拍胸脯答應，回頭叫工程師共體時艱天天加班", type: "B" },
                    { text: "跟客戶說我們盡全力做到最好，預算不夠之後再追加（追加不成功再說）", type: "C" },
                    { text: "默默答應，打算用最便宜的罐頭套版應付，能動就好", type: "D" },
                    { text: "夾在客戶跟老闆中間無法決定，會議開了三次還是沒有結論", type: "E" },
                    { text: "為了安全起見，花了一個月寫完美評估報告，導致專案遲遲無法開工", type: "F" }
                ]
            },
            {
                question: "2. 專案進行到第二週，核心資深工程師突然跟你說：「代碼架構太髒，不花兩週全面重構以後會爆炸」，你怎麼辦？",
                options: [
                    { text: "評估風險後，調整非核心功能時程，撥出 3 天部分重構並做自動化測試", type: "A" },
                    { text: "「重構個屁！死線在即，給我用膠帶把 Bug 貼起來繼續往前衝！」", type: "B" },
                    { text: "全力支持技術完美！主動跟客戶承認進度落後，申請延期一個月", type: "C" },
                    { text: "叫他別管架構了，用最髒的寫法趕快把畫面拼湊出來交差", type: "D" },
                    { text: "跟工程師大吵一架，最後他開始消極怠工，專案陷入泥淖", type: "E" },
                    { text: "開會研究重構計畫，研究到第三週還是沒決定要不要重構", type: "F" }
                ]
            },
            {
                question: "3. 客戶半夜在 LINE 群組傳了一張競品截圖，說：「這個功能很簡單吧？我們網站也順便加一下，明天看成品。」",
                options: [
                    { text: "立刻填寫變更需求單（CR），回覆客戶這需要增加預算與延展工期", type: "A" },
                    { text: "二話不說打給工程師，叫他今晚不准睡覺把這個功能趕出來", type: "B" },
                    { text: "「沒問題！」為了讓客戶開心直接答應，自行吸收所有研發成本", type: "C" },
                    { text: "答應下來，然後叫實習生隨便做個不會動的假按鈕擺著", type: "D" },
                    { text: "跟客戶據理力爭到翻臉，客戶揚言要抽走資金解約", type: "E" },
                    { text: "告訴客戶我們需要經過嚴格的部門會議審查，兩週後再給他覆核報告", type: "F" }
                ]
            },
            {
                question: "4. 專案中期，唯一的 UI 設計師突然被隔壁棚的「緊急大專案」抽走支援 3 天，你的因應對策是？",
                options: [
                    { text: "拿當初開工的資源承諾書去找老闆，要嘛還人，要嘛其他專案時程順延", type: "A" },
                    { text: "叫工程師一邊通宵寫扣，一邊自己用微軟畫小畫家把 UI 畫出來", type: "B" },
                    { text: "自掏腰包或挪用專案公款，立刻去外面找爆肝外包設計師救火", type: "C" },
                    { text: "叫工程師直接抄對手的網頁介面，連顏色都不改了", type: "D" },
                    { text: "進度完全停擺，開始跟主管互甩鍋，專案陷入停滯", type: "E" },
                    { text: "重新撰寫一份 50 頁的風險管理修正案，等核准時設計師已經回來了", type: "F" }
                ]
            },
            {
                question: "5. 測試階段到了，QA（測試員）回報了 80 個一般 Bug 和 5 個可能會導致個資外洩的致命漏洞，而明天就是上線日...",
                options: [
                    { text: "立刻召集核心團隊，連夜修補 5 個致命漏洞，其餘一般 Bug 列入 Phase 2 優化", type: "A" },
                    { text: "把工程師和 QA 關在會議室，揚言「沒修完不准回家」，全面強制加班", type: "B" },
                    { text: "為了商譽，頂著被罰款的風險主動宣布延後上線，徹底把 85 個 Bug 修完", type: "C" },
                    { text: "把測試報告藏起來，直接上線，祈禱使用者跟客戶不會發現漏洞", type: "D" },
                    { text: "上線當天系統直接癱瘓，客戶氣到發律師函，專案當場暴斃", type: "E" },
                    { text: "因為無法承擔上線失敗風險，陷入反覆測試循環，拖延了三個月都沒上線", type: "F" }
                ]
            },
            {
                question: "6. 專案進行到 80%，大老闆突然空降帶了一個「據說很厲害」的空降主管來盯進度，天天要你交日報，你會？",
                options: [
                    { text: "設定固定的自動化數據看板給他看，保護團隊不被外行領導內行", type: "A" },
                    { text: "完全聽從他的瞎指揮，瘋狂壓榨團隊滿足他所有不合理的指令", type: "B" },
                    { text: "為了討好他，花大錢請他吃高級餐廳，並答應他把所有架構打掉重做", type: "C" },
                    { text: "日報全部造假，數據編得很漂亮，反正他也看不懂", type: "D" },
                    { text: "直接在辦公室跟空降主管拍桌互飆，驚動總經理，專案被強行接管", type: "E" },
                    { text: "每天花 8 小時寫精美簡報應付他，導致真正推進專案的時間歸零", type: "F" }
                ]
            },
            {
                question: "7. 客戶與工程師在 API 規格對接會議上各執一詞，雙方在會議室僵持不下，氣氛降到冰點...",
                options: [
                    { text: "以商業目標為核心進行調解，找出折衷技術方案，當場確認會議紀錄", type: "A" },
                    { text: "直接站邊客戶，命令工程師：「客戶要什麼你就寫什麼，不要廢話！」", type: "B" },
                    { text: "答應工程師採取最貴最耗時的技術做法，自己去承擔超支的後果", type: "C" },
                    { text: "隨便他們吵，反正最後做出個表面能跑的假資料對接就好", type: "D" },
                    { text: "會議不歡而散，雙方拒絕溝通，專案直接卡死在技術對接階段", type: "E" },
                    { text: "宣佈成立「規格特別研究小組」，預計召開五次延伸會議來討論這個規格", type: "F" }
                ]
            },
            {
                question: "8. 專案必備的第三方雲端服務（例如資料庫或地圖）突然宣布全面調漲授權費 50%，預算當場超支，你會？",
                options: [
                    { text: "帶著調漲聲明與備用開源方案評估，向客戶追加預算，或改用免費方案", type: "A" },
                    { text: "強迫工程師在 2 天內用純手工寫出一樣的功能，不准依賴第三方服務", type: "B" },
                    { text: "直接自掏腰包代墊，或從其他團隊成員的獎金池裡扣除這筆差額", type: "C" },
                    { text: "改用網路上來路不明、有安全漏洞的免費破解版/盜版服務", type: "D" },
                    { text: "因為預算卡死無法推進，跟財務部互踢皮球，專案中途難產", type: "E" },
                    { text: "花費數週撰寫「全球雲端服務價格波動與替代方案效益最大化分析報告」", type: "F" }
                ]
            },
            {
                question: "9. 距離預定結案日剩下一週，工程師突然回報：「之前埋的底層代碼邏輯有錯，現在還有 20% 的功能卡死動不了」...",
                options: [
                    { text: "啟動應變計畫，先將核心已完成的 80% 部署上線，剩下 20% 簽延展協議", type: "A" },
                    { text: "開啟 24 小時瘋狂加班模式，買咖啡跟睡袋進辦公室，不睡覺死嗑到底", type: "B" },
                    { text: "跟客戶下跪道歉，承認估算錯誤，並同意免收專案尾款以換取延期", type: "C" },
                    { text: "用前端動畫做一個「功能載入中」的假畫面，先把進度呼弄過去", type: "D" },
                    { text: "團隊心態徹底崩盤，工程師集體請假，客戶揚言提告，專案徹底死透", type: "E" },
                    { text: "宣布進入專案深度稽核期，排定下個月開始盤點問題原因", type: "F" }
                ]
            },
            {
                question: "10. 專案終於來到最後的客戶驗收大會，客戶看著成品，摸著下巴準備開口，這時你的內心小劇場是？",
                options: [
                    { text: "我們每一步都有驗收簽字與會議紀錄，完全符合當初合約範圍，穩了", type: "A" },
                    { text: "求你快點簽字...我的團隊已經快暴動了，我抽屜的辭職信也快壓不住了", type: "B" },
                    { text: "雖然超支延期了半年，但這個成品美得像藝術品，客戶一定會感動落淚", type: "C" },
                    { text: "希望他不要點到第三個按鈕...不要點到下拉選單...一按網頁就會當機...", type: "D" },
                    { text: "無所謂了，反正合約早就打爛了，我們法院見吧", type: "E" },
                    { text: "等一下，市場上三個月前好像就出現一模一樣且功能更強的競品了...", type: "F" }
                ]
            }
        ];

        // 2. 6 大專案結局資料庫
        const resultsData = {
            A: {
                title: "👑 金牌製作人（傳奇級結局）",
                desc: "恭喜！你在時程、預算與品質之間跳了一支完美的華爾滋。專案準時上線，沒有超支，且系統穩如泰山。客戶滿意到立刻簽下年度續約，工程師團隊不僅沒人離職，還把你當成業界唯一的清流神拜。你在高層心中一戰成名，升職加薪近在眼前！",
                poison: "這不是專案管理，這是神蹟。請立刻去買樂透。"
            },
            B: {
                title: "💀 慘烈的勝利（血汗死亡行軍）",
                desc: "專案確實順利上線了，功能也很完美，客戶拍手叫好。但在結案報告送出的隔天，你的工程師團隊集體遞交辭呈，連辦公室的盆栽都被搬走了。你雖然拿到了公司的績效獎金，但從此成為軟體界惡名昭彰的「工程師殺手」，以後沒人敢接你的專案。",
                poison: "專案活了，但團隊死了。你贏得了戰役，但失去了軍隊。"
            },
            C: {
                title: "💰 無底洞的黃金甲（預算與時程雙暴）",
                desc: "你做出了媲美藝術品的頂級系統，品質無懈可擊。但原本預計 3 個月的專案硬生生被你拖了 1 年，研發預算超支 200%。雖然成品很穩，但公司差點被你這個專案活活拖到破產。老闆一邊看著成品流淚，一邊開除你來止血。",
                poison: "贏了面子，輸了公司的底褲。你是在做公益還是做專案？"
            },
            D: {
                title: "💩 妥協的豆腐渣工程（低標過關）",
                desc: "你成功壓在死線的最後一秒結案，且一毛錢都沒超支。但因為過程中狂走捷徑、瘋狂刪減測試，整個系統裡面全是 Bug。上線第一天伺服器每小時癱瘓一次，客戶天天打電話飆罵。你跟剩下的工程師每天都在通宵救火，生不如死。",
                poison: "順利結案了，但地獄才剛開始。這代碼髒到連蒼蠅都不想飛進去。"
            },
            E: {
                title: "🚨 中途腰斬（災難級停損）",
                desc: "專案進行到一半，因為進度嚴重落後、溝通完全斷層，你跟客戶、團隊三方徹底撕破臉。客戶失去信任決定撤資，公司高層震怒，下令直接終止專案、認賠殺出。法務部門已經進場準備打官司，而你收到了人事部的解雇通知書。",
                poison: "恭喜，你成功把一個軟體專案做成了法院傳票。"
            },
            F: {
                title: "⏳ 做心酸的過期品（完美錯過時機）",
                desc: "你非常謹慎，不冒任何風險，預算控制得剛剛好，品質也很安全。但因為你極度拖延、凡事都要開會審查，當你終於平穩結案上線時，市場上早就出現了 3 個功能更強、速度快你半年的競爭對手。你們的產品一誕生就直接過期。",
                poison: "你沒有犯任何錯誤，但世界已經不需要你的專案了。"
            }
        };

        // 3. 遊戲狀態
        let currentIdx = 0;
        let scores = { A: 0, B: 0, C: 0, D: 0, E: 0, F: 0 };

        // 4. 渲染情境
        function loadQuiz() {
            const q = quizData[currentIdx];
            document.getElementById('progress-text').innerText = `STAGE: ${String(currentIdx + 1).padStart(2, '0')} / 10`;
            document.getElementById('question-text').innerText = q.question;
            
            const container = document.getElementById('options-container');
            container.innerHTML = '';
            
            q.options.forEach(opt => {
                const btn = document.createElement('button');
                btn.className = "w-full text-left bg-zinc-800 hover:bg-zinc-700/80 text-zinc-300 font-medium py-3.5 px-4 rounded border border-zinc-700/60 transition duration-100 text-sm active:scale-[0.99]";
                btn.innerText = opt.text;
                btn.onclick = () => {
                    scores[opt.type]++;
                    currentIdx++;
                    if (currentIdx < quizData.length) { loadQuiz(); } else { showResult(); }
                };
                container.appendChild(btn);
            });
        }

        // 5. 結算專案命運
        function showResult() {
            document.getElementById('quiz-box').classList.add('hidden');
            document.getElementById('result-box').classList.remove('hidden');

            // 找出分數最高的字母
            let maxType = 'A';
            let maxScore = -1;
            for (const type in scores) {
                if (scores[type] > maxScore) {
                    maxScore = scores[type];
                    maxType = type;
                }
            }

            const finalResult = resultsData[maxType];
            document.getElementById('result-title').innerText = finalResult.title;
            document.getElementById('result-desc').innerText = finalResult.desc;
            document.getElementById('result-poison').innerText = finalResult.poison;
        }

        // 6. 重新開始
        function restartQuiz() {
            currentIdx = 0;
            scores = { A: 0, B: 0, C: 0, D: 0, E: 0, F: 0 };
            document.getElementById('quiz-box').classList.remove('hidden');
            document.getElementById('result-box').classList.add('hidden');
            loadQuiz();
        }

        loadQuiz();
    </script>
</body>
</html>
