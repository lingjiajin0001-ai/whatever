<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>天府智能选菜助手</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;700&display=swap');
        body {
            font-family: 'Noto Serif SC', serif;
            background-color: #fdf6e3; /* Light warm background */
        }
        .pattern-bg {
            background-image: radial-gradient(#d32f2f 0.5px, transparent 0.5px);
            background-size: 10px 10px;
            opacity: 0.05;
        }
        .btn-primary {
            background-color: #b91c1c; /* Red-700 */
            color: white;
            transition: all 0.2s;
        }
        .btn-primary:hover {
            background-color: #991b1b; /* Red-800 */
            transform: translateY(-1px);
        }
        .card-shadow {
            box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
        }
    </style>
</head>
<body class="min-h-screen text-gray-800 relative">
    <div class="pattern-bg absolute inset-0 pointer-events-none"></div>

    <div class="relative max-w-5xl mx-auto px-4 py-8">
        <!-- Header -->
        <header class="text-center mb-10">
            <h1 class="text-4xl font-bold text-red-800 mb-2">
                <i class="fas fa-utensils mr-2"></i>天府 · 智能点菜
            </h1>
            <p class="text-gray-600 italic">正宗川菜 · 经典传承 · 智能搭配</p>
        </header>

        <!-- Input Section -->
        <div class="bg-white rounded-xl card-shadow p-6 mb-8 border-t-4 border-red-700 max-w-xl mx-auto">
            <div class="grid grid-cols-2 gap-4">
                <div>
                    <label class="block text-gray-700 text-sm font-bold mb-2" for="peopleCount">
                        <i class="fas fa-users text-red-600 mr-1"></i> 用餐人数
                    </label>
                    <input type="number" id="peopleCount" value="4" min="1" max="20"
                        class="shadow appearance-none border rounded w-full py-3 px-3 text-gray-700 leading-tight focus:outline-none focus:ring-2 focus:ring-red-500 text-center text-lg">
                </div>
                <div>
                    <label class="block text-gray-700 text-sm font-bold mb-2" for="dishCount">
                        <i class="fas fa-bowl-rice text-red-600 mr-1"></i> 计划点几道菜
                    </label>
                    <input type="number" id="dishCount" value="5" min="1" max="30"
                        class="shadow appearance-none border rounded w-full py-3 px-3 text-gray-700 leading-tight focus:outline-none focus:ring-2 focus:ring-red-500 text-center text-lg">
                </div>
            </div>
            <button onclick="generateAllMenus()" 
                class="w-full mt-6 btn-primary font-bold py-3 px-4 rounded-lg text-lg flex items-center justify-center gap-2">
                <i class="fas fa-wand-magic-sparkles"></i> 生成搭配方案
            </button>
        </div>

        <!-- Results Section -->
        <div id="resultsArea" class="grid grid-cols-1 md:grid-cols-3 gap-6 opacity-0 transition-opacity duration-500">
            
            <!-- Plan A -->
            <div class="bg-white rounded-lg card-shadow overflow-hidden flex flex-col h-full border border-gray-100">
                <div class="bg-green-700 text-white p-4 text-center relative">
                    <h3 class="text-xl font-bold">方案 A: 经济实惠</h3>
                    <p class="text-xs opacity-80 mt-1">家常必点 · 性价比高</p>
                </div>
                <div class="p-4 flex-grow bg-green-50/30">
                    <ul id="menuListA" class="space-y-3 text-sm"></ul>
                </div>
                <div class="p-4 border-t border-gray-200 bg-gray-50">
                    <div class="flex justify-between items-end mb-3">
                        <span class="text-gray-500 text-xs">总价 (不含酒水)</span>
                        <span class="text-2xl font-bold text-green-700" id="totalPriceA">R$ 0</span>
                    </div>
                    <div class="flex justify-between items-end">
                         <span class="text-gray-500 text-xs">人均</span>
                         <span class="text-md font-semibold text-gray-600" id="avgPriceA">R$ 0</span>
                    </div>
                    <button onclick="regeneratePlan('A')" class="w-full mt-3 bg-white border border-green-600 text-green-700 hover:bg-green-50 font-semibold py-2 px-4 rounded text-sm transition-colors">
                        <i class="fas fa-sync-alt mr-1"></i> 换一换
                    </button>
                </div>
            </div>

            <!-- Plan B -->
            <div class="bg-white rounded-lg card-shadow overflow-hidden flex flex-col h-full transform md:-translate-y-4 border-2 border-red-100 ring-4 ring-red-50/50 z-10">
                <div class="bg-red-700 text-white p-4 text-center relative">
                    <div class="absolute top-0 right-0 bg-yellow-400 text-red-900 text-xs font-bold px-2 py-1 rounded-bl">推荐</div>
                    <h3 class="text-xl font-bold">方案 B: 经典招牌</h3>
                    <p class="text-xs opacity-80 mt-1">正宗川味 · 热门首选</p>
                </div>
                <div class="p-4 flex-grow bg-white">
                    <ul id="menuListB" class="space-y-3 text-sm"></ul>
                </div>
                <div class="p-4 border-t border-gray-200 bg-red-50">
                    <div class="flex justify-between items-end mb-3">
                        <span class="text-gray-500 text-xs">总价 (不含酒水)</span>
                        <span class="text-3xl font-bold text-red-700" id="totalPriceB">R$ 0</span>
                    </div>
                    <div class="flex justify-between items-end">
                         <span class="text-gray-500 text-xs">人均</span>
                         <span class="text-md font-semibold text-gray-600" id="avgPriceB">R$ 0</span>
                    </div>
                    <button onclick="regeneratePlan('B')" class="w-full mt-3 bg-red-700 text-white hover:bg-red-800 font-semibold py-2 px-4 rounded text-sm shadow-md transition-colors">
                        <i class="fas fa-sync-alt mr-1"></i> 换一换
                    </button>
                </div>
            </div>

            <!-- Plan C -->
            <div class="bg-white rounded-lg card-shadow overflow-hidden flex flex-col h-full border border-gray-100">
                <div class="bg-slate-800 text-white p-4 text-center">
                    <h3 class="text-xl font-bold">方案 C: 豪华宴请</h3>
                    <p class="text-xs opacity-80 mt-1">海鲜硬菜 · 更有面子</p>
                </div>
                <div class="p-4 flex-grow bg-slate-50/30">
                    <ul id="menuListC" class="space-y-3 text-sm"></ul>
                </div>
                <div class="p-4 border-t border-gray-200 bg-gray-50">
                    <div class="flex justify-between items-end mb-3">
                        <span class="text-gray-500 text-xs">总价 (不含酒水)</span>
                        <span class="text-2xl font-bold text-slate-700" id="totalPriceC">R$ 0</span>
                    </div>
                    <div class="flex justify-between items-end">
                         <span class="text-gray-500 text-xs">人均</span>
                         <span class="text-md font-semibold text-gray-600" id="avgPriceC">R$ 0</span>
                    </div>
                    <button onclick="regeneratePlan('C')" class="w-full mt-3 bg-white border border-slate-600 text-slate-700 hover:bg-slate-50 font-semibold py-2 px-4 rounded text-sm transition-colors">
                        <i class="fas fa-sync-alt mr-1"></i> 换一换
                    </button>
                </div>
            </div>

        </div>
        
        <div class="mt-12 text-center text-xs text-gray-400">
            <p>* 菜品价格仅供参考，请以店内实际菜单为准</p>
            <p>基于天府菜单(新)生成</p>
        </div>
    </div>

    <script>
        // --- DATA ---
        // Categories: E=Cold, T=Trad, P=Premium, F=Seafood, S=Soup, V=Veg, C=Staple, D=Dessert
        const menuData = [
            // Cold (E)
            { code: "E1", name: "天赋口水鸡", price: 78, cat: "E" },
            { code: "E2", name: "夫妻肺片", price: 78, cat: "E" },
            { code: "E4", name: "天府招牌卤鸭", price: 128, cat: "E" },
            { code: "E5", name: "蒜泥白肉", price: 78, cat: "E" },
            { code: "E6", name: "糖醋排骨", price: 88, cat: "E" },
            { code: "E7", name: "鸡丝凉面", price: 58, cat: "E" },
            { code: "E8", name: "川味嫩豆腐", price: 48, cat: "E" },
            { code: "E9", name: "油酥花生米", price: 38, cat: "E" },
            { code: "E10", name: "茄子拌皮蛋", price: 58, cat: "E" },
            { code: "E11", name: "盐水毛豆", price: 58, cat: "E" },
            { code: "E12", name: "爽口千张丝", price: 58, cat: "E" },
            { code: "E13", name: "皮蛋豆腐", price: 58, cat: "E" },
            { code: "E14", name: "冷吃牛肉", price: 88, cat: "E" },
            { code: "E16", name: "拍黄瓜", price: 48, cat: "E" },
            { code: "E17", name: "小拌菜", price: 48, cat: "E" },
            { code: "E23", name: "翡翠清笋干", price: 68, cat: "E" },
            { code: "E25", name: "辣秋葵", price: 58, cat: "E" },
            { code: "E26", name: "酸辣海带苗", price: 68, cat: "E" },
            { code: "E28", name: "干拌金钱肚", price: 78, cat: "E" },

            // Traditional (T)
            { code: "T1", name: "宫保鸡丁", price: 78, cat: "T" },
            { code: "T2", name: "鱼香肉丝", price: 68, cat: "T" },
            { code: "T3", name: "麻婆豆腐", price: 68, cat: "T" },
            { code: "T4", name: "川式回锅肉", price: 68, cat: "T" },
            { code: "T5", name: "天府毛血旺", price: 128, cat: "T" },
            { code: "T6", name: "歌乐山辣子鸡", price: 88, cat: "T" },
            { code: "T7", name: "水煮沸腾鱼", price: 128, cat: "T" },
            { code: "T8", name: "招牌红烧肉", price: 98, cat: "T" },
            { code: "T9", name: "宫爆虾球", price: 128, cat: "T" },
            { code: "T10", name: "鱼香茄子", price: 58, cat: "T" },
            { code: "T11", name: "干锅鸡", price: 88, cat: "T" },
            { code: "T12", name: "豆花牛柳", price: 98, cat: "T" },
            { code: "T14", name: "糖醋鱼柳", price: 98, cat: "T" },
            { code: "T20", name: "腊味鹿茸菇", price: 98, cat: "T" },

            // Premium (P)
            { code: "P1", name: "鲜椒牛蛙", price: 148, cat: "P" },
            { code: "P2", name: "火爆腰花", price: 78, cat: "P" },
            { code: "P3", name: "干锅肥肠", price: 98, cat: "P" },
            { code: "P4", name: "生焗粉丝虾", price: 138, cat: "P" },
            { code: "P5", name: "咸蛋黄焗南瓜", price: 78, cat: "P" },
            { code: "P6", name: "丝瓜烩虾滑", price: 98, cat: "P" },
            { code: "P7", name: "黑椒牛柳", price: 98, cat: "P" },
            { code: "P8", name: "蒜香仔排", price: 118, cat: "P" },
            { code: "P10", name: "酸豆角炒牛肉", price: 98, cat: "P" },
            { code: "P11", name: "金汤酸菜鱼", price: 128, cat: "P" },
            { code: "P12", name: "沸腾牛蛙", price: 148, cat: "P" },
            { code: "P13", name: "葱香小酥肉", price: 88, cat: "P" },
            { code: "P14", name: "红烧虎皮凤爪", price: 78, cat: "P" },
            { code: "P16", name: "蟹黄豆花", price: 88, cat: "P" },
            { code: "P20", name: "佐酒红腰豆微辣", price: 75, cat: "P" },
            { code: "P21", name: "天府小煎鸭", price: 118, cat: "P" },

            // Seafood (F)
            { code: "F1", name: "清蒸海鲈鱼", price: 168, cat: "F" },
            { code: "F3", name: "蒜蓉粉丝蒸扇贝", price: 168, cat: "F" },
            { code: "F4", name: "香辣虾", price: 138, cat: "F" },
            { code: "F5", name: "避风塘炒大虾", price: 138, cat: "F" },
            { code: "F6", name: "香辣蟹", price: 138, cat: "F" },
            { code: "F7", name: "避风塘炒蟹", price: 138, cat: "F" },
            { code: "F8", name: "干烧黄花鱼", price: 98, cat: "F" },
            { code: "F9", name: "白灼海虾", price: 138, cat: "F" },
            { code: "F10", name: "干锅鱿鱼虾", price: 138, cat: "F" },
            { code: "F13", name: "清蒸红雕鱼", price: 168, cat: "F" },
            { code: "F14", name: "葱烧海参", price: 208, cat: "F" },
            { code: "F15", name: "红烧肉配鲍鱼", price: 360, cat: "F" },
            { code: "F20", name: "肉沫海参", price: 208, cat: "F" },

            // Soup (S)
            { code: "S1", name: "滋补土鸡汤", price: 158, cat: "S" },
            { code: "S2", name: "西红柿鸡蛋汤", price: 48, cat: "S" },
            { code: "S3", name: "酸萝卜老鸭汤", price: 168, cat: "S" },
            { code: "S4", name: "西湖牛肉羹", price: 78, cat: "S" },
            { code: "S5", name: "金汤烩鱼翅", price: 88, cat: "S" },

            // Veg (V)
            { code: "V1", name: "茄子豇豆煲", price: 68, cat: "V" },
            { code: "V2", name: "干煸四季豆", price: 68, cat: "V" },
            { code: "V3", name: "手撕包菜", price: 58, cat: "V" },
            { code: "V4", name: "干锅花菜", price: 58, cat: "V" },
            { code: "V5", name: "炒时蔬", price: 58, cat: "V" },
            { code: "V6", name: "白灼广东菜心", price: 58, cat: "V" },
            { code: "V7", name: "山药炒木耳", price: 58, cat: "V" },
            
            // Staple (C) - Usually auxiliary, but including some as fillers for Budget
            { code: "C1", name: "重庆小面", price: 68, cat: "C" },
            { code: "C4", name: "牛肉炒面", price: 68, cat: "C" },
            { code: "C6", name: "海鲜炒饭", price: 68, cat: "C" },
            { code: "C9", name: "手工水饺", price: 68, cat: "C" },

             // Dessert (D)
            { code: "D1", name: "红糖糍粑", price: 58, cat: "D" },
            { code: "D2", name: "酒酿小圆子", price: 68, cat: "D" },
            { code: "D4", name: "彩虹麻糍", price: 68, cat: "D" },
        ];

        // --- UTILS ---
        function getRandomItems(array, count) {
            const shuffled = [...array].sort(() => 0.5 - Math.random());
            return shuffled.slice(0, count);
        }

        function formatCurrency(val) {
            return "R$ " + val.toFixed(2).replace('.', ',');
        }

        // --- GENERATION LOGIC ---
        function generateMenu(type, totalDishes) {
            // Pool separation
            const colds = menuData.filter(d => d.cat === 'E');
            const trads = menuData.filter(d => d.cat === 'T');
            const prems = menuData.filter(d => d.cat === 'P');
            const seafoods = menuData.filter(d => d.cat === 'F');
            const soups = menuData.filter(d => d.cat === 'S');
            const vegs = menuData.filter(d => d.cat === 'V');
            const staples = menuData.filter(d => d.cat === 'C');
            const desserts = menuData.filter(d => d.cat === 'D');

            let selection = [];
            let needed = totalDishes;

            // Logic Configurations
            // Distribution: [Cold, Meat(Main), Veg, Soup, Staple/Other]
            
            if (type === 'A') { 
                // A: Economic (Cheap, Veg heavy, Standard meat, Staple filler)
                // 1 Cold, 1 Veg Mandatory. Rest: Trad/Veg/Staple. No Seafood/Premium.
                
                // 1. Cold
                if (needed > 0) {
                    selection.push(...getRandomItems(colds.filter(i => i.price < 60), 1));
                    needed--;
                }
                
                // 2. Veg
                if (needed > 0) {
                     selection.push(...getRandomItems(vegs, 1));
                     needed--;
                }

                // 3. Fill with Trad or Cheap Staples or More Veg
                const cheapPool = [...trads, ...vegs, ...staples].filter(i => i.price < 90);
                if (needed > 0) {
                    selection.push(...getRandomItems(cheapPool, needed));
                }

            } else if (type === 'B') {
                // B: Classic (Balanced, Signature Dishes)
                // 1-2 Cold. 1 Soup (if dishes > 4). Mix of Trad and Prem. 1 Veg.
                
                let coldCount = totalDishes > 5 ? 2 : 1;
                
                // 1. Cold
                if (needed > 0) {
                    selection.push(...getRandomItems(colds, Math.min(needed, coldCount)));
                    needed -= Math.min(needed, coldCount);
                }

                // 2. Soup (Optional but good for classic)
                if (needed > 0 && totalDishes >= 4 && Math.random() > 0.3) {
                     selection.push(...getRandomItems(soups.filter(s => s.price < 100), 1));
                     needed--;
                }
                
                // 3. Veg
                if (needed > 0) {
                    selection.push(...getRandomItems(vegs, 1));
                    needed--;
                }

                // 4. Main (Trad + Prem)
                const mainPool = [...trads, ...prems];
                if (needed > 0) {
                    selection.push(...getRandomItems(mainPool, needed));
                }

            } else if (type === 'C') {
                // C: Luxury (Seafood, Premium, Expensive Soups)
                // 2 Cold. 1 Seafood Mandatory. 1 Premium. 1 Soup.
                
                let coldCount = totalDishes > 4 ? 2 : 1;

                // 1. Cold (Expensive ones preferred)
                if (needed > 0) {
                    selection.push(...getRandomItems(colds, Math.min(needed, coldCount)));
                    needed -= Math.min(needed, coldCount);
                }

                // 2. Seafood
                if (needed > 0) {
                    selection.push(...getRandomItems(seafoods, 1));
                    needed--;
                }

                // 3. Soup
                if (needed > 0) {
                     selection.push(...getRandomItems(soups, 1));
                     needed--;
                }

                // 4. Fill with Premium, Seafood, Trad
                const richPool = [...prems, ...seafoods, ...trads]; // Weighted towards expensive implicitly by pool
                if (needed > 0) {
                    selection.push(...getRandomItems(richPool, needed));
                }
            }

            // Fallback: If logic failed to fill (e.g., ran out of unique items in small pools), fill with anything unique
            while (selection.length < totalDishes) {
                const usedCodes = new Set(selection.map(i => i.code));
                const allRemaining = menuData.filter(i => !usedCodes.has(i.code));
                if(allRemaining.length === 0) break;
                selection.push(getRandomItems(allRemaining, 1)[0]);
            }

            // Deduplicate just in case
            return [...new Map(selection.map(item => [item.code, item])).values()].slice(0, totalDishes);
        }

        // --- RENDER LOGIC ---
        function renderPlan(type, listId, priceId, avgId) {
            const people = parseInt(document.getElementById('peopleCount').value) || 4;
            const dishCount = parseInt(document.getElementById('dishCount').value) || 5;
            
            const menu = generateMenu(type, dishCount);
            const listEl = document.getElementById(listId);
            const priceEl = document.getElementById(priceId);
            const avgEl = document.getElementById(avgId);

            listEl.innerHTML = '';
            let total = 0;

            menu.forEach(item => {
                total += item.price;
                
                // Icon based on cat
                let iconClass = "fa-circle";
                let colorClass = "text-gray-400";
                
                if (item.cat === 'E') { iconClass = "fa-snowflake"; colorClass = "text-blue-400"; } // Cold
                else if (item.cat === 'T') { iconClass = "fa-fire"; colorClass = "text-red-500"; } // Trad
                else if (item.cat === 'P') { iconClass = "fa-crown"; colorClass = "text-yellow-500"; } // Prem
                else if (item.cat === 'F') { iconClass = "fa-fish"; colorClass = "text-indigo-500"; } // Seafood
                else if (item.cat === 'V') { iconClass = "fa-leaf"; colorClass = "text-green-500"; } // Veg
                else if (item.cat === 'S') { iconClass = "fa-mug-hot"; colorClass = "text-orange-400"; } // Soup
                else if (item.cat === 'C') { iconClass = "fa-bowl-rice"; colorClass = "text-amber-700"; } // Staple

                const li = document.createElement('li');
                li.className = "flex justify-between items-center pb-2 border-b border-dashed border-gray-200 last:border-0";
                li.innerHTML = `
                    <div class="flex items-center gap-2">
                        <span class="w-6 text-center"><i class="fas ${iconClass} ${colorClass} text-xs"></i></span>
                        <span class="text-gray-700 font-medium">${item.name}</span>
                    </div>
                    <span class="font-bold text-gray-500 text-xs tracking-wider">R$ ${item.price}</span>
                `;
                listEl.appendChild(li);
            });

            priceEl.innerText = formatCurrency(total);
            const perPerson = total / people;
            avgEl.innerText = formatCurrency(perPerson) + "/人";
        }

        function generateAllMenus() {
            document.getElementById('resultsArea').classList.remove('opacity-0');
            renderPlan('A', 'menuListA', 'totalPriceA', 'avgPriceA');
            renderPlan('B', 'menuListB', 'totalPriceB', 'avgPriceB');
            renderPlan('C', 'menuListC', 'totalPriceC', 'avgPriceC');
        }

        function regeneratePlan(planType) {
            if (planType === 'A') renderPlan('A', 'menuListA', 'totalPriceA', 'avgPriceA');
            if (planType === 'B') renderPlan('B', 'menuListB', 'totalPriceB', 'avgPriceB');
            if (planType === 'C') renderPlan('C', 'menuListC', 'totalPriceC', 'avgPriceC');
        }

        // Init on load if needed, or wait for user
    </script>
</body>
</html>
