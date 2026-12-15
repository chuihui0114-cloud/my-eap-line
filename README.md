<!DOCTYPE html>
<html lang="zh-TW">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>機關 EAP 員工協助方案 - LINE 智能客服與管理系統</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    body {
      font-family: 'Noto Sans TC', sans-serif;
      background-color: #f4f1ea;
      color: #3f3d3a;
    }
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    .custom-scrollbar::-webkit-scrollbar { width: 5px; }
    .custom-scrollbar::-webkit-scrollbar-track { background: transparent; }
    .custom-scrollbar::-webkit-scrollbar-thumb { background: rgba(0, 0, 0, 0.15); border-radius: 10px; }

    @keyframes popIn {
      0% { opacity: 0; transform: translateY(8px) scale(0.97); }
      100% { opacity: 1; transform: translateY(0) scale(1); }
    }
    .msg-animate { animation: popIn 0.25s cubic-bezier(0.16, 1, 0.3, 1) forwards; }

    .line-chat-bg {
      background-color: #e8efe9;
      background-image: radial-gradient(#d3e0d5 1px, transparent 1px);
      background-size: 16px 16px;
    }

    .bubble-bot::before {
      content: ""; position: absolute; top: 10px; left: -6px; width: 0; height: 0;
      border-top: 6px solid transparent; border-bottom: 6px solid transparent; border-right: 8px solid #ffffff;
    }
    .bubble-user::before {
      content: ""; position: absolute; top: 10px; right: -6px; width: 0; height: 0;
      border-top: 6px solid transparent; border-bottom: 6px solid transparent; border-left: 8px solid #8de086;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-center p-2 sm:p-4 md:p-6">

  <!-- 頂部角色切換導覽列 -->
  <div class="w-full max-w-4xl mb-4 bg-white/90 backdrop-blur-md rounded-2xl shadow-sm border border-[#e5e0d8] p-3 flex flex-col sm:flex-row items-center justify-between gap-3">
    <div class="flex items-center gap-3">
      <div class="w-10 h-10 rounded-xl bg-[#06C755]/15 text-[#06C755] flex items-center justify-center text-xl font-bold">
        <i class="fa-solid fa-seedling"></i>
      </div>
      <div>
        <h1 class="text-base font-bold text-[#2d312e] tracking-wide">機關 EAP 員工協助方案系統</h1>
        <p class="text-xs text-[#6e736f]">專屬員工驗證・匿名族群統計・暖心陪伴</p>
      </div>
    </div>

    <div class="flex bg-[#f2efe9] p-1 rounded-xl border border-[#e5e0d8] w-full sm:w-auto">
      <button id="tab-employee" onclick="switchView('employee')" class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 bg-[#06C755] text-white shadow-sm">
        <i class="fa-brands fa-line text-base"></i>
        <span>同仁 LINE 客服</span>
      </button>
      <button id="tab-admin" onclick="switchView('admin')" class="flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 text-[#5c5954] hover:text-[#2d312e]">
        <i class="fa-solid fa-chart-pie"></i>
        <span>管理者後台</span>
      </button>
    </div>
  </div>

  <!-- ========================================== -->
  <!-- 視角一：同仁 LINE 智能客服模擬介面           -->
  <!-- ========================================== -->
  <main id="view-employee" class="w-full max-w-[430px] h-[82vh] min-h-[620px] max-h-[840px] bg-white rounded-[2.2rem] shadow-xl border-[6px] border-[#2c302e] overflow-hidden flex flex-col relative transition-all duration-300">
    
    <!-- 手機頂部狀態列 -->
    <div class="bg-[#2c302e] text-white text-[11px] px-6 py-1.5 flex justify-between items-center select-none shrink-0">
      <span id="phone-clock" class="font-medium">09:30</span>
      <div class="w-20 h-3.5 bg-black rounded-full"></div>
      <div class="flex items-center gap-1.5">
        <i class="fa-solid fa-signal"></i>
        <i class="fa-solid fa-wifi"></i>
        <i class="fa-solid fa-battery-three-quarters"></i>
      </div>
    </div>

    <!-- ========================================== -->
    <!-- 新增：機關同仁專屬驗證與基本資料調查門禁畫面 -->
    <!-- ========================================== -->
    <div id="employee-gate-screen" class="flex-1 bg-[#fcfaf5] p-6 flex flex-col justify-between overflow-y-auto custom-scrollbar z-20">
      <div class="space-y-5 mt-2">
        <div class="text-center space-y-2">
          <div class="w-16 h-16 rounded-2xl bg-[#06C755]/15 text-[#06C755] flex items-center justify-center text-3xl mx-auto shadow-xs">
            <i class="fa-solid fa-shield-heart"></i>
          </div>
          <h2 class="text-lg font-bold text-[#2d312e]">機關同仁專屬 EAP 關懷通道</h2>
          <p class="text-xs text-[#6e736f] leading-relaxed">
            本服務僅限本機關現職同仁使用。<br>所有對話與測驗皆採<strong>完全匿名</strong>，請安心填寫。
          </p>
        </div>

        <form id="gate-form" onsubmit="handleGateSubmit(event)" class="space-y-4 bg-white p-4 rounded-2xl border border-[#e5e0d8] shadow-xs">
          <!-- 1. 機關專屬通關密碼 -->
          <div>
            <label class="block text-xs font-bold text-[#3f3d3a] mb-1.5">
              <i class="fa-solid fa-key text-[#06C755] mr-1"></i>機關專屬通關密碼 <span class="text-red-500">*</span>
            </label>
            <input type="text" id="gate-passcode" required placeholder="請輸入機關內部公告密碼" value="EAP2026" class="w-full px-3.5 py-2.5 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-[#06C755] bg-[#faf8f5]" />
            <p class="text-[11px] text-gray-400 mt-1">※ 測試預設密碼為 <strong class="text-[#06C755]">EAP2026</strong>（管理者可於後台修改）</p>
          </div>

          <!-- 2. 簡單調查：性別 -->
          <div>
            <label class="block text-xs font-bold text-[#3f3d3a] mb-1.5">
              <i class="fa-solid fa-user text-[#06C755] mr-1"></i>您的性別（僅供匿名統計） <span class="text-red-500">*</span>
            </label>
            <div class="grid grid-cols-3 gap-2">
              <label class="cursor-pointer">
                <input type="radio" name="emp-gender" value="女性" required class="peer sr-only" checked>
                <div class="text-center py-2 px-2 rounded-xl border border-gray-200 text-xs font-medium text-gray-600 peer-checked:bg-[#e6f4ea] peer-checked:border-[#06C755] peer-checked:text-[#1e6b34] peer-checked:font-bold transition">
                  女性
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="emp-gender" value="男性" required class="peer sr-only">
                <div class="text-center py-2 px-2 rounded-xl border border-gray-200 text-xs font-medium text-gray-600 peer-checked:bg-[#e6f4ea] peer-checked:border-[#06C755] peer-checked:text-[#1e6b34] peer-checked:font-bold transition">
                  男性
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="emp-gender" value="其他/不透露" required class="peer sr-only">
                <div class="text-center py-2 px-2 rounded-xl border border-gray-200 text-xs font-medium text-gray-600 peer-checked:bg-[#e6f4ea] peer-checked:border-[#06C755] peer-checked:text-[#1e6b34] peer-checked:font-bold transition">
                  不透露
                </div>
              </label>
            </div>
          </div>

          <!-- 3. 簡單調查：職務類別 -->
          <div>
            <label class="block text-xs font-bold text-[#3f3d3a] mb-1.5">
              <i class="fa-solid fa-briefcase text-[#06C755] mr-1"></i>您的職務類別（僅供匿名統計） <span class="text-red-500">*</span>
            </label>
            <div class="grid grid-cols-2 gap-2">
              <label class="cursor-pointer">
                <input type="radio" name="emp-role" value="非主管職" required class="peer sr-only" checked>
                <div class="text-center py-2.5 px-3 rounded-xl border border-gray-200 text-xs font-medium text-gray-600 peer-checked:bg-[#e6f4ea] peer-checked:border-[#06C755] peer-checked:text-[#1e6b34] peer-checked:font-bold transition">
                  🌱 非主管職同仁
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="emp-role" value="主管職" required class="peer sr-only">
                <div class="text-center py-2.5 px-3 rounded-xl border border-gray-200 text-xs font-medium text-gray-600 peer-checked:bg-[#e6f4ea] peer-checked:border-[#06C755] peer-checked:text-[#1e6b34] peer-checked:font-bold transition">
                  🌳 主管職人員
                </div>
              </label>
            </div>
          </div>

          <button type="submit" class="w-full py-3 rounded-xl bg-[#06C755] hover:bg-[#05b04b] text-white font-bold text-sm shadow-sm transition active:scale-[0.98] flex items-center justify-center gap-2 mt-2">
            <span>驗證並進入暖心客服</span>
            <i class="fa-solid fa-arrow-right"></i>
          </button>
        </form>
      </div>

      <div class="text-center text-[11px] text-gray-400 pt-4">
        <i class="fa-solid fa-lock mr-1"></i>資料僅用於提升機關員工關懷品質，絕不追蹤個人身分
      </div>
    </div>

    <!-- ========================================== -->
    <!-- LINE 聊天室主畫面 (驗證通過後顯示)            -->
    <!-- ========================================== -->
    <div id="employee-chat-screen" class="hidden flex-1 flex-col overflow-hidden">
      <!-- LINE 聊天室標頭 -->
      <header class="bg-[#3b5245] text-white px-4 py-3 flex items-center justify-between shadow-sm z-10 shrink-0">
        <div class="flex items-center gap-2.5">
          <button onclick="lockGateAgain()" title="返回身份驗證頁" class="text-white/80 hover:text-white p-1">
            <i class="fa-solid fa-chevron-left"></i>
          </button>
          <div class="relative">
            <div class="w-9 h-9 rounded-full bg-[#fdfbf7] text-[#3b5245] flex items-center justify-center font-bold text-lg shadow-inner">
              <i class="fa-solid fa-leaf text-[#06C755]"></i>
            </div>
            <span class="absolute bottom-0 right-0 w-2.5 h-2.5 bg-[#06C755] border-2 border-[#3b5245] rounded-full"></span>
          </div>
          <div>
            <div class="flex items-center gap-1.5">
              <span class="font-bold text-sm tracking-wide">機關 EAP 暖心小幫手</span>
              <span class="bg-[#06C755] text-white text-[10px] px-1.5 py-0.2 rounded-full font-medium">官方</span>
            </div>
            <p class="text-[11px] text-white/80" id="current-user-badge">已驗證同仁・24小時保密陪伴</p>
          </div>
        </div>
        <div class="flex items-center gap-2 text-white/85">
          <button onclick="resetChat()" class="hover:text-white text-xs bg-white/15 px-2.5 py-1 rounded-full">
            清空對話
          </button>
        </div>
      </header>

      <!-- LINE 聊天訊息區域 -->
      <div id="chat-messages" class="flex-1 line-chat-bg p-3.5 overflow-y-auto custom-scrollbar space-y-3.5 flex flex-col"></div>

      <!-- 快速回覆氣泡列 -->
      <div id="quick-replies" class="line-chat-bg px-3 py-2 flex gap-2 overflow-x-auto no-scrollbar border-t border-black/5 shrink-0"></div>

      <!-- LINE 底部輸入欄 -->
      <div class="bg-white px-3 py-2 border-t border-gray-200 flex items-center gap-2 shrink-0">
        <button onclick="toggleRichMenu()" class="text-[#5c6660] hover:text-[#06C755] p-2 rounded-full transition" title="開關圖文選單">
          <i class="fa-solid fa-table-cells-large text-lg"></i>
        </button>
        <form id="chat-form" onsubmit="handleUserSubmit(event)" class="flex-1 flex items-center bg-[#f4f5f4] rounded-full px-3.5 py-1.5 border border-gray-200 focus-within:border-[#06C755] focus-within:bg-white transition">
          <input type="text" id="chat-input" placeholder="輸入想詢問的內容（如：諮商、壓力、法律）..." class="w-full bg-transparent text-sm focus:outline-none text-gray-700" autocomplete="off" />
          <button type="submit" class="text-[#06C755] hover:text-[#05b04b] ml-2 font-medium text-sm">
            <i class="fa-solid fa-paper-plane"></i>
          </button>
        </form>
      </div>

      <!-- LINE 圖文選單 (Rich Menu) -->
      <div id="rich-menu" class="bg-[#fcfaf5] border-t border-[#e5e0d8] transition-all duration-300 overflow-hidden shrink-0">
        <div class="grid grid-cols-2 gap-1.5 p-2">
          <button onclick="triggerMenuAction('internal')" class="bg-white hover:bg-[#f2f8f3] active:scale-[0.98] transition p-2.5 rounded-xl border border-[#e6e2d8] shadow-xs flex items-center gap-2.5 text-left group">
            <div class="w-9 h-9 rounded-lg bg-[#e6f4ea] text-[#2e7d32] flex items-center justify-center text-base shrink-0">
              <i class="fa-solid fa-building-shield"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-[#2d312e]">機關內部服務</div>
              <div class="text-[10px] text-[#7a7e7b]">免費諮商・法律財務</div>
            </div>
          </button>

          <button onclick="triggerMenuAction('external')" class="bg-white hover:bg-[#fdf6ec] active:scale-[0.98] transition p-2.5 rounded-xl border border-[#e6e2d8] shadow-xs flex items-center gap-2.5 text-left group">
            <div class="w-9 h-9 rounded-lg bg-[#fef0db] text-[#d97706] flex items-center justify-center text-base shrink-0">
              <i class="fa-solid fa-hand-holding-heart"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-[#2d312e]">外部專業資源</div>
              <div class="text-[10px] text-[#7a7e7b]">專線・醫療與社區支持</div>
            </div>
          </button>

          <button onclick="triggerMenuAction('bsrs')" class="bg-white hover:bg-[#fdf2f4] active:scale-[0.98] transition p-2.5 rounded-xl border border-[#e6e2d8] shadow-xs flex items-center gap-2.5 text-left group">
            <div class="w-9 h-9 rounded-lg bg-[#fce7eb] text-[#e11d48] flex items-center justify-center text-base shrink-0">
              <i class="fa-solid fa-heart-pulse"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-[#2d312e]">心情溫度計</div>
              <div class="text-[10px] text-[#7a7e7b]">1分鐘自我情緒檢測</div>
            </div>
          </button>

          <button onclick="triggerMenuAction('news')" class="bg-white hover:bg-[#eff6ff] active:scale-[0.98] transition p-2.5 rounded-xl border border-[#e6e2d8] shadow-xs flex items-center gap-2.5 text-left group">
            <div class="w-9 h-9 rounded-lg bg-[#e0f2fe] text-[#0284c7] flex items-center justify-center text-base shrink-0">
              <i class="fa-solid fa-bullhorn"></i>
            </div>
            <div>
              <div class="text-xs font-bold text-[#2d312e]">最新關懷訊息</div>
              <div class="text-[10px] text-[#7a7e7b]">紓壓講座・舒心工作坊</div>
            </div>
          </button>
        </div>
        <div onclick="toggleRichMenu()" class="bg-[#f2efe9] text-center py-1 text-[11px] text-[#6e736f] font-medium cursor-pointer hover:bg-[#e8e4dc] select-none">
          <i class="fa-solid fa-chevron-down mr-1"></i> 收合圖文選單
        </div>
      </div>
    </div>
  </main>

  <!-- ========================================== -->
  <!-- 視角二：機關管理者後台介面                   -->
  <!-- ========================================== -->
  <section id="view-admin" class="hidden w-full max-w-4xl bg-white rounded-3xl shadow-lg border border-[#e5e0d8] overflow-hidden flex-col">
    
    <div class="bg-[#fcfaf5] border-b border-[#e5e0d8] p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
      <div>
        <span class="inline-block px-2.5 py-0.5 rounded-full text-xs font-semibold bg-[#06C755]/15 text-[#059641] mb-1">人事室 / EAP 推動小組專區</span>
        <h2 class="text-xl font-bold text-[#2d312e]">EAP 服務數據分析與資訊管理後台</h2>
      </div>
      <div class="flex flex-wrap gap-2">
        <button id="subtab-stats" onclick="switchAdminSubtab('stats')" class="px-4 py-2 rounded-xl text-sm font-semibold bg-[#2d312e] text-white transition">
          <i class="fa-solid fa-chart-column mr-1.5"></i>使用與族群統計
        </button>
        <button id="subtab-manage" onclick="switchAdminSubtab('manage')" class="px-4 py-2 rounded-xl text-sm font-semibold bg-[#f0ece3] text-[#5c5954] hover:bg-[#e5e0d5] transition">
          <i class="fa-solid fa-pen-to-square mr-1.5"></i>增修服務與密碼
        </button>
      </div>
    </div>

    <!-- 子頁面 A：使用次數與族群分析儀表板 -->
    <div id="admin-stats-panel" class="p-6 space-y-6">
      <!-- 時間區間篩選器 -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 bg-[#f8f6f1] p-4 rounded-2xl border border-[#ebe6dc]">
        <div class="flex items-center gap-2 text-sm font-medium text-[#4a4843]">
          <i class="fa-regular fa-calendar-days text-[#06C755] text-base"></i>
          <span>統計時間區間：</span>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button onclick="changeDateRange('7d')" id="range-7d" class="range-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-[#06C755] text-white shadow-xs transition">近 7 日</button>
          <button onclick="changeDateRange('30d')" id="range-30d" class="range-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-[#5c5954] border border-gray-200 hover:bg-gray-50 transition">本月 (近 30 日)</button>
          <button onclick="changeDateRange('quarter')" id="range-quarter" class="range-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-[#5c5954] border border-gray-200 hover:bg-gray-50 transition">本季 (近 90 日)</button>
        </div>
      </div>

      <!-- 總覽數據卡片 -->
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <div class="bg-[#f4f9f5] border border-[#dcece0] p-4 rounded-2xl">
          <div class="text-xs font-medium text-[#4b6b53] mb-1">總互動服務人次</div>
          <div class="text-2xl font-bold text-[#1e3a26]" id="stat-total">0</div>
          <div class="text-[11px] text-[#06C755] mt-1 font-medium"><i class="fa-solid fa-arrow-trend-up mr-1"></i>即時連動 LINE 前台</div>
        </div>
        <div class="bg-[#fef9f2] border border-[#f5e6cf] p-4 rounded-2xl">
          <div class="text-xs font-medium text-[#8a6228] mb-1">心情溫度計完成數</div>
          <div class="text-2xl font-bold text-[#593d14]" id="stat-bsrs-count">0</div>
          <div class="text-[11px] text-[#b87b24] mt-1">高關懷預警：<span id="stat-high-risk" class="font-bold">0</span> 人次</div>
        </div>
        <div class="bg-[#f3f8fc] border border-[#d7e8f7] p-4 rounded-2xl">
          <div class="text-xs font-medium text-[#2c5e8a] mb-1">主管職 / 非主管職佔比</div>
          <div class="text-lg font-bold text-[#173957]" id="stat-role-ratio">22% / 78%</div>
          <div class="text-[11px] text-[#457ba8] mt-1">依登入驗證調查統計</div>
        </div>
        <div class="bg-[#faf5f7] border border-[#f0dce4] p-4 rounded-2xl">
          <div class="text-xs font-medium text-[#854660] mb-1">女性 / 男性使用佔比</div>
          <div class="text-lg font-bold text-[#4f2235]" id="stat-gender-ratio">58% / 39%</div>
          <div class="text-[11px] text-[#a35676] mt-1">另有 3% 選擇不透露</div>
        </div>
      </div>

      <!-- 雙欄圖表：左邊功能次數、右邊族群分佈 -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <!-- 各功能使用次數詳細長條圖表 -->
        <div class="lg:col-span-2 bg-white border border-[#ebe6dc] rounded-2xl p-5">
          <div class="flex items-center justify-between mb-4">
            <h3 class="font-bold text-[#2d312e] text-base">各功能模組使用次數分佈</h3>
            <span class="text-xs text-gray-400">即時統計</span>
          </div>
          <div id="stats-bars-container" class="space-y-4"></div>
        </div>

        <!-- 使用者背景輪廓 (性別 & 主管職調查結果) -->
        <div class="bg-[#fcfaf5] border border-[#ebe6dc] rounded-2xl p-5 flex flex-col justify-between space-y-5">
          <div>
            <h3 class="font-bold text-[#2d312e] text-base mb-1">同仁輪廓調查統計</h3>
            <p class="text-xs text-gray-500 mb-4">來自進入 LINE 客服前的匿名勾選</p>
            
            <!-- 職務分佈 -->
            <div class="mb-5">
              <div class="text-xs font-bold text-[#4a4843] mb-2">📌 職務類別分佈</div>
              <div id="role-bars-container" class="space-y-2.5"></div>
            </div>

            <!-- 性別分佈 -->
            <div>
              <div class="text-xs font-bold text-[#4a4843] mb-2">📌 性別分佈</div>
              <div id="gender-bars-container" class="space-y-2.5"></div>
            </div>
          </div>
          <div class="text-[11px] text-gray-400 bg-white p-2.5 rounded-xl border border-[#ebe6dc]">
            💡 提示：同仁在 LINE 前台驗證進入後，此處的性別與職級人數會自動 +1。
          </div>
        </div>
      </div>
    </div>

    <!-- 子頁面 B：增修 EAP 服務資訊與通關密碼管理 -->
    <div id="admin-manage-panel" class="hidden p-6 space-y-6">
      
      <!-- 機關通關密碼設定區塊 -->
      <div class="bg-[#f4f9f5] border border-[#dcece0] rounded-2xl p-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div>
          <div class="text-sm font-bold text-[#1e3a26] flex items-center gap-1.5">
            <i class="fa-solid fa-key text-[#06C755]"></i>
            <span>機關同仁專屬通關密碼設定</span>
          </div>
          <p class="text-xs text-[#4b6b53] mt-0.5">只有輸入正確密碼的同仁才能進入 LINE 客服，防止外部民眾誤入。</p>
        </div>
        <div class="flex items-center gap-2">
          <input type="text" id="admin-passcode-input" value="EAP2026" class="px-3 py-2 rounded-xl border border-[#b7dec0] bg-white text-sm font-bold text-[#2d312e] w-36 focus:outline-none focus:border-[#06C755]" />
          <button onclick="updateAgencyPasscode()" class="px-4 py-2 rounded-xl bg-[#2e7d32] hover:bg-[#236326] text-white text-xs font-bold transition shadow-xs">
            更新密碼
          </button>
        </div>
      </div>

      <!-- 分類頁籤與新增按鈕 -->
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <div class="flex flex-wrap gap-2">
          <button onclick="selectManageCategory('internal')" id="cat-btn-internal" class="cat-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-[#2e7d32] text-white transition">
            <i class="fa-solid fa-building-shield mr-1"></i>機關內部服務措施
          </button>
          <button onclick="selectManageCategory('external')" id="cat-btn-external" class="cat-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-[#f2efe9] text-[#5c5954] hover:bg-[#e6e1d6] transition">
            <i class="fa-solid fa-hand-holding-heart mr-1"></i>身心健康外部資源
          </button>
          <button onclick="selectManageCategory('news')" id="cat-btn-news" class="cat-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-[#f2efe9] text-[#5c5954] hover:bg-[#e6e1d6] transition">
            <i class="fa-solid fa-bullhorn mr-1"></i>最新關懷與活動訊息
          </button>
        </div>

        <button onclick="openItemModal()" class="px-4 py-2 rounded-xl text-xs font-bold bg-[#06C755] hover:bg-[#05b04b] text-white shadow-sm flex items-center justify-center gap-1.5 transition">
          <i class="fa-solid fa-plus"></i>
          <span>新增項目</span>
        </button>
      </div>

      <!-- 資料列表區 -->
      <div id="manage-items-list" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>
    </div>

  </section>

  <!-- 彈窗 Modal：新增 / 編輯 EAP 服務項目 -->
  <div id="item-modal" class="fixed inset-0 bg-black/40 backdrop-blur-xs hidden items-center justify-center p-4 z-50">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-[#e5e0d8]">
      <div class="flex items-center justify-between mb-4">
        <h3 id="modal-title" class="text-lg font-bold text-[#2d312e]">新增服務資訊</h3>
        <button onclick="closeItemModal()" class="text-gray-400 hover:text-gray-600 p-1">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>
      <form id="item-form" onsubmit="saveItem(event)" class="space-y-4">
        <input type="hidden" id="edit-item-id" />
        <div>
          <label class="block text-xs font-bold text-[#4a4843] mb-1">項目標題 <span class="text-red-500">*</span></label>
          <input type="text" id="item-title" required class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-[#06C755]" />
        </div>
        <div>
          <label class="block text-xs font-bold text-[#4a4843] mb-1">標籤 / 類別說明 <span class="text-red-500">*</span></label>
          <input type="text" id="item-tag" required class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-[#06C755]" />
        </div>
        <div>
          <label class="block text-xs font-bold text-[#4a4843] mb-1">詳細內容說明 <span class="text-red-500">*</span></label>
          <textarea id="item-desc" rows="3" required class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-[#06C755]"></textarea>
        </div>
        <div>
          <label class="block text-xs font-bold text-[#4a4843] mb-1">聯絡方式 / 網址連結</label>
          <input type="text" id="item-contact" class="w-full px-3.5 py-2 rounded-xl border border-gray-300 text-sm focus:outline-none focus:border-[#06C755]" />
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeItemModal()" class="px-4 py-2 rounded-xl text-sm font-medium bg-gray-100 text-gray-600 hover:bg-gray-200 transition">取消</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-sm font-bold bg-[#06C755] text-white hover:bg-[#05b04b] shadow-sm transition">儲存並同步</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 輕量提示氣泡 -->
  <div id="toast-msg" class="fixed bottom-6 left-1/2 -translate-x-1/2 bg-[#2d312e] text-white text-xs font-medium px-4 py-2.5 rounded-full shadow-lg opacity-0 pointer-events-none transition-opacity duration-300 z-50 flex items-center gap-2">
    <i class="fa-solid fa-circle-check text-[#06C755]"></i>
    <span id="toast-text">操作成功</span>
  </div>

  <script>
    // 機關專屬驗證密碼
    let agencyPasscode = 'EAP2026';
    let currentUserProfile = null;

    const eapDatabase = {
      internal: [
        {
          id: 'int-1',
          title: '一對一專業心理諮商',
          tag: '每年最高 6 次免費・全程保密',
          desc: '與合作專業心理諮商所配合，提供職場壓力、情緒困擾、親子家庭及人際溝通等個別諮商服務，費用由機關全額補助，不留任何人事紀錄。',
          contact: '預約專線：0800-000-885 / 人事室關懷信箱'
        },
        {
          id: 'int-2',
          title: '免費法律與財務諮詢服務',
          tag: '專業律師與會計師駐點',
          desc: '協助同仁解決生活常見的民刑事法律問題、債務協商、遺產繼承及理財稅務規劃，每月第二、四週週三下午提供一對一諮詢。',
          contact: '請洽人事室林小姐 (分機 2108) 預約時段'
        },
        {
          id: 'int-3',
          title: '主管人員員工關懷諮詢',
          tag: '管理支持・團隊溝通',
          desc: '專為各級主管設計，當察覺部屬情緒低落或面臨團隊衝突時，提供專業顧問協助主管進行關懷訪談與資源轉介。',
          contact: 'EAP 專案窗口分機 2100'
        }
      ],
      external: [
        {
          id: 'ext-1',
          title: '衛福部 1925 安心專線',
          tag: '24小時免付費心理諮詢',
          desc: '衛生福利部提供全年無休、24小時免付費心理諮詢服務，由專業人員傾聽您的煩惱，陪伴度過情緒低潮。',
          contact: '手機或市話直撥：1925（依舊愛我）'
        },
        {
          id: 'ext-2',
          title: '1995 生命線協談專線',
          tag: '24小時情緒支持與危機處理',
          desc: '提供即時情緒支持、心理輔導與自殺防治協談，無論何時感到孤單無助，都有溫暖的聲音陪伴您。',
          contact: '手機或市話直撥：1995'
        },
        {
          id: 'ext-3',
          title: '各縣市社區心理衛生中心',
          tag: '在地化心理健康資源',
          desc: '提供心理衛生講座、心理師駐點諮詢及精神醫療轉介服務，協助同仁與眷屬就近獲得專業協助。',
          contact: '查詢網址：https://dep.mohw.gov.tw/DOMHAOH'
        }
      ],
      news: [
        {
          id: 'news-1',
          title: '【舒心工作坊】正念減壓與芳療手作體驗',
          tag: '12/22 (二) 14:00・3樓多功能教室',
          desc: '邀請臨床心理師帶領正念呼吸練習，並親手調製專屬放鬆精油滾珠瓶，名額限 30 名，歡迎同仁踴躍報名！',
          contact: '報名請至機關內部差勤系統「教育訓練專區」'
        },
        {
          id: 'news-2',
          title: '冬季暖心關懷：認識季節性情緒低落',
          tag: '健康電子報・第 48 期',
          desc: '年末業務繁忙加上氣溫驟降，容易讓人感到疲憊與焦慮。本期電子報教您 3 招辦公室簡易伸展與睡眠調整小技巧。',
          contact: '點擊即可閱讀全文與舒壓音檔'
        }
      ]
    };

    const usageStats = {
      '7d': {
        internal: 42, external: 28, bsrs: 35, news: 51, chat: 64, highRisk: 3,
        gender: { '女性': 58, '男性': 39, '其他/不透露': 3 },
        role: { '非主管職': 78, '主管職': 22 }
      },
      '30d': {
        internal: 168, external: 112, bsrs: 145, news: 210, chat: 289, highRisk: 11,
        gender: { '女性': 230, '男性': 155, '其他/不透露': 15 },
        role: { '非主管職': 312, '主管職': 88 }
      },
      'quarter': {
        internal: 495, external: 340, bsrs: 420, news: 615, chat: 830, highRisk: 29,
        gender: { '女性': 680, '男性': 460, '其他/不透露': 40 },
        role: { '非主管職': 920, '主管職': 260 }
      }
    };

    let currentRange = '7d';
    let currentManageCategory = 'internal';
    let isRichMenuOpen = true;

    const bsrsQuestions = [
      '1. 睡眠困難，譬如難以入睡、易醒或早醒？',
      '2. 感覺緊張不安？',
      '3. 覺得容易苦惱或動怒？',
      '4. 感覺憂鬱、心情低落？',
      '5. 覺得比不上別人？'
    ];
    let bsrsState = { active: false, step: 0, scores: [] };

    window.onload = function () {
      updateClock();
      setInterval(updateClock, 30000);
      renderStats();
      renderManageList();
    };

    function updateClock() {
      const now = new Date();
      document.getElementById('phone-clock').textContent = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    }

    function getCurrentTimeStr() {
      const now = new Date();
      return `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
    }

    function showToast(text) {
      const toast = document.getElementById('toast-msg');
      document.getElementById('toast-text').textContent = text;
      toast.classList.remove('opacity-0');
      toast.classList.add('opacity-100');
      setTimeout(() => {
        toast.classList.remove('opacity-100');
        toast.classList.add('opacity-0');
      }, 2600);
    }

    // 處理員工驗證與基本調查送出
    function handleGateSubmit(e) {
      e.preventDefault();
      const inputCode = document.getElementById('gate-passcode').value.trim();
      if (inputCode.toUpperCase() !== agencyPasscode.toUpperCase()) {
        showToast('❌ 通關密碼錯誤，請洽人事室確認！');
        return;
      }

      const gender = document.querySelector('input[name="emp-gender"]:checked').value;
      const role = document.querySelector('input[name="emp-role"]:checked').value;
      currentUserProfile = { gender, role };

      // 累加到後台族群統計
      Object.keys(usageStats).forEach(r => {
        usageStats[r].gender[gender] = (usageStats[r].gender[gender] || 0) + 1;
        usageStats[r].role[role] = (usageStats[r].role[role] || 0) + 1;
      });
      renderStats();

      // 切換畫面到聊天室
      document.getElementById('employee-gate-screen').classList.add('hidden');
      const chatScreen = document.getElementById('employee-chat-screen');
      chatScreen.classList.remove('hidden');
      chatScreen.classList.add('flex');
      document.getElementById('current-user-badge').textContent = `已驗證（${role}・${gender}）・保密陪伴`;

      initChat();
      showToast('✅ 驗證成功！歡迎使用機關 EAP 服務');
    }

    function lockGateAgain() {
      document.getElementById('employee-chat-screen').classList.add('hidden');
      document.getElementById('employee-chat-screen').classList.remove('flex');
      document.getElementById('employee-gate-screen').classList.remove('hidden');
    }

    function updateAgencyPasscode() {
      const newCode = document.getElementById('admin-passcode-input').value.trim();
      if (!newCode) {
        showToast('密碼不可為空白');
        return;
      }
      agencyPasscode = newCode;
      showToast(`已更新機關通關密碼為：${agencyPasscode}`);
    }

    function recordUsage(featureKey, isHighRisk = false) {
      Object.keys(usageStats).forEach(range => {
        if (usageStats[range][featureKey] !== undefined) {
          usageStats[range][featureKey] += 1;
        }
        if (isHighRisk) {
          usageStats[range].highRisk += 1;
        }
      });
      renderStats();
    }

    function switchView(viewName) {
      const empView = document.getElementById('view-employee');
      const adminView = document.getElementById('view-admin');
      const tabEmp = document.getElementById('tab-employee');
      const tabAdmin = document.getElementById('tab-admin');

      if (viewName === 'employee') {
        empView.classList.remove('hidden');
        adminView.classList.add('hidden');
        tabEmp.className = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 bg-[#06C755] text-white shadow-sm';
        tabAdmin.className = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 text-[#5c5954] hover:text-[#2d312e]';
      } else {
        empView.classList.add('hidden');
        adminView.classList.remove('hidden');
        adminView.classList.add('flex');
        tabAdmin.className = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 bg-[#2d312e] text-white shadow-sm';
        tabEmp.className = 'flex-1 sm:flex-none px-4 py-2 rounded-lg text-sm font-medium transition-all duration-200 flex items-center justify-center gap-2 text-[#5c5954] hover:text-[#2d312e]';
        renderStats();
        renderManageList();
      }
    }

    function initChat() {
      const container = document.getElementById('chat-messages');
      container.innerHTML = '';
      bsrsState = { active: false, step: 0, scores: [] };

      const roleGreeting = currentUserProfile && currentUserProfile.role === '主管職'
        ? '身為主管平時帶領團隊辛苦了！除了個人紓壓，我們也備有「主管人員員工關懷諮詢」協助您處理團隊溝通議題喔。'
        : '工作辛苦了！無論是業務壓力、人際溝通、法律財務疑問，或只是想找人聊聊，我都在這裡陪伴您。';

      appendDateBadge('今天');
      appendBotMessage(`同仁您好呀 🌿 歡迎來到「機關 EAP 暖心小幫手」！\n\n${roleGreeting}\n\n您可以直接點擊下方選單，或輸入關鍵字：`);

      setQuickReplies([
        { label: '🏢 機關免費諮商怎麼申請？', action: () => triggerMenuAction('internal') },
        { label: '💗 測測看心情溫度計', action: () => triggerMenuAction('bsrs') },
        { label: '📞 外部免付費專線', action: () => triggerMenuAction('external') },
        { label: '📢 近期舒壓活動', action: () => triggerMenuAction('news') }
      ]);
    }

    function resetChat() {
      initChat();
      showToast('已重新開啟暖心對話');
    }

    function toggleRichMenu() {
      const menu = document.getElementById('rich-menu');
      isRichMenuOpen = !isRichMenuOpen;
      menu.style.maxHeight = isRichMenuOpen ? '300px' : '0px';
      menu.style.opacity = isRichMenuOpen ? '1' : '0';
    }

    function appendDateBadge(text) {
      const container = document.getElementById('chat-messages');
      const div = document.createElement('div');
      div.className = 'flex justify-center my-1';
      div.innerHTML = `<span class="bg-black/15 text-white text-[11px] px-3 py-0.5 rounded-full">${text}</span>`;
      container.appendChild(div);
    }

    function appendUserMessage(text) {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = 'flex items-end justify-end gap-1.5 msg-animate';
      wrapper.innerHTML = `
        <div class="flex flex-col items-end text-[10px] text-[#5e6e62] leading-tight mb-0.5">
          <span>已讀</span>
          <span>${getCurrentTimeStr()}</span>
        </div>
        <div class="relative bubble-user bg-[#8de086] text-[#1c2b1e] px-3.5 py-2.5 rounded-2xl rounded-tr-sm max-w-[75%] text-sm shadow-xs leading-relaxed whitespace-pre-line">
          ${escapeHtml(text)}
        </div>
      `;
      container.appendChild(wrapper);
      scrollToBottom();
    }

    function appendBotMessage(text, cardHtml = '') {
      const container = document.getElementById('chat-messages');
      const wrapper = document.createElement('div');
      wrapper.className = 'flex items-start gap-2 msg-animate';
      wrapper.innerHTML = `
        <div class="w-8 h-8 rounded-full bg-white text-[#06C755] flex items-center justify-center shrink-0 shadow-xs border border-black/5 mt-0.5">
          <i class="fa-solid fa-leaf text-sm"></i>
        </div>
        <div class="flex flex-col gap-1.5 max-w-[80%]">
          <span class="text-[11px] text-[#4f5e53] ml-1">EAP 暖心小幫手</span>
          <div class="flex items-end gap-1.5">
            <div class="relative bubble-bot bg-white text-[#2d312e] px-3.5 py-2.5 rounded-2xl rounded-tl-sm text-sm shadow-xs leading-relaxed whitespace-pre-line border border-black/5">
              ${escapeHtml(text)}
            </div>
            <span class="text-[10px] text-[#5e6e62] shrink-0 mb-0.5">${getCurrentTimeStr()}</span>
          </div>
          ${cardHtml}
        </div>
      `;
      container.appendChild(wrapper);
      scrollToBottom();
    }

    function buildCarouselHtml(items, themeColor) {
      if (!items || items.length === 0) {
        return `<div class="bg-white p-3 rounded-xl text-xs text-gray-500 border border-gray-100">目前尚無相關資料。</div>`;
      }
      const cards = items.map(item => `
        <div class="min-w-[225px] max-w-[225px] bg-white rounded-2xl border border-[#e3dfd5] shadow-xs overflow-hidden flex flex-col justify-between shrink-0">
          <div>
            <div class="h-2 w-full" style="background-color: ${themeColor}"></div>
            <div class="p-3">
              <span class="inline-block text-[10px] font-semibold px-2 py-0.5 rounded-md mb-1.5" style="background-color: ${themeColor}18; color: ${themeColor}">
                ${escapeHtml(item.tag)}
              </span>
              <h4 class="font-bold text-sm text-[#2d312e] mb-1.5 leading-snug">${escapeHtml(item.title)}</h4>
              <p class="text-xs text-[#5e5c57] leading-relaxed mb-2">${escapeHtml(item.desc)}</p>
            </div>
          </div>
          <div class="bg-[#faf8f5] px-3 py-2 border-t border-[#f0ece3] text-[11px] text-[#4a4843] font-medium flex items-start gap-1.5">
            <i class="fa-solid fa-circle-info mt-0.5" style="color: ${themeColor}"></i>
            <span>${escapeHtml(item.contact || '請洽人事室')}</span>
          </div>
        </div>
      `).join('');

      return `<div class="flex gap-2.5 overflow-x-auto no-scrollbar py-1 pr-2">${cards}</div>`;
    }

    function setQuickReplies(replies) {
      const container = document.getElementById('quick-replies');
      container.innerHTML = '';
      replies.forEach(item => {
        const btn = document.createElement('button');
        btn.className = 'shrink-0 bg-white hover:bg-[#f2f8f3] text-[#2e7d32] border border-[#b7dec0] text-xs font-medium px-3 py-1.5 rounded-full shadow-2xs transition active:scale-95';
        btn.textContent = item.label;
        btn.onclick = item.action;
        container.appendChild(btn);
      });
    }

    function scrollToBottom() {
      const container = document.getElementById('chat-messages');
      setTimeout(() => { container.scrollTop = container.scrollHeight; }, 50);
    }

    function triggerMenuAction(type) {
      bsrsState.active = false;
      if (type === 'internal') {
        recordUsage('internal');
        appendUserMessage('查詢機關內部服務措施');
        setTimeout(() => {
          appendBotMessage('為您整理本機關為同仁準備的專屬支持資源，所有服務皆嚴格遵守保密原則，請放心申請：', buildCarouselHtml(eapDatabase.internal, '#2e7d32'));
          setQuickReplies([
            { label: '💗 測測看心情溫度計', action: () => triggerMenuAction('bsrs') },
            { label: '📞 外部專業資源', action: () => triggerMenuAction('external') }
          ]);
        }, 300);
      } else if (type === 'external') {
        recordUsage('external');
        appendUserMessage('查詢身心健康外部專業資訊');
        setTimeout(() => {
          appendBotMessage('以下為您彙整政府與專業機構提供的 24 小時免付費諮詢與社區心理健康資源：', buildCarouselHtml(eapDatabase.external, '#d97706'));
          setQuickReplies([
            { label: '🏢 機關內部免費諮商', action: () => triggerMenuAction('internal') },
            { label: '📢 最新關懷活動', action: () => triggerMenuAction('news') }
          ]);
        }, 300);
      } else if (type === 'news') {
        recordUsage('news');
        appendUserMessage('查看最新關懷與活動訊息');
        setTimeout(() => {
          appendBotMessage('這是近期為同仁規劃的舒壓課程與健康關懷資訊，歡迎在忙碌之餘給自己一點喘息時間：', buildCarouselHtml(eapDatabase.news, '#0284c7'));
          setQuickReplies([
            { label: '💗 進行心情溫度檢測', action: () => triggerMenuAction('bsrs') },
            { label: '🏢 機關內部服務', action: () => triggerMenuAction('internal') }
          ]);
        }, 300);
      } else if (type === 'bsrs') {
        appendUserMessage('我想做心情溫度計測驗');
        startBsrsTest();
      }
    }

    function startBsrsTest() {
      bsrsState = { active: true, step: 0, scores: [] };
      setTimeout(() => {
        appendBotMessage(`好的，我們一起花 1 分鐘關心一下最近的自己 💗\n\n請回想「最近一星期（含今天）」內，下列問題讓您感到困擾的程度：\n\n【第 1 / 5 題】\n${bsrsQuestions[0]}`);
        renderBsrsScoreButtons();
      }, 300);
    }

    function renderBsrsScoreButtons() {
      const options = [
        { score: 0, label: '0分：完全沒有' },
        { score: 1, label: '1分：輕微' },
        { score: 2, label: '2分：中等程度' },
        { score: 3, label: '3分：厲害' },
        { score: 4, label: '4分：非常厲害' }
      ];
      setQuickReplies(options.map(opt => ({
        label: opt.label,
        action: () => handleBsrsAnswer(opt.score, opt.label)
      })));
    }

    function handleBsrsAnswer(score, labelText) {
      if (!bsrsState.active) return;
      appendUserMessage(labelText);
      bsrsState.scores.push(score);
      bsrsState.step += 1;

      if (bsrsState.step < bsrsQuestions.length) {
        setTimeout(() => {
          appendBotMessage(`【第 ${bsrsState.step + 1} / 5 題】\n${bsrsQuestions[bsrsState.step]}`);
          renderBsrsScoreButtons();
        }, 280);
      } else {
        bsrsState.active = false;
        const totalScore = bsrsState.scores.reduce((a, b) => a + b, 0);
        const isHighRisk = totalScore >= 10;
        recordUsage('bsrs', isHighRisk);

        let resultTitle = '', resultAdvice = '', badgeColor = '';
        if (totalScore <= 5) {
          resultTitle = '身心適應狀況良好 (0～5分)';
          resultAdvice = '您目前的情緒狀態相當穩定！請繼續保持規律作息與適度休閒。';
          badgeColor = '#06C755';
        } else if (totalScore <= 9) {
          resultTitle = '輕度情緒困擾 (6～9分)';
          resultAdvice = '最近似乎累積了一些壓力呢。建議找信任的親友聊聊，或體驗機關提供的免費舒壓活動。';
          badgeColor = '#f59e0b';
        } else if (totalScore <= 14) {
          resultTitle = '中度情緒困擾 (10～14分)';
          resultAdvice = '您這陣子辛苦了，情緒負荷已達警戒線。非常建議您預約機關的「一對一免費心理諮商」。';
          badgeColor = '#ea580c';
        } else {
          resultTitle = '重度情緒困擾 (15分以上)';
          resultAdvice = '您現在承受了很大的壓力，請不要獨自扛著！建議立即預約機關心理諮商，或撥打 1925 安心專線。';
          badgeColor = '#e11d48';
        }

        const resultCard = `
          <div class="bg-white rounded-2xl border border-[#e3dfd5] p-3.5 shadow-xs">
            <div class="flex items-center justify-between mb-2">
              <span class="text-xs font-bold text-gray-500">BSRS-5 檢測結果</span>
              <span class="text-xs font-bold px-2.5 py-0.5 rounded-full text-white" style="background-color: ${badgeColor}">總分：${totalScore} 分</span>
            </div>
            <div class="font-bold text-sm text-[#2d312e] mb-1.5">${resultTitle}</div>
            <p class="text-xs text-[#5c5954] leading-relaxed">${resultAdvice}</p>
          </div>
        `;

        setTimeout(() => {
          appendBotMessage('感謝您完成檢測，這是您的專屬關懷分析報告：', resultCard);
          setQuickReplies([
            { label: '🏢 預約機關免費諮商', action: () => triggerMenuAction('internal') },
            { label: '📞 查看 24H 安心專線', action: () => triggerMenuAction('external') }
          ]);
        }, 350);
      }
    }

    function handleUserSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('chat-input');
      const text = input.value.trim();
      if (!text) return;

      input.value = '';
      appendUserMessage(text);
      recordUsage('chat');

      setTimeout(() => {
        if (text.includes('諮商') || text.includes('心理') || text.includes('法律') || text.includes('財務') || text.includes('內部')) {
          appendBotMessage('收到！為您提供機關內部的專業諮詢與補助措施：', buildCarouselHtml(eapDatabase.internal, '#2e7d32'));
        } else if (text.includes('外部') || text.includes('專線') || text.includes('1925')) {
          appendBotMessage('這是為您整理的外部專業支持專線與醫療資源：', buildCarouselHtml(eapDatabase.external, '#d97706'));
        } else if (text.includes('測驗') || text.includes('溫度計') || text.includes('壓力') || text.includes('難過') || text.includes('焦慮')) {
          appendBotMessage('聽起來您最近承受了不少壓力，辛苦您了 🫂\n要不要花 1 分鐘做個「心情溫度計」自我檢視呢？');
          setQuickReplies([
            { label: '💗 開始心情溫度計', action: () => triggerMenuAction('bsrs') },
            { label: '🏢 查看免費心理諮商', action: () => triggerMenuAction('internal') }
          ]);
        } else {
          appendBotMessage('謝謝您告訴我 🌿 我已經收到您的訊息了。您可以透過下方按鈕快速查詢所需服務喔！');
        }
      }, 400);
    }

    function switchAdminSubtab(tab) {
      const statsPanel = document.getElementById('admin-stats-panel');
      const managePanel = document.getElementById('admin-manage-panel');
      const btnStats = document.getElementById('subtab-stats');
      const btnManage = document.getElementById('subtab-manage');

      if (tab === 'stats') {
        statsPanel.classList.remove('hidden');
        managePanel.classList.add('hidden');
        btnStats.className = 'px-4 py-2 rounded-xl text-sm font-semibold bg-[#2d312e] text-white transition';
        btnManage.className = 'px-4 py-2 rounded-xl text-sm font-semibold bg-[#f0ece3] text-[#5c5954] hover:bg-[#e5e0d5] transition';
        renderStats();
      } else {
        statsPanel.classList.add('hidden');
        managePanel.classList.remove('hidden');
        btnManage.className = 'px-4 py-2 rounded-xl text-sm font-semibold bg-[#2d312e] text-white transition';
        btnStats.className = 'px-4 py-2 rounded-xl text-sm font-semibold bg-[#f0ece3] text-[#5c5954] hover:bg-[#e5e0d5] transition';
        renderManageList();
      }
    }

    function changeDateRange(range) {
      currentRange = range;
      document.querySelectorAll('.range-btn').forEach(btn => {
        btn.className = 'range-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-[#5c5954] border border-gray-200 hover:bg-gray-50 transition';
      });
      const activeBtn = document.getElementById(`range-${range}`);
      if (activeBtn) {
        activeBtn.className = 'range-btn px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-[#06C755] text-white shadow-xs transition';
      }
      renderStats();
    }

    function renderStats() {
      const data = usageStats[currentRange];
      const total = data.internal + data.external + data.bsrs + data.news + data.chat;

      document.getElementById('stat-total').textContent = total.toLocaleString();
      document.getElementById('stat-bsrs-count').textContent = data.bsrs.toLocaleString();
      document.getElementById('stat-high-risk').textContent = data.highRisk;

      // 計算職務與性別比例
      const totalRole = data.role['主管職'] + data.role['非主管職'];
      const supPct = Math.round((data.role['主管職'] / totalRole) * 100);
      const nonSupPct = 100 - supPct;
      document.getElementById('stat-role-ratio').textContent = `${supPct}% / ${nonSupPct}%`;

      const totalGender = data.gender['女性'] + data.gender['男性'] + data.gender['其他/不透露'];
      const fPct = Math.round((data.gender['女性'] / totalGender) * 100);
      const mPct = Math.round((data.gender['男性'] / totalGender) * 100);
      document.getElementById('stat-gender-ratio').textContent = `${fPct}% / ${mPct}%`;

      // 渲染功能長條圖
      const items = [
        { label: '智能對話與關鍵字諮詢', count: data.chat, color: '#06C755', icon: 'fa-comments' },
        { label: '最新關懷與活動訊息瀏覽', count: data.news, color: '#0284c7', icon: 'fa-bullhorn' },
        { label: '機關內部服務措施查詢', count: data.internal, color: '#2e7d32', icon: 'fa-building-shield' },
        { label: '心情溫度計 (BSRS-5) 檢測', count: data.bsrs, color: '#e11d48', icon: 'fa-heart-pulse' },
        { label: '身心健康外部專業資源', count: data.external, color: '#d97706', icon: 'fa-hand-holding-heart' }
      ];
      const maxCount = Math.max(...items.map(i => i.count), 1);

      document.getElementById('stats-bars-container').innerHTML = items.map(item => {
        const pct = Math.round((item.count / maxCount) * 100);
        return `
          <div class="space-y-1.5">
            <div class="flex items-center justify-between text-xs">
              <div class="flex items-center gap-2 font-bold text-[#3f3d3a]">
                <span class="w-6 h-6 rounded-lg flex items-center justify-center text-white text-[11px]" style="background-color: ${item.color}">
                  <i class="fa-solid ${item.icon}"></i>
                </span>
                <span>${item.label}</span>
              </div>
              <div class="font-bold text-[#2d312e]">${item.count} 次</div>
            </div>
            <div class="w-full h-2.5 bg-[#f2efe9] rounded-full overflow-hidden">
              <div class="h-full rounded-full transition-all duration-500" style="width: ${pct}%; background-color: ${item.color}"></div>
            </div>
          </div>
        `;
      }).join('');

      // 渲染職務分佈
      const roles = [
        { label: '非主管職同仁', count: data.role['非主管職'], pct: nonSupPct, color: '#2e7d32' },
        { label: '主管職人員', count: data.role['主管職'], pct: supPct, color: '#0284c7' }
      ];
      document.getElementById('role-bars-container').innerHTML = roles.map(r => `
        <div>
          <div class="flex justify-between text-xs mb-1">
            <span class="text-gray-600">${r.label}</span>
            <span class="font-bold">${r.count} 人 (${r.pct}%)</span>
          </div>
          <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
            <div class="h-full rounded-full" style="width: ${r.pct}%; background-color: ${r.color}"></div>
          </div>
        </div>
      `).join('');

      // 渲染性別分佈
      const genders = [
        { label: '女性', count: data.gender['女性'], pct: fPct, color: '#e11d48' },
        { label: '男性', count: data.gender['男性'], pct: mPct, color: '#3b82f6' },
        { label: '其他/不透露', count: data.gender['其他/不透露'], pct: Math.max(0, 100 - fPct - mPct), color: '#9ca3af' }
      ];
      document.getElementById('gender-bars-container').innerHTML = genders.map(g => `
        <div>
          <div class="flex justify-between text-xs mb-1">
            <span class="text-gray-600">${g.label}</span>
            <span class="font-bold">${g.count} 人 (${g.pct}%)</span>
          </div>
          <div class="w-full h-2 bg-gray-200 rounded-full overflow-hidden">
            <div class="h-full rounded-full" style="width: ${g.pct}%; background-color: ${g.color}"></div>
          </div>
        </div>
      `).join('');
    }

    function selectManageCategory(cat) {
      currentManageCategory = cat;
      const styles = { internal: 'bg-[#2e7d32] text-white', external: 'bg-[#d97706] text-white', news: 'bg-[#0284c7] text-white' };
      ['internal', 'external', 'news'].forEach(c => {
        const btn = document.getElementById(`cat-btn-${c}`);
        btn.className = c === cat
          ? `cat-btn px-3.5 py-2 rounded-xl text-xs font-bold transition ${styles[c]}`
          : 'cat-btn px-3.5 py-2 rounded-xl text-xs font-bold bg-[#f2efe9] text-[#5c5954] hover:bg-[#e6e1d6] transition';
      });
      renderManageList();
    }

    function renderManageList() {
      const list = eapDatabase[currentManageCategory];
      const container = document.getElementById('manage-items-list');
      if (list.length === 0) {
        container.innerHTML = `<div class="col-span-full text-center py-10 text-sm text-gray-400 bg-[#faf8f5] rounded-2xl border border-dashed border-gray-300">此分類目前沒有資料。</div>`;
        return;
      }
      container.innerHTML = list.map(item => `
        <div class="bg-[#fcfaf5] border border-[#e5e0d8] rounded-2xl p-4 flex flex-col justify-between hover:shadow-sm transition">
          <div>
            <div class="flex items-start justify-between gap-2 mb-2">
              <span class="inline-block px-2.5 py-0.5 rounded-md text-[11px] font-semibold bg-white border border-[#e5e0d8] text-[#5c5954]">
                ${escapeHtml(item.tag)}
              </span>
              <div class="flex items-center gap-1.5 shrink-0">
                <button onclick="openItemModal('${item.id}')" class="p-1.5 text-blue-600 hover:bg-blue-50 rounded-lg transition"><i class="fa-solid fa-pen text-xs"></i></button>
                <button onclick="deleteItem('${item.id}')" class="p-1.5 text-red-500 hover:bg-red-50 rounded-lg transition"><i class="fa-solid fa-trash-can text-xs"></i></button>
              </div>
            </div>
            <h4 class="font-bold text-base text-[#2d312e] mb-1.5">${escapeHtml(item.title)}</h4>
            <p class="text-xs text-[#5c5954] leading-relaxed mb-3">${escapeHtml(item.desc)}</p>
          </div>
          <div class="text-xs text-[#4a4843] bg-white px-3 py-2 rounded-xl border border-[#ebe6dc] flex items-center gap-1.5">
            <i class="fa-solid fa-phone-volume text-[#06C755]"></i>
            <span class="truncate">${escapeHtml(item.contact || '無額外聯絡資訊')}</span>
          </div>
        </div>
      `).join('');
    }

    function openItemModal(itemId = null) {
      const modal = document.getElementById('item-modal');
      document.getElementById('edit-item-id').value = itemId || '';
      if (itemId) {
        document.getElementById('modal-title').textContent = '編輯服務資訊';
        const item = eapDatabase[currentManageCategory].find(i => i.id === itemId);
        if (item) {
          document.getElementById('item-title').value = item.title;
          document.getElementById('item-tag').value = item.tag;
          document.getElementById('item-desc').value = item.desc;
          document.getElementById('item-contact').value = item.contact || '';
        }
      } else {
        document.getElementById('modal-title').textContent = '新增服務資訊';
        document.getElementById('item-form').reset();
      }
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeItemModal() {
      document.getElementById('item-modal').classList.add('hidden');
      document.getElementById('item-modal').classList.remove('flex');
    }

    function saveItem(e) {
      e.preventDefault();
      const id = document.getElementById('edit-item-id').value;
      const title = document.getElementById('item-title').value.trim();
      const tag = document.getElementById('item-tag').value.trim();
      const desc = document.getElementById('item-desc').value.trim();
      const contact = document.getElementById('item-contact').value.trim();

      if (id) {
        const idx = eapDatabase[currentManageCategory].findIndex(i => i.id === id);
        if (idx !== -1) eapDatabase[currentManageCategory][idx] = { id, title, tag, desc, contact };
        showToast('已更新資訊！');
      } else {
        eapDatabase[currentManageCategory].unshift({ id: `${currentManageCategory}-${Date.now()}`, title, tag, desc, contact });
        showToast('已新增資訊！');
      }
      closeItemModal();
      renderManageList();
    }

    function deleteItem(id) {
      eapDatabase[currentManageCategory] = eapDatabase[currentManageCategory].filter(i => i.id !== id);
      renderManageList();
      showToast('已刪除該筆資訊');
    }

    function escapeHtml(str) {
      if (!str) return '';
      return str.replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;').replace(/'/g, '&#039;');
    }
  </script>
</body>
</html>
