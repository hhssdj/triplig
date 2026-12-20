```html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>트립로그 (TripLog) - 실시간 여행기록 & 포토북 스튜디오</title>

    <!-- PWA 홈 화면 앱 설치 지원 (iOS / Android) -->
    <meta name="theme-color" content="#1E4D3B">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="트립로그">
    <link rel="apple-touch-icon" id="apple-touch-icon" href="">
    <link rel="manifest" id="pwa-manifest-link" href="">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        cream: '#FAF8F5',
                        sand: '#F2EDE4',
                        borderwarm: '#EAE5DD',
                        forest: {
                            DEFAULT: '#1E4D3B',
                            light: '#2B6851',
                            dark: '#15372A'
                        },
                        terracotta: {
                            DEFAULT: '#C86446',
                            light: '#DB7B5E',
                            dark: '#A84E34'
                        },
                        charcoal: '#23272A'
                    },
                    fontFamily: {
                        sans: ['"Noto Sans KR"', 'sans-serif'],
                        serif: ['"Noto Serif KR"', 'serif']
                    }
                }
            }
        }
    </script>

    <!-- Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;600;700&family=Noto+Serif+KR:wght@400;600;700&display=swap" rel="stylesheet">

    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <!-- Leaflet.js (Map) -->
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
    <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

    <style>
        body {
            background-color: #FAF8F5;
            color: #23272A;
            font-family: 'Noto Sans KR', sans-serif;
            -webkit-font-smoothing: antialiased;
        }

        /* 커스텀 스크롤바 */
        ::-webkit-scrollbar { width: 6px; height: 6px; }
        ::-webkit-scrollbar-track { background: #FAF8F5; }
        ::-webkit-scrollbar-thumb { background: #D8D0C5; border-radius: 9999px; }

        /* Leaflet 번호 마커 */
        .custom-numbered-marker {
            background-color: #1E4D3B;
            color: #FFFFFF;
            border: 2.5px solid #FFFFFF;
            border-radius: 9999px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            font-size: 13px;
            box-shadow: 0 3px 8px rgba(0, 0, 0, 0.28);
        }

        /* Leaflet 상시 지명 라벨 (원어 + 괄호 한글 번역) */
        .custom-place-tooltip {
            background: rgba(255, 255, 255, 0.96) !important;
            border: 1px solid #EAE5DD !important;
            border-radius: 9999px !important;
            box-shadow: 0 3px 10px rgba(30, 77, 59, 0.16) !important;
            padding: 4px 10px !important;
            color: #23272A !important;
            font-family: 'Noto Sans KR', sans-serif !important;
            font-size: 12px !important;
            line-height: 1.3 !important;
            white-space: nowrap;
        }
        .custom-place-tooltip::before {
            border-right-color: rgba(255, 255, 255, 0.96) !important;
        }
        .place-orig {
            font-weight: 700;
            color: #1E4D3B;
        }
        .place-ko {
            font-weight: 600;
            color: #C86446;
            margin-left: 3px;
        }

        /* 포토북 테마 스타일 */
        .book-theme-essay {
            background-color: #FFFDF9;
            font-family: 'Noto Serif KR', serif;
            color: #23272A;
        }
        .book-theme-magazine {
            background-color: #FFFFFF;
            font-family: 'Noto Sans KR', sans-serif;
            color: #1A1A1A;
        }
        .book-theme-classic {
            background-color: #F6F1E7;
            font-family: 'Noto Serif KR', serif;
            color: #2C241E;
        }

        /* 인쇄 / PDF 저장 전용 스타일 */
        @media print {
            body { background: #FFFFFF !important; }
            .no-print { display: none !important; }
            #print-book-container {
                display: block !important;
            }
            .print-page {
                page-break-after: always;
                break-after: page;
                width: 100%;
                min-height: 92vh;
                padding: 36px;
                box-sizing: border-box;
                display: flex;
                flex-direction: column;
                justify-content: center;
                border: none !important;
                box-shadow: none !important;
            }
            .print-page:last-child {
                page-break-after: auto;
                break-after: auto;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col">

    <!-- ================= 토스트 알림 ================= -->
    <div id="toast-container" class="no-print fixed bottom-5 right-5 z-[100] flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

    <!-- ================= PIN 잠금 오버레이 ================= -->
    <div id="pin-overlay" class="no-print hidden fixed inset-0 z-[90] bg-forest/95 backdrop-blur-md flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl p-7 max-w-xs w-full shadow-2xl text-center border border-borderwarm">
            <div class="w-12 h-12 rounded-2xl bg-forest/10 text-forest flex items-center justify-center mx-auto mb-3">
                <i data-lucide="lock" class="w-6 h-6"></i>
            </div>
            <h2 id="pin-modal-title" class="font-serif font-bold text-xl text-forest mb-1">프라이버시 잠금</h2>
            <p id="pin-modal-desc" class="text-xs text-gray-500 mb-5">4자리 PIN 번호를 입력해 주세요.</p>

            <div class="flex justify-center gap-3 mb-6" id="pin-dots">
                <div class="w-3.5 h-3.5 rounded-full border-2 border-forest/40 transition"></div>
                <div class="w-3.5 h-3.5 rounded-full border-2 border-forest/40 transition"></div>
                <div class="w-3.5 h-3.5 rounded-full border-2 border-forest/40 transition"></div>
                <div class="w-3.5 h-3.5 rounded-full border-2 border-forest/40 transition"></div>
            </div>

            <div class="grid grid-cols-3 gap-2.5 mb-4">
                <button onclick="pressPinKey('1')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">1</button>
                <button onclick="pressPinKey('2')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">2</button>
                <button onclick="pressPinKey('3')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">3</button>
                <button onclick="pressPinKey('4')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">4</button>
                <button onclick="pressPinKey('5')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">5</button>
                <button onclick="pressPinKey('6')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">6</button>
                <button onclick="pressPinKey('7')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">7</button>
                <button onclick="pressPinKey('8')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">8</button>
                <button onclick="pressPinKey('9')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">9</button>
                <button onclick="clearPinInput()" class="h-12 rounded-xl bg-sand/70 hover:bg-sand text-xs font-semibold text-gray-600 transition">초기화</button>
                <button onclick="pressPinKey('0')" class="h-12 rounded-xl bg-cream hover:bg-sand font-semibold text-lg text-charcoal transition">0</button>
                <button onclick="backspacePin()" class="h-12 rounded-xl bg-sand/70 hover:bg-sand flex items-center justify-center text-gray-700 transition">
                    <i data-lucide="delete" class="w-5 h-5"></i>
                </button>
            </div>
            <button id="pin-cancel-btn" onclick="closePinModal()" class="hidden w-full py-2 text-xs text-gray-500 hover:text-charcoal font-medium">취소</button>
        </div>
    </div>

    <!-- ================= 새 여행 만들기 모달 ================= -->
    <div id="new-trip-modal" class="no-print hidden fixed inset-0 z-[80] bg-black/40 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl p-6 max-w-md w-full shadow-xl border border-borderwarm">
            <div class="flex items-center justify-between mb-4">
                <h3 class="font-serif font-bold text-lg text-forest">새 여행 만들기</h3>
                <button onclick="closeNewTripModal()" class="p-1.5 rounded-lg hover:bg-sand text-gray-500"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <form onsubmit="createNewTrip(event)" class="space-y-3.5">
                <div>
                    <label class="block text-xs font-semibold text-gray-600 mb-1">여행 제목 *</label>
                    <input type="text" id="new-trip-title" required placeholder="예: 2026 파리 & 스위스 여름 휴가" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                </div>
                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">시작일</label>
                        <input type="date" id="new-trip-start" required class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">종료일</label>
                        <input type="date" id="new-trip-end" required class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                    </div>
                </div>
                <div>
                    <label class="block text-xs font-semibold text-gray-600 mb-1">총 예산 (원화 기준)</label>
                    <input type="number" id="new-trip-budget" value="1500000" min="0" step="10000" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                </div>
                <div class="flex justify-end gap-2 pt-2">
                    <button type="button" onclick="closeNewTripModal()" class="px-4 py-2 rounded-xl bg-sand text-sm font-medium text-gray-700 hover:bg-borderwarm transition">취소</button>
                    <button type="submit" class="px-5 py-2 rounded-xl bg-forest text-white text-sm font-semibold hover:bg-forest-light transition">여행 시작하기</button>
                </div>
            </form>
        </div>
    </div>

    <!-- ================= 미니 지도 위치 찍기 모달 ================= -->
    <div id="map-picker-modal" class="no-print hidden fixed inset-0 z-[80] bg-black/40 backdrop-blur-xs flex items-center justify-center p-4">
        <div class="bg-white rounded-2xl p-5 max-w-lg w-full shadow-xl border border-borderwarm">
            <div class="flex items-center justify-between mb-3">
                <div>
                    <h3 class="font-serif font-bold text-base text-forest">지도에서 위치 찍기</h3>
                    <p class="text-xs text-gray-500">지도를 클릭하면 좌표와 지명이 자동으로 입력됩니다.</p>
                </div>
                <button onclick="closeMapPicker()" class="p-1.5 rounded-lg hover:bg-sand text-gray-500"><i data-lucide="x" class="w-5 h-5"></i></button>
            </div>
            <div id="picker-map" class="w-full h-72 rounded-xl border border-borderwarm mb-3 z-10"></div>
            <div class="flex items-center justify-between gap-2">
                <span id="picker-coords-label" class="text-xs font-mono text-gray-600">지도를 클릭해 위치를 선택하세요</span>
                <div class="flex gap-2">
                    <button onclick="closeMapPicker()" class="px-3.5 py-2 rounded-xl bg-sand text-xs font-semibold text-gray-700">취소</button>
                    <button onclick="confirmMapPicker()" class="px-4 py-2 rounded-xl bg-forest text-white text-xs font-semibold hover:bg-forest-light">위치 적용</button>
                </div>
            </div>
        </div>
    </div>

    <!-- ================= 사진 크게 보기 (라이트박스 모달) ================= -->
    <div id="photo-lightbox-modal" class="no-print hidden fixed inset-0 z-[85] bg-black/80 backdrop-blur-xs flex items-center justify-center p-4" onclick="if(event.target===this) closePhotoLightbox()">
        <div class="bg-white rounded-3xl overflow-hidden max-w-2xl w-full shadow-2xl border border-borderwarm">
            <div class="relative bg-charcoal flex items-center justify-center max-h-[60vh] overflow-hidden">
                <img id="lightbox-img" src="" alt="앨범 사진" class="max-h-[60vh] w-auto object-contain">
                <button onclick="closePhotoLightbox()" class="absolute top-3 right-3 p-2 rounded-full bg-black/60 hover:bg-black text-white transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>
            <div class="p-5">
                <div class="flex flex-wrap items-start justify-between gap-3 mb-3">
                    <div>
                        <div class="flex items-center gap-2 mb-1">
                            <span id="lightbox-badge" class="px-2 py-0.5 rounded-md text-[11px] font-semibold bg-forest/10 text-forest">앨범</span>
                            <span id="lightbox-date" class="text-xs font-mono text-gray-500"></span>
                        </div>
                        <h4 id="lightbox-location" class="font-bold text-base text-charcoal"></h4>
                    </div>
                    <div class="flex flex-wrap items-center gap-2">
                        <button id="lightbox-promote-btn" onclick="promoteSnapToTimeline()" class="hidden px-3 py-1.5 rounded-xl bg-forest/10 hover:bg-forest hover:text-white text-forest text-xs font-semibold transition flex items-center gap-1">
                            <i data-lucide="clock" class="w-3.5 h-3.5"></i> 타임라인에 등록
                        </button>
                        <button onclick="downloadLightboxPhoto()" class="px-3 py-1.5 rounded-xl bg-sand hover:bg-borderwarm text-charcoal text-xs font-semibold transition flex items-center gap-1">
                            <i data-lucide="download" class="w-3.5 h-3.5"></i> 저장
                        </button>
                        <button onclick="deleteLightboxPhoto()" class="px-3 py-1.5 rounded-xl bg-red-50 hover:bg-red-100 text-red-600 text-xs font-semibold transition flex items-center gap-1">
                            <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> 삭제
                        </button>
                    </div>
                </div>
                <p id="lightbox-note" class="text-sm text-gray-600 leading-relaxed whitespace-pre-line"></p>
            </div>
        </div>
    </div>

    <!-- ================= 상단 헤더 ================= -->
    <header class="no-print sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-borderwarm">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- 브랜드 -->
            <div class="flex items-center gap-2.5">
                <div class="w-9 h-9 rounded-xl bg-forest text-white flex items-center justify-center shadow-sm">
                    <i data-lucide="compass" class="w-5 h-5"></i>
                </div>
                <div>
                    <h1 class="font-serif font-bold text-lg text-forest leading-tight">트립로그 <span class="font-sans font-normal text-xs text-terracotta">TripLog</span></h1>
                    <p class="text-[11px] text-gray-500 hidden sm:block">나만의 실시간 여행기록 & 포토북 스튜디오</p>
                </div>
            </div>

            <!-- 여행 선택 & 액션 -->
            <div class="flex flex-wrap items-center gap-2">
                <select id="trip-selector" onchange="selectTrip(this.value)" class="px-3 py-2 rounded-xl border border-borderwarm bg-cream text-xs sm:text-sm font-semibold text-charcoal focus:outline-none focus:ring-2 focus:ring-forest/30 max-w-[180px] sm:max-w-[230px]">
                    <!-- JS 렌더링 -->
                </select>
                <button onclick="openNewTripModal()" class="p-2 rounded-xl bg-sand hover:bg-borderwarm text-forest transition" title="새 여행 만들기">
                    <i data-lucide="plus" class="w-4 h-4"></i>
                </button>
                <button onclick="loadSampleTrip()" class="px-3 py-2 rounded-xl bg-terracotta/10 hover:bg-terracotta hover:text-white text-terracotta border border-terracotta/30 text-xs font-semibold transition flex items-center gap-1.5">
                    <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                    <span>교토 예시 여행 불러오기</span>
                </button>
                <button id="header-security-pill" onclick="switchTab('security')" class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl bg-forest/10 hover:bg-forest/15 text-forest border border-forest/20 text-[11px] font-semibold transition" title="보안 및 암호화 설정 보기">
                    <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                    <span id="header-security-pill-text">AES-256 로컬암호화</span>
                </button>
                <button id="header-lock-btn" onclick="lockApp()" class="hidden p-2 rounded-xl bg-forest text-white hover:bg-forest-light transition" title="화면 잠금">
                    <i data-lucide="lock" class="w-4 h-4"></i>
                </button>
            </div>
        </div>
        <!-- 탭 네비게이션 -->
        <nav class="max-w-6xl mx-auto px-4 flex items-center gap-1 overflow-x-auto border-t border-borderwarm/60">
            <button onclick="switchTab('timeline')" data-tab="timeline" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-forest text-forest flex items-center gap-1.5 transition">
                <i data-lucide="clock" class="w-4 h-4"></i> 타임라인
            </button>
            <button onclick="switchTab('album')" data-tab="album" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-gray-500 hover:text-forest flex items-center gap-1.5 transition">
                <i data-lucide="camera" class="w-4 h-4"></i> 사진 & 앨범
            </button>
            <button onclick="switchTab('map')" data-tab="map" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-gray-500 hover:text-forest flex items-center gap-1.5 transition">
                <i data-lucide="map" class="w-4 h-4"></i> 이동 경로 지도
            </button>
            <button onclick="switchTab('budget')" data-tab="budget" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-gray-500 hover:text-forest flex items-center gap-1.5 transition">
                <i data-lucide="wallet" class="w-4 h-4"></i> 여행 가계부
            </button>
            <button onclick="switchTab('book')" data-tab="book" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-gray-500 hover:text-forest flex items-center gap-1.5 transition">
                <i data-lucide="book-open" class="w-4 h-4"></i> 포토북 스튜디오
            </button>
            <button onclick="switchTab('security')" data-tab="security" class="tab-btn shrink-0 px-4 py-3 text-xs sm:text-sm font-semibold border-b-2 border-transparent text-gray-500 hover:text-forest flex items-center gap-1.5 transition">
                <i data-lucide="shield-check" class="w-4 h-4"></i> 보안 & 백업
            </button>
        </nav>
    </header>

    <!-- ================= 메인 콘텐츠 ================= -->
    <main class="no-print flex-1 max-w-6xl w-full mx-auto px-4 py-6">

        <!-- 여행 없음 안내 상태 -->
        <div id="empty-trip-state" class="hidden bg-white rounded-3xl p-10 text-center border border-borderwarm shadow-xs my-8">
            <div class="w-16 h-16 rounded-2xl bg-forest/10 text-forest flex items-center justify-center mx-auto mb-4">
                <i data-lucide="map-pinned" class="w-8 h-8"></i>
            </div>
            <h2 class="font-serif font-bold text-2xl text-forest mb-2">첫 번째 여행 기록을 시작해 보세요</h2>
            <p class="text-sm text-gray-500 max-w-md mx-auto mb-6">사진과 위치, 가계부를 실시간으로 기록하고 단 한 번의 클릭으로 나만의 여행 포토북을 완성할 수 있습니다.</p>
            <div class="flex flex-wrap justify-center gap-3">
                <button onclick="loadSampleTrip()" class="px-5 py-3 rounded-xl bg-terracotta text-white text-sm font-semibold hover:bg-terracotta-dark transition flex items-center gap-2 shadow-sm">
                    <i data-lucide="sparkles" class="w-4 h-4"></i> 교토 예시 여행 불러오기
                </button>
                <button onclick="openNewTripModal()" class="px-5 py-3 rounded-xl bg-forest text-white text-sm font-semibold hover:bg-forest-light transition flex items-center gap-2 shadow-sm">
                    <i data-lucide="plus" class="w-4 h-4"></i> 새 여행 만들기
                </button>
            </div>
        </div>

        <!-- ================= TAB 1: 타임라인 ================= -->
        <section id="tab-timeline" class="tab-content grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- 왼쪽: 기록 작성 폼 -->
            <div class="lg:col-span-5">
                <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs sticky top-32">
                    <div class="flex items-center justify-between mb-4">
                        <h3 id="entry-form-title" class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                            <i data-lucide="pen-line" class="w-5 h-5"></i> 새 순간 기록하기
                        </h3>
                        <button id="entry-cancel-edit" onclick="resetEntryForm()" class="hidden text-xs text-gray-500 hover:text-terracotta font-semibold">수정 취소</button>
                    </div>

                    <form onsubmit="saveEntry(event)" class="space-y-3.5">
                        <input type="hidden" id="entry-edit-id">

                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">장소명 * <span class="font-normal text-[11px] text-terracotta">(외국어 입력 시 지도에서 한글 자동 번역)</span></label>
                            <input type="text" id="entry-location" required placeholder="예: Kiyomizu-dera 또는 에펠탑" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">날짜 및 시간 *</label>
                            <input type="datetime-local" id="entry-datetime" required class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                        </div>

                        <!-- 위치 연동 -->
                        <div class="p-3 rounded-xl bg-cream border border-borderwarm space-y-2">
                            <div class="flex items-center justify-between">
                                <span class="text-xs font-semibold text-gray-600">위치 좌표 (지도 경로 연동)</span>
                                <div class="flex gap-1.5">
                                    <button type="button" onclick="getCurrentGPS()" class="px-2.5 py-1.5 rounded-lg bg-white border border-borderwarm hover:border-forest text-[11px] font-semibold text-forest flex items-center gap-1 transition">
                                        <i data-lucide="locate-fixed" class="w-3.5 h-3.5"></i> 현재 GPS 가져오기
                                    </button>
                                    <button type="button" onclick="openMapPicker()" class="px-2.5 py-1.5 rounded-lg bg-forest text-white hover:bg-forest-light text-[11px] font-semibold flex items-center gap-1 transition">
                                        <i data-lucide="map-pin" class="w-3.5 h-3.5"></i> 지도에서 위치 찍기
                                    </button>
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-2">
                                <input type="number" step="any" id="entry-lat" placeholder="위도 (Lat)" class="px-3 py-1.5 rounded-lg border border-borderwarm bg-white text-xs font-mono">
                                <input type="number" step="any" id="entry-lng" placeholder="경도 (Lng)" class="px-3 py-1.5 rounded-lg border border-borderwarm bg-white text-xs font-mono">
                            </div>
                        </div>

                        <!-- 사진 업로드 -->
                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">사진 첨부 (자동 리사이징/압축)</label>
                            <label class="flex items-center justify-center gap-2 w-full py-2.5 px-3 rounded-xl border border-dashed border-forest/40 bg-cream hover:bg-sand/60 cursor-pointer text-xs font-semibold text-forest transition">
                                <i data-lucide="image-plus" class="w-4 h-4"></i>
                                <span id="entry-photo-label">사진 선택하기</span>
                                <input type="file" id="entry-photo-input" accept="image/*" onchange="handlePhotoUpload(event)" class="hidden">
                            </label>
                            <div id="entry-photo-preview-wrap" class="hidden relative mt-2">
                                <img id="entry-photo-preview" src="" alt="미리보기" class="w-full h-40 object-cover rounded-xl border border-borderwarm">
                                <button type="button" onclick="removeUploadedPhoto()" class="absolute top-2 right-2 p-1.5 rounded-full bg-black/60 text-white hover:bg-black transition">
                                    <i data-lucide="x" class="w-3.5 h-3.5"></i>
                                </button>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-semibold text-gray-600 mb-1">여행 메모 *</label>
                            <textarea id="entry-note" rows="3" required placeholder="이곳에서의 느낌, 맛본 음식, 기억하고 싶은 장면을 남겨보세요." class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30"></textarea>
                        </div>

                        <button type="submit" class="w-full py-3 rounded-xl bg-forest hover:bg-forest-light text-white font-semibold text-sm transition shadow-sm flex items-center justify-center gap-2">
                            <i data-lucide="check-circle-2" class="w-4 h-4"></i>
                            <span id="entry-submit-label">타임라인에 기록 저장</span>
                        </button>
                    </form>
                </div>
            </div>

            <!-- 오른쪽: 타임라인 피드 -->
            <div class="lg:col-span-7 space-y-4">
                <div class="flex items-center justify-between">
                    <h3 class="font-serif font-bold text-lg text-forest">여행 타임라인 <span id="timeline-count" class="text-sm font-sans font-normal text-gray-500">(0)</span></h3>
                </div>
                <div id="timeline-feed" class="space-y-4">
                    <!-- JS 렌더링 -->
                </div>
            </div>
        </section>

        <!-- ================= TAB: 사진 찍기 & 여행 앨범 ================= -->
        <section id="tab-album" class="tab-content hidden grid grid-cols-1 lg:grid-cols-12 gap-6">
            <!-- 왼쪽: 실시간 사진 찍기 & 업로드 스튜디오 -->
            <div class="lg:col-span-5">
                <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs sticky top-32 space-y-4">
                    <div class="flex items-center justify-between">
                        <div>
                            <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                                <i data-lucide="camera" class="w-5 h-5"></i> 사진 찍기 & 올리기
                            </h3>
                            <p class="text-[11px] text-gray-500 mt-0.5">촬영하거나 불러온 사진은 오른쪽 여행 앨범에 즉시 저장됩니다.</p>
                        </div>
                    </div>

                    <!-- 실시간 카메라 뷰파인더 -->
                    <div class="relative rounded-2xl overflow-hidden bg-charcoal aspect-[4/3] flex items-center justify-center border border-borderwarm">
                        <video id="camera-video" autoplay playsinline muted class="hidden w-full h-full object-cover"></video>
                        <div id="camera-placeholder" class="text-center p-5 text-white/80">
                            <div class="w-12 h-12 rounded-2xl bg-white/10 flex items-center justify-center mx-auto mb-2.5">
                                <i data-lucide="aperture" class="w-6 h-6 text-terracotta-light"></i>
                            </div>
                            <p class="text-xs font-semibold mb-1">카메라를 켜서 바로 촬영해 보세요</p>
                            <p class="text-[11px] text-white/60">또는 아래 버튼으로 휴대폰 카메라·갤러리를 바로 열 수 있습니다.</p>
                        </div>

                        <!-- 라이브 카메라 켜졌을 때 오버레이 컨트롤 -->
                        <div id="camera-live-controls" class="hidden absolute bottom-3 inset-x-3 flex items-center justify-between">
                            <button type="button" onclick="flipCamera()" class="p-2.5 rounded-full bg-black/55 hover:bg-black/80 text-white backdrop-blur-xs transition" title="전/후면 카메라 전환">
                                <i data-lucide="refresh-cw" class="w-4 h-4"></i>
                            </button>
                            <button type="button" onclick="captureCameraPhoto()" class="w-14 h-14 rounded-full bg-white border-4 border-terracotta shadow-lg hover:scale-105 active:scale-95 transition flex items-center justify-center" title="사진 촬영">
                                <span class="w-10 h-10 rounded-full bg-terracotta"></span>
                            </button>
                            <button type="button" onclick="stopLiveCamera()" class="p-2.5 rounded-full bg-black/55 hover:bg-black/80 text-white backdrop-blur-xs transition" title="카메라 끄기">
                                <i data-lucide="video-off" class="w-4 h-4"></i>
                            </button>
                        </div>
                    </div>

                    <!-- 촬영 / 파일 선택 액션 버튼 3종 -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
                        <button type="button" id="btn-toggle-camera" onclick="toggleLiveCamera()" class="py-2.5 px-3 rounded-xl bg-forest hover:bg-forest-light text-white text-xs font-semibold transition flex items-center justify-center gap-1.5">
                            <i data-lucide="video" class="w-4 h-4"></i> <span>라이브 카메라</span>
                        </button>
                        <label class="py-2.5 px-3 rounded-xl bg-terracotta hover:bg-terracotta-dark text-white text-xs font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer">
                            <i data-lucide="camera" class="w-4 h-4"></i> <span>바로 찍기</span>
                            <input type="file" accept="image/*" capture="environment" onchange="handleAlbumFileUpload(event)" class="hidden">
                        </label>
                        <label class="py-2.5 px-3 rounded-xl bg-sand hover:bg-borderwarm text-forest text-xs font-semibold transition flex items-center justify-center gap-1.5 cursor-pointer">
                            <i data-lucide="images" class="w-4 h-4"></i> <span>앨범 불러오기</span>
                            <input type="file" accept="image/*" multiple onchange="handleAlbumFileUpload(event)" class="hidden">
                        </label>
                    </div>

                    <!-- 사진 정보 입력 (선택) -->
                    <div class="p-3.5 rounded-xl bg-cream border border-borderwarm space-y-2.5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-semibold text-forest">촬영/업로드 시 함께 저장할 정보 (선택)</span>
                            <button type="button" onclick="getAlbumGPS()" class="px-2.5 py-1 rounded-lg bg-white border border-borderwarm hover:border-forest text-[11px] font-semibold text-forest flex items-center gap-1 transition">
                                <i data-lucide="locate-fixed" class="w-3 h-3"></i> 현재 GPS
                            </button>
                        </div>
                        <input type="text" id="album-location" placeholder="장소명 (예: Arashiyama 또는 카페 이름)" class="w-full px-3 py-2 rounded-lg border border-borderwarm bg-white text-xs focus:outline-none focus:ring-2 focus:ring-forest/30">
                        <input type="text" id="album-caption" placeholder="한 줄 메모 (비워두면 사진만 깔끔하게 저장됩니다)" class="w-full px-3 py-2 rounded-lg border border-borderwarm bg-white text-xs focus:outline-none focus:ring-2 focus:ring-forest/30">
                        <input type="hidden" id="album-lat">
                        <input type="hidden" id="album-lng">
                        <label class="flex items-center gap-2 pt-1 cursor-pointer select-none">
                            <input type="checkbox" id="album-sync-timeline" checked class="accent-forest w-4 h-4 rounded">
                            <span class="text-xs font-medium text-charcoal">타임라인 & 지도 경로에도 함께 기록하기</span>
                        </label>
                    </div>
                </div>
            </div>

            <!-- 오른쪽: 여행 포토 앨범 갤러리 -->
            <div class="lg:col-span-7 space-y-4">
                <div class="bg-white rounded-2xl p-4 sm:p-5 border border-borderwarm shadow-xs">
                    <div class="flex flex-wrap items-center justify-between gap-3 mb-4">
                        <div>
                            <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                                <i data-lucide="layout-grid" class="w-5 h-5"></i> 여행 앨범
                                <span id="album-total-count" class="text-sm font-sans font-semibold text-terracotta">(0장)</span>
                            </h3>
                            <p class="text-xs text-gray-500 mt-0.5">타임라인 기록 사진과 직접 찍은 스냅 사진이 한곳에 모입니다.</p>
                        </div>
                        <div class="flex items-center gap-1.5 bg-cream p-1 rounded-xl border border-borderwarm">
                            <button onclick="setAlbumFilter('all')" data-album-filter="all" class="album-filter-btn px-3 py-1.5 rounded-lg text-xs font-semibold bg-forest text-white transition">전체</button>
                            <button onclick="setAlbumFilter('timeline')" data-album-filter="timeline" class="album-filter-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-gray-600 hover:text-forest transition">타임라인</button>
                            <button onclick="setAlbumFilter('snap')" data-album-filter="snap" class="album-filter-btn px-3 py-1.5 rounded-lg text-xs font-semibold text-gray-600 hover:text-forest transition">스냅 앨범</button>
                        </div>
                    </div>

                    <div id="album-photo-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                        <!-- JS 렌더링 -->
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= TAB 2: 이동 경로 지도 ================= -->
        <section id="tab-map" class="tab-content hidden">
            <div class="bg-white rounded-2xl p-4 sm:p-5 border border-borderwarm shadow-xs">
                <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3 mb-4">
                    <div>
                        <div class="flex items-center gap-2 flex-wrap">
                            <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                                <i data-lucide="route" class="w-5 h-5"></i> 이동 경로 지도
                            </h3>
                            <span id="map-translating-badge" class="hidden items-center gap-1.5 px-2.5 py-1 rounded-full bg-amber-50 border border-amber-200 text-[11px] font-semibold text-amber-800">
                                <span class="w-2 h-2 rounded-full bg-amber-500 animate-ping"></span>
                                지명 한글 번역 중...
                            </span>
                        </div>
                        <p class="text-xs text-gray-500 mt-0.5">외국어 지명은 지도 위에 <strong class="text-forest">원어 지명 <span class="text-terracotta">(한글 번역)</span></strong> 형식으로 자동 표시됩니다.</p>
                    </div>

                    <div class="flex flex-wrap items-center gap-2">
                        <label class="inline-flex items-center gap-2 px-3 py-1.5 rounded-xl bg-cream border border-borderwarm text-xs font-semibold text-charcoal cursor-pointer select-none">
                            <input type="checkbox" id="toggle-map-labels" checked onchange="toggleMapLabels(this.checked)" class="accent-forest w-3.5 h-3.5 rounded">
                            <span>지명 라벨 표시</span>
                        </label>
                        <div class="px-3 py-1.5 rounded-xl bg-sand border border-borderwarm text-xs font-semibold text-forest">
                            총 이동 거리: <span id="map-total-distance" class="text-terracotta">0.0 km</span>
                        </div>
                        <button onclick="fitMapToBounds()" class="px-3 py-1.5 rounded-xl bg-forest text-white text-xs font-semibold hover:bg-forest-light transition flex items-center gap-1.5">
                            <i data-lucide="maximize-2" class="w-3.5 h-3.5"></i> 전체 보기
                        </button>
                    </div>
                </div>

                <!-- Leaflet 지도 -->
                <div id="route-map" class="w-full h-[440px] sm:h-[520px] rounded-2xl border border-borderwarm z-10"></div>

                <!-- 하단 시간순 경로 리스트 -->
                <div class="mt-5">
                    <h4 class="text-xs font-bold text-gray-500 uppercase tracking-wider mb-2.5">시간순 이동 경로</h4>
                    <div id="map-stops-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5">
                        <!-- JS 렌더링 -->
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= TAB 3: 여행 가계부 ================= -->
        <section id="tab-budget" class="tab-content hidden space-y-6">
            <!-- 상단 요약 카드 -->
            <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs">
                <div class="flex flex-wrap items-center justify-between gap-4 mb-4">
                    <div>
                        <p class="text-xs font-semibold text-gray-500 mb-0.5">총 지출 (원화 환산)</p>
                        <h3 id="budget-total-spent" class="font-serif font-bold text-2xl sm:text-3xl text-forest">0원</h3>
                    </div>
                    <div class="flex items-center gap-2">
                        <label class="text-xs font-semibold text-gray-600">총 예산:</label>
                        <input type="number" id="budget-limit-input" step="10000" onchange="updateTripBudget(this.value)" class="w-32 px-3 py-1.5 rounded-xl border border-borderwarm bg-cream text-sm font-semibold text-right focus:outline-none focus:ring-2 focus:ring-forest/30">
                        <span class="text-xs text-gray-500">원</span>
                    </div>
                </div>
                <div class="w-full h-3 rounded-full bg-sand overflow-hidden">
                    <div id="budget-progress-bar" class="h-full bg-forest rounded-full transition-all duration-500" style="width: 0%"></div>
                </div>
                <div class="flex justify-between text-xs text-gray-500 mt-2">
                    <span id="budget-percent-label">예산의 0% 사용</span>
                    <span id="budget-remaining-label">잔액: 0원</span>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                <!-- 지출 추가 폼 -->
                <div class="lg:col-span-5">
                    <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs">
                        <h4 class="font-serif font-bold text-base text-forest mb-4 flex items-center gap-2">
                            <i data-lucide="receipt" class="w-4 h-4"></i> 지출 내역 추가
                        </h4>
                        <form onsubmit="addExpense(event)" class="space-y-3">
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">항목명 *</label>
                                <input type="text" id="exp-title" required placeholder="예: 말차 아이스크림, 하루카 특급열차" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                            </div>
                            <div class="grid grid-cols-2 gap-2.5">
                                <div>
                                    <label class="block text-xs font-semibold text-gray-600 mb-1">카테고리</label>
                                    <select id="exp-category" class="w-full px-3 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none">
                                        <option value="식비">식비</option>
                                        <option value="교통">교통</option>
                                        <option value="숙박">숙박</option>
                                        <option value="쇼핑">쇼핑</option>
                                        <option value="관광/입장료">관광/입장료</option>
                                        <option value="기타">기타</option>
                                    </select>
                                </div>
                                <div>
                                    <label class="block text-xs font-semibold text-gray-600 mb-1">통화</label>
                                    <select id="exp-currency" onchange="updateConvertedPreview()" class="w-full px-3 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none">
                                        <option value="KRW">KRW (원)</option>
                                        <option value="JPY">JPY (엔)</option>
                                        <option value="USD">USD (달러)</option>
                                        <option value="EUR">EUR (유로)</option>
                                    </select>
                                </div>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-gray-600 mb-1">금액 *</label>
                                <input type="number" id="exp-amount" step="any" min="0" required oninput="updateConvertedPreview()" placeholder="금액 입력" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                                <p id="exp-krw-preview" class="hidden text-xs text-terracotta font-semibold mt-1"></p>
                            </div>
                            <button type="submit" class="w-full py-2.5 rounded-xl bg-forest hover:bg-forest-light text-white text-sm font-semibold transition">지출 기록하기</button>
                        </form>
                    </div>
                </div>

                <!-- 카테고리 차트 & 지출 목록 -->
                <div class="lg:col-span-7 space-y-5">
                    <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs">
                        <h4 class="font-serif font-bold text-base text-forest mb-3">카테고리별 지출 비중</h4>
                        <div id="budget-category-chart" class="space-y-2.5">
                            <!-- JS 렌더링 -->
                        </div>
                    </div>

                    <div class="bg-white rounded-2xl p-5 border border-borderwarm shadow-xs">
                        <h4 class="font-serif font-bold text-base text-forest mb-3">지출 내역</h4>
                        <div id="expense-list" class="divide-y divide-borderwarm">
                            <!-- JS 렌더링 -->
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= TAB 4: 포토북 스튜디오 ================= -->
        <section id="tab-book" class="tab-content hidden space-y-5">
            <!-- 상단 툴바 -->
            <div class="bg-white rounded-2xl p-4 border border-borderwarm shadow-xs flex flex-wrap items-center justify-between gap-3">
                <div class="flex flex-wrap items-center gap-2">
                    <button onclick="generateBookDraft()" class="px-4 py-2 rounded-xl bg-terracotta hover:bg-terracotta-dark text-white text-xs sm:text-sm font-semibold transition flex items-center gap-1.5 shadow-sm">
                        <i data-lucide="wand-2" class="w-4 h-4"></i> 책 초안 자동 생성
                    </button>
                    <select id="book-theme-select" onchange="changeBookTheme(this.value)" class="px-3 py-2 rounded-xl border border-borderwarm bg-cream text-xs sm:text-sm font-semibold text-charcoal">
                        <option value="essay">감성 에세이 테마</option>
                        <option value="magazine">모던 매거진 테마</option>
                        <option value="classic">클래식 저널 테마</option>
                    </select>
                </div>
                <button onclick="printPhotobook()" class="px-4 py-2 rounded-xl bg-forest hover:bg-forest-light text-white text-xs sm:text-sm font-semibold transition flex items-center gap-1.5">
                    <i data-lucide="printer" class="w-4 h-4"></i> PDF 저장 / 인쇄
                </button>
            </div>

            <!-- 책 편집기 본문 -->
            <div id="book-empty-state" class="bg-white rounded-2xl p-10 text-center border border-borderwarm">
                <i data-lucide="book-open" class="w-10 h-10 text-forest/40 mx-auto mb-3"></i>
                <h4 class="font-serif font-bold text-lg text-forest mb-1">아직 생성된 포토북 초안이 없습니다</h4>
                <p class="text-xs text-gray-500 mb-4">상단의 <strong>'책 초안 자동 생성'</strong> 버튼을 누르면 타임라인 기록과 경로를 바탕으로 책이 자동 구성됩니다.</p>
            </div>

            <div id="book-editor-workspace" class="hidden grid grid-cols-1 lg:grid-cols-12 gap-5">
                <!-- 왼쪽: 페이지 목록 -->
                <div class="lg:col-span-3 bg-white rounded-2xl p-4 border border-borderwarm shadow-xs flex flex-col max-h-[640px]">
                    <div class="flex items-center justify-between mb-3">
                        <span class="text-xs font-bold text-forest">페이지 구성</span>
                        <button onclick="addCustomBookPage()" class="text-xs font-semibold text-terracotta hover:underline flex items-center gap-0.5">
                            <i data-lucide="plus" class="w-3.5 h-3.5"></i> 페이지 추가
                        </button>
                    </div>
                    <div id="book-pages-list" class="space-y-2 overflow-y-auto flex-1 pr-1">
                        <!-- JS 렌더링 -->
                    </div>
                </div>

                <!-- 가운데: 실시간 페이지 미리보기 -->
                <div class="lg:col-span-5">
                    <div id="book-preview-card" class="book-theme-essay rounded-2xl border border-borderwarm shadow-md min-h-[540px] p-7 flex flex-col justify-between transition">
                        <!-- JS 렌더링 -->
                    </div>
                </div>

                <!-- 오른쪽: 선택 페이지 편집 패널 -->
                <div class="lg:col-span-4 bg-white rounded-2xl p-5 border border-borderwarm shadow-xs space-y-3.5">
                    <div class="flex items-center justify-between">
                        <h4 class="font-serif font-bold text-base text-forest">페이지 편집</h4>
                        <div class="flex items-center gap-1">
                            <button onclick="moveBookPage(-1)" class="p-1.5 rounded-lg bg-sand hover:bg-borderwarm text-gray-700" title="위로 이동"><i data-lucide="arrow-up" class="w-3.5 h-3.5"></i></button>
                            <button onclick="moveBookPage(1)" class="p-1.5 rounded-lg bg-sand hover:bg-borderwarm text-gray-700" title="아래로 이동"><i data-lucide="arrow-down" class="w-3.5 h-3.5"></i></button>
                            <button onclick="deleteCurrentBookPage()" class="p-1.5 rounded-lg bg-red-50 hover:bg-red-100 text-red-600" title="페이지 삭제"><i data-lucide="trash-2" class="w-3.5 h-3.5"></i></button>
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">레이아웃</label>
                        <select id="book-edit-layout" onchange="updateCurrentBookPageField('layout', this.value)" class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-xs font-semibold">
                            <option value="cover">표지 (Cover)</option>
                            <option value="full-photo">전면 사진</option>
                            <option value="split-vertical">상하 분할</option>
                            <option value="split-horizontal">좌우 분할</option>
                            <option value="text-only">텍스트 중심</option>
                        </select>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">제목</label>
                        <input type="text" id="book-edit-title" oninput="updateCurrentBookPageField('title', this.value)" class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-sm">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">부제목 / 날짜</label>
                        <input type="text" id="book-edit-subtitle" oninput="updateCurrentBookPageField('subtitle', this.value)" class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-xs">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">본문 내용</label>
                        <textarea id="book-edit-body" rows="5" oninput="updateCurrentBookPageField('body', this.value)" class="w-full px-3 py-2 rounded-xl border border-borderwarm bg-cream text-xs leading-relaxed"></textarea>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-gray-600 mb-1">페이지 사진 변경</label>
                        <label class="flex items-center justify-center gap-2 w-full py-2 px-3 rounded-xl border border-dashed border-forest/40 bg-cream hover:bg-sand/60 cursor-pointer text-xs font-semibold text-forest">
                            <i data-lucide="image" class="w-4 h-4"></i> 새 사진 업로드
                            <input type="file" accept="image/*" onchange="handleBookPhotoUpload(event)" class="hidden">
                        </label>
                    </div>
                </div>
            </div>
        </section>

        <!-- ================= TAB 5: 보안 & 백업 ================= -->
        <section id="tab-security" class="tab-content hidden max-w-2xl mx-auto space-y-5">
            <!-- AES-256 로컬 암호화 금고 & 외부 통신 차단 -->
            <div class="bg-white rounded-2xl p-6 border border-borderwarm shadow-xs space-y-4">
                <div class="flex items-start justify-between gap-4">
                    <div>
                        <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                            <i data-lucide="shield-check" class="w-5 h-5"></i> AES-256 기기 내 암호화 보관 & 외부 차단
                        </h3>
                        <p class="text-xs text-gray-500 mt-1 leading-relaxed">
                            모든 사진·여행 기록·가계부는 <strong>AES-256-GCM으로 암호화</strong>된 뒤 현재 기기의 내부 저장소(IndexedDB)에만 보관되며 평문으로 저장되지 않습니다.
                        </p>
                    </div>
                    <span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-forest text-white shrink-0">암호화 활성</span>
                </div>

                <!-- 세부 차단 스위치 2종 -->
                <div class="space-y-2.5">
                    <label class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-cream border border-borderwarm cursor-pointer">
                        <div>
                            <div class="text-xs font-bold text-charcoal flex items-center gap-1.5">
                                <i data-lucide="hard-drive" class="w-4 h-4 text-forest"></i> 내 기기 전용 모드 (클라우드 전송 완전 차단)
                            </div>
                            <p class="text-[11px] text-gray-500 mt-0.5">사진과 여행 기록을 외부 클라우드 서버에 동기화하지 않고 이 기기에만 암호화 저장합니다.</p>
                        </div>
                        <input type="checkbox" id="toggle-local-only" checked onchange="toggleLocalOnlyMode(this.checked)" class="accent-forest w-5 h-5 rounded shrink-0">
                    </label>

                    <label class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-cream border border-borderwarm cursor-pointer">
                        <div>
                            <div class="text-xs font-bold text-charcoal flex items-center gap-1.5">
                                <i data-lucide="wifi-off" class="w-4 h-4 text-forest"></i> 외부 API 통신 차단 (좌표·지명 외부 조회 차단)
                            </div>
                            <p class="text-[11px] text-gray-500 mt-0.5">GPS 좌표나 지명을 외부 번역/지오코딩 서버로 보내지 않고 내장 오프라인 사전만 사용합니다.</p>
                        </div>
                        <input type="checkbox" id="toggle-block-external" checked onchange="toggleBlockExternalApi(this.checked)" class="accent-forest w-5 h-5 rounded shrink-0">
                    </label>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 text-xs">
                    <div class="p-3 rounded-xl bg-cream border border-borderwarm flex items-start gap-2">
                        <i data-lucide="image-off" class="w-4 h-4 text-forest shrink-0 mt-0.5"></i>
                        <div>
                            <div class="font-semibold text-charcoal">사진 암호화 & 전송 0%</div>
                            <p class="text-[11px] text-gray-500 mt-0.5">기기 저장소에서도 사진 원본이 암호문으로만 보관됩니다.</p>
                        </div>
                    </div>
                    <div class="p-3 rounded-xl bg-cream border border-borderwarm flex items-start gap-2">
                        <i data-lucide="eraser" class="w-4 h-4 text-forest shrink-0 mt-0.5"></i>
                        <div>
                            <div class="font-semibold text-charcoal">EXIF 메타데이터 자동 제거</div>
                            <p class="text-[11px] text-gray-500 mt-0.5">업로드·촬영 시 기기 정보와 원본 GPS 태그가 자동 삭제됩니다.</p>
                        </div>
                    </div>
                </div>
                <p id="storage-status-text" class="text-xs font-medium text-forest bg-forest/5 px-3 py-2.5 rounded-xl leading-relaxed">
                    현재 모드: AES-256 로컬 암호화 보관 · 외부 서버 및 API 통신 차단 중
                </p>
            </div>

            <!-- PIN 잠금 설정 -->
            <div class="bg-white rounded-2xl p-6 border border-borderwarm shadow-xs">
                <div class="flex items-start justify-between gap-4">
                    <div>
                        <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                            <i data-lucide="lock" class="w-5 h-5"></i> 4자리 프라이버시 PIN 금고 잠금
                        </h3>
                        <p class="text-xs text-gray-500 mt-1">PIN을 설정하면 <strong>PIN에서 파생된 AES-256 키</strong>로 데이터가 암호화되며, 잠금 시 화면과 메모리에서 모든 기록이 즉시 비워집니다.</p>
                    </div>
                    <span id="pin-status-badge" class="px-2.5 py-1 rounded-full text-xs font-semibold bg-sand text-gray-600 shrink-0">비활성</span>
                </div>
                <label class="flex items-center justify-between gap-3 p-3 rounded-xl bg-cream border border-borderwarm mt-3.5 cursor-pointer">
                    <span class="text-xs font-medium text-charcoal">다른 앱·탭으로 이동 시 즉시 자동 잠금</span>
                    <input type="checkbox" id="toggle-auto-lock" checked onchange="toggleAutoLockOnHide(this.checked)" class="accent-forest w-4 h-4 rounded">
                </label>
                <div class="flex flex-wrap gap-2.5 mt-4">
                    <button onclick="openPinSetup()" class="px-4 py-2 rounded-xl bg-forest text-white text-xs sm:text-sm font-semibold hover:bg-forest-light transition">PIN 설정 / 변경</button>
                    <button id="btn-disable-pin" onclick="disablePin()" class="hidden px-4 py-2 rounded-xl bg-red-50 text-red-600 border border-red-200 text-xs sm:text-sm font-semibold hover:bg-red-100 transition">PIN 해제</button>
                </div>
            </div>

            <!-- AES-256 암호화 백업 & 복원 -->
            <div class="bg-white rounded-2xl p-6 border border-borderwarm shadow-xs space-y-4">
                <div>
                    <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2 mb-1">
                        <i data-lucide="key-round" class="w-5 h-5"></i> AES-256 암호화 백업 & 복원
                    </h3>
                    <p class="text-xs text-gray-500 leading-relaxed">
                        비밀번호를 설정해 암호화 백업하면, 백업 파일이 외부에 유출되더라도 비밀번호 없이는 사진과 기록을 절대 열람할 수 없습니다.
                    </p>
                </div>

                <div>
                    <label class="block text-xs font-semibold text-gray-600 mb-1">백업/복원 비밀번호</label>
                    <input type="password" id="backup-password" placeholder="암호화 백업 또는 복원 시 사용할 비밀번호 입력" class="w-full px-3.5 py-2.5 rounded-xl border border-borderwarm bg-cream text-sm focus:outline-none focus:ring-2 focus:ring-forest/30">
                </div>

                <div class="flex flex-wrap gap-2.5">
                    <button onclick="exportEncryptedBackup()" class="px-4 py-2.5 rounded-xl bg-forest text-white text-xs sm:text-sm font-semibold hover:bg-forest-light transition flex items-center gap-1.5">
                        <i data-lucide="shield" class="w-4 h-4"></i> 암호화 백업 다운로드
                    </button>
                    <label class="px-4 py-2.5 rounded-xl bg-terracotta text-white text-xs sm:text-sm font-semibold hover:bg-terracotta-dark transition flex items-center gap-1.5 cursor-pointer">
                        <i data-lucide="upload" class="w-4 h-4"></i> 백업 파일 복원하기
                        <input type="file" accept=".json,application/json" onchange="importBackupFile(event)" class="hidden">
                    </label>
                    <button onclick="exportAllDataJSON()" class="px-3.5 py-2.5 rounded-xl bg-sand text-charcoal text-xs font-semibold hover:bg-borderwarm transition flex items-center gap-1.5">
                        <i data-lucide="download" class="w-4 h-4"></i> 일반 JSON 백업
                    </button>
                </div>
            </div>

            <!-- 홈 화면 바로가기(앱) 설치 & 여행 중 접속 가이드 -->
            <div class="bg-white rounded-2xl p-6 border border-borderwarm shadow-xs space-y-3.5">
                <div class="flex flex-wrap items-center justify-between gap-2">
                    <div>
                        <h3 class="font-serif font-bold text-lg text-forest flex items-center gap-2">
                            <i data-lucide="smartphone" class="w-5 h-5"></i> 홈 화면에 앱처럼 설치하기
                        </h3>
                        <p class="text-xs text-gray-500 mt-0.5">HTTPS 주소로 접속한 뒤 홈 화면에 추가하면 주소창 없는 전용 앱처럼 실행됩니다.</p>
                    </div>
                    <button id="btn-pwa-install" onclick="triggerPWAInstall()" class="hidden px-3.5 py-2 rounded-xl bg-forest text-white text-xs font-semibold hover:bg-forest-light transition flex items-center gap-1.5">
                        <i data-lucide="download" class="w-3.5 h-3.5"></i> 지금 홈 화면에 설치
                    </button>
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
                    <div class="p-3.5 rounded-xl bg-cream border border-borderwarm">
                        <div class="font-bold text-charcoal mb-1">아이폰 (Safari)</div>
                        <p class="text-gray-600 leading-relaxed">하단 <strong>공유 버튼(↑)</strong> 클릭 → 아래로 내려 <strong>[홈 화면에 추가]</strong> 선택 → 추가 완료</p>
                    </div>
                    <div class="p-3.5 rounded-xl bg-cream border border-borderwarm">
                        <div class="font-bold text-charcoal mb-1">안드로이드 (Chrome / 삼성 인터넷)</div>
                        <p class="text-gray-600 leading-relaxed">우측 상단 <strong>메뉴(⋮)</strong> 클릭 → <strong>[홈 화면에 추가]</strong> 또는 <strong>[앱 설치]</strong> 선택</p>
                    </div>
                </div>
            </div>

            <!-- 긴급 데이터 초기화 -->
            <div class="bg-white rounded-2xl p-6 border border-red-200/80 shadow-xs flex flex-wrap items-center justify-between gap-3">
                <div>
                    <h4 class="font-bold text-sm text-red-700 flex items-center gap-1.5">
                        <i data-lucide="trash-2" class="w-4 h-4"></i> 공용 기기 사용 후 전체 데이터 삭제
                    </h4>
                    <p class="text-xs text-gray-500 mt-0.5">이 브라우저에 저장된 모든 사진·여행 기록·PIN 설정을 즉시 영구 삭제합니다.</p>
                </div>
                <button id="btn-wipe-data" onclick="wipeAllLocalData()" class="px-4 py-2 rounded-xl bg-red-50 hover:bg-red-100 text-red-600 border border-red-200 text-xs font-semibold transition">
                    기기 데이터 완전 삭제
                </button>
            </div>
        </section>
    </main>

    <!-- ================= 인쇄 전용 포토북 컨테이너 ================= -->
    <div id="print-book-container" class="hidden"></div>

    <!-- ================= 메인 스크립트 ================= -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getAuth, signInAnonymously, signInWithCustomToken } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
        import { getFirestore, doc, setDoc, collection, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // ------------------------------------------------------------
        // 1. 앱 상태 & 환율 설정
        // ------------------------------------------------------------
        const state = {
            trips: [],
            activeTripId: null,
            activeTab: 'timeline',
            pinHash: null,
            localOnlyMode: true,
            blockExternalApi: true,
            autoLockOnHide: true,
            vaultKey: null,
            vaultEncryptionType: 'device', // 'device' | 'pin'
            wipeConfirmPending: false,
            isLocked: false,
            pinMode: 'unlock', // 'unlock' | 'setup'
            pinBuffer: '',
            uploadedPhotoBase64: '',
            currentBookPageIdx: 0,
            showMapLabels: true,
            isTranslatingPlaces: false,
            albumFilter: 'all',
            cameraStream: null,
            cameraFacingMode: 'environment',
            lightboxItem: null,
            user: null,
            db: null,
            appId: typeof __app_id !== 'undefined' ? __app_id : 'triplog-default'
        };

        const EXCHANGE_RATES = {
            KRW: 1,
            JPY: 9.2,
            USD: 1380,
            EUR: 1490
        };

        // 외부 API 차단 모드에서도 작동하는 오프라인 주요 여행지 한글 사전
        const OFFLINE_PLACE_DICTIONARY = {
            'kinkaku-ji': '킨카쿠지',
            'kiyomizu-dera': '기요미즈데라',
            'nishiki market': '니시키 시장',
            'gion hanamikoji': '기온 하나미코지',
            'fushimi inari taisha': '후시미 이나리 신사',
            'arashiyama': '아라시야마',
            'kyoto station': '교토역',
            'nijo castle': '니조성',
            'tokyo tower': '도쿄 타워',
            'shibuya': '시부야',
            'shinjuku': '신주쿠',
            'asakusa': '아사쿠사',
            'senso-ji': '센소지',
            'osaka castle': '오사카성',
            'dotonbori': '도톤보리',
            'eiffel tower': '에펠탑',
            'louvre museum': '루브르 박물관',
            'arc de triomphe': '개선문',
            'montmartre': '몽마르트',
            'colosseum': '콜로세움',
            'trevi fountain': '트레비 분수',
            'sagrada familia': '사그라다 파밀리아',
            'big ben': '빅벤',
            'tower bridge': '타워 브리지',
            'central park': '센트럴 파크',
            'times square': '타임스퀘어',
            'statue of liberty': '자유의 여신상'
        };

        let routeMap = null;
        let routeLayerGroup = null;
        let pickerMap = null;
        let pickerMarker = null;
        let pickedLatLng = null;

        // ------------------------------------------------------------
        // 2. 기기 내부 저장소 (IndexedDB) & 선택적 Firebase 연동
        // ------------------------------------------------------------
        function openLocalDB() {
            return new Promise((resolve, reject) => {
                if (!window.indexedDB) return reject(new Error('IndexedDB unavailable'));
                const req = indexedDB.open('TripLogPrivateDB', 1);
                req.onupgradeneeded = (e) => {
                    const db = e.target.result;
                    if (!db.objectStoreNames.contains('kv')) db.createObjectStore('kv');
                };
                req.onsuccess = () => resolve(req.result);
                req.onerror = () => reject(req.error);
            });
        }

        async function idbGet(key) {
            try {
                const db = await openLocalDB();
                return await new Promise((resolve, reject) => {
                    const tx = db.transaction('kv', 'readonly');
                    const req = tx.objectStore('kv').get(key);
                    req.onsuccess = () => resolve(req.result);
                    req.onerror = () => reject(req.error);
                });
            } catch {
                return undefined;
            }
        }

        async function idbSet(key, val) {
            try {
                const db = await openLocalDB();
                await new Promise((resolve, reject) => {
                    const tx = db.transaction('kv', 'readwrite');
                    tx.objectStore('kv').put(val, key);
                    tx.oncomplete = () => resolve();
                    tx.onerror = () => reject(tx.error);
                });
            } catch (err) {
                console.debug('Local DB save skipped:', err);
            }
        }

        async function idbClearAll() {
            try {
                const db = await openLocalDB();
                await new Promise((resolve, reject) => {
                    const tx = db.transaction('kv', 'readwrite');
                    tx.objectStore('kv').clear();
                    tx.oncomplete = () => resolve();
                    tx.onerror = () => reject(tx.error);
                });
            } catch (err) {
                console.debug('Local DB clear skipped:', err);
            }
        }

        async function idbDelete(key) {
            try {
                const db = await openLocalDB();
                await new Promise((resolve, reject) => {
                    const tx = db.transaction('kv', 'readwrite');
                    tx.objectStore('kv').delete(key);
                    tx.oncomplete = () => resolve();
                    tx.onerror = () => reject(tx.error);
                });
            } catch (err) {
                console.debug('Local DB delete skipped:', err);
            }
        }

        // 기기 전용 비추출(non-extractable) AES-256-GCM 암호화 키 관리
        async function getOrCreateDeviceVaultKey() {
            if (!window.crypto?.subtle) return null;
            let key = await idbGet('deviceVaultKey');
            if (!key) {
                key = await crypto.subtle.generateKey(
                    { name: 'AES-GCM', length: 256 },
                    false, // 외부로 원본 키 추출 불가
                    ['encrypt', 'decrypt']
                );
                await idbSet('deviceVaultKey', key);
            }
            return key;
        }

        async function getOrCreateVaultSalt() {
            let saltB64 = await idbGet('vaultSalt');
            if (!saltB64) {
                const salt = crypto.getRandomValues(new Uint8Array(16));
                saltB64 = uint8ToBase64(salt);
                await idbSet('vaultSalt', saltB64);
            }
            return base64ToUint8(saltB64);
        }

        async function derivePinVaultKey(pinStr) {
            if (!window.crypto?.subtle) return null;
            const salt = await getOrCreateVaultSalt();
            return deriveAesKey('triplog_pin_vault_' + pinStr, salt);
        }

        async function encryptTripsForVault(tripsData, key) {
            const iv = crypto.getRandomValues(new Uint8Array(12));
            const plainBytes = new TextEncoder().encode(JSON.stringify(tripsData));
            const cipherBuf = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, plainBytes);
            return {
                format: 'TRIPLOG_VAULT_AES256_V1',
                mode: state.vaultEncryptionType,
                iv: uint8ToBase64(iv),
                ciphertext: uint8ToBase64(new Uint8Array(cipherBuf))
            };
        }

        async function decryptTripsFromVault(vaultObj, key) {
            const iv = base64ToUint8(vaultObj.iv);
            const cipher = base64ToUint8(vaultObj.ciphertext);
            const plainBuf = await crypto.subtle.decrypt({ name: 'AES-GCM', iv }, key, cipher);
            const parsed = JSON.parse(new TextDecoder().decode(plainBuf));
            return Array.isArray(parsed) ? parsed : [];
        }

        // 모든 여행 사진·기록을 AES-256-GCM으로 암호화해 내 기기 저장소에만 보관 (평문 즉시 제거)
        async function saveTripsToLocalVault() {
            if (window.crypto?.subtle) {
                if (!state.vaultKey && !state.pinHash) {
                    state.vaultKey = await getOrCreateDeviceVaultKey();
                    state.vaultEncryptionType = 'device';
                }
                if (state.vaultKey) {
                    const encrypted = await encryptTripsForVault(state.trips, state.vaultKey);
                    await idbSet('tripsVault', encrypted);
                    await idbDelete('trips'); // 구버전 평문 잔여물 완전 제거
                    return;
                }
            }
            // Web Crypto 미지원 환경 폴백
            await idbSet('trips', state.trips);
        }

        async function loadTripsFromLocalVault(preferredKey) {
            const vaultObj = await idbGet('tripsVault');
            if (vaultObj && vaultObj.format === 'TRIPLOG_VAULT_AES256_V1' && window.crypto?.subtle) {
                if (preferredKey) {
                    try {
                        return await decryptTripsFromVault(vaultObj, preferredKey);
                    } catch {
                        // PIN 설정 이전 기기 키로 암호화된 데이터 자동 마이그레이션 시도
                        const devKey = await idbGet('deviceVaultKey');
                        if (devKey) {
                            const migrated = await decryptTripsFromVault(vaultObj, devKey);
                            state.trips = migrated;
                            await saveTripsToLocalVault();
                            return migrated;
                        }
                        throw new Error('Vault decrypt failed');
                    }
                }
            }
            // 구버전 평문 데이터가 있으면 즉시 암호화 금고로 이관 후 평문 삭제
            const legacyPlain = await idbGet('trips');
            if (Array.isArray(legacyPlain) && legacyPlain.length > 0) {
                state.trips = legacyPlain;
                await saveTripsToLocalVault();
                return legacyPlain;
            }
            return [];
        }

        async function initApp() {
            lucide.createIcons();
            setDefaultEntryDateTime();

            // 1) 기기 내부 저장소에서 보안 설정 복원
            const savedLocalMode = await idbGet('localOnlyMode');
            state.localOnlyMode = savedLocalMode !== undefined ? Boolean(savedLocalMode) : true;

            const savedBlockExt = await idbGet('blockExternalApi');
            state.blockExternalApi = savedBlockExt !== undefined ? Boolean(savedBlockExt) : true;

            const savedAutoLock = await idbGet('autoLockOnHide');
            state.autoLockOnHide = savedAutoLock !== undefined ? Boolean(savedAutoLock) : true;

            const savedPinHash = await idbGet('pinHash');
            if (savedPinHash) state.pinHash = savedPinHash;

            // 화면 이탈 시 자동 잠금 리스너
            document.addEventListener('visibilitychange', () => {
                if (document.hidden && state.pinHash && state.autoLockOnHide && !state.isLocked) {
                    lockApp();
                }
            });

            // 2) PIN이 설정된 경우 복호화하지 않고 즉시 잠금 화면 표시 (메모리 노출 차단)
            if (state.pinHash) {
                state.vaultEncryptionType = 'pin';
                state.vaultKey = null;
                state.trips = [];
                updateUI();
                lockApp();
            } else {
                state.vaultEncryptionType = 'device';
                state.vaultKey = await getOrCreateDeviceVaultKey();
                try {
                    const loaded = await loadTripsFromLocalVault(state.vaultKey);
                    if (loaded.length > 0) {
                        state.trips = loaded;
                        state.activeTripId = loaded[0].id;
                    }
                } catch (err) {
                    console.debug('Vault load skipped:', err);
                }
                updateUI();
            }

            // 3) 로컬 전용 모드가 해제된 경우에만 클라우드 동기화 연결
            if (!state.localOnlyMode) {
                await connectCloudSync();
            }
        }

        async function connectCloudSync() {
            try {
                if (typeof __firebase_config !== 'undefined' && __firebase_config && !state.db) {
                    const firebaseConfig = JSON.parse(__firebase_config);
                    const app = initializeApp(firebaseConfig);
                    const auth = getAuth(app);
                    state.db = getFirestore(app);

                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        const cred = await signInWithCustomToken(auth, __initial_auth_token);
                        state.user = cred.user;
                    } else {
                        const cred = await signInAnonymously(auth);
                        state.user = cred.user;
                    }

                    const tripsCol = collection(state.db, 'artifacts', state.appId, 'users', state.user.uid, 'trips');
                    onSnapshot(tripsCol, async (snapshot) => {
                        if (state.localOnlyMode) return;
                        const loaded = [];
                        snapshot.forEach(d => loaded.push(d.data()));
                        if (loaded.length > 0) {
                            loaded.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
                            state.trips = loaded;
                            await saveTripsToLocalVault();
                            if (!state.activeTripId) state.activeTripId = state.trips[0].id;
                            updateUI();
                        }
                    }, (err) => {
                        console.debug('Firestore listener fallback:', err);
                    });
                    updatePinStatusUI();
                }
            } catch (err) {
                console.debug('Running in local-only mode:', err);
            }
        }

        async function persistTrip(trip) {
            const idx = state.trips.findIndex(t => t.id === trip.id);
            if (idx >= 0) state.trips[idx] = trip;
            else state.trips.unshift(trip);

            // 항상 내 기기 내부(IndexedDB)에 AES-256으로 암호화해 저장
            await saveTripsToLocalVault();

            // 로컬 전용 모드가 꺼져 있을 때만 클라우드에 동기화
            if (!state.localOnlyMode && state.db && state.user) {
                try {
                    const ref = doc(state.db, 'artifacts', state.appId, 'users', state.user.uid, 'trips', trip.id);
                    await setDoc(ref, trip);
                } catch (err) {
                    console.debug('Cloud save skipped:', err);
                }
            }
            updateUI();
        }

        function getActiveTrip() {
            return state.trips.find(t => t.id === state.activeTripId) || null;
        }

        // ------------------------------------------------------------
        // 3. 공통 유틸 & UI 전환
        // ------------------------------------------------------------
        function escapeHTML(str) {
            return String(str || '')
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;');
        }

        window.showToast = function(message, type = 'success') {
            const container = document.getElementById('toast-container');
            const el = document.createElement('div');
            const bg = type === 'error' ? 'bg-red-600' : type === 'info' ? 'bg-charcoal' : 'bg-forest';
            el.className = `${bg} text-white text-xs font-medium px-4 py-3 rounded-xl shadow-lg pointer-events-auto transition-all duration-300`;
            el.textContent = message;
            container.appendChild(el);
            setTimeout(() => {
                el.style.opacity = '0';
                setTimeout(() => el.remove(), 300);
            }, 2800);
        };

        function setDefaultEntryDateTime() {
            const input = document.getElementById('entry-datetime');
            if (input && !input.value) {
                const now = new Date();
                now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
                input.value = now.toISOString().slice(0, 16);
            }
        }

        window.switchTab = function(tabName) {
            if (state.activeTab === 'album' && tabName !== 'album') {
                stopLiveCamera();
            }
            state.activeTab = tabName;
            document.querySelectorAll('.tab-content').forEach(s => s.classList.add('hidden'));
            const activeSection = document.getElementById(`tab-${tabName}`);
            if (activeSection && getActiveTrip()) {
                activeSection.classList.remove('hidden');
            } else if (tabName === 'security') {
                activeSection.classList.remove('hidden');
            }

            document.querySelectorAll('.tab-btn').forEach(btn => {
                const isCurrent = btn.dataset.tab === tabName;
                btn.classList.toggle('border-forest', isCurrent);
                btn.classList.toggle('text-forest', isCurrent);
                btn.classList.toggle('border-transparent', !isCurrent);
                btn.classList.toggle('text-gray-500', !isCurrent);
            });

            if (tabName === 'album' && getActiveTrip()) {
                renderAlbumTab();
            } else if (tabName === 'map' && getActiveTrip()) {
                renderMapTab(true);
            } else if (tabName === 'book' && getActiveTrip()) {
                renderBookTab();
            }
        };

        function updateUI() {
            const trip = getActiveTrip();
            const selector = document.getElementById('trip-selector');
            selector.innerHTML = state.trips.length === 0
                ? '<option value="">여행을 선택하세요</option>'
                : state.trips.map(t => `<option value="${t.id}" ${t.id === state.activeTripId ? 'selected' : ''}>${escapeHTML(t.title)}</option>`).join('');

            const emptyState = document.getElementById('empty-trip-state');
            if (!trip && state.activeTab !== 'security') {
                emptyState.classList.remove('hidden');
                document.querySelectorAll('.tab-content').forEach(s => s.classList.add('hidden'));
            } else {
                emptyState.classList.add('hidden');
                document.querySelectorAll('.tab-content').forEach(s => s.classList.add('hidden'));
                const activeEl = document.getElementById(`tab-${state.activeTab}`);
                if (activeEl) activeEl.classList.remove('hidden');
            }

            if (trip) {
                renderTimeline();
                renderAlbumTab();
                renderBudgetTab();
                if (state.activeTab === 'map') renderMapTab(false);
                if (state.activeTab === 'book') renderBookTab();
            }

            updatePinStatusUI();
            lucide.createIcons();
        }

        // ------------------------------------------------------------
        // 4. 여행 생성 / 선택 / 교토 예시 데이터
        // ------------------------------------------------------------
        window.openNewTripModal = function() {
            const today = new Date().toISOString().slice(0, 10);
            document.getElementById('new-trip-start').value = today;
            document.getElementById('new-trip-end').value = today;
            document.getElementById('new-trip-modal').classList.remove('hidden');
        };

        window.closeNewTripModal = function() {
            document.getElementById('new-trip-modal').classList.add('hidden');
        };

        window.createNewTrip = async function(e) {
            e.preventDefault();
            const newTrip = {
                id: 'trip_' + Date.now(),
                title: document.getElementById('new-trip-title').value.trim(),
                startDate: document.getElementById('new-trip-start').value,
                endDate: document.getElementById('new-trip-end').value,
                budget: parseInt(document.getElementById('new-trip-budget').value, 10) || 1000000,
                createdAt: Date.now(),
                entries: [],
                photos: [],
                expenses: [],
                book: null
            };
            state.activeTripId = newTrip.id;
            await persistTrip(newTrip);
            closeNewTripModal();
            showToast(`'${newTrip.title}' 여행이 생성되었습니다!`);
        };

        window.selectTrip = function(id) {
            state.activeTripId = id;
            state.currentBookPageIdx = 0;
            updateUI();
        };

        window.loadSampleTrip = async function() {
            const sampleId = 'trip_kyoto_' + Date.now();
            const sampleTrip = {
                id: sampleId,
                title: '2026 교토 가을 감성 여행',
                startDate: '2026-11-12',
                endDate: '2026-11-14',
                budget: 1400000,
                createdAt: Date.now(),
                entries: [
                    {
                        id: 'ent_1',
                        datetime: '2026-11-12T10:30',
                        location: 'Kiyomizu-dera (기요미즈데라)',
                        lat: 34.9949,
                        lng: 135.7850,
                        note: '이른 아침 인파를 피해 방문한 기요미즈데라. 본당 무대 아래로 붉게 물든 단풍 바다가 펼쳐져 숨이 멎을 만큼 아름다웠다.',
                        photo: 'https://placehold.co/800x520/8B3A2B/FAF8F5?text=Kiyomizu-dera+Autumn'
                    },
                    {
                        id: 'ent_2',
                        datetime: '2026-11-12T13:20',
                        location: 'Nishiki Market (니시키 시장)',
                        lat: 35.0050,
                        lng: 135.7649,
                        note: '교토의 부엌이라 불리는 니시키 시장에서 계란말이와 두유 도넛을 맛보았다. 활기찬 상점가 분위기가 매력적이다.',
                        photo: 'https://placehold.co/800x520/C86446/FAF8F5?text=Nishiki+Market'
                    },
                    {
                        id: 'ent_3',
                        datetime: '2026-11-12T17:15',
                        location: 'Gion Hanamikoji (기온 하나미코지)',
                        lat: 35.0037,
                        lng: 135.7750,
                        note: '해 질 녘 붉은 노을과 전통 목조 가옥의 조명이 켜지기 시작하는 순간. 고즈넉한 골목을 걸으니 비로소 여행이 실감난다.',
                        photo: 'https://placehold.co/800x520/1E4D3B/FAF8F5?text=Gion+Hanamikoji'
                    },
                    {
                        id: 'ent_4',
                        datetime: '2026-11-13T09:00',
                        location: 'Fushimi Inari Taisha (후시미 이나리 신사)',
                        lat: 34.9671,
                        lng: 135.7727,
                        note: '끝없이 이어지는 주홍빛 도리이 터널을 걸으며 아침 햇살을 만끽했다. 사진으로 다 담기지 않는 신비로운 분위기.',
                        photo: 'https://placehold.co/800x520/A8382B/FAF8F5?text=Fushimi+Inari+Taisha'
                    },
                    {
                        id: 'ent_5',
                        datetime: '2026-11-13T14:00',
                        location: 'Arashiyama (아라시야마)',
                        lat: 35.0168,
                        lng: 135.6713,
                        note: '하늘을 찌를 듯 뻗은 대나무 사이로 햇살이 쏟아져 내린다. 바람에 대나무 잎이 부딪히는 소리가 마음을 차분하게 만들어주었다.',
                        photo: 'https://placehold.co/800x520/2B6851/FAF8F5?text=Arashiyama+Bamboo+Forest'
                    },
                    {
                        id: 'ent_6',
                        datetime: '2026-11-13T16:30',
                        location: 'Kinkaku-ji',
                        lat: 35.0394,
                        lng: 135.7292,
                        note: '석양빛을 받아 연못 위로 반짝이는 금각사의 모습은 말 그대로 한 폭의 그림 같았다.',
                        photo: 'https://placehold.co/800x520/B8860B/FAF8F5?text=Kinkaku-ji+Temple'
                    }
                ],
                expenses: [
                    { id: 'exp_1', title: '인천-간사이 왕복 항공권', category: '교통', amount: 420000, currency: 'KRW', krwAmount: 420000 },
                    { id: 'exp_2', title: '교토 전통 료칸 2박', category: '숙박', amount: 45000, currency: 'JPY', krwAmount: 414000 },
                    { id: 'exp_3', title: '니시키 시장 먹거리 투어', category: '식비', amount: 3200, currency: 'JPY', krwAmount: 29440 },
                    { id: 'exp_4', title: '기요미즈데라 & 금각사 입장료', category: '관광/입장료', amount: 1000, currency: 'JPY', krwAmount: 9200 },
                    { id: 'exp_5', title: '아라시야마 말차 디저트 카페', category: '식비', amount: 2400, currency: 'JPY', krwAmount: 22080 }
                ],
                photos: [],
                book: null
            };
            state.activeTripId = sampleId;
            await persistTrip(sampleTrip);
            showToast('교토 예시 여행을 불러왔습니다! 이동 경로 지도 탭을 확인해 보세요.');
        };

        // ------------------------------------------------------------
        // 5. 타임라인 기록 & 사진 압축 & GPS / 미니지도 역지오코딩
        // ------------------------------------------------------------
        window.handlePhotoUpload = function(event) {
            const file = event.target.files[0];
            if (!file) return;
            compressImageFile(file, 1000, 0.8, (base64) => {
                state.uploadedPhotoBase64 = base64;
                document.getElementById('entry-photo-preview').src = base64;
                document.getElementById('entry-photo-preview-wrap').classList.remove('hidden');
                document.getElementById('entry-photo-label').textContent = '사진 변경하기';
            });
        };

        function compressImageFile(file, maxDim, quality, callback) {
            const reader = new FileReader();
            reader.onload = (e) => {
                const img = new Image();
                img.onload = () => {
                    let { width, height } = img;
                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }
                    const canvas = document.createElement('canvas');
                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);
                    callback(canvas.toDataURL('image/jpeg', quality));
                };
                img.src = e.target.result;
            };
            reader.readAsDataURL(file);
        }

        window.removeUploadedPhoto = function() {
            state.uploadedPhotoBase64 = '';
            document.getElementById('entry-photo-input').value = '';
            document.getElementById('entry-photo-preview-wrap').classList.add('hidden');
            document.getElementById('entry-photo-label').textContent = '사진 선택하기';
        };

        // 이중 언어 역지오코딩 (원어 + 한글 괄호 자동 포맷)
        async function fillBilingualPlaceName(lat, lng, targetInputId = 'entry-location') {
            const locInput = document.getElementById(targetInputId);
            if (!locInput || locInput.value.trim() !== '') return;
            if (state.blockExternalApi) {
                showToast('외부 통신 차단 중: 좌표만 기기에 저장했습니다. 장소명을 직접 입력해 주세요.', 'info');
                return;
            }
            try {
                const baseUrl = `https://nominatim.openstreetmap.org/reverse?format=jsonv2&lat=${lat}&lon=${lng}&zoom=16`;
                const [enRes, koRes] = await Promise.all([
                    fetch(baseUrl, { headers: { 'Accept-Language': 'en' } }),
                    fetch(baseUrl, { headers: { 'Accept-Language': 'ko' } })
                ]);
                const enData = await enRes.json();
                const koData = await koRes.json();

                const pick = (d) => d.name || d.address?.tourism || d.address?.amenity || d.address?.suburb || d.address?.city || d.display_name?.split(',')[0] || '';
                const origName = pick(enData).trim();
                const koName = pick(koData).trim();

                if (origName && koName && origName !== koName && !/[가-힣]/.test(origName)) {
                    locInput.value = `${origName} (${koName})`;
                } else if (koName || origName) {
                    locInput.value = koName || origName;
                }
            } catch (err) {
                console.debug('Reverse geocode skipped:', err);
            }
        }

        window.getCurrentGPS = function() {
            if (!navigator.geolocation) {
                showToast('이 브라우저에서는 GPS를 지원하지 않습니다.', 'error');
                return;
            }
            showToast('현재 위치를 가져오는 중...', 'info');
            navigator.geolocation.getCurrentPosition(
                async (pos) => {
                    const { latitude, longitude } = pos.coords;
                    document.getElementById('entry-lat').value = latitude.toFixed(5);
                    document.getElementById('entry-lng').value = longitude.toFixed(5);
                    showToast('현재 GPS 좌표가 입력되었습니다.');
                    await fillBilingualPlaceName(latitude, longitude);
                },
                () => showToast('위치 권한을 확인하거나 지도에서 직접 찍어주세요.', 'error')
            );
        };

        window.openMapPicker = function() {
            document.getElementById('map-picker-modal').classList.remove('hidden');
            setTimeout(() => {
                if (!pickerMap) {
                    pickerMap = L.map('picker-map').setView([35.0116, 135.7681], 12);
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: '© OpenStreetMap'
                    }).addTo(pickerMap);
                    pickerMap.on('click', (e) => {
                        pickedLatLng = e.latlng;
                        if (pickerMarker) pickerMarker.setLatLng(e.latlng);
                        else pickerMarker = L.marker(e.latlng).addTo(pickerMap);
                        document.getElementById('picker-coords-label').textContent = `${e.latlng.lat.toFixed(5)}, ${e.latlng.lng.toFixed(5)}`;
                    });
                } else {
                    pickerMap.invalidateSize();
                }
            }, 120);
        };

        window.closeMapPicker = function() {
            document.getElementById('map-picker-modal').classList.add('hidden');
        };

        window.confirmMapPicker = async function() {
            if (pickedLatLng) {
                document.getElementById('entry-lat').value = pickedLatLng.lat.toFixed(5);
                document.getElementById('entry-lng').value = pickedLatLng.lng.toFixed(5);
                closeMapPicker();
                await fillBilingualPlaceName(pickedLatLng.lat, pickedLatLng.lng);
            } else {
                closeMapPicker();
            }
        };

        window.saveEntry = async function(e) {
            e.preventDefault();
            const trip = getActiveTrip();
            if (!trip) return;

            const editId = document.getElementById('entry-edit-id').value;
            const latVal = parseFloat(document.getElementById('entry-lat').value);
            const lngVal = parseFloat(document.getElementById('entry-lng').value);

            const entryObj = {
                id: editId || 'ent_' + Date.now(),
                location: document.getElementById('entry-location').value.trim(),
                datetime: document.getElementById('entry-datetime').value,
                lat: isNaN(latVal) ? null : latVal,
                lng: isNaN(lngVal) ? null : lngVal,
                note: document.getElementById('entry-note').value.trim(),
                photo: state.uploadedPhotoBase64 || ''
            };

            const entries = [...(trip.entries || [])];
            const idx = entries.findIndex(item => item.id === entryObj.id);
            if (idx >= 0) entries[idx] = entryObj;
            else entries.push(entryObj);

            await persistTrip({ ...trip, entries });
            resetEntryForm();
            showToast(editId ? '기록이 수정되었습니다.' : '새 여행 기록이 저장되었습니다.');
        };

        window.editEntry = function(id) {
            const trip = getActiveTrip();
            const entry = trip?.entries?.find(e => e.id === id);
            if (!entry) return;

            document.getElementById('entry-edit-id').value = entry.id;
            document.getElementById('entry-location').value = entry.location;
            document.getElementById('entry-datetime').value = entry.datetime;
            document.getElementById('entry-lat').value = entry.lat ?? '';
            document.getElementById('entry-lng').value = entry.lng ?? '';
            document.getElementById('entry-note').value = entry.note;

            if (entry.photo) {
                state.uploadedPhotoBase64 = entry.photo;
                document.getElementById('entry-photo-preview').src = entry.photo;
                document.getElementById('entry-photo-preview-wrap').classList.remove('hidden');
            } else {
                removeUploadedPhoto();
            }

            document.getElementById('entry-form-title').innerHTML = '<i data-lucide="edit-3" class="w-5 h-5"></i> 기록 수정하기';
            document.getElementById('entry-submit-label').textContent = '수정 내용 저장';
            document.getElementById('entry-cancel-edit').classList.remove('hidden');
            lucide.createIcons();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        };

        window.deleteEntry = async function(id) {
            const trip = getActiveTrip();
            if (!trip) return;
            const entries = (trip.entries || []).filter(e => e.id !== id);
            await persistTrip({ ...trip, entries });
            showToast('기록이 삭제되었습니다.');
        };

        window.resetEntryForm = function() {
            document.getElementById('entry-edit-id').value = '';
            document.getElementById('entry-location').value = '';
            document.getElementById('entry-lat').value = '';
            document.getElementById('entry-lng').value = '';
            document.getElementById('entry-note').value = '';
            setDefaultEntryDateTime();
            removeUploadedPhoto();
            document.getElementById('entry-form-title').innerHTML = '<i data-lucide="pen-line" class="w-5 h-5"></i> 새 순간 기록하기';
            document.getElementById('entry-submit-label').textContent = '타임라인에 기록 저장';
            document.getElementById('entry-cancel-edit').classList.add('hidden');
            lucide.createIcons();
        };

        function renderTimeline() {
            const trip = getActiveTrip();
            const entries = [...(trip?.entries || [])].sort((a, b) => new Date(b.datetime) - new Date(a.datetime));
            document.getElementById('timeline-count').textContent = `(${entries.length})`;

            const feed = document.getElementById('timeline-feed');
            if (entries.length === 0) {
                feed.innerHTML = `<div class="bg-white rounded-2xl p-8 text-center border border-borderwarm text-sm text-gray-500">아직 기록된 순간이 없습니다. 왼쪽 폼에서 첫 기록을 남겨보세요!</div>`;
                return;
            }

            feed.innerHTML = entries.map(entry => `
                <article class="bg-white rounded-2xl overflow-hidden border border-borderwarm shadow-xs">
                    ${entry.photo ? `<img src="${entry.photo}" alt="${escapeHTML(entry.location)}" class="w-full h-56 object-cover">` : ''}
                    <div class="p-4 sm:p-5">
                        <div class="flex items-start justify-between gap-2 mb-2">
                            <div>
                                <span class="text-xs font-mono font-semibold text-terracotta">${(entry.datetime || '').replace('T', ' ')}</span>
                                <h4 class="font-bold text-base text-charcoal mt-0.5">${formatPlaceNameHTML(entry.location)}</h4>
                                ${entry.lat != null && entry.lng != null ? `
                                    <span class="inline-flex items-center gap-1 text-[11px] text-forest bg-forest/5 px-2 py-0.5 rounded-md mt-1">
                                        <i data-lucide="map-pin" class="w-3 h-3"></i> ${entry.lat.toFixed(4)}, ${entry.lng.toFixed(4)}
                                    </span>
                                ` : ''}
                            </div>
                            <div class="flex items-center gap-1 shrink-0">
                                <button onclick="editEntry('${entry.id}')" class="p-1.5 rounded-lg hover:bg-sand text-gray-500 hover:text-forest transition" title="수정"><i data-lucide="pencil" class="w-4 h-4"></i></button>
                                <button onclick="deleteEntry('${entry.id}')" class="p-1.5 rounded-lg hover:bg-red-50 text-gray-500 hover:text-red-600 transition" title="삭제"><i data-lucide="trash-2" class="w-4 h-4"></i></button>
                            </div>
                        </div>
                        <p class="text-sm text-gray-700 leading-relaxed whitespace-pre-line">${escapeHTML(entry.note)}</p>
                    </div>
                </article>
            `).join('');
        }

        // ------------------------------------------------------------
        // 5-B. 사진 찍기 (실시간 카메라/모바일 촬영) & 여행 앨범
        // ------------------------------------------------------------
        window.toggleLiveCamera = async function() {
            if (state.cameraStream) {
                stopLiveCamera();
                return;
            }
            if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
                showToast('이 브라우저에서는 라이브 카메라를 지원하지 않습니다. [바로 찍기]를 이용해 주세요.', 'error');
                return;
            }
            try {
                const stream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: state.cameraFacingMode },
                    audio: false
                });
                state.cameraStream = stream;
                const video = document.getElementById('camera-video');
                video.srcObject = stream;
                video.classList.remove('hidden');
                document.getElementById('camera-placeholder').classList.add('hidden');
                document.getElementById('camera-live-controls').classList.remove('hidden');
                const toggleBtn = document.getElementById('btn-toggle-camera');
                if (toggleBtn) toggleBtn.querySelector('span').textContent = '카메라 끄기';
                lucide.createIcons();
            } catch (err) {
                showToast('카메라 권한이 거부되었거나 차단되었습니다. [바로 찍기] 버튼을 이용해 주세요.', 'error');
            }
        };

        window.stopLiveCamera = function() {
            if (state.cameraStream) {
                state.cameraStream.getTracks().forEach(track => track.stop());
                state.cameraStream = null;
            }
            const video = document.getElementById('camera-video');
            if (video) {
                video.srcObject = null;
                video.classList.add('hidden');
            }
            const placeholder = document.getElementById('camera-placeholder');
            if (placeholder) placeholder.classList.remove('hidden');
            const controls = document.getElementById('camera-live-controls');
            if (controls) controls.classList.add('hidden');
            const toggleBtn = document.getElementById('btn-toggle-camera');
            if (toggleBtn) toggleBtn.querySelector('span').textContent = '라이브 카메라';
        };

        window.flipCamera = async function() {
            state.cameraFacingMode = state.cameraFacingMode === 'environment' ? 'user' : 'environment';
            if (state.cameraStream) {
                stopLiveCamera();
                await toggleLiveCamera();
            }
        };

        window.captureCameraPhoto = async function() {
            const video = document.getElementById('camera-video');
            if (!video || !state.cameraStream || video.videoWidth === 0) return;

            const maxDim = 1000;
            let width = video.videoWidth;
            let height = video.videoHeight;
            if (width > maxDim || height > maxDim) {
                if (width > height) {
                    height = Math.round((height * maxDim) / width);
                    width = maxDim;
                } else {
                    width = Math.round((width * maxDim) / height);
                    height = maxDim;
                }
            }
            const canvas = document.createElement('canvas');
            canvas.width = width;
            canvas.height = height;
            canvas.getContext('2d').drawImage(video, 0, 0, width, height);
            const base64 = canvas.toDataURL('image/jpeg', 0.82);

            await saveAlbumPhotos([base64]);
        };

        window.handleAlbumFileUpload = function(event) {
            const files = Array.from(event.target.files || []);
            if (files.length === 0) return;

            let processed = 0;
            const results = [];
            files.forEach(file => {
                compressImageFile(file, 1000, 0.82, async (base64) => {
                    results.push(base64);
                    processed++;
                    if (processed === files.length) {
                        await saveAlbumPhotos(results);
                        event.target.value = '';
                    }
                });
            });
        };

        window.getAlbumGPS = function() {
            if (!navigator.geolocation) {
                showToast('이 브라우저에서는 GPS를 지원하지 않습니다.', 'error');
                return;
            }
            showToast('현재 위치를 가져오는 중...', 'info');
            navigator.geolocation.getCurrentPosition(
                async (pos) => {
                    const { latitude, longitude } = pos.coords;
                    document.getElementById('album-lat').value = latitude.toFixed(5);
                    document.getElementById('album-lng').value = longitude.toFixed(5);
                    showToast('현재 GPS 위치가 사진 정보에 연결되었습니다.');
                    await fillBilingualPlaceName(latitude, longitude, 'album-location');
                },
                () => showToast('위치 권한을 확인해 주세요.', 'error')
            );
        };

        async function saveAlbumPhotos(base64List) {
            const trip = getActiveTrip();
            if (!trip || base64List.length === 0) return;

            const now = new Date();
            now.setMinutes(now.getMinutes() - now.getTimezoneOffset());
            const nowStr = now.toISOString().slice(0, 16);

            const locationVal = (document.getElementById('album-location')?.value || '').trim() || '여행 스냅';
            const captionVal = (document.getElementById('album-caption')?.value || '').trim();
            const latVal = parseFloat(document.getElementById('album-lat')?.value);
            const lngVal = parseFloat(document.getElementById('album-lng')?.value);
            const syncTimeline = document.getElementById('album-sync-timeline')?.checked;

            const entries = [...(trip.entries || [])];
            const photos = [...(trip.photos || [])];

            base64List.forEach((photoData, i) => {
                const uniqueId = `${Date.now()}_${i}`;
                if (syncTimeline) {
                    entries.push({
                        id: 'ent_' + uniqueId,
                        location: locationVal,
                        datetime: nowStr,
                        lat: isNaN(latVal) ? null : latVal,
                        lng: isNaN(lngVal) ? null : lngVal,
                        note: captionVal || `${locationVal}에서 담은 순간`,
                        photo: photoData
                    });
                } else {
                    photos.unshift({
                        id: 'pho_' + uniqueId,
                        location: locationVal,
                        datetime: nowStr,
                        lat: isNaN(latVal) ? null : latVal,
                        lng: isNaN(lngVal) ? null : lngVal,
                        caption: captionVal,
                        photo: photoData
                    });
                }
            });

            await persistTrip({ ...trip, entries, photos });
            if (document.getElementById('album-caption')) document.getElementById('album-caption').value = '';
            showToast(
                syncTimeline
                    ? `${base64List.length}장의 사진이 앨범과 타임라인에 저장되었습니다!`
                    : `${base64List.length}장의 사진이 스냅 앨범에 저장되었습니다!`
            );
        }

        function getCombinedAlbumPhotos(trip) {
            if (!trip) return [];
            const fromTimeline = (trip.entries || [])
                .filter(e => e.photo)
                .map(e => ({
                    id: e.id,
                    source: 'timeline',
                    photo: e.photo,
                    location: e.location,
                    datetime: e.datetime,
                    note: e.note,
                    lat: e.lat,
                    lng: e.lng
                }));
            const fromSnaps = (trip.photos || [])
                .map(p => ({
                    id: p.id,
                    source: 'snap',
                    photo: p.photo,
                    location: p.location || '여행 스냅',
                    datetime: p.datetime,
                    note: p.caption || '',
                    lat: p.lat,
                    lng: p.lng
                }));
            return [...fromSnaps, ...fromTimeline].sort((a, b) => new Date(b.datetime || 0) - new Date(a.datetime || 0));
        }

        window.setAlbumFilter = function(filter) {
            state.albumFilter = filter;
            document.querySelectorAll('.album-filter-btn').forEach(btn => {
                const active = btn.dataset.albumFilter === filter;
                btn.classList.toggle('bg-forest', active);
                btn.classList.toggle('text-white', active);
                btn.classList.toggle('text-gray-600', !active);
            });
            renderAlbumTab();
        };

        function renderAlbumTab() {
            const trip = getActiveTrip();
            const grid = document.getElementById('album-photo-grid');
            const countEl = document.getElementById('album-total-count');
            if (!grid || !countEl) return;

            const allPhotos = getCombinedAlbumPhotos(trip);
            const filtered = state.albumFilter === 'all'
                ? allPhotos
                : allPhotos.filter(item => item.source === state.albumFilter);

            countEl.textContent = `(${allPhotos.length}장)`;

            if (filtered.length === 0) {
                grid.innerHTML = `
                    <div class="col-span-full py-12 text-center rounded-2xl bg-cream border border-dashed border-borderwarm">
                        <i data-lucide="image" class="w-8 h-8 text-forest/35 mx-auto mb-2"></i>
                        <p class="text-xs font-semibold text-gray-600">표시할 사진이 없습니다.</p>
                        <p class="text-[11px] text-gray-400 mt-1">왼쪽에서 바로 촬영하거나 기기 앨범에서 사진을 불러와 보세요!</p>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            grid.innerHTML = filtered.map(item => `
                <button onclick="openPhotoLightbox('${item.source}', '${item.id}')" class="group relative aspect-square rounded-2xl overflow-hidden border border-borderwarm bg-sand text-left focus:outline-none focus:ring-2 focus:ring-forest/40">
                    <img src="${item.photo}" alt="${escapeHTML(item.location)}" class="w-full h-full object-cover group-hover:scale-105 transition duration-300">
                    <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent p-2.5 pt-7">
                        <span class="inline-block px-1.5 py-0.5 rounded text-[9px] font-semibold mb-1 ${item.source === 'timeline' ? 'bg-forest text-white' : 'bg-terracotta text-white'}">
                            ${item.source === 'timeline' ? '타임라인' : '스냅'}
                        </span>
                        <div class="text-[11px] font-semibold text-white truncate">${escapeHTML(item.location)}</div>
                        <div class="text-[10px] font-mono text-white/75">${(item.datetime || '').slice(0, 10)}</div>
                    </div>
                </button>
            `).join('');
            lucide.createIcons();
        }

        window.openPhotoLightbox = function(source, id) {
            const trip = getActiveTrip();
            const item = getCombinedAlbumPhotos(trip).find(p => p.source === source && p.id === id);
            if (!item) return;

            state.lightboxItem = item;
            document.getElementById('lightbox-img').src = item.photo;
            document.getElementById('lightbox-badge').textContent = item.source === 'timeline' ? '타임라인 기록 사진' : '스냅 앨범 사진';
            document.getElementById('lightbox-date').textContent = (item.datetime || '').replace('T', ' ');
            document.getElementById('lightbox-location').innerHTML = formatPlaceNameHTML(item.location);
            document.getElementById('lightbox-note').textContent = item.note || '메모 없음';

            const promoteBtn = document.getElementById('lightbox-promote-btn');
            if (item.source === 'snap') promoteBtn.classList.remove('hidden');
            else promoteBtn.classList.add('hidden');

            document.getElementById('photo-lightbox-modal').classList.remove('hidden');
            lucide.createIcons();
        };

        window.closePhotoLightbox = function() {
            document.getElementById('photo-lightbox-modal').classList.add('hidden');
            state.lightboxItem = null;
        };

        window.downloadLightboxPhoto = function() {
            if (!state.lightboxItem) return;
            const a = document.createElement('a');
            a.href = state.lightboxItem.photo;
            a.download = `triplog-photo-${Date.now()}.jpg`;
            a.click();
            showToast('사진 다운로드를 시작합니다.');
        };

        window.promoteSnapToTimeline = async function() {
            const trip = getActiveTrip();
            const item = state.lightboxItem;
            if (!trip || !item || item.source !== 'snap') return;

            const newEntry = {
                id: 'ent_' + Date.now(),
                location: item.location || '여행 스냅',
                datetime: item.datetime,
                lat: item.lat ?? null,
                lng: item.lng ?? null,
                note: item.note || `${item.location || '여행'}에서 찍은 스냅 사진`,
                photo: item.photo
            };
            const entries = [...(trip.entries || []), newEntry];
            const photos = (trip.photos || []).filter(p => p.id !== item.id);
            closePhotoLightbox();
            await persistTrip({ ...trip, entries, photos });
            showToast('스냅 사진이 타임라인 기록으로 등록되었습니다!');
        };

        window.deleteLightboxPhoto = async function() {
            const trip = getActiveTrip();
            const item = state.lightboxItem;
            if (!trip || !item) return;

            if (item.source === 'snap') {
                const photos = (trip.photos || []).filter(p => p.id !== item.id);
                closePhotoLightbox();
                await persistTrip({ ...trip, photos });
                showToast('스냅 사진이 앨범에서 삭제되었습니다.');
            } else {
                const entries = (trip.entries || []).map(e => e.id === item.id ? { ...e, photo: '' } : e);
                closePhotoLightbox();
                await persistTrip({ ...trip, entries });
                showToast('타임라인 기록에서 사진이 제거되었습니다.');
            }
        };

        // ------------------------------------------------------------
        // 6. 지도 연동 & 이동 경로 + 원어 지명 (한글 번역) 자동 변환
        // ------------------------------------------------------------
        function formatPlaceNameHTML(name) {
            const safe = escapeHTML(name || '');
            const match = safe.match(/^(.+?)\s*\(([^)]*[가-힣][^)]*)\)$/);
            if (match) {
                return `<span class="place-orig">${match[1].trim()}</span><span class="place-ko">(${match[2].trim()})</span>`;
            }
            return `<span class="place-orig">${safe}</span>`;
        }

        function needsKoreanTranslation(locationStr) {
            if (!locationStr) return false;
            const trimmed = locationStr.trim();
            if (/\([^)]*[가-힣][^)]*\)/.test(trimmed)) return false;
            if (/^[가-힣0-9\s\-·.,&()]+$/.test(trimmed)) return false;
            return /[A-Za-z\u3040-\u30FF\u4E00-\u9FFF\u00C0-\u024F]/.test(trimmed);
        }

        window.toggleMapLabels = function(checked) {
            state.showMapLabels = checked;
            renderMapTab(false);
        };

        async function autoTranslateForeignLocations() {
            const trip = getActiveTrip();
            if (!trip || state.isTranslatingPlaces) return;

            const targets = (trip.entries || []).filter(e => needsKoreanTranslation(e.location));
            if (targets.length === 0) return;

            state.isTranslatingPlaces = true;
            const badge = document.getElementById('map-translating-badge');
            if (badge) { badge.classList.remove('hidden'); badge.classList.add('inline-flex'); }

            try {
                const uniqueNames = [...new Set(targets.map(t => t.location.trim()))];
                const translatedMap = {};
                const remainingNames = [];

                // 1단계: 외부 통신 없이 내장 오프라인 사전으로 우선 번역
                uniqueNames.forEach(name => {
                    const ko = OFFLINE_PLACE_DICTIONARY[name.toLowerCase()];
                    if (ko) translatedMap[name] = ko;
                    else remainingNames.push(name);
                });

                // 2단계: 외부 API 통신이 허용된 경우에만 남은 지명을 온라인 번역
                if (remainingNames.length > 0 && !state.blockExternalApi) {
                    const onlineMap = await fetchKoreanPlaceTranslations(remainingNames);
                    Object.assign(translatedMap, onlineMap);
                }

                let updatedCount = 0;
                const updatedEntries = (trip.entries || []).map(entry => {
                    const orig = (entry.location || '').trim();
                    const ko = translatedMap[orig];
                    if (ko && ko !== orig && !orig.includes(`(${ko})`)) {
                        updatedCount++;
                        return { ...entry, location: `${orig} (${ko})` };
                    }
                    return entry;
                });

                if (updatedCount > 0) {
                    await persistTrip({ ...trip, entries: updatedEntries });
                    showToast(`${updatedCount}개의 외국어 지명에 한글 번역을 추가했습니다.`);
                }
            } catch (err) {
                console.debug('Auto translation skipped:', err);
            } finally {
                state.isTranslatingPlaces = false;
                if (badge) { badge.classList.add('hidden'); badge.classList.remove('inline-flex'); }
            }
        }

        async function fetchKoreanPlaceTranslations(placeNames) {
            const apiKey = "";
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
            const payload = {
                contents: [{
                    parts: [{
                        text: `다음 외국어 여행지/지명 목록을 한국인 여행자들이 가장 흔히 쓰는 자연스러운 한글 명칭으로 번역해 주세요.\n목록: ${JSON.stringify(placeNames)}`
                    }]
                }],
                systemInstruction: {
                    parts: [{ text: "당신은 세계 지명 번역 전문가입니다. 원어 지명에 대응하는 자연스러운 한국어 통용 명칭만 간결하게 반환하세요." }]
                },
                generationConfig: {
                    responseMimeType: "application/json",
                    responseSchema: {
                        type: "ARRAY",
                        items: {
                            type: "OBJECT",
                            properties: {
                                original: { type: "STRING" },
                                korean: { type: "STRING" }
                            },
                            propertyOrdering: ["original", "korean"]
                        }
                    }
                }
            };

            const delays = [1000, 2000, 4000];
            for (let attempt = 0; attempt <= delays.length; attempt++) {
                try {
                    const res = await fetch(apiUrl, {
                        method: 'POST',
                        headers: { 'Content-Type': 'application/json' },
                        body: JSON.stringify(payload)
                    });
                    if (!res.ok) throw new Error(`HTTP ${res.status}`);
                    const data = await res.json();
                    const text = data?.candidates?.[0]?.content?.parts?.[0]?.text;
                    if (!text) return {};
                    const arr = JSON.parse(text);
                    const map = {};
                    arr.forEach(item => {
                        if (item.original && item.korean) map[item.original.trim()] = item.korean.trim();
                    });
                    return map;
                } catch (err) {
                    if (attempt === delays.length) throw err;
                    await new Promise(r => setTimeout(r, delays[attempt]));
                }
            }
            return {};
        }

        function calculateDistanceKm(lat1, lon1, lat2, lon2) {
            const R = 6371;
            const dLat = (lat2 - lat1) * Math.PI / 180;
            const dLon = (lon2 - lon1) * Math.PI / 180;
            const a = Math.sin(dLat / 2) ** 2 +
                      Math.cos(lat1 * Math.PI / 180) * Math.cos(lat2 * Math.PI / 180) *
                      Math.sin(dLon / 2) ** 2;
            return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        }

        function calculateTotalDistance(entries) {
            let total = 0;
            for (let i = 1; i < entries.length; i++) {
                total += calculateDistanceKm(entries[i - 1].lat, entries[i - 1].lng, entries[i].lat, entries[i].lng);
            }
            return total;
        }

        function renderMapTab(triggerAutoTranslate = true) {
            const trip = getActiveTrip();
            const entries = [...(trip?.entries || [])]
                .filter(e => e.lat != null && e.lng != null)
                .sort((a, b) => new Date(a.datetime) - new Date(b.datetime));

            const totalDist = calculateTotalDistance(entries);
            document.getElementById('map-total-distance').textContent = `${totalDist.toFixed(1)} km`;
            document.getElementById('toggle-map-labels').checked = state.showMapLabels;

            setTimeout(() => {
                if (!routeMap) {
                    routeMap = L.map('route-map').setView([35.0, 135.75], 12);
                    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
                        attribution: '© OpenStreetMap contributors'
                    }).addTo(routeMap);
                    routeLayerGroup = L.layerGroup().addTo(routeMap);
                } else {
                    routeMap.invalidateSize();
                    routeLayerGroup.clearLayers();
                }

                const latLngs = [];
                entries.forEach((entry, idx) => {
                    const pos = [entry.lat, entry.lng];
                    latLngs.push(pos);

                    const icon = L.divIcon({
                        className: 'custom-numbered-marker',
                        html: `${idx + 1}`,
                        iconSize: [28, 28],
                        iconAnchor: [14, 14]
                    });

                    const formattedName = formatPlaceNameHTML(entry.location);
                    const popupHtml = `
                        <div style="min-width:185px; max-width:220px; font-family:'Noto Sans KR',sans-serif;">
                            <div style="font-size:11px; color:#C86446; font-weight:600;">#${idx + 1} · ${(entry.datetime || '').replace('T', ' ')}</div>
                            <div style="font-size:13px; margin:3px 0 6px;">${formattedName}</div>
                            ${entry.photo ? `<img src="${entry.photo}" style="width:100%; height:95px; object-fit:cover; border-radius:8px; margin-bottom:6px;">` : ''}
                            <div style="font-size:11.5px; color:#444; line-height:1.4;">${escapeHTML(entry.note.slice(0, 80))}${entry.note.length > 80 ? '...' : ''}</div>
                        </div>
                    `;

                    const marker = L.marker(pos, { icon }).bindPopup(popupHtml);
                    if (state.showMapLabels) {
                        marker.bindTooltip(formattedName, {
                            permanent: true,
                            direction: 'right',
                            offset: [14, 0],
                            className: 'custom-place-tooltip'
                        });
                    }
                    marker.addTo(routeLayerGroup);
                });

                if (latLngs.length > 1) {
                    L.polyline(latLngs, {
                        color: '#C86446',
                        weight: 3.5,
                        opacity: 0.85,
                        dashArray: '8, 8'
                    }).addTo(routeLayerGroup);
                }

                if (latLngs.length > 0) {
                    routeMap.fitBounds(L.latLngBounds(latLngs), { padding: [55, 55], maxZoom: 15 });
                }

                const stopsEl = document.getElementById('map-stops-list');
                if (entries.length === 0) {
                    stopsEl.innerHTML = '<p class="text-xs text-gray-500 col-span-full">위치 좌표가 입력된 기록이 없습니다. 타임라인에서 GPS나 지도 찍기로 위치를 추가해 보세요.</p>';
                } else {
                    stopsEl.innerHTML = entries.map((e, i) => `
                        <button onclick="focusMapPoint(${e.lat}, ${e.lng})" class="text-left flex items-center gap-3 p-3 rounded-xl bg-cream border border-borderwarm hover:border-forest transition">
                            <span class="w-6 h-6 shrink-0 rounded-full bg-forest text-white flex items-center justify-center text-xs font-bold">${i + 1}</span>
                            <div class="min-w-0">
                                <div class="text-xs font-semibold truncate">${formatPlaceNameHTML(e.location)}</div>
                                <div class="text-[11px] font-mono text-gray-500 mt-0.5">${(e.datetime || '').replace('T', ' ')}</div>
                            </div>
                        </button>
                    `).join('');
                }
            }, 120);

            if (triggerAutoTranslate) {
                autoTranslateForeignLocations();
            }
        }

        window.focusMapPoint = function(lat, lng) {
            if (routeMap) routeMap.setView([lat, lng], 15, { animate: true });
        };

        window.fitMapToBounds = function() {
            renderMapTab(false);
        };

        // ------------------------------------------------------------
        // 7. 여행 가계부
        // ------------------------------------------------------------
        window.updateConvertedPreview = function() {
            const amount = parseFloat(document.getElementById('exp-amount').value) || 0;
            const currency = document.getElementById('exp-currency').value;
            const preview = document.getElementById('exp-krw-preview');
            if (currency === 'KRW' || amount <= 0) {
                preview.classList.add('hidden');
            } else {
                const krw = Math.round(amount * (EXCHANGE_RATES[currency] || 1));
                preview.textContent = `원화 환산: 약 ${krw.toLocaleString()}원 (1 ${currency} ≈ ${EXCHANGE_RATES[currency]}원)`;
                preview.classList.remove('hidden');
            }
        };

        window.updateTripBudget = async function(val) {
            const trip = getActiveTrip();
            if (!trip) return;
            const budget = Math.max(0, parseInt(val, 10) || 0);
            await persistTrip({ ...trip, budget });
            showToast('예산이 업데이트되었습니다.');
        };

        window.addExpense = async function(e) {
            e.preventDefault();
            const trip = getActiveTrip();
            if (!trip) return;

            const amount = parseFloat(document.getElementById('exp-amount').value) || 0;
            const currency = document.getElementById('exp-currency').value;
            const krwAmount = Math.round(amount * (EXCHANGE_RATES[currency] || 1));

            const newExp = {
                id: 'exp_' + Date.now(),
                title: document.getElementById('exp-title').value.trim(),
                category: document.getElementById('exp-category').value,
                amount,
                currency,
                krwAmount
            };

            const expenses = [newExp, ...(trip.expenses || [])];
            await persistTrip({ ...trip, expenses });

            document.getElementById('exp-title').value = '';
            document.getElementById('exp-amount').value = '';
            document.getElementById('exp-krw-preview').classList.add('hidden');
            showToast('지출이 기록되었습니다.');
        };

        window.deleteExpense = async function(id) {
            const trip = getActiveTrip();
            if (!trip) return;
            const expenses = (trip.expenses || []).filter(ex => ex.id !== id);
            await persistTrip({ ...trip, expenses });
            showToast('지출 내역이 삭제되었습니다.');
        };

        function renderBudgetTab() {
            const trip = getActiveTrip();
            if (!trip) return;

            const expenses = trip.expenses || [];
            const totalSpent = expenses.reduce((sum, ex) => sum + (ex.krwAmount || 0), 0);
            const budget = trip.budget || 1000000;
            const pct = budget > 0 ? Math.min(100, Math.round((totalSpent / budget) * 100)) : 0;
            const remaining = budget - totalSpent;

            document.getElementById('budget-total-spent').textContent = `${totalSpent.toLocaleString()}원`;
            document.getElementById('budget-limit-input').value = budget;
            const bar = document.getElementById('budget-progress-bar');
            bar.style.width = `${pct}%`;
            bar.className = `h-full rounded-full transition-all duration-500 ${remaining < 0 ? 'bg-red-500' : 'bg-forest'}`;
            document.getElementById('budget-percent-label').textContent = `예산의 ${pct}% 사용`;
            document.getElementById('budget-remaining-label').textContent = remaining >= 0
                ? `잔액: ${remaining.toLocaleString()}원`
                : `예산 초과: ${Math.abs(remaining).toLocaleString()}원`;

            // 카테고리별 차트
            const catTotals = {};
            expenses.forEach(ex => {
                catTotals[ex.category] = (catTotals[ex.category] || 0) + ex.krwAmount;
            });
            const chartEl = document.getElementById('budget-category-chart');
            const entries = Object.entries(catTotals).sort((a, b) => b[1] - a[1]);
            if (entries.length === 0) {
                chartEl.innerHTML = '<p class="text-xs text-gray-500">아직 지출 내역이 없습니다.</p>';
            } else {
                chartEl.innerHTML = entries.map(([cat, amt]) => {
                    const ratio = totalSpent > 0 ? Math.round((amt / totalSpent) * 100) : 0;
                    return `
                        <div>
                            <div class="flex justify-between text-xs font-medium mb-1">
                                <span>${cat}</span>
                                <span class="text-gray-600">${amt.toLocaleString()}원 (${ratio}%)</span>
                            </div>
                            <div class="w-full h-2 rounded-full bg-sand overflow-hidden">
                                <div class="h-full bg-terracotta rounded-full" style="width:${ratio}%"></div>
                            </div>
                        </div>
                    `;
                }).join('');
            }

            // 지출 목록
            const listEl = document.getElementById('expense-list');
            if (expenses.length === 0) {
                listEl.innerHTML = '<p class="text-xs text-gray-500 py-3">기록된 지출이 없습니다.</p>';
            } else {
                listEl.innerHTML = expenses.map(ex => `
                    <div class="py-3 flex items-center justify-between gap-3">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="text-[11px] font-semibold px-2 py-0.5 rounded-md bg-sand text-forest">${escapeHTML(ex.category)}</span>
                                <span class="text-sm font-semibold text-charcoal">${escapeHTML(ex.title)}</span>
                            </div>
                            <div class="text-xs text-gray-500 mt-0.5">
                                ${ex.currency !== 'KRW' ? `${ex.amount.toLocaleString()} ${ex.currency} → ` : ''}<strong class="text-charcoal">${ex.krwAmount.toLocaleString()}원</strong>
                            </div>
                        </div>
                        <button onclick="deleteExpense('${ex.id}')" class="p-1.5 rounded-lg hover:bg-red-50 text-gray-400 hover:text-red-600 transition">
                            <i data-lucide="trash-2" class="w-4 h-4"></i>
                        </button>
                    </div>
                `).join('');
            }
        }

        // ------------------------------------------------------------
        // 8. 포토북 스튜디오 (자동 생성, 편집, PDF 인쇄)
        // ------------------------------------------------------------
        window.generateBookDraft = async function() {
            const trip = getActiveTrip();
            if (!trip) return;

            const entries = [...(trip.entries || [])].sort((a, b) => new Date(a.datetime) - new Date(b.datetime));
            const geoEntries = entries.filter(e => e.lat != null && e.lng != null);
            const totalDist = calculateTotalDistance(geoEntries).toFixed(1);
            const totalSpent = (trip.expenses || []).reduce((s, x) => s + (x.krwAmount || 0), 0);

            const pages = [];
            // 1. 표지
            pages.push({
                id: 'pg_cover',
                layout: 'cover',
                title: trip.title,
                subtitle: `${trip.startDate} — ${trip.endDate}`,
                body: '길 위에서 만난 빛과 바람, 그리고 오래 기억하고 싶은 순간들의 기록.',
                photo: entries.find(e => e.photo)?.photo || ''
            });

            // 2. 프롤로그 & 여정 요약
            const routeLines = entries.map((e, i) => `${i + 1}. ${e.location}`).join('\n');
            pages.push({
                id: 'pg_prologue',
                layout: 'text-only',
                title: '프롤로그 : 여정의 발자취',
                subtitle: `총 ${entries.length}개의 기록 · 이동 거리 ${totalDist} km`,
                body: `${trip.startDate}부터 ${trip.endDate}까지 이어진 '${trip.title}'의 발자취를 한 권의 책으로 엮었습니다.\n\n[주요 이동 경로]\n${routeLines || '기록된 장소가 없습니다.'}`,
                photo: ''
            });

            // 3. 각 타임라인 기록 페이지
            entries.forEach((e, idx) => {
                pages.push({
                    id: 'pg_' + e.id,
                    layout: e.photo ? (idx % 2 === 0 ? 'split-vertical' : 'split-horizontal') : 'text-only',
                    title: e.location,
                    subtitle: (e.datetime || '').replace('T', ' '),
                    body: e.note,
                    photo: e.photo || ''
                });
            });

            // 3-B. 스냅 앨범 전용 사진도 포토북에 자동 포함
            (trip.photos || []).forEach((p) => {
                pages.push({
                    id: 'pg_' + p.id,
                    layout: 'full-photo',
                    title: p.location || '여행 스냅',
                    subtitle: (p.datetime || '').replace('T', ' '),
                    body: p.caption || '',
                    photo: p.photo
                });
            });

            // 4. 에필로그
            pages.push({
                id: 'pg_epilogue',
                layout: 'text-only',
                title: '에필로그',
                subtitle: `총 경비 ${totalSpent.toLocaleString()}원`,
                body: `여행은 끝났지만 사진과 글 속에 담긴 기억은 언제든 다시 꺼내 볼 수 있습니다.\n다음 여행을 기약하며, ${trip.title} 기록을 마칩니다.`,
                photo: ''
            });

            state.currentBookPageIdx = 0;
            await persistTrip({ ...trip, book: { theme: trip.book?.theme || 'essay', pages } });
            showToast('포토북 초안이 자동으로 생성되었습니다! 자유롭게 편집해 보세요.');
        };

        window.changeBookTheme = async function(theme) {
            const trip = getActiveTrip();
            if (!trip || !trip.book) return;
            await persistTrip({ ...trip, book: { ...trip.book, theme } });
        };

        window.selectBookPage = function(idx) {
            state.currentBookPageIdx = idx;
            renderBookTab();
        };

        window.updateCurrentBookPageField = async function(field, value) {
            const trip = getActiveTrip();
            if (!trip?.book?.pages) return;
            const pages = [...trip.book.pages];
            pages[state.currentBookPageIdx] = { ...pages[state.currentBookPageIdx], [field]: value };
            trip.book = { ...trip.book, pages };
            renderBookPreviewOnly();
            // 기기 내부 암호화 저장소 반영
            await saveTripsToLocalVault();
            if (!state.localOnlyMode && state.db && state.user) {
                const ref = doc(state.db, 'artifacts', state.appId, 'users', state.user.uid, 'trips', trip.id);
                setDoc(ref, trip).catch(() => {});
            }
        };

        window.handleBookPhotoUpload = function(event) {
            const file = event.target.files[0];
            if (!file) return;
            compressImageFile(file, 1000, 0.85, (base64) => {
                updateCurrentBookPageField('photo', base64);
                showToast('페이지 사진이 변경되었습니다.');
            });
        };

        window.addCustomBookPage = async function() {
            const trip = getActiveTrip();
            if (!trip?.book?.pages) return;
            const pages = [...trip.book.pages, {
                id: 'pg_custom_' + Date.now(),
                layout: 'split-vertical',
                title: '새로운 페이지',
                subtitle: trip.startDate,
                body: '여기에 추가하고 싶은 여행 이야기를 적어보세요.',
                photo: ''
            }];
            state.currentBookPageIdx = pages.length - 1;
            await persistTrip({ ...trip, book: { ...trip.book, pages } });
        };

        window.moveBookPage = async function(dir) {
            const trip = getActiveTrip();
            if (!trip?.book?.pages) return;
            const pages = [...trip.book.pages];
            const target = state.currentBookPageIdx + dir;
            if (target < 0 || target >= pages.length) return;
            [pages[state.currentBookPageIdx], pages[target]] = [pages[target], pages[state.currentBookPageIdx]];
            state.currentBookPageIdx = target;
            await persistTrip({ ...trip, book: { ...trip.book, pages } });
        };

        window.deleteCurrentBookPage = async function() {
            const trip = getActiveTrip();
            if (!trip?.book?.pages || trip.book.pages.length <= 1) {
                showToast('최소 1페이지는 유지되어야 합니다.', 'error');
                return;
            }
            const pages = trip.book.pages.filter((_, i) => i !== state.currentBookPageIdx);
            state.currentBookPageIdx = Math.max(0, state.currentBookPageIdx - 1);
            await persistTrip({ ...trip, book: { ...trip.book, pages } });
        };

        function buildBookPageHTML(page, pageNum) {
            if (page.layout === 'cover') {
                return `
                    <div class="flex-1 flex flex-col justify-center items-center text-center py-6">
                        <span class="text-[11px] tracking-widest uppercase text-terracotta font-sans font-semibold mb-3">TRIPLOG PHOTOBOOK</span>
                        <h2 class="text-2xl sm:text-3xl font-bold mb-2 leading-snug">${escapeHTML(page.title)}</h2>
                        <p class="text-xs text-gray-500 font-sans mb-6">${escapeHTML(page.subtitle)}</p>
                        ${page.photo ? `<img src="${page.photo}" class="w-full h-56 object-cover rounded-xl shadow-sm mb-6">` : ''}
                        <p class="text-xs text-gray-600 max-w-xs leading-relaxed">${escapeHTML(page.body)}</p>
                    </div>
                `;
            }
            if (page.layout === 'full-photo') {
                return `
                    <div class="flex-1 flex flex-col justify-between">
                        ${page.photo ? `<img src="${page.photo}" class="w-full h-80 object-cover rounded-xl mb-4">` : '<div class="w-full h-80 rounded-xl bg-sand flex items-center justify-center text-xs text-gray-400 mb-4">사진 없음</div>'}
                        <div>
                            <h3 class="text-lg font-bold">${escapeHTML(page.title)}</h3>
                            <p class="text-[11px] text-terracotta font-sans mb-2">${escapeHTML(page.subtitle)}</p>
                            <p class="text-xs leading-relaxed whitespace-pre-line text-gray-700">${escapeHTML(page.body)}</p>
                        </div>
                    </div>
                `;
            }
            if (page.layout === 'split-horizontal') {
                return `
                    <div class="flex-1 grid grid-cols-2 gap-4 items-center">
                        ${page.photo ? `<img src="${page.photo}" class="w-full h-72 object-cover rounded-xl">` : '<div class="w-full h-72 rounded-xl bg-sand flex items-center justify-center text-xs text-gray-400">사진 없음</div>'}
                        <div>
                            <p class="text-[11px] text-terracotta font-sans mb-1">${escapeHTML(page.subtitle)}</p>
                            <h3 class="text-base font-bold mb-2">${escapeHTML(page.title)}</h3>
                            <p class="text-xs leading-relaxed whitespace-pre-line text-gray-700">${escapeHTML(page.body)}</p>
                        </div>
                    </div>
                `;
            }
            if (page.layout === 'text-only') {
                return `
                    <div class="flex-1 flex flex-col justify-center py-6 px-2">
                        <p class="text-[11px] text-terracotta font-sans mb-1">${escapeHTML(page.subtitle)}</p>
                        <h3 class="text-xl font-bold mb-4">${escapeHTML(page.title)}</h3>
                        <p class="text-sm leading-loose whitespace-pre-line text-gray-700">${escapeHTML(page.body)}</p>
                    </div>
                `;
            }
            // split-vertical (기본)
            return `
                <div class="flex-1 flex flex-col justify-between">
                    ${page.photo ? `<img src="${page.photo}" class="w-full h-56 object-cover rounded-xl mb-4">` : ''}
                    <div>
                        <p class="text-[11px] text-terracotta font-sans mb-1">${escapeHTML(page.subtitle)}</p>
                        <h3 class="text-lg font-bold mb-2">${escapeHTML(page.title)}</h3>
                        <p class="text-xs leading-relaxed whitespace-pre-line text-gray-700">${escapeHTML(page.body)}</p>
                    </div>
                </div>
            `;
        }

        function renderBookPreviewOnly() {
            const trip = getActiveTrip();
            if (!trip?.book?.pages?.length) return;
            const page = trip.book.pages[state.currentBookPageIdx];
            const card = document.getElementById('book-preview-card');
            card.className = `book-theme-${trip.book.theme || 'essay'} rounded-2xl border border-borderwarm shadow-md min-h-[540px] p-7 flex flex-col justify-between transition`;
            card.innerHTML = `
                ${buildBookPageHTML(page, state.currentBookPageIdx + 1)}
                <div class="pt-4 mt-4 border-t border-borderwarm/70 flex justify-between text-[10px] font-sans text-gray-400">
                    <span>${escapeHTML(trip.title)}</span>
                    <span>- ${state.currentBookPageIdx + 1} -</span>
                </div>
            `;
        }

        function renderBookTab() {
            const trip = getActiveTrip();
            const emptyEl = document.getElementById('book-empty-state');
            const workspace = document.getElementById('book-editor-workspace');

            if (!trip?.book?.pages?.length) {
                emptyEl.classList.remove('hidden');
                workspace.classList.add('hidden');
                return;
            }

            emptyEl.classList.add('hidden');
            workspace.classList.remove('hidden');
            document.getElementById('book-theme-select').value = trip.book.theme || 'essay';

            const pages = trip.book.pages;
            if (state.currentBookPageIdx >= pages.length) state.currentBookPageIdx = 0;

            document.getElementById('book-pages-list').innerHTML = pages.map((pg, i) => `
                <button onclick="selectBookPage(${i})" class="w-full text-left px-3 py-2.5 rounded-xl border text-xs transition ${i === state.currentBookPageIdx ? 'bg-forest text-white border-forest font-semibold' : 'bg-cream border-borderwarm text-charcoal hover:border-forest'}">
                    <span class="opacity-70 mr-1.5">${i + 1}.</span> ${escapeHTML(pg.title || '제목 없음')}
                </button>
            `).join('');

            const cur = pages[state.currentBookPageIdx];
            document.getElementById('book-edit-layout').value = cur.layout || 'split-vertical';
            document.getElementById('book-edit-title').value = cur.title || '';
            document.getElementById('book-edit-subtitle').value = cur.subtitle || '';
            document.getElementById('book-edit-body').value = cur.body || '';

            renderBookPreviewOnly();
        }

        window.printPhotobook = function() {
            const trip = getActiveTrip();
            if (!trip?.book?.pages?.length) {
                showToast('먼저 책 초안을 자동 생성해 주세요.', 'error');
                return;
            }
            const themeClass = `book-theme-${trip.book.theme || 'essay'}`;
            const container = document.getElementById('print-book-container');
            container.innerHTML = trip.book.pages.map((pg, idx) => `
                <div class="print-page ${themeClass}">
                    ${buildBookPageHTML(pg, idx + 1)}
                    <div style="margin-top:24px; padding-top:12px; border-top:1px solid #EAE5DD; display:flex; justify-content:space-between; font-size:11px; color:#888;">
                        <span>${escapeHTML(trip.title)}</span>
                        <span>- ${idx + 1} -</span>
                    </div>
                </div>
            `).join('');
            window.print();
        };

        // ------------------------------------------------------------
        // 9. 보안 (로컬 암호화, SHA-256 PIN 잠금, AES-256 암호화 백업)
        // ------------------------------------------------------------
        function uint8ToBase64(bytes) {
            let binary = '';
            const chunkSize = 0x8000;
            for (let i = 0; i < bytes.length; i += chunkSize) {
                binary += String.fromCharCode.apply(null, bytes.subarray(i, i + chunkSize));
            }
            return btoa(binary);
        }

        function base64ToUint8(base64) {
            const binary = atob(base64);
            const len = binary.length;
            const bytes = new Uint8Array(len);
            for (let i = 0; i < len; i++) {
                bytes[i] = binary.charCodeAt(i);
            }
            return bytes;
        }

        async function hashPin(pin) {
            const input = 'triplog_pin_salt_v1_' + pin;
            if (window.crypto?.subtle) {
                const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(input));
                return uint8ToBase64(new Uint8Array(buf));
            }
            return btoa(input);
        }

        async function deriveAesKey(password, saltBytes) {
            const baseKey = await crypto.subtle.importKey(
                'raw',
                new TextEncoder().encode(password),
                { name: 'PBKDF2' },
                false,
                ['deriveKey']
            );
            return crypto.subtle.deriveKey(
                {
                    name: 'PBKDF2',
                    salt: saltBytes,
                    iterations: 100000,
                    hash: 'SHA-256'
                },
                baseKey,
                { name: 'AES-GCM', length: 256 },
                false,
                ['encrypt', 'decrypt']
            );
        }

        function updatePinStatusUI() {
            const badge = document.getElementById('pin-status-badge');
            const disableBtn = document.getElementById('btn-disable-pin');
            const headerLockBtn = document.getElementById('header-lock-btn');
            const localToggle = document.getElementById('toggle-local-only');
            const extToggle = document.getElementById('toggle-block-external');
            const autoLockToggle = document.getElementById('toggle-auto-lock');
            const storageText = document.getElementById('storage-status-text');
            const pillText = document.getElementById('header-security-pill-text');

            const hasPin = Boolean(state.pinHash);
            if (badge) {
                badge.textContent = hasPin ? '활성 (PIN 암호화)' : '비활성';
                badge.className = hasPin
                    ? 'px-2.5 py-1 rounded-full text-xs font-semibold bg-forest text-white shrink-0'
                    : 'px-2.5 py-1 rounded-full text-xs font-semibold bg-sand text-gray-600 shrink-0';
            }
            if (disableBtn) disableBtn.classList.toggle('hidden', !hasPin);
            if (headerLockBtn) headerLockBtn.classList.toggle('hidden', !hasPin);
            if (localToggle) localToggle.checked = state.localOnlyMode;
            if (extToggle) extToggle.checked = state.blockExternalApi;
            if (autoLockToggle) autoLockToggle.checked = state.autoLockOnHide;

            if (storageText) {
                const modeLabel = state.localOnlyMode ? '내 기기 전용 (클라우드 차단)' : '기기 암호화 + 클라우드 동기화';
                const apiLabel = state.blockExternalApi ? '외부 API 차단 ON' : '외부 번역/지오코딩 허용';
                storageText.textContent = `현재 모드: AES-256 로컬 암호화 · ${modeLabel} · ${apiLabel}`;
            }
            if (pillText) {
                pillText.textContent = state.blockExternalApi ? 'AES-256 · 외부차단 ON' : 'AES-256 로컬암호화';
            }
        }

        window.toggleLocalOnlyMode = async function(checked) {
            state.localOnlyMode = checked;
            await idbSet('localOnlyMode', checked);
            updatePinStatusUI();
            if (!checked) {
                await connectCloudSync();
                showToast('클라우드 동기화가 허용되었습니다.', 'info');
            } else {
                showToast('내 기기 전용 모드가 활성화되었습니다. 데이터가 기기 밖으로 전송되지 않습니다.');
            }
        };

        window.toggleBlockExternalApi = async function(checked) {
            state.blockExternalApi = checked;
            await idbSet('blockExternalApi', checked);
            updatePinStatusUI();
            showToast(
                checked
                    ? '외부 API 통신이 차단되었습니다. 내장 오프라인 사전만 사용합니다.'
                    : '외부 지명 번역 및 역지오코딩이 허용되었습니다.',
                'info'
            );
        };

        window.toggleAutoLockOnHide = async function(checked) {
            state.autoLockOnHide = checked;
            await idbSet('autoLockOnHide', checked);
            updatePinStatusUI();
            showToast(
                checked ? '화면 이탈 시 자동 잠금이 켜졌습니다.' : '화면 이탈 시 자동 잠금이 꺼졌습니다.',
                'info'
            );
        };

        function updatePinDots() {
            const dots = document.querySelectorAll('#pin-dots > div');
            dots.forEach((dot, idx) => {
                const filled = idx < state.pinBuffer.length;
                dot.classList.toggle('bg-forest', filled);
                dot.classList.toggle('border-forest', filled);
                dot.classList.toggle('border-forest/40', !filled);
            });
        }

        function clearSensitiveDOM() {
            [
                'timeline-feed',
                'album-photo-grid',
                'map-stops-list',
                'expense-list',
                'budget-category-chart',
                'book-pages-list',
                'book-preview-card',
                'print-book-container'
            ].forEach(id => {
                const el = document.getElementById(id);
                if (el) el.innerHTML = '';
            });
            const lightImg = document.getElementById('lightbox-img');
            if (lightImg) lightImg.src = '';
            const previewImg = document.getElementById('entry-photo-preview');
            if (previewImg) previewImg.src = '';
            const pwInput = document.getElementById('backup-password');
            if (pwInput) pwInput.value = '';
            state.uploadedPhotoBase64 = '';
        }

        window.lockApp = function() {
            if (!state.pinHash) {
                showToast('먼저 보안 탭에서 4자리 PIN을 설정해 주세요.', 'info');
                return;
            }
            stopLiveCamera();
            closePhotoLightbox();
            state.isLocked = true;
            state.pinMode = 'unlock';
            state.pinBuffer = '';
            // 잠금 시 메모리 및 화면 DOM에서 민감 데이터 즉시 비우기
            state.trips = [];
            state.vaultKey = null;
            if (routeLayerGroup) routeLayerGroup.clearLayers();
            clearSensitiveDOM();
            updateUI();

            document.getElementById('pin-modal-title').textContent = '프라이버시 금고 잠금';
            document.getElementById('pin-modal-desc').textContent = '저장된 여행 기록을 복호화하려면 4자리 PIN을 입력하세요.';
            document.getElementById('pin-cancel-btn').classList.add('hidden');
            updatePinDots();
            document.getElementById('pin-overlay').classList.remove('hidden');
            lucide.createIcons();
        };

        window.openPinSetup = function() {
            state.pinMode = 'setup';
            state.pinBuffer = '';
            document.getElementById('pin-modal-title').textContent = '새 4자리 PIN 설정';
            document.getElementById('pin-modal-desc').textContent = '암호화 금고에 사용할 4자리 숫자를 입력하세요.';
            document.getElementById('pin-cancel-btn').classList.remove('hidden');
            updatePinDots();
            document.getElementById('pin-overlay').classList.remove('hidden');
            lucide.createIcons();
        };

        window.closePinModal = function() {
            if (state.isLocked && state.pinMode === 'unlock') return;
            state.pinBuffer = '';
            updatePinDots();
            document.getElementById('pin-overlay').classList.add('hidden');
        };

        window.clearPinInput = function() {
            state.pinBuffer = '';
            updatePinDots();
        };

        window.backspacePin = function() {
            state.pinBuffer = state.pinBuffer.slice(0, -1);
            updatePinDots();
        };

        window.pressPinKey = async function(digit) {
            if (state.pinBuffer.length >= 4) return;
            state.pinBuffer += digit;
            updatePinDots();
            if (state.pinBuffer.length === 4) {
                const entered = state.pinBuffer;
                setTimeout(() => handlePinComplete(entered), 120);
            }
        };

        async function handlePinComplete(pin) {
            try {
                const hashed = await hashPin(pin);
                if (state.pinMode === 'setup') {
                    state.pinHash = hashed;
                    await idbSet('pinHash', hashed);
                    state.vaultEncryptionType = 'pin';
                    state.vaultKey = await derivePinVaultKey(pin);
                    await saveTripsToLocalVault();
                    state.isLocked = false;
                    state.pinBuffer = '';
                    document.getElementById('pin-overlay').classList.add('hidden');
                    updateUI();
                    showToast('4자리 PIN이 설정되었으며 데이터가 PIN 키로 재암호화되었습니다!');
                } else {
                    if (hashed !== state.pinHash) {
                        state.pinBuffer = '';
                        updatePinDots();
                        showToast('PIN 번호가 일치하지 않습니다.', 'error');
                        return;
                    }
                    state.vaultEncryptionType = 'pin';
                    state.vaultKey = await derivePinVaultKey(pin);
                    const loaded = await loadTripsFromLocalVault(state.vaultKey);
                    state.trips = loaded;
                    if (!state.activeTripId && loaded.length > 0) {
                        state.activeTripId = loaded[0].id;
                    }
                    state.isLocked = false;
                    state.pinBuffer = '';
                    document.getElementById('pin-overlay').classList.add('hidden');
                    updateUI();
                    showToast('금고 잠금이 해제되었습니다.');
                }
            } catch (err) {
                state.pinBuffer = '';
                updatePinDots();
                showToast('PIN 처리 중 오류가 발생했습니다. 다시 시도해 주세요.', 'error');
            }
        }

        window.disablePin = async function() {
            state.pinHash = null;
            await idbDelete('pinHash');
            state.vaultEncryptionType = 'device';
            state.vaultKey = await getOrCreateDeviceVaultKey();
            await saveTripsToLocalVault();
            updatePinStatusUI();
            showToast('PIN 잠금이 해제되었습니다. (기기 기본 AES-256 암호화는 유지됩니다)', 'info');
        };

        function triggerDownloadFile(filename, contentStr) {
            const blob = new Blob([contentStr], { type: 'application/json;charset=utf-8' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = filename;
            a.click();
            setTimeout(() => URL.revokeObjectURL(url), 1000);
        }

        window.exportEncryptedBackup = async function() {
            const password = (document.getElementById('backup-password')?.value || '').trim();
            if (password.length < 4) {
                showToast('암호화 백업 비밀번호를 4자 이상 입력해 주세요.', 'error');
                return;
            }
            if (!window.crypto?.subtle) {
                showToast('이 환경에서는 AES-256 암호화를 지원하지 않습니다. HTTPS 환경에서 이용해 주세요.', 'error');
                return;
            }
            try {
                const salt = crypto.getRandomValues(new Uint8Array(16));
                const iv = crypto.getRandomValues(new Uint8Array(12));
                const key = await deriveAesKey(password, salt);
                const payloadBytes = new TextEncoder().encode(JSON.stringify({
                    exportedAt: new Date().toISOString(),
                    trips: state.trips
                }));
                const cipherBuf = await crypto.subtle.encrypt({ name: 'AES-GCM', iv }, key, payloadBytes);
                const backupObj = {
                    format: 'TRIPLOG_ENCRYPTED_AES256_V1',
                    salt: uint8ToBase64(salt),
                    iv: uint8ToBase64(iv),
                    ciphertext: uint8ToBase64(new Uint8Array(cipherBuf))
                };
                const dateStr = new Date().toISOString().slice(0, 10);
                triggerDownloadFile(`triplog-encrypted-${dateStr}.json`, JSON.stringify(backupObj, null, 2));
                const pwInput = document.getElementById('backup-password');
                if (pwInput) pwInput.value = '';
                showToast('AES-256 암호화 백업 파일이 저장되었습니다!');
            } catch (err) {
                showToast('암호화 백업 생성에 실패했습니다.', 'error');
            }
        };

        window.exportAllDataJSON = function() {
            const dateStr = new Date().toISOString().slice(0, 10);
            triggerDownloadFile(`triplog-backup-${dateStr}.json`, JSON.stringify({
                exportedAt: new Date().toISOString(),
                trips: state.trips
            }, null, 2));
            showToast('일반 JSON 백업 파일이 저장되었습니다.');
        };

        window.importBackupFile = function(event) {
            const file = event.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async (e) => {
                try {
                    const parsed = JSON.parse(e.target.result);
                    let importedTrips = [];

                    if (parsed?.format === 'TRIPLOG_ENCRYPTED_AES256_V1') {
                        const password = (document.getElementById('backup-password')?.value || '').trim();
                        if (!password) {
                            showToast('암호화 백업을 복원하려면 먼저 비밀번호를 입력해 주세요.', 'error');
                            event.target.value = '';
                            return;
                        }
                        const key = await deriveAesKey(password, base64ToUint8(parsed.salt));
                        const plainBuf = await crypto.subtle.decrypt(
                            { name: 'AES-GCM', iv: base64ToUint8(parsed.iv) },
                            key,
                            base64ToUint8(parsed.ciphertext)
                        );
                        const decrypted = JSON.parse(new TextDecoder().decode(plainBuf));
                        importedTrips = Array.isArray(decrypted?.trips) ? decrypted.trips : [];
                    } else if (Array.isArray(parsed)) {
                        importedTrips = parsed;
                    } else if (Array.isArray(parsed?.trips)) {
                        importedTrips = parsed.trips;
                    } else {
                        throw new Error('Unsupported backup format');
                    }

                    if (importedTrips.length === 0) {
                        showToast('복원할 여행 기록이 없는 파일입니다.', 'info');
                        event.target.value = '';
                        return;
                    }

                    state.trips = importedTrips;
                    state.activeTripId = importedTrips[0].id;
                    await saveTripsToLocalVault();
                    const pwInput = document.getElementById('backup-password');
                    if (pwInput) pwInput.value = '';
                    updateUI();
                    showToast(`${importedTrips.length}개의 여행 기록을 성공적으로 복원했습니다!`);
                } catch (err) {
                    showToast('복원에 실패했습니다. 비밀번호가 틀렸거나 올바른 백업 파일이 아닙니다.', 'error');
                } finally {
                    event.target.value = '';
                }
            };
            reader.readAsText(file);
        };

        window.wipeAllLocalData = async function() {
            const btn = document.getElementById('btn-wipe-data');
            if (!state.wipeConfirmPending) {
                state.wipeConfirmPending = true;
                if (btn) btn.textContent = '정말 삭제하려면 한 번 더 클릭';
                setTimeout(() => {
                    if (state.wipeConfirmPending) {
                        state.wipeConfirmPending = false;
                        if (btn) btn.textContent = '기기 데이터 완전 삭제';
                    }
                }, 5000);
                return;
            }
            state.wipeConfirmPending = false;
            if (btn) btn.textContent = '기기 데이터 완전 삭제';

            await idbClearAll();
            state.trips = [];
            state.activeTripId = null;
            state.pinHash = null;
            state.isLocked = false;
            state.vaultEncryptionType = 'device';
            state.vaultKey = await getOrCreateDeviceVaultKey();
            clearSensitiveDOM();
            updateUI();
            showToast('이 기기의 모든 트립로그 데이터가 영구 삭제되었습니다.', 'info');
        };

        // ------------------------------------------------------------
        // 10. PWA 홈 화면 앱 설치 지원 (아이콘·매니페스트 동적 생성)
        // ------------------------------------------------------------
        let deferredInstallPrompt = null;

        function initPWAFeatures() {
            try {
                // iOS/Android 홈 화면용 PNG 아이콘 동적 생성
                const canvas = document.createElement('canvas');
                canvas.width = 512;
                canvas.height = 512;
                const ctx = canvas.getContext('2d');
                ctx.fillStyle = '#1E4D3B';
                ctx.fillRect(0, 0, 512, 512);
                ctx.strokeStyle = '#FAF8F5';
                ctx.lineWidth = 22;
                ctx.beginPath();
                ctx.arc(256, 256, 150, 0, Math.PI * 2);
                ctx.stroke();
                ctx.fillStyle = '#C86446';
                ctx.beginPath();
                ctx.moveTo(256, 130);
                ctx.lineTo(298, 256);
                ctx.lineTo(256, 232);
                ctx.lineTo(214, 256);
                ctx.closePath();
                ctx.fill();
                ctx.fillStyle = '#FAF8F5';
                ctx.beginPath();
                ctx.moveTo(256, 382);
                ctx.lineTo(298, 256);
                ctx.lineTo(256, 280);
                ctx.lineTo(214, 256);
                ctx.closePath();
                ctx.fill();

                const iconDataUrl = canvas.toDataURL('image/png');
                const appleIcon = document.getElementById('apple-touch-icon');
                if (appleIcon) appleIcon.href = iconDataUrl;

                const manifest = {
                    name: '트립로그 (TripLog)',
                    short_name: '트립로그',
                    description: '나만의 실시간 여행기록 & 포토북 스튜디오',
                    start_url: location.protocol.startsWith('http') ? (location.origin + location.pathname) : './',
                    display: 'standalone',
                    background_color: '#FAF8F5',
                    theme_color: '#1E4D3B',
                    icons: [{ src: iconDataUrl, sizes: '512x512', type: 'image/png' }]
                };
                const manifestBlob = new Blob([JSON.stringify(manifest)], { type: 'application/manifest+json' });
                const manifestLink = document.getElementById('pwa-manifest-link');
                if (manifestLink) manifestLink.href = URL.createObjectURL(manifestBlob);

                window.addEventListener('beforeinstallprompt', (e) => {
                    e.preventDefault();
                    deferredInstallPrompt = e;
                    const installBtn = document.getElementById('btn-pwa-install');
                    if (installBtn) installBtn.classList.remove('hidden');
                });

                window.addEventListener('appinstalled', () => {
                    deferredInstallPrompt = null;
                    const installBtn = document.getElementById('btn-pwa-install');
                    if (installBtn) installBtn.classList.add('hidden');
                    showToast('트립로그가 홈 화면에 설치되었습니다!');
                });
            } catch (err) {
                console.debug('PWA init skipped:', err);
            }
        }

        window.triggerPWAInstall = async function() {
            if (!deferredInstallPrompt) {
                showToast('브라우저 메뉴에서 [홈 화면에 추가]를 선택해 주세요.', 'info');
                return;
            }
            deferredInstallPrompt.prompt();
            await deferredInstallPrompt.userChoice;
            deferredInstallPrompt = null;
        };

        // 앱 시작
        window.addEventListener('DOMContentLoaded', () => {
            initPWAFeatures();
            initApp();
        });
    </script>
</body>
</html>
```
