<!DOCTYPE html>
<html lang="ko" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>어원·그림 일본어 단어장</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Firebase 10 Compat CDN (단일 HTML 실시간 동기화용) -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>

  <!-- Google Fonts: Inter, Noto Sans KR, Noto Sans JP -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Sans+JP:wght@400;500;700&family=Noto+Sans+KR:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'Noto Sans KR', 'sans-serif'],
            jp: ['Noto Sans JP', 'sans-serif'],
          },
          colors: {
            slate: {
              850: '#151e2e',
              925: '#0c1220',
              950: '#070b14',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* 기본 스크롤바 스타일링 (다크 모드 최적화) */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0c1220;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }

    /* 루비(후리가나) 스타일링 및 숨기기 토글 */
    ruby {
      ruby-align: center;
    }
    rt {
      font-size: 0.52em;
      font-weight: 500;
      color: #fbbf24; /* warm amber */
      transition: opacity 0.2s ease, transform 0.2s ease;
      user-select: none;
    }
    .example-jp rt {
      font-size: 0.62em;
      color: #a5b4fc; /* soft indigo */
    }
    .hide-furigana rt {
      opacity: 0;
      pointer-events: none;
    }

    /* 카드 전환 애니메이션 */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .animate-card {
      animation: fadeSlideUp 0.26s cubic-bezier(0.16, 1, 0.3, 1);
    }

    /* 음성 재생 시 펄스 효과 */
    @keyframes soundWave {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.15); }
    }
    .speaking-pulse {
      animation: soundWave 0.7s infinite ease-in-out;
      color: #fbbf24 !important;
      border-color: rgba(251, 191, 36, 0.5) !important;
    }

    /* SVG 일러스트 컨테이너 내부 SVG 반응형 맞춤 */
    .svg-stage svg {
      width: 100%;
      height: 100%;
      max-height: 185px;
      display: block;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 font-sans min-h-screen flex flex-col selection:bg-indigo-500/30 selection:text-indigo-200 overflow-x-hidden">

  <!-- 상단 글로벌 헤더 -->
  <header class="sticky top-0 z-30 bg-slate-950/85 backdrop-blur-md border-b border-slate-800/80">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 py-3 flex items-center justify-between gap-2">
      <!-- 왼쪽: 모바일 메뉴 버튼 + 타이틀 -->
      <div class="flex items-center gap-2.5 min-w-0">
        <button id="openDrawerBtn" type="button" aria-label="단어 목록 열기"
          class="lg:hidden p-2 rounded-xl bg-slate-900 border border-slate-800 text-slate-300 hover:text-white hover:border-slate-700 transition active:scale-95">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h10" />
          </svg>
        </button>

        <div class="flex items-center gap-2.5 min-w-0">
          <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-amber-500 p-[1px] shrink-0 shadow-lg shadow-indigo-500/15">
            <div class="w-full h-full bg-slate-950 rounded-[11px] flex items-center justify-center font-jp font-bold text-amber-400 text-base">
              語
            </div>
          </div>
          <div class="truncate">
            <div class="flex items-center gap-2">
              <h1 class="text-sm sm:text-base font-bold tracking-tight text-slate-100 truncate">어원·그림 일본어 단어장</h1>
              <!-- 동기화 상태 배지 (로컬 저장 / 클라우드 동기화) -->
              <span id="syncStatusBadge"
                class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-slate-800/90 border border-slate-700 text-slate-400 shrink-0"
                title="현재 데이터 저장 방식">
                <span id="syncStatusDot" class="w-1.5 h-1.5 rounded-full bg-slate-400"></span>
                <span id="syncStatusText">로컬 저장</span>
              </span>
            </div>
            <p class="text-[11px] text-slate-400 hidden sm:block">이미지와 이야기로 오래 남는 일본어 암기</p>
          </div>
        </div>
      </div>

      <!-- 오른쪽: 컨트롤 토글 및 AI 생성 버튼 -->
      <div class="flex items-center gap-1.5 sm:gap-2 shrink-0">
        <!-- Gemini API 키 설정 버튼 -->
        <button id="openApiKeyModalBtn" type="button"
          class="flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-medium border transition active:scale-95 bg-slate-900 border-slate-800 text-slate-300 hover:border-slate-700"
          title="Gemini API 키 설정 (내 기기 브라우저에만 안전하게 저장)">
          <span id="apiKeyStatusDot" class="w-2 h-2 rounded-full bg-slate-500 shrink-0"></span>
          <span class="hidden sm:inline">⚙️ API 키</span>
          <span class="sm:hidden">⚙️</span>
        </button>

        <!-- 후리가나 토글 -->
        <button id="toggleFuriganaBtn" type="button"
          class="flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-medium border transition active:scale-95 bg-slate-900 border-slate-800 text-slate-300 hover:border-slate-700"
          title="후리가나(읽기) 표시/숨기기">
          <span class="font-jp text-amber-400 font-bold">あ</span>
          <span id="furiganaBtnLabel" class="hidden sm:inline">후리가나 숨기기</span>
        </button>

        <!-- 테스트 모드 토글 -->
        <button id="toggleTestModeBtn" type="button"
          class="flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-medium border transition active:scale-95 bg-slate-900 border-slate-800 text-slate-300 hover:border-slate-700"
          title="뜻·어원·그림 가리기 테스트 모드">
          <svg class="w-4 h-4 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
          </svg>
          <span class="hidden sm:inline">테스트 모드</span>
        </button>

        <!-- AI 단어 추가 버튼 -->
        <button id="openAiModalBtn" type="button"
          class="flex items-center gap-1.5 px-3 sm:px-3.5 py-2 rounded-xl text-xs font-semibold bg-gradient-to-r from-indigo-600 to-indigo-500 hover:from-indigo-500 hover:to-indigo-400 text-white shadow-lg shadow-indigo-600/25 transition active:scale-95">
          <svg class="w-4 h-4 text-amber-300" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
          </svg>
          <span>AI 단어 추가</span>
        </button>
      </div>
    </div>

    <!-- 상단 암기 진도율 바 -->
    <div class="max-w-7xl mx-auto px-3 sm:px-6 pb-2.5">
      <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
        <div class="flex items-center gap-3">
          <span>전체 <strong id="statTotal" class="text-slate-200">0</strong></span>
          <span class="text-emerald-400">외웠음 <strong id="statKnown">0</strong></span>
          <span class="text-amber-400">헷갈림 <strong id="statConfused">0</strong></span>
        </div>
        <span id="progressPercentText" class="font-semibold text-indigo-300">0% 완료</span>
      </div>
      <div class="w-full h-1.5 bg-slate-900 rounded-full overflow-hidden border border-slate-800/80">
        <div id="progressBarFill" class="h-full bg-gradient-to-r from-indigo-500 via-indigo-400 to-amber-400 rounded-full transition-all duration-500" style="width: 0%"></div>
      </div>
    </div>
  </header>

  <!-- 메인 레이아웃 컨테이너 (PC: 사이드바 + 카드 뷰 / 모바일: 카드 뷰 + 드로어) -->
  <div class="flex-1 max-w-7xl w-full mx-auto px-3 sm:px-6 py-4 sm:py-6 flex gap-6">

    <!-- 좌측 단어 목록 사이드바 (데스크탑 / 넓은 폴더블 화면) -->
    <aside class="hidden lg:flex flex-col w-80 shrink-0 bg-slate-900/70 border border-slate-800/80 rounded-2xl overflow-hidden h-[calc(100vh-148px)] sticky top-[124px]">
      <!-- 필터 탭 -->
      <div class="p-3 border-b border-slate-800/80 bg-slate-900/90">
        <div class="grid grid-cols-4 gap-1 p-1 bg-slate-950 rounded-xl border border-slate-800/70" id="desktopFilterGroup">
          <button data-filter="all" class="filter-btn py-1.5 rounded-lg text-xs font-medium transition">전체</button>
          <button data-filter="unlearned" class="filter-btn py-1.5 rounded-lg text-xs font-medium transition">미학습</button>
          <button data-filter="confused" class="filter-btn py-1.5 rounded-lg text-xs font-medium transition">헷갈림</button>
          <button data-filter="known" class="filter-btn py-1.5 rounded-lg text-xs font-medium transition">외웠음</button>
        </div>
      </div>

      <!-- 단어 리스트 스크롤 영역 -->
      <div id="desktopWordList" class="flex-1 overflow-y-auto p-2.5 space-y-1.5">
        <!-- JS로 렌더링 -->
      </div>

      <!-- 사이드바 하단 안내 -->
      <div class="p-3 border-t border-slate-800/80 bg-slate-950/60 space-y-2.5">
        <div class="grid grid-cols-2 gap-1.5">
          <button type="button" class="export-deck-btn flex items-center justify-center gap-1.5 py-2 px-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-[11px] font-medium text-slate-300 transition active:scale-95">
            <svg class="w-3.5 h-3.5 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            <span>JSON 백업</span>
          </button>
          <button type="button" class="import-deck-btn flex items-center justify-center gap-1.5 py-2 px-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-[11px] font-medium text-slate-300 transition active:scale-95">
            <svg class="w-3.5 h-3.5 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
            </svg>
            <span>불러오기</span>
          </button>
        </div>
        <div class="text-[11px] text-slate-500 flex items-center justify-between px-0.5">
          <span>키보드 ← / → 이동</span>
          <span>Space 정답 확인</span>
        </div>
      </div>
    </aside>

    <!-- 우측 메인 단어 카드 학습 영역 -->
    <main class="flex-1 min-w-0 flex flex-col">
      <!-- 모바일용 필터 바 -->
      <div class="lg:hidden mb-3 flex items-center justify-between gap-2">
        <div class="grid grid-cols-4 gap-1 p-1 bg-slate-900 rounded-xl border border-slate-800 flex-1 max-w-sm" id="mobileFilterGroup">
          <button data-filter="all" class="filter-btn py-1.5 rounded-lg text-[11px] font-medium transition">전체</button>
          <button data-filter="unlearned" class="filter-btn py-1.5 rounded-lg text-[11px] font-medium transition">미학습</button>
          <button data-filter="confused" class="filter-btn py-1.5 rounded-lg text-[11px] font-medium transition">헷갈림</button>
          <button data-filter="known" class="filter-btn py-1.5 rounded-lg text-[11px] font-medium transition">외웠음</button>
        </div>
        <span id="mobileCardCounter" class="text-xs font-medium text-slate-400 tabular-nums px-1.5 shrink-0">0 / 0</span>
      </div>

      <!-- 필터 결과 없음 빈 상태 -->
      <div id="emptyState" class="hidden flex-1 flex flex-col items-center justify-center text-center py-16 px-6 bg-slate-900/50 border border-slate-800/80 rounded-3xl">
        <div class="w-16 h-16 rounded-2xl bg-slate-800/80 flex items-center justify-center mb-4 text-slate-400">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" stroke-width="1.6" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
        </div>
        <h2 class="text-base font-semibold text-slate-200 mb-1">표시할 단어가 없습니다</h2>
        <p id="emptyStateDesc" class="text-sm text-slate-400 mb-5">선택한 필터 조건에 해당하는 단어가 아직 없어요.</p>
        <div class="flex flex-wrap justify-center gap-2">
          <button id="resetFilterBtn" type="button" class="px-4 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs font-medium transition">
            전체 단어 보기
          </button>
          <button id="emptyAddAiBtn" type="button" class="px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs font-semibold transition">
            + AI 새 단어 만들기
          </button>
        </div>
      </div>

      <!-- 단어 카드 본문 -->
      <article id="wordCard" class="bg-slate-900/80 border border-slate-800/90 rounded-3xl shadow-2xl shadow-black/40 overflow-hidden flex flex-col">

        <!-- 카드 상단 헤더: 인덱스, 품사 뱃지, 삭제 버튼 -->
        <div class="px-5 sm:px-7 pt-5 pb-3 flex items-center justify-between gap-2 border-b border-slate-800/60 bg-slate-900/60">
          <div class="flex items-center gap-2 flex-wrap">
            <span id="cardIndexBadge" class="text-xs font-semibold text-slate-400 tabular-nums bg-slate-950/80 border border-slate-800 px-2.5 py-1 rounded-lg">1 / 6</span>
            <span id="cardPosBadge" class="text-xs font-medium text-indigo-300 bg-indigo-500/15 border border-indigo-500/30 px-2.5 py-1 rounded-lg">동사</span>
            <span id="cardAiBadge" class="hidden text-[11px] font-medium text-amber-300 bg-amber-500/15 border border-amber-500/30 px-2 py-0.5 rounded-lg">AI 생성</span>
          </div>

          <div class="flex items-center gap-1.5">
            <!-- 현재 암기 상태 표시 -->
            <span id="cardStatusPill" class="hidden text-[11px] font-semibold px-2.5 py-1 rounded-lg"></span>
            <!-- 카드 삭제 버튼 -->
            <button id="deleteCardBtn" type="button" title="이 단어 카드 삭제"
              class="p-2 rounded-xl text-slate-500 hover:text-rose-400 hover:bg-rose-500/10 transition active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
              </svg>
            </button>
          </div>
        </div>

        <!-- 단어 표기 및 발음 섹션 -->
        <div class="px-5 sm:px-7 pt-6 pb-5 text-center relative">
          <div class="inline-flex items-center justify-center gap-3 flex-wrap">
            <h2 id="cardWordDisplay" class="font-jp text-4xl sm:text-5xl font-bold tracking-wide text-white leading-snug">
              <!-- <ruby> 포함 단어 -->
            </h2>
            <button id="speakWordBtn" type="button" aria-label="단어 발음 듣기"
              class="p-3 rounded-2xl bg-slate-800/90 hover:bg-slate-800 border border-slate-700/80 text-indigo-300 hover:text-amber-400 transition active:scale-95 shadow-md"
              title="일본어 발음 듣기">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
              </svg>
            </button>
          </div>
          <p id="cardReadingSub" class="mt-1.5 text-sm font-jp text-slate-400"></p>
        </div>

        <!-- 테스트 모드 가림막 (테스트 모드 ON & 미공개 상태일 때 표시) -->
        <div id="testModeCurtain" class="hidden mx-5 sm:mx-7 mb-6">
          <button id="revealAnswerBtn" type="button"
            class="w-full py-12 px-6 rounded-2xl bg-gradient-to-b from-slate-850 to-slate-950 border-2 border-dashed border-indigo-500/40 hover:border-amber-400/60 flex flex-col items-center justify-center gap-3 group transition cursor-pointer active:scale-[0.99]">
            <div class="w-12 h-12 rounded-2xl bg-indigo-500/15 border border-indigo-500/30 flex items-center justify-center text-indigo-300 group-hover:text-amber-400 group-hover:scale-105 transition">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
            </div>
            <div class="text-center">
              <p class="text-sm sm:text-base font-semibold text-slate-200 group-hover:text-amber-300 transition">뜻과 어원, 그림을 머릿속으로 떠올려보세요</p>
              <p class="text-xs text-slate-400 mt-1">여기를 클릭하거나 <kbd class="px-1.5 py-0.5 rounded bg-slate-800 border border-slate-700 text-slate-300 font-mono text-[10px]">Space</kbd>를 눌러 정답 확인</p>
            </div>
          </button>
        </div>

        <!-- 정답 상세 영역 (뜻 + SVG 일러스트 + 어원 스토리 + 실전 예문) -->
        <div id="cardAnswerContent" class="px-5 sm:px-7 pb-6 space-y-5">
          <!-- 한국어 뜻 -->
          <div class="text-center pb-2">
            <p id="cardMeaning" class="text-xl sm:text-2xl font-bold text-amber-400 tracking-tight"></p>
          </div>

          <!-- 일러스트 + 어원 2단 그리드 (모바일은 1단, 태블릿/폴더블/PC는 2단) -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
            <!-- SVG 일러스트 박스 -->
            <div class="bg-slate-950/80 border border-slate-800/90 rounded-2xl p-4 flex flex-col justify-between">
              <div class="flex items-center justify-between mb-2">
                <span class="text-[11px] font-semibold uppercase tracking-wider text-indigo-400 flex items-center gap-1.5">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z" />
                  </svg>
                  이미지 연상 그림
                </span>
              </div>
              <div id="cardSvgStage" class="svg-stage w-full aspect-[240/150] rounded-xl bg-slate-900/60 border border-slate-800/60 flex items-center justify-center overflow-hidden p-2">
                <!-- SVG 일러스트 삽입 -->
              </div>
            </div>

            <!-- 어원 / 기원 스토리 박스 -->
            <div class="bg-gradient-to-br from-indigo-950/40 via-slate-950/80 to-amber-950/20 border border-indigo-500/20 rounded-2xl p-4 sm:p-5 flex flex-col justify-center">
              <div class="flex items-center gap-1.5 text-xs font-semibold text-amber-400 mb-2">
                <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
                </svg>
                <span id="cardEtymologyTitle">단어의 기원 · 어원 스토리</span>
              </div>
              <p id="cardEtymologyText" class="text-sm leading-relaxed text-slate-300 break-keep"></p>
            </div>
          </div>

          <!-- 실전 예문 2개 영역 -->
          <div class="space-y-2.5">
            <h3 class="text-xs font-semibold text-slate-400 uppercase tracking-wider flex items-center gap-1.5 px-1">
              <svg class="w-3.5 h-3.5 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 10h.01M12 10h.01M16 10h.01M9 16H5a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v8a2 2 0 01-2 2h-5l-5 5v-5z" />
              </svg>
              실전 예문
            </h3>
            <div id="cardExamplesList" class="grid grid-cols-1 gap-2.5">
              <!-- JS로 예문 2개 렌더링 -->
            </div>
          </div>
        </div>

        <!-- 카드 하단 액션 바: 암기 체크 + 이전/다음 네비게이션 -->
        <div class="px-4 sm:px-7 py-4 bg-slate-950/75 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-3">
          <!-- 암기 체크 버튼 그룹 -->
          <div class="flex items-center gap-2 w-full sm:w-auto">
            <button id="markConfusedBtn" type="button"
              class="flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8.228 9c.549-1.165 2.03-2 3.772-2 2.21 0 4 1.343 4 3 0 1.4-1.278 2.575-3.006 2.907-.542.104-.994.54-.994 1.093m0 3h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
              <span>헷갈림</span>
            </button>
            <button id="markKnownBtn" type="button"
              class="flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
              </svg>
              <span>외웠음</span>
            </button>
          </div>

          <!-- 이전 / 다음 카드 버튼 -->
          <div class="flex items-center gap-2 w-full sm:w-auto">
            <button id="prevCardBtn" type="button"
              class="flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold bg-slate-900 hover:bg-slate-800 border border-slate-700/80 text-slate-200 transition active:scale-95">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
              </svg>
              <span>이전</span>
            </button>
            <button id="nextCardBtn" type="button"
              class="flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-5 py-2.5 rounded-xl text-xs font-semibold bg-indigo-600 hover:bg-indigo-500 text-white shadow-md shadow-indigo-600/20 transition active:scale-95">
              <span>다음</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
              </svg>
            </button>
          </div>
        </div>
      </article>
    </main>
  </div>

  <!-- 모바일 전체 단어 목록 드로어 (모달) -->
  <div id="mobileDrawerBackdrop" class="fixed inset-0 z-40 bg-black/70 backdrop-blur-sm hidden opacity-0 transition-opacity duration-200 lg:hidden">
    <div id="mobileDrawerPanel" class="w-80 max-w-[85vw] h-full bg-slate-950 border-r border-slate-800 flex flex-col transform -translate-x-full transition-transform duration-200">
      <div class="p-4 border-b border-slate-800 flex items-center justify-between">
        <div>
          <h2 class="text-sm font-bold text-slate-100">전체 단어 목록</h2>
          <p class="text-[11px] text-slate-400">터치해서 바로 이동하세요</p>
        </div>
        <button id="closeDrawerBtn" type="button" class="p-2 rounded-xl text-slate-400 hover:text-white hover:bg-slate-900">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
      <div id="mobileWordList" class="flex-1 overflow-y-auto p-3 space-y-1.5">
        <!-- JS로 렌더링 -->
      </div>
      <!-- 모바일 드로어 하단 백업/복원 -->
      <div class="p-3 border-t border-slate-800 bg-slate-900/60 grid grid-cols-2 gap-2">
        <button type="button" class="export-deck-btn flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-xs font-medium text-slate-300 transition active:scale-95">
          <svg class="w-3.5 h-3.5 text-indigo-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
          </svg>
          <span>JSON 백업</span>
        </button>
        <button type="button" class="import-deck-btn flex items-center justify-center gap-1.5 py-2.5 px-3 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-xs font-medium text-slate-300 transition active:scale-95">
          <svg class="w-3.5 h-3.5 text-amber-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />
          </svg>
          <span>불러오기</span>
        </button>
      </div>
    </div>
  </div>

  <!-- 숨겨진 JSON 가져오기 파일 입력 -->
  <input id="importFileInput" type="file" accept="application/json,.json" class="hidden" />

  <!-- AI 새 단어 일괄 생성 모달 (직접 입력 + 테마별 10개 자동 추천 + 실시간 큐 진행률) -->
  <div id="aiModalBackdrop" class="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm hidden items-center justify-center p-3 sm:p-4">
    <div class="w-full max-w-xl bg-slate-900 border border-slate-700/80 rounded-3xl shadow-2xl overflow-hidden animate-card flex flex-col max-h-[90vh]">
      <!-- 모달 헤더 -->
      <div class="p-4 sm:p-5 border-b border-slate-800 flex items-center justify-between shrink-0">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-indigo-500/20 border border-indigo-500/30 flex items-center justify-center text-amber-400 shrink-0">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M5 3v4M3 5h4M6 17v4m-2-2h4m5-16l2.286 6.857L21 12l-5.714 2.143L13 21l-2.286-6.857L5 12l5.714-2.143L13 3z" />
            </svg>
          </div>
          <div>
            <h2 class="text-base font-bold text-slate-100">AI 단어 일괄 생성기</h2>
            <p class="text-xs text-slate-400">10개 이상도 한 번에! 하나씩 안전하게 어원·그림 카드를 만듭니다</p>
          </div>
        </div>
        <button id="closeAiModalBtn" type="button" class="p-2 rounded-xl text-slate-400 hover:text-white hover:bg-slate-800 transition" title="닫기 / 최소화">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- [뷰 1] 입력 뷰 (탭 A: 직접 입력 / 탭 B: 테마별 10개 자동 추천) -->
      <div id="aiInputView" class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-4">
        <!-- 탭 전환 버튼 -->
        <div class="grid grid-cols-2 gap-1.5 p-1 bg-slate-950 rounded-2xl border border-slate-800">
          <button id="tabBatchManualBtn" type="button" class="py-2 px-3 rounded-xl text-xs font-semibold transition bg-indigo-600 text-white shadow-sm">
            직접 입력 (여러 개)
          </button>
          <button id="tabBatchThemeBtn" type="button" class="py-2 px-3 rounded-xl text-xs font-medium transition text-slate-400 hover:text-slate-200">
            테마별 10개 자동 추천
          </button>
        </div>

        <!-- 탭 A: 직접 입력 (여러 개) -->
        <form id="aiBatchManualForm" class="space-y-3.5">
          <div>
            <div class="flex items-center justify-between mb-1.5">
              <label for="aiBatchTextarea" class="text-xs font-semibold text-slate-300">일본어 단어 목록 (줄바꿈 또는 쉼표로 구분)</label>
              <button id="fillSample10Btn" type="button" class="text-[11px] font-medium text-indigo-400 hover:text-indigo-300 transition">
                예시 10개 채우기
              </button>
            </div>
            <textarea id="aiBatchTextarea" rows="6"
              placeholder="한 줄에 하나씩 또는 쉼표(,)로 구분해 10~20개씩 편하게 붙여넣으세요.&#10;예:&#10;頼る&#10;眩しい&#10;憧れる&#10;穏やか, 悔しい, 馴染む"
              class="w-full px-4 py-3 rounded-2xl bg-slate-950 border border-slate-700/80 text-slate-100 placeholder-slate-500 font-jp text-sm leading-relaxed focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/20 transition resize-none"></textarea>

            <!-- 실시간 단어 감지 및 중복 안내 -->
            <div class="mt-2 flex flex-wrap items-center justify-between gap-2 text-xs">
              <div class="flex items-center gap-2">
                <span class="px-2.5 py-1 rounded-lg bg-slate-800/90 border border-slate-700/70 text-slate-300">
                  생성 예정 <strong id="detectedNewCount" class="text-amber-400">0</strong>개
                </span>
                <span id="detectedDupBadge" class="hidden px-2.5 py-1 rounded-lg bg-slate-800/60 border border-slate-700/50 text-slate-400">
                  이미 있는 단어 <strong id="detectedDupCount" class="text-slate-300">0</strong>개 자동 제외
                </span>
              </div>
              <span class="text-[11px] text-slate-500">개당 약 4~6초 소요</span>
            </div>
            <p id="detectedDupListText" class="hidden mt-1.5 text-[11px] text-slate-500 font-jp truncate"></p>
          </div>

          <div id="aiManualErrorBox" class="hidden p-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-xs text-rose-300"></div>

          <div class="flex items-center justify-end gap-2 pt-1">
            <button type="button" class="ai-modal-cancel-btn px-4 py-2.5 rounded-xl text-xs font-medium bg-slate-800 hover:bg-slate-700 text-slate-300 transition">
              취소
            </button>
            <button id="startManualBatchBtn" type="submit" disabled
              class="px-5 py-2.5 rounded-xl text-xs font-semibold bg-gradient-to-r from-indigo-600 to-indigo-500 hover:from-indigo-500 hover:to-indigo-400 text-white shadow-lg shadow-indigo-600/25 transition disabled:opacity-40 disabled:cursor-not-allowed">
              일괄 생성 시작
            </button>
          </div>
        </form>

        <!-- 탭 B: 테마별 10개 자동 추천 -->
        <form id="aiBatchThemeForm" class="hidden space-y-4">
          <div>
            <p class="text-xs font-semibold text-slate-300 mb-2">추천 테마 선택</p>
            <div class="grid grid-cols-2 gap-2" id="themePresetGrid">
              <button type="button" data-theme="JLPT N2 필수 어휘" class="theme-preset-btn text-left p-3 rounded-2xl border transition bg-indigo-600/20 border-indigo-500/60 text-white">
                <p class="text-xs font-bold">JLPT N2 필수</p>
                <p class="text-[11px] text-slate-400 mt-0.5">시험·실전 핵심 단어 10개</p>
              </button>
              <button type="button" data-theme="J-POP 가사 단골 감성 어휘" class="theme-preset-btn text-left p-3 rounded-2xl border transition bg-slate-950/70 border-slate-800 text-slate-300 hover:border-slate-700">
                <p class="text-xs font-bold">J-POP 가사 단골</p>
                <p class="text-[11px] text-slate-400 mt-0.5">노래에 자주 나오는 표현</p>
              </button>
              <button type="button" data-theme="일상 회화 감성·심리 표현" class="theme-preset-btn text-left p-3 rounded-2xl border transition bg-slate-950/70 border-slate-800 text-slate-300 hover:border-slate-700">
                <p class="text-xs font-bold">일상 회화 감성 표현</p>
                <p class="text-[11px] text-slate-400 mt-0.5">뉘앙스가 살아있는 단어</p>
              </button>
              <button type="button" data-theme="어원이 재미있는 일본어 핵심 동사" class="theme-preset-btn text-left p-3 rounded-2xl border transition bg-slate-950/70 border-slate-800 text-slate-300 hover:border-slate-700">
                <p class="text-xs font-bold">동사 집중 공략</p>
                <p class="text-[11px] text-slate-400 mt-0.5">어원으로 외우는 필수 동사</p>
              </button>
            </div>
          </div>

          <div>
            <label for="aiCustomThemeInput" class="block text-xs font-semibold text-slate-300 mb-1.5">또는 원하는 주제 직접 입력 (선택)</label>
            <input id="aiCustomThemeInput" type="text" autocomplete="off"
              placeholder="예: 애니메이션 일상 대사, 여행/식당 필수 단어, JLPT N3 형용사..."
              class="w-full px-4 py-2.5 rounded-xl bg-slate-950 border border-slate-700/80 text-slate-100 placeholder-slate-500 text-xs focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/20 transition" />
            <p class="mt-1.5 text-[11px] text-slate-500">이미 단어장에 있는 단어는 자동으로 제외하고 새로운 10개를 추천받아 바로 생성합니다.</p>
          </div>

          <div id="aiThemeErrorBox" class="hidden p-3 rounded-xl bg-rose-500/10 border border-rose-500/30 text-xs text-rose-300"></div>

          <div id="aiThemeLoadingBox" class="hidden p-3.5 rounded-xl bg-indigo-500/10 border border-indigo-500/25 flex items-center gap-3">
            <svg class="w-4 h-4 text-amber-400 animate-spin shrink-0" fill="none" viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
            </svg>
            <span class="text-xs font-medium text-indigo-200">Gemini가 테마에 맞는 새 단어 10개를 고르는 중...</span>
          </div>

          <div class="flex items-center justify-end gap-2 pt-1">
            <button type="button" class="ai-modal-cancel-btn px-4 py-2.5 rounded-xl text-xs font-medium bg-slate-800 hover:bg-slate-700 text-slate-300 transition">
              취소
            </button>
            <button id="startThemeBatchBtn" type="submit"
              class="px-5 py-2.5 rounded-xl text-xs font-semibold bg-gradient-to-r from-indigo-600 to-amber-500 hover:from-indigo-500 hover:to-amber-400 text-white shadow-lg shadow-indigo-600/25 transition disabled:opacity-40 disabled:cursor-not-allowed">
              10개 추천받고 바로 생성
            </button>
          </div>
        </form>
      </div>

      <!-- [뷰 2] 실시간 큐 진행률 뷰 -->
      <div id="aiQueueView" class="hidden flex-1 flex flex-col min-h-0">
        <!-- 상단 전체 진행률 요약 -->
        <div class="p-4 sm:p-5 bg-slate-950/60 border-b border-slate-800/80 space-y-2.5 shrink-0">
          <div class="flex items-center justify-between gap-2">
            <div class="flex items-center gap-2">
              <span id="queueStatusSpinner" class="inline-flex">
                <svg class="w-4 h-4 text-amber-400 animate-spin" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
                </svg>
              </span>
              <span id="queueSummaryTitle" class="text-sm font-bold text-slate-100">0 / 0 완료</span>
            </div>
            <span id="queueTimeText" class="text-[11px] text-slate-400 tabular-nums">경과 0초</span>
          </div>

          <div class="w-full h-2 bg-slate-900 rounded-full overflow-hidden border border-slate-800">
            <div id="queueProgressBar" class="h-full bg-gradient-to-r from-indigo-500 via-indigo-400 to-amber-400 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>

          <p class="text-[11px] text-slate-400">
            완성된 단어는 즉시 저장됩니다. 아래 <strong class="text-slate-200">백그라운드로 최소화</strong>를 누르면 남은 단어가 만들어지는 동안 먼저 공부할 수 있어요!
          </p>
        </div>

        <!-- 단어별 실시간 상태 리스트 -->
        <div id="queueItemList" class="flex-1 overflow-y-auto p-3.5 sm:p-4 space-y-2">
          <!-- JS로 렌더링 -->
        </div>

        <!-- 하단 컨트롤 바 -->
        <div class="p-4 border-t border-slate-800 bg-slate-950/80 flex flex-wrap items-center justify-between gap-2 shrink-0">
          <div class="flex items-center gap-2">
            <button id="stopQueueBtn" type="button"
              class="px-3.5 py-2 rounded-xl text-xs font-semibold bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/40 text-rose-300 transition active:scale-95">
              중단
            </button>
            <button id="retryFailedQueueBtn" type="button"
              class="hidden px-3.5 py-2 rounded-xl text-xs font-semibold bg-amber-500/15 hover:bg-amber-500/25 border border-amber-500/40 text-amber-300 transition active:scale-95">
              실패 항목 재시도
            </button>
            <button id="newBatchFromQueueBtn" type="button"
              class="hidden px-3.5 py-2 rounded-xl text-xs font-medium bg-slate-800 hover:bg-slate-700 text-slate-200 transition active:scale-95">
              새 단어 더 추가
            </button>
          </div>

          <button id="minimizeQueueBtn" type="button"
            class="px-4 py-2 rounded-xl text-xs font-semibold bg-indigo-600 hover:bg-indigo-500 text-white shadow-md shadow-indigo-600/20 transition active:scale-95">
            백그라운드로 최소화
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 우측 하단 백그라운드 큐 진행 플로팅 알약 (Pill) -->
  <button id="floatingQueuePill" type="button"
    class="hidden fixed bottom-5 right-4 sm:right-6 z-40 flex items-center gap-2.5 pl-3.5 pr-4 py-2.5 rounded-full bg-slate-900/95 hover:bg-slate-800 border border-indigo-500/50 shadow-2xl shadow-indigo-950/60 backdrop-blur-md transition active:scale-95">
    <span id="floatingPillSpinner" class="inline-flex">
      <svg class="w-4 h-4 text-amber-400 animate-spin" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 1.135 5.824 3 7.938l3-2.647z"></path>
      </svg>
    </span>
    <div class="text-left">
      <p id="floatingPillText" class="text-xs font-bold text-slate-100 leading-tight">AI 생성 중 0/0</p>
      <p id="floatingPillSub" class="text-[10px] text-indigo-300 leading-tight mt-0.5">클릭해서 진행 상황 보기</p>
    </div>
  </button>

  <!-- 커스텀 삭제 확인 모달 (confirm() 대체) -->
  <div id="deleteModalBackdrop" class="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="w-full max-w-sm bg-slate-900 border border-slate-700/80 rounded-3xl shadow-2xl p-6 animate-card">
      <div class="w-11 h-11 rounded-2xl bg-rose-500/15 border border-rose-500/30 flex items-center justify-center text-rose-400 mb-4">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
        </svg>
      </div>
      <h3 class="text-base font-bold text-slate-100 mb-1">단어 카드를 삭제할까요?</h3>
      <p id="deleteModalDesc" class="text-xs text-slate-400 leading-relaxed mb-5"></p>
      <div class="flex items-center justify-end gap-2">
        <button id="cancelDeleteBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-medium bg-slate-800 hover:bg-slate-700 text-slate-300 transition">
          취소
        </button>
        <button id="confirmDeleteBtn" type="button" class="px-4 py-2 rounded-xl text-xs font-semibold bg-rose-600 hover:bg-rose-500 text-white transition">
          삭제하기
        </button>
      </div>
    </div>
  </div>

  <!-- 안전한 로컬 Gemini API 키 설정 모달 -->
  <div id="apiKeyModalBackdrop" class="fixed inset-0 z-50 bg-black/75 backdrop-blur-sm hidden items-center justify-center p-4">
    <div class="w-full max-w-md bg-slate-900 border border-slate-700/80 rounded-3xl shadow-2xl overflow-hidden animate-card">
      <!-- 헤더 -->
      <div class="p-5 border-b border-slate-800 flex items-center justify-between">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 7a2 2 0 012 2m4 0a6 6 0 01-7.743 5.743L11 17H9v2H7v2H4a1 1 0 01-1-1v-2.586a1 1 0 01.293-.707l5.964-5.964A6 6 0 1121 9z" />
            </svg>
          </div>
          <div>
            <h2 class="text-base font-bold text-slate-100">Gemini API 키 설정</h2>
            <p class="text-xs text-slate-400">AI 단어 카드 자동 생성에 사용됩니다</p>
          </div>
        </div>
        <button id="closeApiKeyModalBtn" type="button" class="p-2 rounded-xl text-slate-400 hover:text-white hover:bg-slate-800 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- 본문 -->
      <div class="p-5 space-y-4">
        <!-- 보안 안내 배너 -->
        <div class="p-3.5 rounded-2xl bg-emerald-500/10 border border-emerald-500/25 flex items-start gap-2.5">
          <svg class="w-4 h-4 text-emerald-400 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
          </svg>
          <p class="text-[11px] leading-relaxed text-emerald-200/90">
            입력한 API 키는 <strong>오직 현재 기기의 브라우저(localStorage)</strong>에만 저장됩니다. GitHub 코드나 Firebase DB로 절대 전송되지 않으니 안심하세요.
          </p>
        </div>

        <!-- API 키 입력 필드 -->
        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label for="geminiApiKeyInput" class="text-xs font-semibold text-slate-300">Google AI Studio API 키</label>
            <a href="https://aistudio.google.com/app/apikey" target="_blank" rel="noopener noreferrer"
              class="text-[11px] font-medium text-indigo-400 hover:text-indigo-300 underline underline-offset-2">
              무료 키 발급받기 ↗
            </a>
          </div>
          <div class="relative">
            <input id="geminiApiKeyInput" type="password" autocomplete="off" spellcheck="false"
              placeholder="AIzaSy..."
              class="w-full pl-4 pr-11 py-3 rounded-xl bg-slate-950 border border-slate-700/80 text-slate-100 placeholder-slate-500 font-mono text-xs focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/20 transition" />
            <button id="toggleApiKeyVisibilityBtn" type="button" aria-label="API 키 표시/숨기기"
              class="absolute right-2.5 top-1/2 -translate-y-1/2 p-1.5 rounded-lg text-slate-400 hover:text-slate-200 hover:bg-slate-800 transition">
              <svg id="eyeIconShow" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z" />
              </svg>
              <svg id="eyeIconHide" class="w-4 h-4 hidden" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.88 9.88l-3.29-3.29m7.532 7.532l3.29 3.29M3 3l3.59 3.59m0 0A9.953 9.953 0 0112 5c4.478 0 8.268 2.943 9.543 7a10.025 10.025 0 01-4.132 5.411m0 0L21 21" />
              </svg>
            </button>
          </div>
        </div>

        <!-- 연결 테스트 결과 메시지 -->
        <div id="apiKeyTestResult" class="hidden p-3 rounded-xl text-xs font-medium border"></div>

        <!-- 하단 버튼 -->
        <div class="flex flex-wrap items-center justify-between gap-2 pt-1">
          <div class="flex items-center gap-1.5">
            <button id="testApiKeyBtn" type="button"
              class="px-3.5 py-2.5 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-200 transition active:scale-95">
              연결 테스트
            </button>
            <button id="deleteApiKeyBtn" type="button"
              class="px-3 py-2.5 rounded-xl text-xs font-medium bg-rose-500/10 hover:bg-rose-500/20 border border-rose-500/30 text-rose-300 transition active:scale-95">
              삭제
            </button>
          </div>
          <button id="saveApiKeyBtn" type="button"
            class="px-5 py-2.5 rounded-xl text-xs font-semibold bg-gradient-to-r from-indigo-600 to-emerald-600 hover:from-indigo-500 hover:to-emerald-500 text-white shadow-lg shadow-indigo-600/25 transition active:scale-95">
            저장하기
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 토스트 알림 컨테이너 -->
  <div id="toastContainer" class="fixed bottom-5 left-1/2 -translate-x-1/2 z-50 pointer-events-none flex flex-col gap-2 items-center w-full max-w-xs px-4"></div>

  <script>
    /**
     * ============================================================================
     * 0. Firebase Realtime Database 설정 (여기에 본인 프로젝트 설정값 붙여넣기)
     * ============================================================================
     * - Firebase 콘솔 > 프로젝트 설정 > 내 앱(웹)에서 복사한 값을 아래에 넣어주세요.
     * - 아직 비워두거나 "여기에_붙여넣기" 상태여도 오류 없이 로컬 모드로 정상 동작합니다.
     * - 데이터는 기존 프로젝트와 충돌하지 않도록 'jp_vocab_app/words' 경로에 분리 저장됩니다.
     */
    const firebaseConfig = { 
  apiKey: "AIzaSyCX457oRf1aWuQQwYIeQ5a2m_OORNIrtjA",
  authDomain: "japaneseword-2e008.firebaseapp.com",
  databaseURL: "https://japaneseword-2e008-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "japaneseword-2e008",
  storageBucket: "japaneseword-2e008.firebasestorage.app",
  messagingSenderId: "661357027180",
  appId: "1:661357027180:web:6630de92f432253edddd49",
  measurementId: "G-430GG28HTS"
    };

    const FIREBASE_DB_PATH = 'jp_vocab_app/words';
    const API_KEY_STORAGE_KEY = 'jp_vocab_gemini_api_key';

    /**
     * ============================================================================
     * 1. 기본 수록 단어 데이터 (6개) - 완성도 높은 SVG 일러스트, 어원, 실전 예문 포함
     * ============================================================================
     */
    const DEFAULT_WORDS = [
      {
        id: 'default-1',
        word: '諦める',
        wordHtml: '<ruby>諦<rt>あきら</rt></ruby>める',
        reading: 'あきらめる',
        meaning: '포기하다, 단념하다',
        pos: '2그룹 동사',
        etymologyTitle: '원래 뜻은 "밝게(明) 깨닫다"',
        etymology: '원래 옛 일본어 "明らめる(밝게 하다, 분명히 하다)"에서 유래했습니다. 어둠 속에 구름이 걷히듯 사정과 한계를 명확하게(諦) 깨닫고 나면, 억지로 매달리지 않고 마음이 개운해지며 미련 없이 내려놓게 된다는 데서 "포기하다"라는 뜻으로 발전했습니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <radialGradient id="sunGlow1" cx="50%" cy="45%" r="48%">
              <stop offset="0%" stop-color="#fbbf24" stop-opacity="0.95"/>
              <stop offset="55%" stop-color="#f59e0b" stop-opacity="0.25"/>
              <stop offset="100%" stop-color="#0f172a" stop-opacity="0"/>
            </radialGradient>
            <linearGradient id="sky1" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#1e1b4b"/>
              <stop offset="100%" stop-color="#0f172a"/>
            </linearGradient>
          </defs>
          <rect width="240" height="150" rx="12" fill="url(#sky1)"/>
          <!-- 밝게 떠오르는 빛 (明) -->
          <circle cx="120" cy="68" r="56" fill="url(#sunGlow1)"/>
          <circle cx="120" cy="68" r="20" fill="#fde68a"/>
          <!-- 좌우로 걷히는 어두운 구름 -->
          <path d="M18 82 Q40 66 64 78 Q78 72 88 86 L18 86 Z" fill="#334155" opacity="0.85"/>
          <path d="M154 84 Q170 68 194 76 Q210 68 224 84 Z" fill="#334155" opacity="0.85"/>
          <!-- 평온한 수평선 -->
          <line x1="20" y1="114" x2="220" y2="114" stroke="#6366f1" stroke-width="1.5" stroke-opacity="0.5"/>
          <!-- 미련 없이 날려 보내는 깃털/잎사귀 -->
          <path d="M148 96 Q164 88 174 96 Q162 104 148 96 Z" fill="#fcd34d" opacity="0.85"/>
          <path d="M134 106 Q142 102 146 98" stroke="#fbbf24" stroke-width="1.2" stroke-dasharray="2 3" fill="none"/>
          <text x="120" y="136" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">明らめる → 분명히 깨닫고 내려놓다</text>
        </svg>`,
        examples: [
          {
            jpHtml: '<ruby>最後<rt>さいご</rt></ruby>まで<ruby>諦<rt>あきら</rt></ruby>めないで<ruby>頑張<rt>がんば</rt></ruby>ろう。',
            jpPlain: '最後まで諦めないで頑張ろう。',
            kr: '끝까지 포기하지 말고 힘내자.'
          },
          {
            jpHtml: '<ruby>雨<rt>あめ</rt></ruby>がひどいので、<ruby>今日<rt>きょう</rt></ruby>の<ruby>旅行<rt>りょこう</rt></ruby>は<ruby>諦<rt>あきら</rt></ruby>めた。',
            jpPlain: '雨がひどいので、今日の旅行は諦めた。',
            kr: '비가 너무 심해서 오늘 여행은 단념했다.'
          }
        ],
        status: 'none',
        isAi: false
      },
      {
        id: 'default-2',
        word: '懐かしい',
        wordHtml: '<ruby>懐<rt>なつ</rt></ruby>かしい',
        reading: 'なつかしい',
        meaning: '그립다, 정겹다',
        pos: 'い형용사',
        etymologyTitle: '품(懐)에 꼭 끌어안고 싶은 마음',
        etymology: '한자 "懐(품을 회)"는 마음(忄)을 옷 품속에 소중히 간직한다는 뜻입니다. 또한 동사 "懐く(なつく·길들다, 친근하게 따르다)"와 어원이 같아, 옛 추억이나 소중한 대상을 내 품에 가까이 끌어안고 싶을 만큼 정겹고 그리운 감정을 뜻합니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <radialGradient id="warmHeart" cx="50%" cy="50%" r="50%">
              <stop offset="0%" stop-color="#f59e0b" stop-opacity="0.5"/>
              <stop offset="70%" stop-color="#818cf8" stop-opacity="0.15"/>
              <stop offset="100%" stop-color="#0f172a" stop-opacity="0"/>
            </radialGradient>
          </defs>
          <rect width="240" height="150" rx="12" fill="#0f172a"/>
          <!-- 따뜻한 기억의 파동 -->
          <circle cx="120" cy="68" r="54" fill="url(#warmHeart)"/>
          <circle cx="120" cy="68" r="36" fill="none" stroke="#f59e0b" stroke-width="1" stroke-opacity="0.35" stroke-dasharray="4 4"/>
          <circle cx="120" cy="68" r="48" fill="none" stroke="#818cf8" stroke-width="1" stroke-opacity="0.25"/>
          <!-- 두 팔로 감싸 안는 품(懐)의 곡선 -->
          <path d="M74 66 C74 96, 108 106, 120 96 C132 106, 166 96, 166 66" fill="none" stroke="#cbd5e1" stroke-width="3" stroke-linecap="round" opacity="0.8"/>
          <!-- 품 안의 따뜻한 빛나는 마음 -->
          <path d="M120 82 C120 82 100 69 100 57 C100 50 106 46 112 46 C116 46 119 49 120 52 C121 49 124 46 128 46 C134 46 140 50 140 57 C140 69 120 82 120 82 Z" fill="#fbbf24"/>
          <text x="120" y="135" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">懐 (품) → 품에 가까이 두고 싶은 그리움</text>
        </svg>`,
        examples: [
          {
            jpHtml: 'この<ruby>曲<rt>きょく</rt></ruby>を<ruby>聞<rt>き</rt></ruby>くと、<ruby>学生時代<rt>がくせいじだい</rt></ruby>が<ruby>懐<rt>なつ</rt></ruby>かしい。',
            jpPlain: 'この曲を聞くと、学生時代が懐かしい。',
            kr: '이 노래를 들으면 학창 시절이 그립다.'
          },
          {
            jpHtml: '<ruby>久<rt>ひさ</rt></ruby>しぶりに<ruby>地元<rt>じもと</rt></ruby>へ<ruby>帰<rt>かえ</rt></ruby>って、<ruby>懐<rt>なつ</rt></ruby>かしい<ruby>友達<rt>ともだち</rt></ruby>に<ruby>会<rt>あ</rt></ruby>った。',
            jpPlain: '久しぶりに地元へ帰って、懐かしい友達に会った。',
            kr: '오랜만에 고향에 내려가서 그리운 친구를 만났다.'
          }
        ],
        status: 'none',
        isAi: false
      },
      {
        id: 'default-3',
        word: '気配',
        wordHtml: '<ruby>気配<rt>けはい</rt></ruby>',
        reading: 'けはい',
        meaning: '기척, 낌새, 분위기',
        pos: '명사',
        etymologyTitle: '보이지 않는 기운(気)이 퍼져 있는(配) 느낌',
        etymology: '눈에 보이지 않는 기운·분위기를 뜻하는 "気(け)"와, 사방에 나누어 퍼뜨린다는 뜻의 "配(はい)"가 합쳐졌습니다. 직접 보거나 듣지 않아도 누군가 가까이 있거나 어떤 일이 일어날 것 같은 미묘한 기운이 공기 중에 퍼져 있는 상태를 말합니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <rect width="240" height="150" rx="12" fill="#0f172a"/>
          <!-- 퍼져나가는 기운의 동심원 -->
          <circle cx="120" cy="68" r="16" fill="none" stroke="#818cf8" stroke-width="1.8" opacity="0.9"/>
          <circle cx="120" cy="68" r="30" fill="none" stroke="#6366f1" stroke-width="1.4" opacity="0.65" stroke-dasharray="6 4"/>
          <circle cx="120" cy="68" r="45" fill="none" stroke="#38bdf8" stroke-width="1.1" opacity="0.4" stroke-dasharray="3 5"/>
          <circle cx="120" cy="68" r="58" fill="none" stroke="#fbbf24" stroke-width="0.9" opacity="0.25"/>
          <!-- 중심의 은은한 존재감 -->
          <circle cx="120" cy="68" r="6" fill="#e0e7ff"/>
          <!-- 공기 중에 흩뿌려진(配) 미세한 기운 입자들 -->
          <circle cx="82" cy="48" r="2.2" fill="#fbbf24" opacity="0.8"/>
          <circle cx="160" cy="44" r="1.8" fill="#38bdf8" opacity="0.8"/>
          <circle cx="156" cy="92" r="2.4" fill="#a5b4fc" opacity="0.75"/>
          <circle cx="76" cy="88" r="1.8" fill="#818cf8" opacity="0.7"/>
          <circle cx="120" cy="24" r="1.6" fill="#fbbf24" opacity="0.65"/>
          <text x="120" y="135" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">気(기운) + 配(퍼짐) → 공기 속 미묘한 기척</text>
        </svg>`,
        examples: [
          {
            jpHtml: '<ruby>背後<rt>はいご</rt></ruby>に<ruby>誰<rt>だれ</rt></ruby>かの<ruby>気配<rt>けはい</rt></ruby>を<ruby>感<rt>かん</rt></ruby>じた。',
            jpPlain: '背後に誰かの気配を感じた。',
            kr: '등 뒤에서 누군가의 기척을 느꼈다.'
          },
          {
            jpHtml: '<ruby>風<rt>かぜ</rt></ruby>が<ruby>涼<rt>すず</rt></ruby>しくなり、<ruby>秋<rt>あき</rt></ruby>の<ruby>気配<rt>けはい</rt></ruby>がする。',
            jpPlain: '風が涼しくなり、秋の気配がする。',
            kr: '바람이 선선해져서 가을의 기운이 느껴진다.'
          }
        ],
        status: 'none',
        isAi: false
      },
      {
        id: 'default-4',
        word: '溢れる',
        wordHtml: '<ruby>溢<rt>あふ</rt></ruby>れる',
        reading: 'あふれる',
        meaning: '넘치다, 가득 차 흐르다',
        pos: '2그룹 동사',
        etymologyTitle: '물(氵)이 그릇(皿) 위로 더(益) 차올라 흐르는 모습',
        etymology: '"溢"은 물(氵)과 "益(더할 익)"이 결합된 한자입니다. "益" 자체가 원래 그릇(皿) 위에 물이 가득 차 올라 넘치는 모양을 본뜬 글자인데, 여기에 물 수(氵)를 더해 액체나 감정, 에너지가 한계를 넘어 쏟아져 흐르는 이미지를 생생히 표현합니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="waterGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#38bdf8"/>
              <stop offset="100%" stop-color="#4f46e5"/>
            </linearGradient>
          </defs>
          <rect width="240" height="150" rx="12" fill="#0f172a"/>
          <!-- 그릇(皿) 위로 솟아 넘치는 물결 -->
          <path d="M74 64 Q96 48 120 56 Q144 48 166 64 L156 106 Q120 112 84 106 Z" fill="url(#waterGrad)" opacity="0.88"/>
          <!-- 양옆으로 흘러넘치는 물줄기 -->
          <path d="M76 66 C60 70 58 88 62 104" fill="none" stroke="#38bdf8" stroke-width="3.5" stroke-linecap="round"/>
          <path d="M164 66 C180 70 182 88 178 104" fill="none" stroke="#38bdf8" stroke-width="3.5" stroke-linecap="round"/>
          <!-- 튀어 오르는 물방울들 -->
          <circle cx="58" cy="112" r="2.8" fill="#7dd3fc"/>
          <circle cx="182" cy="112" r="2.8" fill="#7dd3fc"/>
          <circle cx="104" cy="40" r="2.2" fill="#fbbf24" opacity="0.9"/>
          <circle cx="136" cy="36" r="2.6" fill="#7dd3fc"/>
          <!-- 미니멀한 그릇(皿) 윤곽 -->
          <path d="M72 64 L84 106 Q120 114 156 106 L168 64" fill="none" stroke="#e2e8f0" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"/>
          <text x="120" y="135" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">氵(물) + 益(그릇 위 넘침) → 가득 차 흐르다</text>
        </svg>`,
        examples: [
          {
            jpHtml: 'コップから<ruby>水<rt>みず</rt></ruby>が<ruby>溢<rt>あふ</rt></ruby>れてしまった。',
            jpPlain: 'コップから水が溢れてしまった。',
            kr: '컵에서 물이 넘쳐 버렸다.'
          },
          {
            jpHtml: '<ruby>彼女<rt>かのじょ</rt></ruby>の<ruby>笑顔<rt>えがお</rt></ruby>は<ruby>優<rt>やさ</rt></ruby>しさに<ruby>溢<rt>あふ</rt></ruby>れている。',
            jpPlain: '彼女の笑顔は優しさに溢れている。',
            kr: '그녀의 미소는 다정함으로 넘쳐 흐른다.'
          }
        ],
        status: 'none',
        isAi: false
      },
      {
        id: 'default-5',
        word: '切ない',
        wordHtml: '<ruby>切<rt>せつ</rt></ruby>ない',
        reading: 'せつない',
        meaning: '애달프다, 가슴이 저미듯 아프다',
        pos: 'い형용사',
        etymologyTitle: '칼(刀)로 베듯 가슴이 꽉 조여오는 감정',
        etymology: '"切(끊을 절)"은 칼(刀)로 자른다는 뜻에서 나아가 "매우 절실하다, 꽉 조여오다"라는 뉘앙스를 가집니다. 여기에 정도가 심함을 강조하는 접미사 "ない"가 붙어, 슬픔이나 그리움이 너무 깊어 가슴을 칼로 베듯 저미고 답답한 애달픈 마음을 나타냅니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="bladeGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#f8fafc"/>
              <stop offset="50%" stop-color="#fbbf24"/>
              <stop offset="100%" stop-color="#f43f5e" stop-opacity="0"/>
            </linearGradient>
          </defs>
          <rect width="240" height="150" rx="12" fill="#0f172a"/>
          <!-- 애달픈 마음의 구체 -->
          <circle cx="120" cy="68" r="34" fill="#1e1b4b" stroke="#6366f1" stroke-width="1.5"/>
          <circle cx="120" cy="68" r="22" fill="#312e81" opacity="0.8"/>
          <!-- 마음을 가로지르는 예리한 칼날 빛(刀) -->
          <line x1="68" y1="98" x2="174" y2="36" stroke="url(#bladeGrad)" stroke-width="2.8" stroke-linecap="round"/>
          <!-- 갈라진 틈에서 흩어지는 미세한 빛 조각 -->
          <circle cx="136" cy="62" r="2.2" fill="#fbbf24"/>
          <circle cx="104" cy="78" r="1.8" fill="#fb7185"/>
          <circle cx="148" cy="50" r="1.5" fill="#fde68a"/>
          <text x="120" y="135" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">切(칼로 베듯 절실함) → 가슴이 저미는 애달픔</text>
        </svg>`,
        examples: [
          {
            jpHtml: '<ruby>夕焼<rt>ゆうや</rt></ruby>けを<ruby>見<rt>み</rt></ruby>ると、なぜか<ruby>切<rt>せつ</rt></ruby>ない<ruby>気持<rt>きも</rt></ruby>ちになる。',
            jpPlain: '夕焼けを見ると、なぜか切ない気持ちになる。',
            kr: '노을을 보면 왠지 애달픈 기분이 든다.'
          },
          {
            jpHtml: '<ruby>彼<rt>かれ</rt></ruby>との<ruby>別<rt>わか</rt></ruby>れが<ruby>本当<rt>ほんとう</rt></ruby>に<ruby>切<rt>せつ</rt></ruby>なかった。',
            jpPlain: '彼との別れが本当に切なかった。',
            kr: '그와의 이별이 정말 가슴 아팠다.'
          }
        ],
        status: 'none',
        isAi: false
      },
      {
        id: 'default-6',
        word: '確かめる',
        wordHtml: '<ruby>確<rt>たし</rt></ruby>かめる',
        reading: 'たしかめる',
        meaning: '확인하다, 확실히 하다',
        pos: '2그룹 동사',
        etymologyTitle: '돌(石)처럼 단단하고 확실한(確) 상태로 만들다',
        etymology: '"確(굳을 확)"에는 단단한 바위를 뜻하는 "石(돌 석)"이 들어 있습니다. 흔들리거나 애매한 것을 돌처럼 단단하고 변함없는(確か) 상태로 다져 놓는 동작을 뜻하므로, 사실 여부를 꼼꼼히 "확인하다"라는 의미가 되었습니다.',
        svg: `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="stoneGrad" x1="0" y1="0" x2="1" y2="1">
              <stop offset="0%" stop-color="#475569"/>
              <stop offset="100%" stop-color="#1e293b"/>
            </linearGradient>
          </defs>
          <rect width="240" height="150" rx="12" fill="#0f172a"/>
          <!-- 바닥 받침선 -->
          <line x1="54" y1="108" x2="186" y2="108" stroke="#334155" stroke-width="2" stroke-linecap="round"/>
          <!-- 단단한 다각형 돌(石) -->
          <polygon points="82,108 74,78 96,48 140,46 164,74 156,108" fill="url(#stoneGrad)" stroke="#94a3b8" stroke-width="1.8" stroke-linejoin="round"/>
          <!-- 돌의 입체 면 분할선 -->
          <polyline points="96,48 114,76 164,74" fill="none" stroke="#64748b" stroke-width="1.2"/>
          <line x1="114" y1="76" x2="106" y2="108" stroke="#64748b" stroke-width="1.2"/>
          <!-- 확실함을 인증하는 앰버 체크 뱃지 -->
          <circle cx="154" cy="52" r="15" fill="#0f172a" stroke="#fbbf24" stroke-width="2"/>
          <polyline points="147,52 152,57 161,47" fill="none" stroke="#fbbf24" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
          <text x="120" y="135" text-anchor="middle" fill="#94a3b8" font-size="10" font-family="sans-serif">石(단단한 돌) → 흔들림 없이 확실하게 확인</text>
        </svg>`,
        examples: [
          {
            jpHtml: '<ruby>家<rt>いえ</rt></ruby>を<ruby>出<rt>で</rt></ruby>る<ruby>前<rt>まえ</rt></ruby>に、<ruby>鍵<rt>かぎ</rt></ruby>を<ruby>閉<rt>し</rt></ruby>めたか<ruby>確<rt>たし</rt></ruby>めた。',
            jpPlain: '家を出る前に、鍵を閉めたか確かめた。',
            kr: '집을 나서기 전에 문을 잠갔는지 확인했다.'
          },
          {
            jpHtml: '<ruby>自分<rt>じぶん</rt></ruby>の<ruby>目<rt>め</rt></ruby>で<ruby>事実<rt>じじつ</rt></ruby>を<ruby>確<rt>たし</rt></ruby>めたい。',
            jpPlain: '自分の目で事実を確かめたい。',
            kr: '내 눈으로 직접 사실을 확인하고 싶다.'
          }
        ],
        status: 'none',
        isAi: false
      }
    ];

    /**
     * ============================================================================
     * 2. 앱 전역 상태 관리 및 LocalStorage / Firebase Realtime DB 연동
     * ============================================================================
     */
    const STORAGE_KEY = 'jp_etymology_vocab_v1';

    let firebaseDbRef = null;
    let isFirebaseConnected = false;
    let isApplyingRemoteUpdate = false;

    const state = {
      words: [],
      currentFilter: 'all', // 'all' | 'unlearned' | 'confused' | 'known'
      currentIndex: 0,
      hideFurigana: false,
      testMode: false,
      isRevealed: false,
      pendingDeleteId: null,
      // 배치 AI 생성 큐 상태
      activeAiTab: 'manual', // 'manual' | 'theme'
      selectedTheme: 'JLPT N2 필수 어휘',
      isRecommending: false,
      queue: [], // [{ id, word, status: 'pending'|'running'|'done'|'failed', error?: string, cardId?: string }]
      queueRunning: false,
      queueAborted: false,
      queueStartedAt: null,
      queueTimerId: null,
    };

    function getStoredApiKey() {
      try {
        return (localStorage.getItem(API_KEY_STORAGE_KEY) || '').trim();
      } catch {
        return '';
      }
    }

    function setStoredApiKey(key) {
      try {
        if (key) localStorage.setItem(API_KEY_STORAGE_KEY, key.trim());
        else localStorage.removeItem(API_KEY_STORAGE_KEY);
      } catch (err) {
        console.error('API 키 저장 오류:', err);
      }
    }

    function updateSyncStatusBadge(mode) {
      const badge = document.getElementById('syncStatusBadge');
      const dot = document.getElementById('syncStatusDot');
      const text = document.getElementById('syncStatusText');
      if (!badge || !dot || !text) return;

      if (mode === 'cloud') {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-emerald-500/15 border border-emerald-500/35 text-emerald-300 shrink-0';
        dot.className = 'w-1.5 h-1.5 rounded-full bg-emerald-400';
        text.textContent = '클라우드 동기화';
      } else {
        badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-semibold bg-slate-800/90 border border-slate-700 text-slate-400 shrink-0';
        dot.className = 'w-1.5 h-1.5 rounded-full bg-slate-400';
        text.textContent = '로컬 저장';
      }
    }

    function updateApiKeyIndicator() {
      const dot = document.getElementById('apiKeyStatusDot');
      if (!dot) return;
      const hasKey = Boolean(getStoredApiKey());
      dot.className = hasKey
        ? 'w-2 h-2 rounded-full bg-emerald-400 shadow-sm shadow-emerald-400/50 shrink-0'
        : 'w-2 h-2 rounded-full bg-slate-500 shrink-0';
    }

    function isFirebaseConfigured() {
      const url = (firebaseConfig && firebaseConfig.databaseURL || '').trim();
      return Boolean(url) && !url.includes('여기에_붙여넣기') && url.startsWith('http');
    }

    function initFirebaseSync() {
      if (!isFirebaseConfigured() || typeof firebase === 'undefined') {
        isFirebaseConnected = false;
        updateSyncStatusBadge('local');
        return;
      }

      try {
        if (!firebase.apps.length) {
          firebase.initializeApp(firebaseConfig);
        }
        firebaseDbRef = firebase.database().ref(FIREBASE_DB_PATH);

        // 실시간 양방향 동기화 리스너 등록
        firebaseDbRef.on(
          'value',
          (snapshot) => {
            isFirebaseConnected = true;
            updateSyncStatusBadge('cloud');

            const val = snapshot.val();
            if (!val) {
              // 클라우드가 비어 있으면 현재 로컬 단어장을 초기 업로드
              if (state.words.length > 0) {
                firebaseDbRef.set(state.words).catch(err => console.error('Firebase 초기 업로드 오류:', err));
              }
              return;
            }

            const remoteWords = Array.isArray(val) ? val.filter(Boolean) : Object.values(val).filter(Boolean);
            if (remoteWords.length === 0) return;

            // 현재 보고 있던 단어 ID를 기억해 동기화 후에도 위치 유지
            const filteredBefore = getFilteredWords();
            const activeWordId = filteredBefore[state.currentIndex]?.id;

            isApplyingRemoteUpdate = true;
            state.words = remoteWords;
            try {
              localStorage.setItem(STORAGE_KEY, JSON.stringify(state.words));
            } catch (err) {
              console.error('로컬 캐시 저장 오류:', err);
            }

            if (activeWordId) {
              const filteredAfter = getFilteredWords();
              const foundIdx = filteredAfter.findIndex(w => w.id === activeWordId);
              if (foundIdx >= 0) state.currentIndex = foundIdx;
            }

            renderAll();
            isApplyingRemoteUpdate = false;
          },
          (error) => {
            console.error('Firebase 동기화 오류 (로컬 모드로 전환):', error);
            isFirebaseConnected = false;
            updateSyncStatusBadge('local');
          }
        );
      } catch (err) {
        console.error('Firebase 초기화 실패 (로컬 모드로 동작):', err);
        isFirebaseConnected = false;
        updateSyncStatusBadge('local');
      }
    }

    function loadWords() {
      try {
        const saved = localStorage.getItem(STORAGE_KEY);
        if (saved) {
          const parsed = JSON.parse(saved);
          if (Array.isArray(parsed) && parsed.length > 0) {
            state.words = parsed;
            return;
          }
        }
      } catch (err) {
        console.error('로컬 스토리지 불러오기 오류:', err);
      }
      // 저장된 데이터가 없거나 비어 있으면 기본 6개 단어 로드
      state.words = JSON.parse(JSON.stringify(DEFAULT_WORDS));
      saveWords();
    }

    function saveWords() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state.words));
      } catch (err) {
        console.error('로컬 스토리지 저장 오류:', err);
      }

      // Firebase 연동 중이면 클라우드에도 실시간 반영
      if (firebaseDbRef && !isApplyingRemoteUpdate) {
        firebaseDbRef.set(state.words).catch(err => {
          console.error('Firebase 저장 오류:', err);
        });
      }
    }

    function getFilteredWords() {
      if (state.currentFilter === 'all') return state.words;
      if (state.currentFilter === 'unlearned') {
        return state.words.filter(w => !w.status || w.status === 'none');
      }
      return state.words.filter(w => w.status === state.currentFilter);
    }

    /**
     * ============================================================================
     * 3. Web Speech API (ja-JP 음성 합성)
     * ============================================================================
     */
    let activeSpeakBtn = null;

    function speakJapanese(text, triggerBtn = null) {
      if (!('speechSynthesis' in window)) {
        showToast('이 브라우저는 음성 합성을 지원하지 않습니다.', 'error');
        return;
      }

      try {
        window.speechSynthesis.cancel();
        if (activeSpeakBtn) {
          activeSpeakBtn.classList.remove('speaking-pulse');
          activeSpeakBtn = null;
        }

        const utterance = new SpeechSynthesisUtterance(text);
        utterance.lang = 'ja-JP';
        utterance.rate = 0.88; // 학습자가 듣기 편한 속도
        utterance.pitch = 1.0;

        // 일본어 음성이 설치되어 있으면 우선 선택
        const voices = window.speechSynthesis.getVoices();
        const jpVoice = voices.find(v => v.lang === 'ja-JP' || v.lang.startsWith('ja'));
        if (jpVoice) utterance.voice = jpVoice;

        if (triggerBtn) {
          activeSpeakBtn = triggerBtn;
          triggerBtn.classList.add('speaking-pulse');
        }

        utterance.onend = () => {
          if (activeSpeakBtn) {
            activeSpeakBtn.classList.remove('speaking-pulse');
            activeSpeakBtn = null;
          }
        };
        utterance.onerror = () => {
          if (activeSpeakBtn) {
            activeSpeakBtn.classList.remove('speaking-pulse');
            activeSpeakBtn = null;
          }
        };

        window.speechSynthesis.speak(utterance);
      } catch (err) {
        showToast('음성 재생 중 오류가 발생했습니다.', 'error');
      }
    }

    // 일부 브라우저에서 음성 목록 비동기 로딩 대응
    if ('speechSynthesis' in window) {
      window.speechSynthesis.onvoiceschanged = () => {
        window.speechSynthesis.getVoices();
      };
    }

    /**
     * ============================================================================
     * 4. UI 렌더링 함수들
     * ============================================================================
     */
    const els = {
      statTotal: document.getElementById('statTotal'),
      statKnown: document.getElementById('statKnown'),
      statConfused: document.getElementById('statConfused'),
      progressPercentText: document.getElementById('progressPercentText'),
      progressBarFill: document.getElementById('progressBarFill'),

      desktopWordList: document.getElementById('desktopWordList'),
      mobileWordList: document.getElementById('mobileWordList'),
      mobileCardCounter: document.getElementById('mobileCardCounter'),

      emptyState: document.getElementById('emptyState'),
      emptyStateDesc: document.getElementById('emptyStateDesc'),
      wordCard: document.getElementById('wordCard'),

      cardIndexBadge: document.getElementById('cardIndexBadge'),
      cardPosBadge: document.getElementById('cardPosBadge'),
      cardAiBadge: document.getElementById('cardAiBadge'),
      cardStatusPill: document.getElementById('cardStatusPill'),
      cardWordDisplay: document.getElementById('cardWordDisplay'),
      cardReadingSub: document.getElementById('cardReadingSub'),
      speakWordBtn: document.getElementById('speakWordBtn'),

      testModeCurtain: document.getElementById('testModeCurtain'),
      cardAnswerContent: document.getElementById('cardAnswerContent'),
      cardMeaning: document.getElementById('cardMeaning'),
      cardSvgStage: document.getElementById('cardSvgStage'),
      cardEtymologyTitle: document.getElementById('cardEtymologyTitle'),
      cardEtymologyText: document.getElementById('cardEtymologyText'),
      cardExamplesList: document.getElementById('cardExamplesList'),

      markConfusedBtn: document.getElementById('markConfusedBtn'),
      markKnownBtn: document.getElementById('markKnownBtn'),
      prevCardBtn: document.getElementById('prevCardBtn'),
      nextCardBtn: document.getElementById('nextCardBtn'),

      toggleFuriganaBtn: document.getElementById('toggleFuriganaBtn'),
      furiganaBtnLabel: document.getElementById('furiganaBtnLabel'),
      toggleTestModeBtn: document.getElementById('toggleTestModeBtn'),
    };

    function renderAll() {
      renderStats();
      renderFilterButtons();
      renderWordLists();
      renderCurrentCard();
      renderTopToggles();
    }

    function renderStats() {
      const total = state.words.length;
      const known = state.words.filter(w => w.status === 'known').length;
      const confused = state.words.filter(w => w.status === 'confused').length;
      const percent = total > 0 ? Math.round((known / total) * 100) : 0;

      els.statTotal.textContent = total;
      els.statKnown.textContent = known;
      els.statConfused.textContent = confused;
      els.progressPercentText.textContent = `${percent}% 완료`;
      els.progressBarFill.style.width = `${percent}%`;
    }

    function renderFilterButtons() {
      document.querySelectorAll('.filter-btn').forEach(btn => {
        const isActive = btn.dataset.filter === state.currentFilter;
        if (isActive) {
          btn.className = 'filter-btn py-1.5 rounded-lg text-xs font-semibold transition bg-indigo-600 text-white shadow-sm';
        } else {
          btn.className = 'filter-btn py-1.5 rounded-lg text-xs font-medium transition text-slate-400 hover:text-slate-200 hover:bg-slate-800/60';
        }
      });
    }

    function renderTopToggles() {
      // 후리가나 토글 스타일
      if (state.hideFurigana) {
        els.toggleFuriganaBtn.className = 'flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-semibold border transition active:scale-95 bg-amber-500/15 border-amber-500/40 text-amber-300';
        els.furiganaBtnLabel.textContent = '후리가나 보기';
        els.wordCard.classList.add('hide-furigana');
      } else {
        els.toggleFuriganaBtn.className = 'flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-medium border transition active:scale-95 bg-slate-900 border-slate-800 text-slate-300 hover:border-slate-700';
        els.furiganaBtnLabel.textContent = '후리가나 숨기기';
        els.wordCard.classList.remove('hide-furigana');
      }

      // 테스트 모드 토글 스타일
      if (state.testMode) {
        els.toggleTestModeBtn.className = 'flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-semibold border transition active:scale-95 bg-indigo-500/20 border-indigo-400/50 text-indigo-200';
      } else {
        els.toggleTestModeBtn.className = 'flex items-center gap-1.5 px-2.5 sm:px-3 py-2 rounded-xl text-xs font-medium border transition active:scale-95 bg-slate-900 border-slate-800 text-slate-300 hover:border-slate-700';
      }
    }

    function buildWordListHtml(filtered) {
      if (filtered.length === 0) {
        return `<div class="py-10 text-center text-xs text-slate-500">해당 조건의 단어가 없습니다.</div>`;
      }

      return filtered.map((item, idx) => {
        const isSelected = idx === state.currentIndex;
        const statusDot =
          item.status === 'known'
            ? '<span class="w-2 h-2 rounded-full bg-emerald-400 shrink-0" title="외웠음"></span>'
            : item.status === 'confused'
            ? '<span class="w-2 h-2 rounded-full bg-amber-400 shrink-0" title="헷갈림"></span>'
            : '<span class="w-2 h-2 rounded-full bg-slate-700 shrink-0" title="미체크"></span>';

        return `
          <button type="button" data-idx="${idx}"
            class="word-list-item w-full text-left px-3 py-2.5 rounded-xl border transition flex items-center justify-between gap-2 ${
              isSelected
                ? 'bg-indigo-600/20 border-indigo-500/50 text-white shadow-sm'
                : 'bg-slate-950/40 border-transparent hover:bg-slate-800/60 hover:border-slate-800 text-slate-300'
            }">
            <div class="min-w-0">
              <div class="flex items-center gap-1.5">
                <span class="font-jp font-bold text-sm truncate">${escapeHtml(item.word)}</span>
                <span class="font-jp text-[11px] text-slate-400 truncate">${escapeHtml(item.reading)}</span>
              </div>
              <p class="text-xs text-slate-400 truncate mt-0.5">${state.testMode ? '••• (테스트 중)' : escapeHtml(item.meaning)}</p>
            </div>
            ${statusDot}
          </button>
        `;
      }).join('');
    }

    function renderWordLists() {
      const filtered = getFilteredWords();
      if (state.currentIndex >= filtered.length) {
        state.currentIndex = Math.max(0, filtered.length - 1);
      }

      const html = buildWordListHtml(filtered);
      els.desktopWordList.innerHTML = html;
      els.mobileWordList.innerHTML = html;

      // 리스트 클릭 이벤트 바인딩
      document.querySelectorAll('.word-list-item').forEach(btn => {
        btn.addEventListener('click', () => {
          const idx = parseInt(btn.dataset.idx, 10);
          state.currentIndex = idx;
          state.isRevealed = false;
          renderWordLists();
          renderCurrentCard();
          closeMobileDrawer();
        });
      });
    }

    function renderCurrentCard() {
      const filtered = getFilteredWords();

      if (filtered.length === 0) {
        els.emptyState.classList.remove('hidden');
        els.wordCard.classList.add('hidden');
        els.mobileCardCounter.textContent = '0 / 0';
        const filterLabel =
          state.currentFilter === 'known'
            ? '외웠음'
            : state.currentFilter === 'confused'
            ? '헷갈림'
            : state.currentFilter === 'unlearned'
            ? '미학습'
            : '전체';
        els.emptyStateDesc.textContent = `'${filterLabel}' 목록에 해당하는 단어가 아직 없어요.`;
        return;
      }

      els.emptyState.classList.add('hidden');
      els.wordCard.classList.remove('hidden');

      const word = filtered[state.currentIndex];
      const counterStr = `${state.currentIndex + 1} / ${filtered.length}`;
      els.cardIndexBadge.textContent = counterStr;
      els.mobileCardCounter.textContent = counterStr;

      els.cardPosBadge.textContent = word.pos || '단어';
      els.cardAiBadge.classList.toggle('hidden', !word.isAi);

      // 상태 뱃지
      if (word.status === 'known') {
        els.cardStatusPill.textContent = '외웠음';
        els.cardStatusPill.className = 'text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-emerald-500/15 border border-emerald-500/30 text-emerald-300';
      } else if (word.status === 'confused') {
        els.cardStatusPill.textContent = '헷갈림';
        els.cardStatusPill.className = 'text-[11px] font-semibold px-2.5 py-1 rounded-lg bg-amber-500/15 border border-amber-500/30 text-amber-300';
      } else {
        els.cardStatusPill.className = 'hidden';
      }

      // 단어 표기 & 읽기
      els.cardWordDisplay.innerHTML = word.wordHtml || escapeHtml(word.word);
      els.cardReadingSub.textContent = state.hideFurigana ? '' : word.reading;

      // 테스트 모드 가림 처리
      const shouldHideAnswer = state.testMode && !state.isRevealed;
      els.testModeCurtain.classList.toggle('hidden', !shouldHideAnswer);
      els.cardAnswerContent.classList.toggle('hidden', shouldHideAnswer);

      // 뜻, SVG, 어원
      els.cardMeaning.textContent = word.meaning;
      els.cardSvgStage.innerHTML = sanitizeSvg(word.svg);
      els.cardEtymologyTitle.textContent = word.etymologyTitle || '단어의 기원 · 어원 스토리';
      els.cardEtymologyText.textContent = word.etymology;

      // 실전 예문 2개 렌더링
      els.cardExamplesList.innerHTML = (word.examples || []).map((ex, i) => `
        <div class="p-3.5 sm:p-4 rounded-2xl bg-slate-950/75 border border-slate-800/80 flex items-start justify-between gap-3">
          <div class="space-y-1 min-w-0">
            <p class="example-jp font-jp text-sm sm:text-base text-slate-100 leading-relaxed">${ex.jpHtml || escapeHtml(ex.jpPlain)}</p>
            <p class="text-xs sm:text-sm text-slate-400">${escapeHtml(ex.kr)}</p>
          </div>
          <button type="button" data-example-idx="${i}" aria-label="예문 발음 듣기"
            class="speak-example-btn p-2.5 rounded-xl bg-slate-900 hover:bg-slate-800 border border-slate-800 text-indigo-300 hover:text-amber-400 transition active:scale-95 shrink-0"
            title="예문 발음 듣기">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.536 8.464a5 5 0 010 7.072M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z" />
            </svg>
          </button>
        </div>
      `).join('');

      // 예문 TTS 버튼 이벤트
      els.cardExamplesList.querySelectorAll('.speak-example-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const exIdx = parseInt(btn.dataset.exampleIdx, 10);
          const ex = word.examples[exIdx];
          if (ex) speakJapanese(ex.jpPlain, btn);
        });
      });

      // 암기 체크 버튼 스타일 업데이트
      if (word.status === 'confused') {
        els.markConfusedBtn.className = 'flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95 bg-amber-500/20 border-amber-400/60 text-amber-300 shadow-sm';
      } else {
        els.markConfusedBtn.className = 'flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95 bg-slate-900 border-slate-700/80 text-slate-300 hover:border-amber-500/40 hover:text-amber-300';
      }

      if (word.status === 'known') {
        els.markKnownBtn.className = 'flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95 bg-emerald-500/20 border-emerald-400/60 text-emerald-300 shadow-sm';
      } else {
        els.markKnownBtn.className = 'flex-1 sm:flex-none flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-xs font-semibold border transition active:scale-95 bg-slate-900 border-slate-700/80 text-slate-300 hover:border-emerald-500/40 hover:text-emerald-300';
      }

      // 카드 전환 애니메이션 재트리거
      els.wordCard.classList.remove('animate-card');
      void els.wordCard.offsetWidth;
      els.wordCard.classList.add('animate-card');
    }

    /**
     * ============================================================================
     * 5. 네비게이션, 암기 상태 변경, 삭제 로직
     * ============================================================================
     */
    function goPrev() {
      const filtered = getFilteredWords();
      if (filtered.length <= 1) return;
      state.currentIndex = (state.currentIndex - 1 + filtered.length) % filtered.length;
      state.isRevealed = false;
      renderWordLists();
      renderCurrentCard();
    }

    function goNext() {
      const filtered = getFilteredWords();
      if (filtered.length <= 1) return;
      state.currentIndex = (state.currentIndex + 1) % filtered.length;
      state.isRevealed = false;
      renderWordLists();
      renderCurrentCard();
    }

    function toggleWordStatus(targetStatus) {
      const filtered = getFilteredWords();
      if (filtered.length === 0) return;
      const word = filtered[state.currentIndex];
      // 같은 버튼을 한 번 더 누르면 해제('none')
      word.status = word.status === targetStatus ? 'none' : targetStatus;
      saveWords();
      renderAll();

      if (word.status === 'known') {
        showToast(`'${word.word}' 외웠음으로 표시했습니다.`, 'success');
      } else if (word.status === 'confused') {
        showToast(`'${word.word}' 헷갈림 목록에 추가했습니다.`, 'info');
      }
    }

    function openDeleteModal() {
      const filtered = getFilteredWords();
      if (filtered.length === 0) return;
      const word = filtered[state.currentIndex];
      state.pendingDeleteId = word.id;
      document.getElementById('deleteModalDesc').textContent =
        `'${word.word} (${word.meaning})' 카드를 단어장에서 영구적으로 삭제합니다.`;
      const backdrop = document.getElementById('deleteModalBackdrop');
      backdrop.classList.remove('hidden');
      backdrop.classList.add('flex');
    }

    function closeDeleteModal() {
      state.pendingDeleteId = null;
      const backdrop = document.getElementById('deleteModalBackdrop');
      backdrop.classList.add('hidden');
      backdrop.classList.remove('flex');
    }

    function confirmDeleteCard() {
      if (!state.pendingDeleteId) return;
      state.words = state.words.filter(w => w.id !== state.pendingDeleteId);
      saveWords();
      closeDeleteModal();
      state.isRevealed = false;
      renderAll();
      showToast('단어 카드를 삭제했습니다.', 'info');
    }

    /**
     * ============================================================================
     * 6. Gemini API 연동: AI 새 단어 카드 자동 생성기 (지수 백오프 포함)
     * ============================================================================
     */
    const GEMINI_MODEL = 'gemini-2.5-flash';

    async function fetchWithBackoff(url, options, maxRetries = 4) {
      let delay = 1000;
      for (let attempt = 0; attempt <= maxRetries; attempt++) {
        try {
          const response = await fetch(url, options);
          if (response.ok) {
            return await response.json();
          }
          // 400/401/403 인증·키 오류는 재시도하지 않고 즉시 반환
          if (response.status === 400 || response.status === 401 || response.status === 403) {
            const errText = await response.text();
            throw new Error(`API 키 또는 요청 오류 (${response.status}): ${errText}`);
          }
          // 429 또는 5xx 에러인 경우 재시도
          if ((response.status === 429 || response.status >= 500) && attempt < maxRetries) {
            await new Promise(res => setTimeout(res, delay));
            delay *= 2;
            continue;
          }
          const errText = await response.text();
          throw new Error(`API 요청 실패 (${response.status}): ${errText}`);
        } catch (err) {
          if (err.message && err.message.includes('API 키')) throw err;
          if (attempt < maxRetries) {
            await new Promise(res => setTimeout(res, delay));
            delay *= 2;
            continue;
          }
          throw err;
        }
      }
    }

    async function testGeminiApiKey(key) {
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${encodeURIComponent(key)}`;
      const payload = {
        contents: [{ role: 'user', parts: [{ text: 'Respond with JSON: {"ok": true}' }] }],
        generationConfig: { responseMimeType: 'application/json' }
      };
      const response = await fetch(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });
      if (!response.ok) {
        const errData = await response.json().catch(() => ({}));
        const msg = errData?.error?.message || `HTTP ${response.status}`;
        throw new Error(msg);
      }
      return true;
    }

    async function generateWordCardWithAI(inputWord) {
      const apiKey = getStoredApiKey();
      if (!apiKey) {
        throw new Error('API 키가 설정되어 있지 않습니다.');
      }
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${encodeURIComponent(apiKey)}`;

      const systemPrompt = `당신은 한국인 학습자를 위한 최고의 일본어 어원 전문가이자 미니멀 SVG 일러스트레이터입니다.
사용자가 일본어 단어(또는 한국어 뜻에 해당하는 일본어 단어)를 입력하면, 암기에 탁월한 JSON 데이터를 생성하세요.

규칙:
1. word: 표준 일본어 표기 (예: 頼る)
2. wordHtml: 한자에 <ruby>漢字<rt>かんじ</rt></ruby> 형식으로 후리가나를 정확히 단 HTML 문자열. 히라가나/가타카나 부분은 <ruby> 밖에 둡니다.
3. reading: 전체 히라가나 읽기 (예: たよる)
4. meaning: 자연스러운 한국어 뜻 (간결하게 1~2개)
5. pos: 한국어 품사 표기 (예: 1그룹 동사, 2그룹 동사, い형용사, な형용사, 명사, 부사 등)
6. etymologyTitle: 어원의 핵심을 찌르는 짧은 한 줄 제목 (한국어)
7. etymology: 한자의 파자(부수/구성 원리)나 옛 일본어 어원을 바탕으로 왜 이런 뜻이 되었는지 초보자도 단번에 이해하고 머릿속에 이미지가 그려지도록 2~3문장으로 친절하게 설명 (한국어).
8. examples: 실생활에서 자주 쓰는 자연스러운 예문 정확히 2개. 각 예문은 jpHtml(<ruby> 태그로 모든 한자에 후리가나 표기), jpPlain(루비 없는 순수 일본어 문장), kr(자연스러운 한국어 번역)을 포함.
9. svg: 단어의 어원이나 핵심 이미지를 직관적으로 표현하는 깔끔하고 예술적인 인라인 SVG 코드.
   - 반드시 viewBox="0 0 240 150" 과 xmlns="http://www.w3.org/2000/svg" 포함.
   - 다크 슬레이트 배경(#0f172a) 위에 따뜻한 앰버(#fbbf24, #f59e0b), 인디고(#6366f1, #818cf8), 스카이블루(#38bdf8), 밝은 슬레이트(#e2e8f0) 컬러만 조화롭게 사용.
   - 하단(y="135")에 어원 핵심 이미지를 요약하는 짧은 한글/한자 캡션 <text>를 넣어도 좋음.
   - <script>나 외부 이미지 URL은 절대 포함하지 말 것.`;

      const payload = {
        contents: [
          {
            role: 'user',
            parts: [{ text: `다음 일본어 단어의 어원·그림 단어 카드를 만들어 주세요: "${inputWord}"` }]
          }
        ],
        systemInstruction: {
          parts: [{ text: systemPrompt }]
        },
        generationConfig: {
          responseMimeType: 'application/json',
          responseSchema: {
            type: 'OBJECT',
            properties: {
              word: { type: 'STRING' },
              wordHtml: { type: 'STRING' },
              reading: { type: 'STRING' },
              meaning: { type: 'STRING' },
              pos: { type: 'STRING' },
              etymologyTitle: { type: 'STRING' },
              etymology: { type: 'STRING' },
              svg: { type: 'STRING' },
              examples: {
                type: 'ARRAY',
                items: {
                  type: 'OBJECT',
                  properties: {
                    jpHtml: { type: 'STRING' },
                    jpPlain: { type: 'STRING' },
                    kr: { type: 'STRING' }
                  },
                  required: ['jpHtml', 'jpPlain', 'kr']
                }
              }
            },
            required: ['word', 'wordHtml', 'reading', 'meaning', 'pos', 'etymologyTitle', 'etymology', 'svg', 'examples']
          }
        }
      };

      const result = await fetchWithBackoff(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
      if (!rawText) {
        throw new Error('AI 응답에서 단어 데이터를 찾을 수 없습니다.');
      }

      const data = JSON.parse(rawText);
      return {
        id: 'ai-' + Date.now() + '-' + Math.random().toString(36).slice(2, 6),
        word: data.word || inputWord,
        wordHtml: data.wordHtml || escapeHtml(data.word || inputWord),
        reading: data.reading || '',
        meaning: data.meaning || '',
        pos: data.pos || '단어',
        etymologyTitle: data.etymologyTitle || '단어의 기원 · 어원 스토리',
        etymology: data.etymology || '',
        svg: data.svg || createFallbackSvg(data.word || inputWord),
        examples: Array.isArray(data.examples) ? data.examples.slice(0, 2) : [],
        status: 'none',
        isAi: true
      };
    }

    /**
     * 테마별 10개 일본어 단어 목록을 Gemini API로 추천받는 함수
     */
    async function recommendThemeWordsWithAI(theme, existingWords) {
      const apiKey = getStoredApiKey();
      if (!apiKey) {
        throw new Error('API 키가 설정되어 있지 않습니다.');
      }
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/${GEMINI_MODEL}:generateContent?key=${encodeURIComponent(apiKey)}`;
      const excludeSample = existingWords.slice(0, 80).join(', ');

      const prompt = `주제: "${theme}"
이 주제에 잘 어울리고, 한자나 어원 스토리가 흥미로워 그림으로 외우기 좋은 일본어 단어 10개를 추천해 주세요.
조건:
- 반드시 표준 일본어 표기(한자 포함, 예: 頼る, 眩しい, 憧れる)만 배열에 담을 것.
- 아래 이미 단어장에 있는 단어들은 절대 중복 추천하지 말 것:
[${excludeSample}]
- 정확히 10개의 서로 다른 단어를 JSON 배열로 반환할 것.`;

      const payload = {
        contents: [{ role: 'user', parts: [{ text: prompt }] }],
        generationConfig: {
          responseMimeType: 'application/json',
          responseSchema: {
            type: 'OBJECT',
            properties: {
              words: {
                type: 'ARRAY',
                items: { type: 'STRING' }
              }
            },
            required: ['words']
          }
        }
      };

      const result = await fetchWithBackoff(apiUrl, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload)
      });

      const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
      if (!rawText) throw new Error('추천 단어 목록을 받아오지 못했습니다.');
      const parsed = JSON.parse(rawText);
      const list = Array.isArray(parsed.words) ? parsed.words : [];

      const existingSet = new Set(existingWords.map(w => w.trim()));
      const uniqueNew = [];
      for (const w of list) {
        const clean = String(w || '').trim();
        if (clean && !existingSet.has(clean) && !uniqueNew.includes(clean)) {
          uniqueNew.push(clean);
        }
      }
      return uniqueNew.slice(0, 12);
    }

    /**
     * ============================================================================
     * 6-2. 배치 생성 큐(Queue) 엔진 및 JSON 백업/복원
     * ============================================================================
     */
    function parseBatchInput(rawText) {
      const tokens = rawText
        .split(/[\n,、;]+/)
        .map(s => s.trim())
        .filter(Boolean);

      const existingSet = new Set(state.words.map(w => w.word.trim()));
      const seenInInput = new Set();
      const newWords = [];
      const duplicates = [];

      for (const token of tokens) {
        if (seenInInput.has(token)) continue;
        seenInInput.add(token);
        if (existingSet.has(token)) {
          duplicates.push(token);
        } else {
          newWords.push(token);
        }
      }
      return { newWords, duplicates };
    }

    function updateBatchInputStats() {
      const textarea = document.getElementById('aiBatchTextarea');
      const { newWords, duplicates } = parseBatchInput(textarea.value);

      document.getElementById('detectedNewCount').textContent = newWords.length;
      const dupBadge = document.getElementById('detectedDupBadge');
      const dupListText = document.getElementById('detectedDupListText');

      if (duplicates.length > 0) {
        dupBadge.classList.remove('hidden');
        document.getElementById('detectedDupCount').textContent = duplicates.length;
        dupListText.classList.remove('hidden');
        dupListText.textContent = `제외된 중복 단어: ${duplicates.join(', ')}`;
      } else {
        dupBadge.classList.add('hidden');
        dupListText.classList.add('hidden');
      }

      const startBtn = document.getElementById('startManualBatchBtn');
      startBtn.disabled = newWords.length === 0;
      startBtn.textContent = newWords.length > 0 ? `${newWords.length}개 일괄 생성 시작` : '일괄 생성 시작';
    }

    function startBatchQueue(wordList) {
      if (!wordList || wordList.length === 0) return;
      state.queue = wordList.map((w, idx) => ({
        id: `q-${Date.now()}-${idx}`,
        word: w,
        status: 'pending',
        error: ''
      }));
      state.queueRunning = true;
      state.queueAborted = false;
      state.queueStartedAt = Date.now();

      showAiQueueView();
      startQueueTimer();
      renderQueueUI();
      processQueueLoop();
    }

    async function processQueueLoop() {
      state.queueRunning = true;
      state.queueAborted = false;
      startQueueTimer();

      for (let i = 0; i < state.queue.length; i++) {
        if (state.queueAborted) break;
        const item = state.queue[i];
        if (item.status !== 'pending') continue;

        item.status = 'running';
        item.error = '';
        renderQueueUI();

        try {
          const newCard = await generateWordCardWithAI(item.word);
          // 생성 도중 중복이 생겼을 경우를 대비해 다시 확인하지 않고 새 카드 추가
          state.words.unshift(newCard);
          saveWords();
          // 현재 보고 있던 카드가 밀리지 않도록 인덱스 보정 (단, 전체가 비어있던 경우 제외)
          if (state.words.length > 1 && state.currentFilter === 'all') {
            state.currentIndex += 1;
          }
          item.status = 'done';
          item.cardId = newCard.id;
          item.createdWord = newCard.word;
          item.createdMeaning = newCard.meaning;
          renderAll();
        } catch (err) {
          console.error(`단어 '${item.word}' 생성 실패:`, err);
          item.status = 'failed';
          item.error = '생성 실패';
        }

        renderQueueUI();

        // API 과부하 방지를 위한 짧은 텀 (500ms)
        if (!state.queueAborted && i < state.queue.length - 1) {
          await new Promise(res => setTimeout(res, 500));
        }
      }

      state.queueRunning = false;
      stopQueueTimer();
      renderQueueUI();

      const doneCount = state.queue.filter(q => q.status === 'done').length;
      const failCount = state.queue.filter(q => q.status === 'failed').length;
      if (state.queueAborted) {
        showToast(`생성을 중단했습니다. (${doneCount}개 저장됨)`, 'info');
      } else if (failCount > 0) {
        showToast(`${doneCount}개 완료, ${failCount}개 실패. 실패 항목만 재시도할 수 있어요.`, 'info');
      } else if (doneCount > 0) {
        showToast(`총 ${doneCount}개 단어 카드 생성이 완료되었습니다!`, 'success');
      }
    }

    function stopBatchQueue() {
      if (!state.queueRunning) return;
      state.queueAborted = true;
      showToast('현재 진행 중인 단어까지만 마치고 중단합니다...', 'info');
      renderQueueUI();
    }

    function retryFailedQueueItems() {
      if (state.queueRunning) return;
      let hasFailed = false;
      state.queue.forEach(item => {
        if (item.status === 'failed' || item.status === 'pending') {
          item.status = 'pending';
          item.error = '';
          hasFailed = true;
        }
      });
      if (!hasFailed) return;
      state.queueStartedAt = Date.now();
      renderQueueUI();
      processQueueLoop();
    }

    function startQueueTimer() {
      stopQueueTimer();
      state.queueTimerId = setInterval(() => {
        updateQueueTimeLabel();
      }, 1000);
    }

    function stopQueueTimer() {
      if (state.queueTimerId) {
        clearInterval(state.queueTimerId);
        state.queueTimerId = null;
      }
    }

    function updateQueueTimeLabel() {
      const timeEl = document.getElementById('queueTimeText');
      if (!state.queueStartedAt) return;
      const elapsedSec = Math.max(0, Math.floor((Date.now() - state.queueStartedAt) / 1000));
      const doneCount = state.queue.filter(q => q.status === 'done' || q.status === 'failed').length;
      const remainCount = state.queue.length - doneCount;

      if (!state.queueRunning) {
        timeEl.textContent = `총 ${elapsedSec}초 소요`;
        return;
      }
      if (doneCount > 0 && remainCount > 0) {
        const avgSec = elapsedSec / doneCount;
        const estRemain = Math.ceil(avgSec * remainCount);
        timeEl.textContent = `경과 ${elapsedSec}초 · 약 ${estRemain}초 남음`;
      } else {
        timeEl.textContent = `경과 ${elapsedSec}초`;
      }
    }

    function renderQueueUI() {
      const total = state.queue.length;
      const done = state.queue.filter(q => q.status === 'done').length;
      const failed = state.queue.filter(q => q.status === 'failed').length;
      const finished = done + failed;
      const percent = total > 0 ? Math.round((finished / total) * 100) : 0;

      document.getElementById('queueSummaryTitle').textContent =
        state.queueRunning
          ? `${done} / ${total} 완료 (생성 중...)`
          : state.queueAborted
          ? `${done} / ${total} 완료 (중단됨)`
          : `${done} / ${total} 완료${failed > 0 ? ` · 실패 ${failed}` : ''}`;

      document.getElementById('queueProgressBar').style.width = `${percent}%`;
      document.getElementById('queueStatusSpinner').classList.toggle('hidden', !state.queueRunning);
      updateQueueTimeLabel();

      // 버튼 상태 전환
      const stopBtn = document.getElementById('stopQueueBtn');
      const retryBtn = document.getElementById('retryFailedQueueBtn');
      const newBatchBtn = document.getElementById('newBatchFromQueueBtn');
      const minBtn = document.getElementById('minimizeQueueBtn');

      stopBtn.classList.toggle('hidden', !state.queueRunning);
      stopBtn.disabled = state.queueAborted;
      stopBtn.textContent = state.queueAborted ? '중단 중...' : '중단';

      const hasRetryable = !state.queueRunning && state.queue.some(q => q.status === 'failed' || q.status === 'pending');
      retryBtn.classList.toggle('hidden', !hasRetryable);
      newBatchBtn.classList.toggle('hidden', state.queueRunning);
      minBtn.textContent = state.queueRunning ? '백그라운드로 최소화' : '완료하고 학습하기';

      // 단어별 상태 리스트 렌더링
      const listEl = document.getElementById('queueItemList');
      listEl.innerHTML = state.queue.map((item, idx) => {
        let badge = '';
        let rowStyle = 'bg-slate-950/50 border-slate-800/80';
        if (item.status === 'pending') {
          badge = '<span class="px-2 py-0.5 rounded-md text-[11px] font-medium bg-slate-800 text-slate-400">대기</span>';
        } else if (item.status === 'running') {
          rowStyle = 'bg-indigo-950/40 border-indigo-500/50';
          badge = '<span class="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-indigo-500/20 text-indigo-300 flex items-center gap-1"><span class="w-1.5 h-1.5 rounded-full bg-amber-400 animate-ping"></span>생성 중...</span>';
        } else if (item.status === 'done') {
          rowStyle = 'bg-emerald-950/20 border-emerald-500/30';
          badge = '<span class="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-emerald-500/15 text-emerald-300">완료</span>';
        } else if (item.status === 'failed') {
          rowStyle = 'bg-rose-950/20 border-rose-500/30';
          badge = '<span class="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-rose-500/15 text-rose-300">실패</span>';
        }

        return `
          <div class="px-3.5 py-2.5 rounded-xl border flex items-center justify-between gap-2 transition ${rowStyle}">
            <div class="flex items-center gap-2.5 min-w-0">
              <span class="text-[11px] font-mono text-slate-500 w-5 shrink-0">${idx + 1}.</span>
              <div class="min-w-0">
                <p class="font-jp text-sm font-semibold text-slate-100 truncate">${escapeHtml(item.createdWord || item.word)}</p>
                ${item.createdMeaning ? `<p class="text-[11px] text-slate-400 truncate">${escapeHtml(item.createdMeaning)}</p>` : ''}
              </div>
            </div>
            <div class="shrink-0">${badge}</div>
          </div>
        `;
      }).join('');

      updateFloatingPill();
    }

    function updateFloatingPill() {
      const pill = document.getElementById('floatingQueuePill');
      const isModalOpen = !aiModalBackdrop.classList.contains('hidden');
      const hasQueue = state.queue.length > 0;

      // 모달이 닫혀 있고 큐가 실행 중이거나 완료 직후(아직 확인 안 함)일 때 표시
      if (!isModalOpen && hasQueue && state.queueRunning) {
        pill.classList.remove('hidden');
        const total = state.queue.length;
        const done = state.queue.filter(q => q.status === 'done').length;
        document.getElementById('floatingPillSpinner').classList.remove('hidden');
        document.getElementById('floatingPillText').textContent = `AI 생성 중 ${done} / ${total}`;
        document.getElementById('floatingPillSub').textContent = '백그라운드 실행 중 · 클릭해서 보기';
      } else {
        pill.classList.add('hidden');
      }
    }

    /**
     * JSON 백업 내보내기 및 불러오기
     */
    function exportDeckJson() {
      try {
        const dataStr = JSON.stringify(state.words, null, 2);
        const blob = new Blob([dataStr], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        const dateStr = new Date().toISOString().slice(0, 10);
        a.href = url;
        a.download = `jp-etymology-vocab-${dateStr}.json`;
        document.body.appendChild(a);
        a.click();
        a.remove();
        URL.revokeObjectURL(url);
        showToast(`단어 ${state.words.length}개를 JSON 파일로 백업했습니다.`, 'success');
      } catch (err) {
        showToast('백업 파일 생성 중 오류가 발생했습니다.', 'error');
      }
    }

    function importDeckJson(file) {
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const parsed = JSON.parse(e.target.result);
          if (!Array.isArray(parsed)) throw new Error('올바른 단어장 형식이 아닙니다.');

          const validItems = parsed.filter(item => item && typeof item.word === 'string' && typeof item.meaning === 'string');
          if (validItems.length === 0) throw new Error('가져올 수 있는 유효한 단어가 없습니다.');

          const existingSet = new Set(state.words.map(w => w.word.trim()));
          let addedCount = 0;

          validItems.forEach((item, idx) => {
            if (!existingSet.has(item.word.trim())) {
              state.words.push({
                ...item,
                id: item.id || `imp-${Date.now()}-${idx}`,
                status: item.status || 'none'
              });
              existingSet.add(item.word.trim());
              addedCount++;
            }
          });

          saveWords();
          renderAll();
          closeMobileDrawer();
          if (addedCount > 0) {
            showToast(`새로운 단어 ${addedCount}개를 성공적으로 불러왔습니다!`, 'success');
          } else {
            showToast('이미 모두 단어장에 등록된 단어들입니다.', 'info');
          }
        } catch (err) {
          showToast('JSON 파일을 읽을 수 없습니다. 올바른 백업 파일인지 확인해 주세요.', 'error');
        }
      };
      reader.readAsText(file);
    }

    /**
     * ============================================================================
     * 7. 유틸리티 함수 (XSS 방지, SVG 정화, 토스트 알림)
     * ============================================================================
     */
    function escapeHtml(str) {
      if (typeof str !== 'string') return '';
      return str
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    function sanitizeSvg(svgString) {
      if (typeof svgString !== 'string' || !svgString.includes('<svg')) {
        return createFallbackSvg('語');
      }
      // 스크립트 태그 및 인라인 이벤트 핸들러 제거
      return svgString
        .replace(/<script[\s\S]*?>[\s\S]*?<\/script>/gi, '')
        .replace(/\son\w+="[^"]*"/gi, '')
        .replace(/\son\w+='[^']*'/gi, '');
    }

    function createFallbackSvg(label) {
      return `<svg viewBox="0 0 240 150" xmlns="http://www.w3.org/2000/svg">
        <rect width="240" height="150" rx="12" fill="#0f172a"/>
        <circle cx="120" cy="75" r="38" fill="#1e1b4b" stroke="#6366f1" stroke-width="1.5"/>
        <text x="120" y="83" text-anchor="middle" fill="#fbbf24" font-size="24" font-weight="bold">${escapeHtml(label.slice(0, 2))}</text>
      </svg>`;
    }

    function showToast(message, type = 'info') {
      const container = document.getElementById('toastContainer');
      const toast = document.createElement('div');
      const colorClass =
        type === 'success'
          ? 'bg-emerald-950/95 border-emerald-500/40 text-emerald-200'
          : type === 'error'
          ? 'bg-rose-950/95 border-rose-500/40 text-rose-200'
          : 'bg-slate-900/95 border-indigo-500/40 text-slate-100';

      toast.className = `px-4 py-2.5 rounded-2xl border shadow-xl text-xs font-medium backdrop-blur-md transition-all duration-300 opacity-0 translate-y-2 ${colorClass}`;
      toast.textContent = message;
      container.appendChild(toast);

      requestAnimationFrame(() => {
        toast.classList.remove('opacity-0', 'translate-y-2');
      });

      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        setTimeout(() => toast.remove(), 300);
      }, 2500);
    }

    /**
     * ============================================================================
     * 8. 모달 / 드로어 / 이벤트 리스너 초기화
     * ============================================================================
     */
    const mobileDrawerBackdrop = document.getElementById('mobileDrawerBackdrop');
    const mobileDrawerPanel = document.getElementById('mobileDrawerPanel');

    function openMobileDrawer() {
      mobileDrawerBackdrop.classList.remove('hidden');
      requestAnimationFrame(() => {
        mobileDrawerBackdrop.classList.remove('opacity-0');
        mobileDrawerPanel.classList.remove('-translate-x-full');
      });
    }

    function closeMobileDrawer() {
      mobileDrawerBackdrop.classList.add('opacity-0');
      mobileDrawerPanel.classList.add('-translate-x-full');
      setTimeout(() => mobileDrawerBackdrop.classList.add('hidden'), 200);
    }

    const aiModalBackdrop = document.getElementById('aiModalBackdrop');
    const aiInputView = document.getElementById('aiInputView');
    const aiQueueView = document.getElementById('aiQueueView');

    function showAiInputView() {
      aiInputView.classList.remove('hidden');
      aiQueueView.classList.add('hidden');
    }

    function showAiQueueView() {
      aiInputView.classList.add('hidden');
      aiQueueView.classList.remove('hidden');
      aiQueueView.classList.add('flex');
    }

    function setAiTab(tab) {
      state.activeAiTab = tab;
      const manualBtn = document.getElementById('tabBatchManualBtn');
      const themeBtn = document.getElementById('tabBatchThemeBtn');
      const manualForm = document.getElementById('aiBatchManualForm');
      const themeForm = document.getElementById('aiBatchThemeForm');

      if (tab === 'manual') {
        manualBtn.className = 'py-2 px-3 rounded-xl text-xs font-semibold transition bg-indigo-600 text-white shadow-sm';
        themeBtn.className = 'py-2 px-3 rounded-xl text-xs font-medium transition text-slate-400 hover:text-slate-200';
        manualForm.classList.remove('hidden');
        themeForm.classList.add('hidden');
      } else {
        themeBtn.className = 'py-2 px-3 rounded-xl text-xs font-semibold transition bg-indigo-600 text-white shadow-sm';
        manualBtn.className = 'py-2 px-3 rounded-xl text-xs font-medium transition text-slate-400 hover:text-slate-200';
        themeForm.classList.remove('hidden');
        manualForm.classList.add('hidden');
      }
    }

    function openAiModal() {
      // API 키가 없고 실행 중인 큐도 없으면 키 설정 모달을 먼저 열도록 유도
      if (!getStoredApiKey() && !state.queueRunning) {
        showToast('먼저 Gemini API 키를 입력하고 저장해 주세요!', 'info');
        openApiKeyModal();
        return;
      }

      document.getElementById('aiManualErrorBox').classList.add('hidden');
      document.getElementById('aiThemeErrorBox').classList.add('hidden');
      aiModalBackdrop.classList.remove('hidden');
      aiModalBackdrop.classList.add('flex');

      // 이미 백그라운드에서 큐가 실행 중이면 진행률 뷰를 바로 표시
      if (state.queueRunning) {
        showAiQueueView();
        renderQueueUI();
      } else {
        showAiInputView();
        updateBatchInputStats();
        if (state.activeAiTab === 'manual') {
          setTimeout(() => document.getElementById('aiBatchTextarea').focus(), 50);
        }
      }
      updateFloatingPill();
    }

    function closeAiModal() {
      if (state.isRecommending) return;
      aiModalBackdrop.classList.add('hidden');
      aiModalBackdrop.classList.remove('flex');
      updateFloatingPill();
    }

    // Gemini API 키 설정 모달 제어
    const apiKeyModalBackdrop = document.getElementById('apiKeyModalBackdrop');
    const geminiApiKeyInput = document.getElementById('geminiApiKeyInput');
    const apiKeyTestResult = document.getElementById('apiKeyTestResult');

    function openApiKeyModal() {
      geminiApiKeyInput.value = getStoredApiKey();
      geminiApiKeyInput.type = 'password';
      document.getElementById('eyeIconShow').classList.remove('hidden');
      document.getElementById('eyeIconHide').classList.add('hidden');
      apiKeyTestResult.classList.add('hidden');
      apiKeyModalBackdrop.classList.remove('hidden');
      apiKeyModalBackdrop.classList.add('flex');
      setTimeout(() => geminiApiKeyInput.focus(), 50);
    }

    function closeApiKeyModal() {
      apiKeyModalBackdrop.classList.add('hidden');
      apiKeyModalBackdrop.classList.remove('flex');
    }

    function showApiKeyResult(message, type) {
      apiKeyTestResult.textContent = message;
      apiKeyTestResult.classList.remove('hidden');
      if (type === 'success') {
        apiKeyTestResult.className = 'p-3 rounded-xl text-xs font-medium border bg-emerald-500/10 border-emerald-500/30 text-emerald-300';
      } else if (type === 'error') {
        apiKeyTestResult.className = 'p-3 rounded-xl text-xs font-medium border bg-rose-500/10 border-rose-500/30 text-rose-300';
      } else {
        apiKeyTestResult.className = 'p-3 rounded-xl text-xs font-medium border bg-indigo-500/10 border-indigo-500/30 text-indigo-200';
      }
    }

    function bindEvents() {
      // 상단 토글: 후리가나 숨기기 / 테스트 모드
      els.toggleFuriganaBtn.addEventListener('click', () => {
        state.hideFurigana = !state.hideFurigana;
        renderTopToggles();
        renderCurrentCard();
      });

      els.toggleTestModeBtn.addEventListener('click', () => {
        state.testMode = !state.testMode;
        state.isRevealed = false;
        renderTopToggles();
        renderWordLists();
        renderCurrentCard();
      });

      // 모바일 드로어 열기/닫기
      document.getElementById('openDrawerBtn').addEventListener('click', openMobileDrawer);
      document.getElementById('closeDrawerBtn').addEventListener('click', closeMobileDrawer);
      mobileDrawerBackdrop.addEventListener('click', (e) => {
        if (e.target === mobileDrawerBackdrop) closeMobileDrawer();
      });

      // 필터 버튼 (전체 / 미학습 / 헷갈림 / 외웠음)
      document.querySelectorAll('.filter-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.currentFilter = btn.dataset.filter;
          state.currentIndex = 0;
          state.isRevealed = false;
          renderAll();
        });
      });
      document.getElementById('resetFilterBtn').addEventListener('click', () => {
        state.currentFilter = 'all';
        state.currentIndex = 0;
        state.isRevealed = false;
        renderAll();
      });

      // 단어 발음 듣기 & 테스트 모드 정답 공개
      els.speakWordBtn.addEventListener('click', () => {
        const filtered = getFilteredWords();
        const word = filtered[state.currentIndex];
        if (word) speakJapanese(word.reading || word.word, els.speakWordBtn);
      });

      document.getElementById('revealAnswerBtn').addEventListener('click', () => {
        state.isRevealed = true;
        renderCurrentCard();
      });

      // 암기 체크 및 이전/다음 카드 네비게이션
      els.markConfusedBtn.addEventListener('click', () => toggleWordStatus('confused'));
      els.markKnownBtn.addEventListener('click', () => toggleWordStatus('known'));
      els.prevCardBtn.addEventListener('click', goPrev);
      els.nextCardBtn.addEventListener('click', goNext);

      // 카드 삭제 모달
      document.getElementById('deleteCardBtn').addEventListener('click', openDeleteModal);
      document.getElementById('cancelDeleteBtn').addEventListener('click', closeDeleteModal);
      document.getElementById('confirmDeleteBtn').addEventListener('click', confirmDeleteCard);
      document.getElementById('deleteModalBackdrop').addEventListener('click', (e) => {
        if (e.target.id === 'deleteModalBackdrop') closeDeleteModal();
      });

      // Gemini API 키 설정 모달 이벤트
      document.getElementById('openApiKeyModalBtn').addEventListener('click', openApiKeyModal);
      document.getElementById('closeApiKeyModalBtn').addEventListener('click', closeApiKeyModal);
      apiKeyModalBackdrop.addEventListener('click', (e) => {
        if (e.target === apiKeyModalBackdrop) closeApiKeyModal();
      });

      document.getElementById('toggleApiKeyVisibilityBtn').addEventListener('click', () => {
        const isPassword = geminiApiKeyInput.type === 'password';
        geminiApiKeyInput.type = isPassword ? 'text' : 'password';
        document.getElementById('eyeIconShow').classList.toggle('hidden', isPassword);
        document.getElementById('eyeIconHide').classList.toggle('hidden', !isPassword);
      });

      document.getElementById('testApiKeyBtn').addEventListener('click', async () => {
        const key = geminiApiKeyInput.value.trim();
        if (!key) {
          showApiKeyResult('먼저 API 키를 입력해 주세요.', 'error');
          return;
        }
        const testBtn = document.getElementById('testApiKeyBtn');
        testBtn.disabled = true;
        showApiKeyResult('Gemini API 연결을 확인하는 중...', 'info');
        try {
          await testGeminiApiKey(key);
          showApiKeyResult('연결 성공! 정상적으로 작동하는 API 키입니다.', 'success');
        } catch (err) {
          showApiKeyResult(`연결 실패: ${err.message}`, 'error');
        } finally {
          testBtn.disabled = false;
        }
      });

      document.getElementById('saveApiKeyBtn').addEventListener('click', () => {
        const key = geminiApiKeyInput.value.trim();
        if (!key) {
          showApiKeyResult('저장할 API 키를 입력해 주세요.', 'error');
          return;
        }
        setStoredApiKey(key);
        updateApiKeyIndicator();
        closeApiKeyModal();
        showToast('Gemini API 키가 현재 브라우저에 안전하게 저장되었습니다.', 'success');
      });

      document.getElementById('deleteApiKeyBtn').addEventListener('click', () => {
        setStoredApiKey('');
        geminiApiKeyInput.value = '';
        updateApiKeyIndicator();
        showApiKeyResult('저장된 API 키를 삭제했습니다.', 'info');
      });

      // AI 생성 모달 열기/닫기
      document.getElementById('openAiModalBtn').addEventListener('click', openAiModal);
      document.getElementById('emptyAddAiBtn').addEventListener('click', openAiModal);
      document.getElementById('closeAiModalBtn').addEventListener('click', closeAiModal);
      document.querySelectorAll('.ai-modal-cancel-btn').forEach(btn => {
        btn.addEventListener('click', closeAiModal);
      });
      aiModalBackdrop.addEventListener('click', (e) => {
        if (e.target === aiModalBackdrop) closeAiModal();
      });

      // 플로팅 알약 클릭 시 진행률 모달 다시 열기
      document.getElementById('floatingQueuePill').addEventListener('click', () => {
        openAiModal();
        showAiQueueView();
        renderQueueUI();
      });

      // 탭 전환
      document.getElementById('tabBatchManualBtn').addEventListener('click', () => setAiTab('manual'));
      document.getElementById('tabBatchThemeBtn').addEventListener('click', () => setAiTab('theme'));

      // 직접 입력 텍스트 변경 시 실시간 단어 수 & 중복 체크
      const batchTextarea = document.getElementById('aiBatchTextarea');
      batchTextarea.addEventListener('input', updateBatchInputStats);

      // 예시 10개 채우기 버튼
      document.getElementById('fillSample10Btn').addEventListener('click', () => {
        batchTextarea.value = '頼る\n眩しい\n憧れる\n穏やか\n悔しい\n馴染む\n叶う\n焦る\n響く\n漂う';
        updateBatchInputStats();
        batchTextarea.focus();
      });

      // 탭 A 제출: 직접 입력 일괄 생성 시작
      document.getElementById('aiBatchManualForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const errBox = document.getElementById('aiManualErrorBox');
        errBox.classList.add('hidden');
        const { newWords } = parseBatchInput(batchTextarea.value);
        if (newWords.length === 0) {
          errBox.textContent = '새로 생성할 일본어 단어를 입력해 주세요.';
          errBox.classList.remove('hidden');
          return;
        }
        batchTextarea.value = '';
        updateBatchInputStats();
        startBatchQueue(newWords);
      });

      // 탭 B 프리셋 테마 선택
      document.querySelectorAll('.theme-preset-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          state.selectedTheme = btn.dataset.theme;
          document.querySelectorAll('.theme-preset-btn').forEach(b => {
            if (b === btn) {
              b.className = 'theme-preset-btn text-left p-3 rounded-2xl border transition bg-indigo-600/20 border-indigo-500/60 text-white';
            } else {
              b.className = 'theme-preset-btn text-left p-3 rounded-2xl border transition bg-slate-950/70 border-slate-800 text-slate-300 hover:border-slate-700';
            }
          });
        });
      });

      // 탭 B 제출: 테마별 10개 추천 후 바로 큐 생성 시작
      document.getElementById('aiBatchThemeForm').addEventListener('submit', async (e) => {
        e.preventDefault();
        if (state.isRecommending || state.queueRunning) return;

        const customTheme = document.getElementById('aiCustomThemeInput').value.trim();
        const targetTheme = customTheme || state.selectedTheme;
        const errBox = document.getElementById('aiThemeErrorBox');
        const loadingBox = document.getElementById('aiThemeLoadingBox');
        const submitBtn = document.getElementById('startThemeBatchBtn');

        errBox.classList.add('hidden');
        loadingBox.classList.remove('hidden');
        submitBtn.disabled = true;
        state.isRecommending = true;

        try {
          const existingWords = state.words.map(w => w.word);
          const recommended = await recommendThemeWordsWithAI(targetTheme, existingWords);
          if (recommended.length === 0) {
            throw new Error('추천할 수 있는 새 단어를 찾지 못했습니다. 다른 주제를 입력해 보세요.');
          }
          document.getElementById('aiCustomThemeInput').value = '';
          state.isRecommending = false;
          loadingBox.classList.add('hidden');
          submitBtn.disabled = false;
          startBatchQueue(recommended);
        } catch (err) {
          console.error(err);
          errBox.textContent = err.message || '추천 목록을 가져오지 못했습니다. 잠시 후 다시 시도해 주세요.';
          errBox.classList.remove('hidden');
          state.isRecommending = false;
          loadingBox.classList.add('hidden');
          submitBtn.disabled = false;
        }
      });

      // 큐 컨트롤 버튼들 (중단 / 재시도 / 최소화 / 새 배치)
      document.getElementById('stopQueueBtn').addEventListener('click', stopBatchQueue);
      document.getElementById('retryFailedQueueBtn').addEventListener('click', retryFailedQueueItems);
      document.getElementById('minimizeQueueBtn').addEventListener('click', () => {
        closeAiModal();
        if (!state.queueRunning && state.queue.some(q => q.status === 'done')) {
          // 완료 후 닫을 때는 첫 번째(가장 최근 생성된) 카드로 이동해 바로 학습 가능
          state.currentFilter = 'all';
          state.currentIndex = 0;
          state.isRevealed = false;
          renderAll();
        }
      });
      document.getElementById('newBatchFromQueueBtn').addEventListener('click', () => {
        showAiInputView();
        updateBatchInputStats();
      });

      // JSON 백업 내보내기 / 불러오기
      const importFileInput = document.getElementById('importFileInput');
      document.querySelectorAll('.export-deck-btn').forEach(btn => {
        btn.addEventListener('click', exportDeckJson);
      });
      document.querySelectorAll('.import-deck-btn').forEach(btn => {
        btn.addEventListener('click', () => importFileInput.click());
      });
      importFileInput.addEventListener('change', (e) => {
        const file = e.target.files?.[0];
        if (file) importDeckJson(file);
        importFileInput.value = '';
      });

      // 키보드 단축키 (좌우 화살표 이동, Space 정답 확인)
      document.addEventListener('keydown', (e) => {
        // 입력창이나 모달이 열려 있을 때는 단축키 무시
        const tag = document.activeElement?.tagName;
        if (tag === 'INPUT' || tag === 'TEXTAREA') return;
        if (!aiModalBackdrop.classList.contains('hidden')) return;
        if (!apiKeyModalBackdrop.classList.contains('hidden')) return;
        if (!document.getElementById('deleteModalBackdrop').classList.contains('hidden')) return;

        if (e.key === 'ArrowLeft') {
          e.preventDefault();
          goPrev();
        } else if (e.key === 'ArrowRight') {
          e.preventDefault();
          goNext();
        } else if (e.key === ' ' && state.testMode && !state.isRevealed) {
          e.preventDefault();
          state.isRevealed = true;
          renderCurrentCard();
        }
      });

      // 모바일 터치 스와이프 (좌우 카드 넘기기)
      let touchStartX = 0;
      let touchStartY = 0;
      els.wordCard.addEventListener('touchstart', (e) => {
        touchStartX = e.changedTouches[0].screenX;
        touchStartY = e.changedTouches[0].screenY;
      }, { passive: true });

      els.wordCard.addEventListener('touchend', (e) => {
        const dx = e.changedTouches[0].screenX - touchStartX;
        const dy = e.changedTouches[0].screenY - touchStartY;
        // 수직 스크롤보다 수평 스와이프가 뚜렷할 때만 동작
        if (Math.abs(dx) > 55 && Math.abs(dx) > Math.abs(dy) * 1.4) {
          if (dx < 0) goNext();
          else goPrev();
        }
      }, { passive: true });
    }

    // 앱 시작
    window.addEventListener('DOMContentLoaded', () => {
      loadWords();
      bindEvents();
      updateApiKeyIndicator();
      renderAll();
      initFirebaseSync();
    });
  </script>
</body>
</html>
