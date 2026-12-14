<!DOCTYPE html>
<html lang="ko" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 - 포스터 &amp; AI 챗봇</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans KR & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;600;700&family=Noto+Sans+KR:wght@300;400;500;600;700;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <!-- Marked.js for Markdown rendering in chat -->
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

    <script>
        // Configure Tailwind theme tokens matching the poster's editorial palette
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans KR"', 'sans-serif'],
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        cream: {
                            50: '#FCFBF8',
                            100: '#F8F6F0',
                            200: '#EFECE2',
                            300: '#E2DDD0',
                        },
                        charcoal: {
                            800: '#2C3539',
                            900: '#1E2528',
                        },
                        terracotta: {
                            500: '#C85A40',
                            600: '#B85038',
                            700: '#9A3F2B',
                            100: '#F7E8E4',
                        },
                        slateblue: {
                            500: '#376B8E',
                            600: '#2E5A78',
                            700: '#22455D',
                            100: '#E5EEF4',
                        },
                        mustard: {
                            500: '#D4A03C',
                            100: '#FBF3E2',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #F8F6F0;
            color: #2C3539;
        }
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: transparent;
        }
        ::-webkit-scrollbar-thumb {
            background: #D5CFC0;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #B8B09E;
        }
        .prose-chat p { margin-bottom: 0.5rem; line-height: 1.65; }
        .prose-chat p:last-child { margin-bottom: 0; }
        .prose-chat ul { list-style-type: disc; padding-left: 1.25rem; margin-bottom: 0.5rem; }
        .prose-chat ol { list-style-type: decimal; padding-left: 1.25rem; margin-bottom: 0.5rem; }
        .prose-chat li { margin-bottom: 0.25rem; }
        .prose-chat strong { font-weight: 700; color: #1E2528; }
        .prose-chat code {
            font-family: 'JetBrains Mono', monospace;
            background-color: #EFECE2;
            padding: 0.125rem 0.375rem;
            border-radius: 0.25rem;
            font-size: 0.85em;
            color: #B85038;
        }
        .typing-dot {
            animation: typingBounce 1.4s infinite ease-in-out both;
        }
        .typing-dot:nth-child(1) { animation-delay: -0.32s; }
        .typing-dot:nth-child(2) { animation-delay: -0.16s; }
        @keyframes typingBounce {
            0%, 80%, 100% { transform: scale(0); }
            40% { transform: scale(1); }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-terracotta-100 selection:text-terracotta-700">

    <!-- ===================================================================== -->
    <!-- 1. COVER / HERO SECTION: FULL POSTER ON PAGE OPEN                    -->
    <!-- ===================================================================== -->
    <section id="poster-cover" class="min-h-screen bg-cream-100 border-b-2 border-cream-300 py-6 sm:py-10 px-4 sm:px-6 lg:px-8 flex flex-col justify-between">
        <div class="max-w-6xl w-full mx-auto space-y-6">

            <!-- Top Action Bar inside Poster Cover -->
            <div class="flex flex-wrap items-center justify-between gap-3 bg-cream-50 border border-cream-300 rounded-2xl px-4 py-3 shadow-xs">
                <div class="flex items-center gap-2 text-xs font-bold text-terracotta-600">
                    <span class="w-2.5 h-2.5 rounded-full bg-terracotta-600"></span>
                    POSTER COVER · 표지 보기
                </div>
                <div class="flex items-center gap-2 flex-wrap">
                    <label class="text-xs font-semibold bg-cream-200 hover:bg-cream-300 text-charcoal-800 px-3 py-1.5 rounded-xl cursor-pointer transition flex items-center gap-1.5">
                        <i data-lucide="image-plus" class="w-3.5 h-3.5 text-slateblue-600"></i>
                        <span>포스터 이미지 파일 불러오기</span>
                        <input type="file" id="poster-image-input" accept="image/*" onchange="handlePosterImageUpload(event)" class="hidden">
                    </label>
                    <button type="button" id="reset-poster-img-btn" onclick="resetPosterImage()" class="hidden text-xs font-semibold bg-terracotta-100 hover:bg-terracotta-600 hover:text-white text-terracotta-700 px-3 py-1.5 rounded-xl transition cursor-pointer">
                        기본 포스터 레이아웃으로 복귀
                    </button>
                    <a href="#chatbot-section" class="text-xs font-bold bg-charcoal-800 hover:bg-charcoal-900 text-white px-3.5 py-1.5 rounded-xl transition flex items-center gap-1.5 shadow-xs">
                        <span>AI 챗봇으로 이동</span>
                        <i data-lucide="arrow-down" class="w-3.5 h-3.5"></i>
                    </a>
                </div>
            </div>

            <!-- Optional Uploaded Image View (Also auto-displays poster.jpg if present in same GitHub folder) -->
            <div id="custom-poster-image-wrap" class="hidden bg-cream-50 border-2 border-cream-300 rounded-3xl p-4 sm:p-6 shadow-md text-center">
                <img id="custom-poster-image" src="" alt="식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까 포스터" class="max-h-[82vh] w-auto mx-auto rounded-2xl shadow-sm object-contain">
            </div>

            <!-- Editorial Poster Canvas -->
            <article id="editorial-poster-card" class="bg-cream-50 border-2 border-cream-300 rounded-3xl p-5 sm:p-8 md:p-10 shadow-md space-y-6">

                <!-- Poster Header -->
                <header class="flex flex-col md:flex-row md:items-end justify-between gap-4 border-b border-cream-300 pb-6">
                    <div>
                        <p class="text-xs sm:text-sm font-bold text-charcoal-800/75 tracking-tight">
                            지속가능한 문제 해결을 위한 데이터 과학 프로젝트
                        </p>
                        <h1 class="text-2xl sm:text-4xl md:text-5xl font-black text-charcoal-900 tracking-tight leading-tight mt-1">
                            식민지 역사는 오늘의 격차에<br class="hidden sm:inline"> 어떤 흔적을 남겼을까
                        </h1>
                        <p class="text-xs sm:text-base font-medium text-charcoal-800/80 mt-2">
                            12개국 33년(1990~2022) 데이터로 본 경제·교육·인프라 격차
                        </p>
                    </div>
                    <div class="bg-cream-100 border border-cream-300 rounded-2xl px-4 py-3 text-xs space-y-1.5 shrink-0">
                        <div class="flex items-center gap-2 font-bold text-terracotta-700">
                            <span class="w-3 h-3 rounded-full bg-terracotta-600 inline-block"></span>
                            식민지 경험국 (7)
                        </div>
                        <div class="flex items-center gap-2 font-bold text-slateblue-700">
                            <span class="w-3 h-3 rounded-full bg-slateblue-600 inline-block"></span>
                            지배국·비식민지국 (5)
                        </div>
                    </div>
                </header>

                <!-- Two-Column Poster Body -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

                    <!-- Left Column (1. 문제 정의, 2. 데이터 수집 & 전처리, 3. 탐색적 데이터 분석) -->
                    <div class="lg:col-span-6 space-y-6">

                        <!-- 1. 문제 정의 -->
                        <div class="bg-mustard-100/80 border-2 border-mustard-500/40 rounded-2xl p-5 space-y-3">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-charcoal-800 text-white text-xs font-black flex items-center justify-center">1</span>
                                <h2 class="text-lg font-black text-charcoal-900">문제 정의</h2>
                            </div>
                            <p class="text-sm font-bold text-charcoal-900">
                                식민 지배는 끝났지만, 나라 사이의 소득·교육 격차는 여전히 크다.
                            </p>
                            <div class="space-y-2 text-xs sm:text-sm">
                                <div class="bg-white/90 border border-cream-300 rounded-xl p-3 flex items-start gap-2.5">
                                    <span class="bg-charcoal-800 text-white font-mono font-bold text-xs px-2 py-0.5 rounded mt-0.5">Q1</span>
                                    <span class="font-medium text-charcoal-900">식민지 경험국과 그렇지 않은 나라의 격차는 얼마나 큰가?</span>
                                </div>
                                <div class="bg-white/90 border border-cream-300 rounded-xl p-3 flex items-start gap-2.5">
                                    <span class="bg-charcoal-800 text-white font-mono font-bold text-xs px-2 py-0.5 rounded mt-0.5">Q2</span>
                                    <span class="font-medium text-charcoal-900">그 격차는 교육·전기 인프라 차이로 얼마나 설명되는가?</span>
                                </div>
                            </div>
                            <div class="bg-white border border-terracotta-500/30 rounded-xl p-3 text-xs sm:text-sm">
                                <span class="font-black text-terracotta-700">목표</span>
                                <span class="text-charcoal-900 font-medium ml-1.5">지속가능한 국제 협력(ODA·공정무역)의 방향을 데이터로 제안한다.</span>
                            </div>
                        </div>

                        <!-- 2. 데이터 수집 & 전처리 -->
                        <div class="bg-mustard-100/50 border-2 border-mustard-500/30 rounded-2xl p-5 space-y-4">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-charcoal-800 text-white text-xs font-black flex items-center justify-center">2</span>
                                <h2 class="text-lg font-black text-charcoal-900">데이터 수집 &amp; 전처리</h2>
                            </div>

                            <div class="bg-white border border-cream-300 rounded-xl p-3.5 text-xs space-y-1.5">
                                <div class="font-black text-charcoal-900 text-sm mb-1">수집 · Our World in Data의 CSV 3종</div>
                                <div class="flex justify-between gap-2 border-b border-cream-200 pb-1">
                                    <span class="font-bold text-charcoal-900">1인당 GDP</span>
                                    <span class="text-charcoal-800/80">Maddison Project Database (달러)</span>
                                </div>
                                <div class="flex justify-between gap-2 border-b border-cream-200 pb-1">
                                    <span class="font-bold text-charcoal-900">평균 교육 연수</span>
                                    <span class="text-charcoal-800/80">성인이 학교에 다닌 평균 기간 (년)</span>
                                </div>
                                <div class="flex justify-between gap-2">
                                    <span class="font-bold text-charcoal-900">전기 접근성</span>
                                    <span class="text-charcoal-800/80">전기를 쓸 수 있는 인구 비율 (%)</span>
                                </div>
                            </div>

                            <div class="space-y-2.5 text-xs">
                                <div>
                                    <div class="font-bold text-slateblue-700 mb-1.5">지배국·비식민지국 5</div>
                                    <div class="flex flex-wrap gap-1.5">
                                        <span class="bg-slateblue-600 text-white font-bold px-3 py-1 rounded-full">영국</span>
                                        <span class="bg-slateblue-600 text-white font-bold px-3 py-1 rounded-full">프랑스</span>
                                        <span class="bg-slateblue-600 text-white font-bold px-3 py-1 rounded-full">네덜란드</span>
                                        <span class="bg-slateblue-600 text-white font-bold px-3 py-1 rounded-full">일본</span>
                                        <span class="bg-slateblue-600 text-white font-bold px-3 py-1 rounded-full">태국</span>
                                    </div>
                                </div>
                                <div>
                                    <div class="font-bold text-terracotta-700 mb-1.5">식민지 경험국 7</div>
                                    <div class="flex flex-wrap gap-1.5">
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">대한민국</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">인도네시아</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">필리핀</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">인도</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">나이지리아</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">가나</span>
                                        <span class="bg-terracotta-600 text-white font-bold px-3 py-1 rounded-full">케냐</span>
                                    </div>
                                </div>
                            </div>

                            <div class="bg-white border border-cream-300 rounded-xl p-3.5 text-xs space-y-1.5">
                                <div class="font-black text-charcoal-900 text-sm mb-1">전처리</div>
                                <p>① 세 파일의 공통 기간인 <strong>1990–2022년</strong>으로 동일</p>
                                <p>② 국가·연도 기준으로 병합 → <strong>12개국 × 33년 = 396행</strong></p>
                                <p>③ 전기 접근성 결측 <strong>23건</strong>(1990년대)은 가장 가까운 연도 값으로 채움</p>
                                <p>④ 식민지 경험 변수 추가, GDP는 <strong>로그(ln)로 변환</strong></p>
                            </div>
                        </div>

                        <!-- 3. 탐색적 데이터 분석 -->
                        <div class="bg-mustard-100/50 border-2 border-mustard-500/30 rounded-2xl p-5 space-y-4">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-charcoal-800 text-white text-xs font-black flex items-center justify-center">3</span>
                                <h2 class="text-lg font-black text-charcoal-900">탐색적 데이터 분석</h2>
                            </div>

                            <div class="grid grid-cols-3 gap-2.5 text-center">
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black text-charcoal-900">3.1배</div>
                                    <div class="text-[11px] font-bold text-charcoal-800/80 mt-0.5">2022년 평균 소득 격차</div>
                                    <div class="text-[10px] font-mono text-charcoal-800/60 mt-0.5">36,366 vs 11,854달러</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-base sm:text-lg font-black text-charcoal-900">5.8 → 3.1배</div>
                                    <div class="text-[11px] font-bold text-charcoal-800/80 mt-0.5">1990 → 2022년 격차</div>
                                    <div class="text-[10px] text-charcoal-800/60 mt-0.5">줄었지만 여전히 큼</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black font-mono text-slateblue-700">r = 0.92</div>
                                    <div class="text-[11px] font-bold text-charcoal-800/80 mt-0.5">교육 연수와 소득의 상관계수</div>
                                    <div class="text-[10px] text-charcoal-800/60 mt-0.5">(2022년)</div>
                                </div>
                            </div>

                            <div class="bg-white border border-cream-300 rounded-xl p-3.5 text-xs space-y-2">
                                <div class="font-black text-charcoal-900">평균 1인당 GDP 추이 (1990–2022) &amp; 2022년 교육·소득 분포</div>
                                <p class="text-charcoal-800/90 leading-relaxed">
                                    지배국·비식민지국 평균은 전 기간에 걸쳐 식민지 경험국 평균보다 높게 유지되며, <strong class="text-terracotta-700">대한민국은 식민지 경험국 중 유일하게 고소득 그룹</strong>(네덜란드·프랑스·일본·영국 수준)에 속합니다.
                                </p>
                            </div>
                        </div>
                    </div>

                    <!-- Right Column (4. 데이터 모델링, 5. 결과 분석 & 결론·한계) -->
                    <div class="lg:col-span-6 space-y-6">

                        <!-- 4. 데이터 모델링 -->
                        <div class="bg-terracotta-100/45 border-2 border-terracotta-600/40 rounded-2xl p-5 space-y-4">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-charcoal-800 text-white text-xs font-black flex items-center justify-center">4</span>
                                <h2 class="text-lg font-black text-charcoal-900">데이터 모델링</h2>
                            </div>
                            <p class="text-xs sm:text-sm text-charcoal-800">
                                회귀·분류·군집 중 <strong>회귀</strong>를 선택했다. 교육·전기 인프라로 소득을 얼마나 설명할 수 있는지 수치로 확인하기 위해서다.
                            </p>

                            <div class="grid grid-cols-2 gap-3 text-xs">
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="font-black text-charcoal-900">학습</div>
                                    <div class="font-mono text-charcoal-800/80 mt-0.5">1990–2015년 · 312행</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="font-black text-charcoal-900">평가</div>
                                    <div class="font-mono text-charcoal-800/80 mt-0.5">2016–2022년 · 84행</div>
                                </div>
                            </div>

                            <div class="bg-charcoal-900 text-cream-50 rounded-2xl p-4 font-mono text-xs sm:text-sm space-y-1 shadow-xs">
                                <div class="font-bold text-white">ln(1인당 GDP) = 5.976</div>
                                <div class="text-mustard-500 font-bold">+ 0.204 × 교육 연수 + 0.0198 × 전기 접근성</div>
                            </div>

                            <div class="grid grid-cols-2 gap-3">
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black text-slateblue-700">+22.6%</div>
                                    <div class="text-xs text-charcoal-800/80 mt-0.5">교육 연수가 1년 길 때 소득</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black text-terracotta-700">+21.9%</div>
                                    <div class="text-xs text-charcoal-800/80 mt-0.5">전기 접근성이 10%p 높을 때 소득</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black font-mono text-charcoal-900">R² 0.82</div>
                                    <div class="text-xs text-charcoal-800/80 mt-0.5">평가 구간의 소득 차이 설명력</div>
                                </div>
                                <div class="bg-white border border-cream-300 rounded-xl p-3">
                                    <div class="text-lg sm:text-xl font-black font-mono text-charcoal-900">39.3%</div>
                                    <div class="text-xs text-charcoal-800/80 mt-0.5">평균 오차율 (개별 금액은 부정확)</div>
                                </div>
                            </div>
                        </div>

                        <!-- 5. 결과 분석 & 결론·한계 -->
                        <div class="bg-mustard-100/50 border-2 border-mustard-500/30 rounded-2xl p-5 space-y-4">
                            <div class="flex items-center gap-2.5">
                                <span class="w-7 h-7 rounded-full bg-charcoal-800 text-white text-xs font-black flex items-center justify-center">5</span>
                                <h2 class="text-lg font-black text-charcoal-900">결과 분석</h2>
                            </div>

                            <!-- 발견 1 -->
                            <div class="bg-white border border-cream-300 rounded-xl p-4 space-y-2.5 text-xs">
                                <div class="flex items-center gap-2">
                                    <span class="bg-charcoal-800 text-white font-bold px-2 py-0.5 rounded">발견 1</span>
                                    <span class="font-black text-charcoal-900 text-sm">격차의 약 3분의 2는 교육·인프라 차이와 겹친다</span>
                                </div>
                                <div class="space-y-1.5">
                                    <div class="flex justify-between font-semibold">
                                        <span>식민지 경험만 볼 때</span>
                                        <span class="font-mono font-bold text-terracotta-700">-82.4%</span>
                                    </div>
                                    <div class="w-full bg-cream-200 h-3 rounded-full overflow-hidden">
                                        <div class="bg-terracotta-600 h-full rounded-full" style="width: 82.4%"></div>
                                    </div>
                                    <div class="flex justify-between font-semibold pt-1">
                                        <span>교육·전기를 감안하면</span>
                                        <span class="font-mono font-bold text-terracotta-700">-44.4%</span>
                                    </div>
                                    <div class="w-full bg-cream-200 h-3 rounded-full overflow-hidden">
                                        <div class="bg-terracotta-500 h-full rounded-full" style="width: 44.4%"></div>
                                    </div>
                                </div>
                                <p class="text-charcoal-800/80 pt-1">
                                    식민지 경험국의 소득이 얼마나 낮은지를 나타낸다. 교육·전기를 감안해도 격차가 남는다.
                                </p>
                            </div>

                            <!-- 발견 2: 2022년 소득 예측 오차 -->
                            <div class="bg-white border border-cream-300 rounded-xl p-4 space-y-2 text-xs">
                                <div class="flex items-center gap-2">
                                    <span class="bg-charcoal-800 text-white font-bold px-2 py-0.5 rounded">발견 2</span>
                                    <span class="font-black text-charcoal-900 text-sm">교육·전기 수준이 같아도 실제 소득은 더 낮다</span>
                                </div>
                                <div class="font-bold text-charcoal-900 pt-1">2022년 소득 예측 오차 (그 나라를 빼고 학습한 모델)</div>
                                <div id="poster-error-bars" class="space-y-1 pt-1">
                                    <!-- Populated by JS -->
                                </div>
                                <p class="text-charcoal-800/80 pt-1">
                                    식민지 경험국 7곳 중 6곳에서 예측이 실제보다 높았다. <strong>대한민국(-8%)</strong>은 교육·인프라 수준만큼 소득이 따라온 사례다.
                                </p>
                            </div>

                            <!-- 결론 · 지속가능한 해결 방향 -->
                            <div class="space-y-2.5 text-xs">
                                <div class="font-black text-charcoal-900 text-sm">결론 · 지속가능한 해결 방향</div>
                                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5">
                                    <div class="bg-white border border-cream-300 rounded-xl p-3">
                                        <div class="font-black text-slateblue-700 mb-1">ODA</div>
                                        <p class="text-charcoal-800/85">격차의 큰 부분이 교육·인프라와 겹치므로 <strong>교육·전력 중심으로 지원</strong>한다.</p>
                                    </div>
                                    <div class="bg-white border border-cream-300 rounded-xl p-3">
                                        <div class="font-black text-terracotta-700 mb-1">공정무역</div>
                                        <p class="text-charcoal-800/85">교육·인프라로 풀리지 않는 격차는 <strong>무역 구조 개선</strong>이 함께 필요하다.</p>
                                    </div>
                                </div>
                                <div class="flex flex-wrap gap-1.5 pt-1">
                                    <span class="bg-terracotta-600 text-white font-bold px-2.5 py-1 rounded text-[11px]">SDG 4 양질의 교육</span>
                                    <span class="bg-mustard-500 text-white font-bold px-2.5 py-1 rounded text-[11px]">SDG 7 깨끗한 에너지</span>
                                    <span class="bg-terracotta-700 text-white font-bold px-2.5 py-1 rounded text-[11px]">SDG 10 불평등 감소</span>
                                </div>
                            </div>

                            <!-- 한계 -->
                            <div class="bg-white border border-cream-300 rounded-xl p-3.5 text-xs space-y-1">
                                <div class="font-black text-charcoal-900">한계</div>
                                <p>• 함께 움직이는 관계일 뿐 인과관계는 아니다.</p>
                                <p>• 12개국은 직접 고른 표본이다. 162개국으로 확인해도 교육 1년당 +24.6%로 비슷했다.</p>
                                <p>• 교육의 질과 전력 품질은 반영하지 못했다.</p>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Poster Footer Source -->
                <footer class="border-t border-cream-300 pt-4 text-[11px] text-charcoal-800/70 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                    <span>출처 Our World in Data · gdp-per-capita-maddison-project-database · years-of-schooling · share-of-the-population-with-access-to-electricity</span>
                    <a href="#chatbot-section" class="font-bold text-terracotta-700 hover:underline shrink-0">↓ 아래 AI 챗봇에서 질문하기</a>
                </footer>
            </article>
        </div>

        <!-- Scroll CTA at Bottom of Cover -->
        <div class="max-w-6xl w-full mx-auto pt-8 pb-2 flex flex-col items-center justify-center text-center">
            <a href="#chatbot-section" class="group inline-flex items-center gap-3 bg-terracotta-600 hover:bg-terracotta-700 text-white font-black text-sm sm:text-base px-7 py-4 rounded-2xl shadow-lg transition transform hover:-translate-y-0.5">
                <i data-lucide="message-square-text" class="w-5 h-5"></i>
                <span>아래로 스크롤하여 AI 챗봇 대화하기</span>
                <i data-lucide="chevron-down" class="w-5 h-5 group-hover:translate-y-0.5 transition-transform"></i>
            </a>
            <span class="text-xs text-charcoal-800/60 mt-2">포스터 데이터(1990–2022, 12개국, 회귀식, 국가별 오차, ODA·공정무역) 기반 질의응답</span>
        </div>
    </section>

    <!-- ===================================================================== -->
    <!-- 2. BELOW-THE-FOLD SECTION: AI DATA CHATBOT                          -->
    <!-- ===================================================================== -->
    <section id="chatbot-section" class="min-h-screen bg-cream-100 py-8 sm:py-12 px-4 sm:px-6 lg:px-8 flex flex-col justify-center">
        <div class="max-w-5xl w-full mx-auto space-y-4">

            <!-- Section Heading -->
            <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
                <div>
                    <span class="text-xs font-bold text-slateblue-700 uppercase tracking-wider">Interactive Data Q&amp;A</span>
                    <h2 class="text-xl sm:text-2xl font-black text-charcoal-900">포스터 데이터 AI 챗봇</h2>
                </div>
                <a href="#poster-cover" class="text-xs font-bold text-charcoal-800 hover:text-terracotta-700 bg-cream-50 border border-cream-300 px-3.5 py-2 rounded-xl inline-flex items-center gap-1.5 self-start sm:self-auto transition">
                    <i data-lucide="arrow-up" class="w-3.5 h-3.5"></i>
                    <span>포스터 표지로 돌아가기</span>
                </a>
            </div>

            <!-- Chat Card -->
            <div class="flex flex-col bg-cream-50 rounded-3xl border-2 border-cream-300 shadow-md h-[76vh] min-h-[560px] overflow-hidden">
                <!-- Chat Header -->
                <div class="bg-charcoal-800 text-cream-50 px-5 py-3.5 flex items-center justify-between shrink-0">
                    <div class="flex items-center gap-3">
                        <div class="w-9 h-9 rounded-xl bg-terracotta-600 flex items-center justify-center text-white shadow-inner">
                            <i data-lucide="bot" class="w-5 h-5"></i>
                        </div>
                        <div>
                            <h3 class="font-bold text-sm sm:text-base leading-tight">포스터 데이터 분석 AI 어시스턴트</h3>
                            <p class="text-xs text-cream-300 flex items-center gap-1.5 mt-0.5">
                                <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
                                12개국 33년(1990–2022) 포스터 데이터 전용 응답
                            </p>
                        </div>
                    </div>
                    <button type="button" onclick="resetChat()" title="대화 초기화" class="text-xs bg-charcoal-900/70 hover:bg-charcoal-900 text-cream-200 px-3 py-1.5 rounded-lg border border-white/10 flex items-center gap-1.5 transition cursor-pointer">
                        <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
                        <span class="hidden sm:inline">초기화</span>
                    </button>
                </div>

                <!-- Chat Messages Stream -->
                <div id="chat-messages" class="flex-1 overflow-y-auto p-4 sm:p-5 space-y-4 bg-cream-100/50">
                    <div class="flex items-start gap-3">
                        <div class="w-8 h-8 rounded-xl bg-terracotta-600 text-white flex items-center justify-center shrink-0 mt-0.5 shadow-xs">
                            <i data-lucide="sparkles" class="w-4 h-4"></i>
                        </div>
                        <div class="bg-white border border-cream-300 rounded-2xl rounded-tl-none p-4 shadow-xs max-w-[88%] text-sm text-charcoal-800 prose-chat">
                            <p class="font-bold text-charcoal-900 text-base mb-1">안녕하세요! 포스터 데이터 AI 챗봇입니다 📊</p>
                            <p>위 표지 포스터 <strong>「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」</strong>의 데이터와 분석 결과만 바탕으로 답변합니다.</p>
                            <ul>
                                <li><strong>데이터 범위</strong>: 12개국(식민지 경험국 7 · 지배국·비식민지국 5), 1990–2022년(396행)</li>
                                <li><strong>주요 지표</strong>: 2022년 3.1배 소득 격차, 상관계수 <code>r = 0.92</code>, 회귀 설명력 <code>R² = 0.82</code></li>
                                <li><strong>포스터 외 질문</strong>: 포스터에 없는 내용은 알지 못한다고 솔직히 안내해 드립니다.</li>
                            </ul>
                        </div>
                    </div>
                </div>

                <!-- Suggested Quick-Question Chips -->
                <div class="px-4 py-2.5 bg-cream-50 border-t border-cream-200 shrink-0">
                    <div class="flex items-center gap-1.5 mb-1.5">
                        <i data-lucide="lightbulb" class="w-3.5 h-3.5 text-mustard-500"></i>
                        <span class="text-[11px] font-bold text-charcoal-800/70">추천 질문</span>
                    </div>
                    <div id="quick-chips" class="flex gap-2 overflow-x-auto pb-1">
                        <button type="button" onclick="sendSuggestedQuestion(this.innerText)" class="shrink-0 text-xs font-medium bg-cream-100 hover:bg-terracotta-100 hover:text-terracotta-700 hover:border-terracotta-500/30 text-charcoal-800 px-3 py-1.5 rounded-full border border-cream-300 transition cursor-pointer">
                            몇년도부터 수집한 데이터야?
                        </button>
                        <button type="button" onclick="sendSuggestedQuestion(this.innerText)" class="shrink-0 text-xs font-medium bg-cream-100 hover:bg-terracotta-100 hover:text-terracotta-700 hover:border-terracotta-500/30 text-charcoal-800 px-3 py-1.5 rounded-full border border-cream-300 transition cursor-pointer">
                            식민지 경험국과 지배국의 소득 격차는 얼마나 되나요?
                        </button>
                        <button type="button" onclick="sendSuggestedQuestion(this.innerText)" class="shrink-0 text-xs font-medium bg-cream-100 hover:bg-terracotta-100 hover:text-terracotta-700 hover:border-terracotta-500/30 text-charcoal-800 px-3 py-1.5 rounded-full border border-cream-300 transition cursor-pointer">
                            회귀분석 모델 식과 R² 값을 설명해줘
                        </button>
                        <button type="button" onclick="sendSuggestedQuestion(this.innerText)" class="shrink-0 text-xs font-medium bg-cream-100 hover:bg-terracotta-100 hover:text-terracotta-700 hover:border-terracotta-500/30 text-charcoal-800 px-3 py-1.5 rounded-full border border-cream-300 transition cursor-pointer">
                            대한민국은 분석 결과에서 어떤 특이점을 보였나요?
                        </button>
                        <button type="button" onclick="sendSuggestedQuestion(this.innerText)" class="shrink-0 text-xs font-medium bg-cream-100 hover:bg-terracotta-100 hover:text-terracotta-700 hover:border-terracotta-500/30 text-charcoal-800 px-3 py-1.5 rounded-full border border-cream-300 transition cursor-pointer">
                            ODA와 공정무역 및 한계점을 알려줘
                        </button>
                    </div>
                </div>

                <!-- Interactive Regression Simulator Drawer -->
                <div id="simulator-drawer" class="hidden bg-cream-100 border-t border-cream-300 px-4 py-3 text-xs shrink-0">
                    <div class="flex items-center justify-between mb-2">
                        <span class="font-bold text-charcoal-900 flex items-center gap-1.5">
                            <i data-lucide="calculator" class="w-3.5 h-3.5 text-terracotta-600"></i>
                            포스터 회귀식 시뮬레이터: <code class="font-mono text-terracotta-700">ln(GDP) = 5.976 + 0.204×교육 + 0.0198×전기</code>
                        </span>
                        <button type="button" onclick="toggleSimulator()" class="text-charcoal-800/60 hover:text-charcoal-900 font-bold cursor-pointer">닫기 ✕</button>
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-center">
                        <div>
                            <label class="flex justify-between font-semibold mb-1">
                                <span>평균 교육 연수</span>
                                <span id="sim-edu-val" class="font-mono text-slateblue-700">10.0년</span>
                            </label>
                            <input type="range" id="sim-edu" min="4" max="15" step="0.5" value="10" oninput="updateSimulator()" class="w-full accent-slateblue-600 cursor-pointer">
                        </div>
                        <div>
                            <label class="flex justify-between font-semibold mb-1">
                                <span>전기 접근성</span>
                                <span id="sim-elec-val" class="font-mono text-terracotta-700">85%</span>
                            </label>
                            <input type="range" id="sim-elec" min="10" max="100" step="1" value="85" oninput="updateSimulator()" class="w-full accent-terracotta-600 cursor-pointer">
                        </div>
                        <div class="bg-white border border-cream-300 rounded-xl px-3 py-2 flex items-center justify-between">
                            <span class="text-charcoal-800/70 font-medium">예측 1인당 GDP</span>
                            <span id="sim-gdp-result" class="font-mono font-black text-sm text-charcoal-900">$16,301</span>
                        </div>
                    </div>
                </div>

                <!-- Input Area -->
                <form id="chat-form" onsubmit="handleFormSubmit(event)" class="p-3 sm:p-4 bg-white border-t border-cream-300 flex items-center gap-2 shrink-0">
                    <button
                        type="button"
                        onclick="toggleSimulator()"
                        title="회귀식 시뮬레이터 열기/닫기"
                        class="bg-cream-100 hover:bg-cream-200 text-charcoal-800 font-bold px-3 py-3 rounded-xl border border-cream-300 flex items-center gap-1 transition cursor-pointer shrink-0 text-xs"
                    >
                        <i data-lucide="calculator" class="w-4 h-4 text-slateblue-600"></i>
                        <span class="hidden md:inline">회귀 계산기</span>
                    </button>
                    <input
                        type="text"
                        id="user-input"
                        placeholder="포스터의 데이터, 국가별 예측 오차, ODA·공정무역 등에 대해 질문하세요..."
                        autocomplete="off"
                        class="flex-1 bg-cream-100 text-charcoal-900 placeholder-charcoal-800/40 text-sm px-4 py-3 rounded-xl border border-cream-300 focus:outline-none focus:ring-2 focus:ring-terracotta-600/40 focus:border-terracotta-600 transition"
                    />
                    <button
                        type="submit"
                        id="send-btn"
                        class="bg-terracotta-600 hover:bg-terracotta-700 disabled:opacity-50 disabled:cursor-not-allowed text-white font-bold px-4 sm:px-5 py-3 rounded-xl shadow-xs flex items-center gap-1.5 transition cursor-pointer shrink-0"
                    >
                        <span class="text-sm hidden sm:inline">전송</span>
                        <i data-lucide="send" class="w-4 h-4"></i>
                    </button>
                </form>
            </div>
        </div>
    </section>

    <!-- Custom Toast Banner -->
    <div id="toast-box" class="fixed bottom-5 right-5 z-50 hidden">
        <div class="bg-charcoal-900 text-white text-xs font-medium px-4 py-3 rounded-xl shadow-lg flex items-center gap-2 border border-white/10">
            <i data-lucide="info" class="w-4 h-4 text-mustard-500"></i>
            <span id="toast-message">알림 메시지</span>
        </div>
    </div>

    <script>
        lucide.createIcons();

        // =========================================================================
        // POSTER DATA & RENDERING FOR COVER SECTION
        // =========================================================================
        const predictionErrorData = [
            { name: '케냐', val: 188, type: 'colony' },
            { name: '필리핀', val: 142, type: 'colony' },
            { name: '가나', val: 108, type: 'colony' },
            { name: '인도', val: 28, type: 'colony' },
            { name: '인도네시아', val: 26, type: 'colony' },
            { name: '영국', val: 18, type: 'ruler' },
            { name: '나이지리아', val: 15, type: 'colony' },
            { name: '일본', val: -1, type: 'ruler' },
            { name: '태국', val: -3, type: 'ruler' },
            { name: '대한민국', val: -8, type: 'colony' },
            { name: '프랑스', val: -25, type: 'ruler' },
            { name: '네덜란드', val: -29, type: 'ruler' },
        ];

        function renderCoverErrorBars() {
            const target = document.getElementById('poster-error-bars');
            if (!target) return;

            const maxPos = 188;
            const maxNeg = 29;

            target.innerHTML = predictionErrorData.map(item => {
                const isPos = item.val >= 0;
                const barColor = item.type === 'colony' ? 'bg-terracotta-600' : 'bg-slateblue-600';
                const textColor = isPos ? 'text-terracotta-700' : 'text-slateblue-700';
                const label = item.val > 0 ? `+${item.val}%` : `${item.val}%`;

                const negWidth = !isPos ? Math.min((Math.abs(item.val) / maxNeg) * 100, 100) : 0;
                const posWidth = isPos ? Math.min((item.val / maxPos) * 100, 100) : 0;

                return `
                    <button type="button" onclick="askFromPoster('${item.name}의 2022년 소득 예측 오차(${label})는 어떤 의미인가요?')" class="w-full flex items-center gap-2 py-0.5 px-1.5 rounded hover:bg-cream-100 transition cursor-pointer text-left">
                        <span class="w-16 font-bold text-charcoal-900 shrink-0">${item.name}</span>
                        <div class="flex-1 flex items-center">
                            <div class="w-1/4 flex justify-end pr-1 border-r border-charcoal-800/20">
                                ${!isPos ? `<div class="${barColor} h-3 rounded-l-sm" style="width:${negWidth}%"></div>` : ''}
                            </div>
                            <div class="w-3/4 flex items-center pl-1">
                                ${isPos ? `<div class="${barColor} h-3 rounded-r-sm" style="width:${posWidth}%"></div>` : ''}
                                <span class="ml-1.5 font-mono text-[11px] font-bold ${textColor}">${label}</span>
                            </div>
                        </div>
                    </button>
                `;
            }).join('');
        }

        function askFromPoster(questionText) {
            const chatSection = document.getElementById('chatbot-section');
            chatSection.scrollIntoView({ behavior: 'smooth' });
            setTimeout(() => {
                processUserQuery(questionText);
            }, 350);
        }

        function handlePosterImageUpload(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                const imgEl = document.getElementById('custom-poster-image');
                const wrapEl = document.getElementById('custom-poster-image-wrap');
                const cardEl = document.getElementById('editorial-poster-card');
                const resetBtn = document.getElementById('reset-poster-img-btn');

                imgEl.src = e.target.result;
                wrapEl.classList.remove('hidden');
                cardEl.classList.add('hidden');
                resetBtn.classList.remove('hidden');
                showToast('포스터 이미지가 표지에 적용되었습니다.');
            };
            reader.readAsDataURL(file);
        }

        function resetPosterImage() {
            document.getElementById('custom-poster-image-wrap').classList.add('hidden');
            document.getElementById('editorial-poster-card').classList.remove('hidden');
            document.getElementById('reset-poster-img-btn').classList.add('hidden');
            document.getElementById('poster-image-input').value = '';
            showToast('기본 포스터 레이아웃으로 돌아왔습니다.');
        }

        // =========================================================================
        // REGRESSION SIMULATOR & SELF-CONTAINED POSTER KNOWLEDGE ENGINE
        // =========================================================================
        function toggleSimulator() {
            const drawer = document.getElementById('simulator-drawer');
            drawer.classList.toggle('hidden');
            updateSimulator();
        }

        function updateSimulator() {
            const edu = parseFloat(document.getElementById('sim-edu').value);
            const elec = parseFloat(document.getElementById('sim-elec').value);
            document.getElementById('sim-edu-val').textContent = `${edu.toFixed(1)}년`;
            document.getElementById('sim-elec-val').textContent = `${elec}%`;

            // ln(1인당 GDP) = 5.976 + 0.204 * 교육연수 + 0.0198 * 전기접근성
            const lnGdp = 5.976 + (0.204 * edu) + (0.0198 * elec);
            const predictedGdp = Math.round(Math.exp(lnGdp));
            document.getElementById('sim-gdp-result').textContent = `$${predictedGdp.toLocaleString()}`;
        }

        function generatePosterOnlyResponse(query) {
            const raw = query.trim();
            const q = raw.toLowerCase().replace(/\s+/g, '');

            const outOfScopePatterns = [
                '몇살', '나이', '생일', '이름이뭐', '누구야', '어디살', '성별', '키가', '몸무게',
                '날씨', '오늘뭐먹', '점심추천', '저녁추천', '주식', '비트코인', '로또', '연예인',
                '게임', '축구', '야구', '영화추천', '노래추천', '사랑해', '심심해', '농담', '개그'
            ];
            const posterDomainKeywords = [
                '포스터', '식민', '지배', '격차', '소득', 'gdp', '교육', '전기', '전력', '인프라',
                '데이터', '수집', '전처리', '결측', '행', '연도', '년도', '1990', '2022', '2015', '2016',
                '기간', '년', '국가', '나라', '12개', '162개', '영국', '프랑스', '네덜란드', '일본', '태국',
                '대한민국', '한국', '인도네시아', '필리핀', '인도', '나이지리아', '가나', '케냐',
                '상관', '0.92', '회귀', '수식', '모델', 'r2', 'r²', '0.82', '설명력', '오차', '39.3',
                '예측', '발견', '82.4', '44.4', '3.1', '5.8', '3분의2', '2/3', 'oda', '원조', '공정무역',
                '무역', 'sdg', '지속가능', '한계', '인과', '질', '품질', '문제', '정의', '목표', '출처', 'maddison', 'ourworld'
            ];

            const hasDomainKeyword = posterDomainKeywords.some(kw => q.includes(kw));
            const isExplicitlyOutOfScope = outOfScopePatterns.some(kw => q.includes(kw));

            if (isExplicitlyOutOfScope || !hasDomainKeyword) {
                return `죄송하지만 해당 질문은 제가 학습한 포스터 **「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」**에 없는 내용이라 알지 못합니다. 😅\n\n` +
                       `포스터에 수록된 **수집 기간·출처, 12개국 데이터, 회귀 모델 수식, 국가별 예측 오차, ODA·공정무역 제언, 연구 한계** 등에 대해서만 답변할 수 있습니다.`;
            }

            if (q.includes('몇년') || q.includes('언제부터') || q.includes('기간') || q.includes('연도') || q.includes('년도') || q.includes('1990') || q.includes('2022')) {
                if (!q.includes('오차') && !q.includes('상관')) {
                    return `### 📅 데이터 수집 기간 및 구성\n\n` +
                           `- **수집 기간**: **1990년부터 2022년까지 총 33년**간 데이터를 수집했습니다.\n` +
                           `- **전체 데이터 규모**: **12개국 × 33년 = 총 396행**으로 병합했습니다.\n` +
                           `- **학습·평가 분할**: 학습 **1990–2015년(312행)**, 평가 **2016–2022년(84행)**입니다.`;
                }
            }

            if (q.includes('결측') || q.includes('전처리') || q.includes('출처') || q.includes('maddison') || q.includes('ourworld') || q.includes('로그')) {
                return `### 🧹 데이터 출처 및 전처리\n\n` +
                       `- **출처**: **Our World in Data**의 CSV 3종 (*1인당 GDP: Maddison Project Database(달러)*, *평균 교육 연수(년)*, *전기 접근성(%)*)\n` +
                       `- **전처리**:\n` +
                       `  1. 공통 기간 **1990–2022년** 통일\n` +
                       `  2. 국가·연도 병합 → **12개국 × 33년 = 396행**\n` +
                       `  3. 전기 접근성 결측 **23건**(1990년대)은 가장 가까운 연도 값으로 채움\n` +
                       `  4. 식민지 경험 변수 추가 및 1인당 GDP **로그(ln) 변환**`;
            }

            const countryDetails = {
                '케냐': { err: '+188%', group: '식민지 경험국', desc: '예측 오차가 **+188%**로 가장 크며, 모델 예측보다 실제 소득이 크게 낮습니다.' },
                '필리핀': { err: '+142%', group: '식민지 경험국', desc: '예측 오차가 **+142%**로 두 번째로 크며, 교육·전기 수준 대비 실제 소득이 낮습니다.' },
                '가나': { err: '+108%', group: '식민지 경험국', desc: '예측 오차가 **+108%**로, 인프라 지원과 함께 무역 구조 개선이 필요한 사례입니다.' },
                '인도': { err: '+28%', group: '식민지 경험국', desc: '예측 오차가 **+28%**이며, 2022년 산점도에서 교육 연수와 1인당 GDP 모두 하위권에 있습니다.' },
                '인도네시아': { err: '+26%', group: '식민지 경험국', desc: '예측 오차가 **+26%**로, 교육·전기 수준 대비 실제 소득이 다소 낮습니다.' },
                '나이지리아': { err: '+15%', group: '식민지 경험국', desc: '예측 오차가 **+15%**이며, 식민지 경험국 7곳 중 예측보다 실제 소득이 낮은 6개국에 포함됩니다.' },
                '영국': { err: '+18%', group: '지배국·비식민지국', desc: '예측 오차가 **+18%**로, 높은 교육·인프라 수준 기준 예측치가 실제 소득보다 높게 나왔습니다.' },
                '일본': { err: '-1%', group: '지배국·비식민지국', desc: '예측 오차가 **-1%**로, 모델 예측과 실제 소득이 거의 일치합니다.' },
                '태국': { err: '-3%', group: '지배국·비식민지국', desc: '비식민지국으로 분류되며 예측 오차는 **-3%**입니다.' },
                '프랑스': { err: '-25%', group: '지배국·비식민지국', desc: '예측 오차가 **-25%**로, 고소득 그룹에 속합니다.' },
                '네덜란드': { err: '-29%', group: '지배국·비식민지국', desc: '예측 오차가 **-29%**로, 12개국 중 1인당 GDP가 가장 높은 최상위권 국가입니다.' }
            };

            for (const [name, info] of Object.entries(countryDetails)) {
                if (q.includes(name)) {
                    return `### 📊 ${name} (${info.group})\n\n` +
                           `- **2022년 소득 예측 오차**: **${info.err}**\n` +
                           `- **설명**: ${info.desc}`;
                }
            }

            if (q.includes('대한민국') || q.includes('한국') || q.includes('특이점') || q.includes('예외')) {
                return `### 🇰🇷 대한민국의 특이점\n\n` +
                       `- **식민지 경험국 7개국 중 유일하게 고소득 그룹**에 속합니다.\n` +
                       `- **2022년 소득 예측 오차는 -8%**로, 다른 식민지 경험국 6곳과 달리 **교육·인프라 수준만큼 실제 소득이 따라온 사례**입니다.`;
            }

            if (q.includes('회귀') || q.includes('수식') || q.includes('모델') || q.includes('r2') || q.includes('r²') || q.includes('설명력') || q.includes('오차율')) {
                return `### 📐 회귀 모델 분석 결과\n\n` +
                       `- **회귀식**: \`ln(1인당 GDP) = 5.976 + 0.204 × 교육 연수 + 0.0198 × 전기 접근성\`\n` +
                       `- **교육 연수 1년 증가 시**: 소득 **+22.6%**\n` +
                       `- **전기 접근성 10%p 증가 시**: 소득 **+21.9%**\n` +
                       `- **평가 구간 설명력**: **R² = 0.82**, **평균 오차율**: **39.3%** (개별 금액은 부정확)`;
            }

            if (q.includes('격차') || q.includes('얼마나') || q.includes('3분의2') || q.includes('2/3') || q.includes('82.4') || q.includes('44.4') || q.includes('상관') || q.includes('0.92') || q.includes('3.1') || q.includes('5.8')) {
                return `### 📉 격차 및 상관관계 분석\n\n` +
                       `- **2022년 평균 소득 격차**: **3.1배** (지배국·비식민지국 평균 **$36,366** vs 식민지 경험국 평균 **$11,854**)\n` +
                       `- **1990 → 2022년 격차**: **5.8배 → 3.1배** (줄었지만 여전히 큼)\n` +
                       `- **2022년 교육 연수와 소득 상관계수**: **r = 0.92**\n` +
                       `- **발견 1**: 격차의 약 **3분의 2**는 교육·인프라 차이와 겹치며, 식민지 경험만 볼 때 **-82.4%**, 교육·전기를 감안하면 **-44.4%**입니다.`;
            }

            if (q.includes('oda') || q.includes('공정무역') || q.includes('결론') || q.includes('해결') || q.includes('sdg') || q.includes('한계')) {
                return `### 🌍 결론(ODA·공정무역·SDGs) 및 한계\n\n` +
                       `- **ODA**: 격차의 큰 부분이 교육·인프라와 겹치므로 **교육·전력 중심 지원**\n` +
                       `- **공정무역**: 교육·인프라로 풀리지 않는 격차 해소를 위한 **무역 구조 개선** 병행\n` +
                       `- **연계 목표**: **SDG 4 (양질의 교육)**, **SDG 7 (깨끗한 에너지)**, **SDG 10 (불평등 감소)**\n` +
                       `- **한계**: ① 상관관계일 뿐 인과관계는 아님 ② 12개국은 직접 고른 표본(162개국 검증 시 교육 1년당 +24.6%) ③ 교육의 질과 전력 품질 미반영`;
            }

            return `### 📌 포스터 핵심 요약\n\n` +
                   `12개국(식민지 경험국 7 · 지배국·비식민지국 5)의 **1990–2022년(33년, 396행)** 데이터 분석 결과, 2022년 평균 소득 격차는 **3.1배**이며, 격차의 약 **2/3**는 교육·전기 인프라와 겹치지만 이를 감안해도 **-44.4%**의 격차가 남습니다. **ODA(교육·전력)**와 **공정무역**이 함께 필요합니다.`;
        }

        let conversationHistory = [];
        let isGenerating = false;

        async function getChatbotResponse(userQuery) {
            await new Promise(resolve => setTimeout(resolve, 250));
            return generatePosterOnlyResponse(userQuery);
        }

        function showToast(msg) {
            const box = document.getElementById('toast-box');
            const text = document.getElementById('toast-message');
            text.textContent = msg;
            box.classList.remove('hidden');
            setTimeout(() => box.classList.add('hidden'), 2800);
        }

        function appendMessage(role, text) {
            const container = document.getElementById('chat-messages');
            const wrapper = document.createElement('div');
            wrapper.className = role === 'user' ? 'flex items-start justify-end gap-2.5' : 'flex items-start gap-3';

            if (role === 'user') {
                wrapper.innerHTML = `
                    <div class="bg-charcoal-800 text-white rounded-2xl rounded-tr-none px-4 py-3 shadow-xs max-w-[85%] text-sm leading-relaxed">
                        ${escapeHtml(text)}
                    </div>
                    <div class="w-8 h-8 rounded-xl bg-slateblue-600 text-white flex items-center justify-center shrink-0 mt-0.5 text-xs font-bold">
                        나
                    </div>
                `;
            } else {
                wrapper.innerHTML = `
                    <div class="w-8 h-8 rounded-xl bg-terracotta-600 text-white flex items-center justify-center shrink-0 mt-0.5 shadow-xs">
                        <i data-lucide="bot" class="w-4 h-4"></i>
                    </div>
                    <div class="bg-white border border-cream-300 rounded-2xl rounded-tl-none p-4 shadow-xs max-w-[88%] text-sm text-charcoal-800 prose-chat">
                        ${marked.parse(text)}
                    </div>
                `;
            }

            container.appendChild(wrapper);
            lucide.createIcons();
            container.scrollTop = container.scrollHeight;
        }

        function showTypingIndicator() {
            const container = document.getElementById('chat-messages');
            const indicator = document.createElement('div');
            indicator.id = 'typing-indicator';
            indicator.className = 'flex items-start gap-3';
            indicator.innerHTML = `
                <div class="w-8 h-8 rounded-xl bg-terracotta-600 text-white flex items-center justify-center shrink-0 mt-0.5">
                    <i data-lucide="bot" class="w-4 h-4"></i>
                </div>
                <div class="bg-white border border-cream-300 rounded-2xl rounded-tl-none px-4 py-3.5 shadow-xs flex items-center gap-1.5">
                    <span class="w-2 h-2 rounded-full bg-terracotta-600 typing-dot"></span>
                    <span class="w-2 h-2 rounded-full bg-terracotta-600 typing-dot"></span>
                    <span class="w-2 h-2 rounded-full bg-terracotta-600 typing-dot"></span>
                </div>
            `;
            container.appendChild(indicator);
            lucide.createIcons();
            container.scrollTop = container.scrollHeight;
        }

        function removeTypingIndicator() {
            const el = document.getElementById('typing-indicator');
            if (el) el.remove();
        }

        function escapeHtml(str) {
            const div = document.createElement('div');
            div.textContent = str;
            return div.innerHTML;
        }

        async function processUserQuery(query) {
            const trimmed = query.trim();
            if (!trimmed || isGenerating) return;

            isGenerating = true;
            const inputEl = document.getElementById('user-input');
            const sendBtn = document.getElementById('send-btn');
            inputEl.value = '';
            sendBtn.disabled = true;

            appendMessage('user', trimmed);
            conversationHistory.push({ role: 'user', parts: [{ text: trimmed }] });

            showTypingIndicator();
            const replyText = await getChatbotResponse(trimmed);
            removeTypingIndicator();

            conversationHistory.push({ role: 'model', parts: [{ text: replyText }] });
            appendMessage('model', replyText);

            isGenerating = false;
            sendBtn.disabled = false;
            inputEl.focus();
        }

        function handleFormSubmit(e) {
            e.preventDefault();
            processUserQuery(document.getElementById('user-input').value);
        }

        function sendSuggestedQuestion(text) {
            processUserQuery(text);
        }

        function resetChat() {
            if (isGenerating) return;
            conversationHistory = [];
            document.getElementById('chat-messages').innerHTML = `
                <div class="flex items-start gap-3">
                    <div class="w-8 h-8 rounded-xl bg-terracotta-600 text-white flex items-center justify-center shrink-0 mt-0.5 shadow-xs">
                        <i data-lucide="sparkles" class="w-4 h-4"></i>
                    </div>
                    <div class="bg-white border border-cream-300 rounded-2xl rounded-tl-none p-4 shadow-xs max-w-[88%] text-sm text-charcoal-800 prose-chat">
                        <p class="font-bold text-charcoal-900 text-base mb-1">대화가 초기화되었습니다 🔄</p>
                        <p>포스터 <strong>「식민지 역사는 오늘의 격차에 어떤 흔적을 남겼을까」</strong>의 데이터에 대해 질문해 주세요!</p>
                    </div>
                </div>
            `;
            lucide.createIcons();
            showToast('대화가 초기화되었습니다.');
        }

        window.addEventListener('DOMContentLoaded', () => {
            renderCoverErrorBars();
            lucide.createIcons();
        });
    </script>
</body>
</html>
