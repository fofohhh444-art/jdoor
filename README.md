<!doctype html>
<html lang="ar" dir="rtl">
 <head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>جذور | موقع تعليمي عن النباتات</title>
  <script src="/_sdk/element_sdk.js"></script><!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800;900&amp;display=swap" rel="stylesheet"><!-- Tailwind -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: { sans: ['Cairo', 'ui-sans-serif', 'system-ui'] },
          colors: {
            brand: {
              50: '#f5faf0',
              100: '#e5f3d0',
              200: '#d0e9a8',
              300: '#bce080',
              400: '#acd765',
              500: '#9dce4a',
              600: '#8bc040',
              700: '#75b035',
              800: '#60a02a',
              900: '#3d8a1a'
            },
            emerald: {
              50: '#f0fdf7',
              100: '#dcfce7',
              200: '#bbf7d0',
              300: '#86efac',
              400: '#4ade80',
              500: '#22c55e',
              600: '#16a34a',
              700: '#15803d',
              800: '#166534',
              900: '#14532d'
            },
            teal: {
              50: '#f0fdfa',
              100: '#ccfbf1',
              200: '#99f6e4',
              300: '#5eead4',
              400: '#2dd4bf',
              500: '#14b8a6',
              600: '#0d9488',
              700: '#0f766e',
              800: '#115e59',
              900: '#134e4a'
            }
          },
          boxShadow: {
            soft: '0 10px 30px -10px rgba(139,197,63,.35)',
            glow: '0 0 20px rgba(139,197,63,.3)'
          }
        }
      }
    }
  </script>
  <style>
    body {
      box-sizing: border-box;
    }

    /* Subtle floating animation for decorative leaves */
    @keyframes floaty {
      0% { transform: translateY(0) rotate(0deg); }
      50% { transform: translateY(-10px) rotate(3deg); }
      100% { transform: translateY(0) rotate(0deg); }
    }

    /* Pulse animation for decorative elements */
    @keyframes pulse-glow {
      0%, 100% { opacity: 0.3; }
      50% { opacity: 0.5; }
    }

    /* Gentle shimmer on headings (on hover) */
    @keyframes shimmer {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }
    
    h1:hover, h2:hover, h3:hover {
      background: linear-gradient(90deg, rgba(255,255,255,0.95), rgba(139,197,63,0.8), rgba(255,255,255,0.95)) no-repeat;
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      background-size: 200% 100%;
      animation: shimmer 1.5s linear infinite;
      text-shadow: 0 2px 12px rgba(139,197,63,.3);
    }

    /* Smooth scroll */
    html {
      scroll-behavior: smooth;
    }

    /* Custom gradient background */
    .gradient-bg {
      background: linear-gradient(135deg, #3d2817 0%, #4a3420 25%, #5c4230 50%, #6b4d38 75%, #7a5840 100%);
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="font-sans text-slate-800 gradient-bg min-h-full relative selection:bg-brand-300 selection:text-emerald-900"><!-- Decorative background shapes -->
  <div class="pointer-events-none absolute inset-0 overflow-hidden">
   <div class="absolute -top-24 -left-24 h-96 w-96 rounded-full bg-emerald-400/20 blur-3xl animate-[pulse-glow_4s_ease-in-out_infinite]"></div>
   <div class="absolute -bottom-24 -right-24 h-96 w-96 rounded-full bg-brand-400/20 blur-3xl animate-[pulse-glow_5s_ease-in-out_infinite]"></div>
   <div class="absolute top-1/4 left-1/4 h-64 w-64 rounded-full bg-teal-400/15 blur-3xl animate-[pulse-glow_6s_ease-in-out_infinite]"></div><!-- Floating leaves -->
   <div class="absolute top-32 right-20 opacity-40 animate-[floaty_8s_ease-in-out_infinite]">
    <svg width="140" height="140" viewbox="0 0 24 24" class="text-emerald-200" fill="currentColor" aria-hidden="true"><path d="M17 8C8 10 5.9 16.17 3.82 21.34l1.89.66L5.71 22C8.1 16.83 10.03 10.66 19 9l-2-1zm-2-.82C7.5 8.81 5.4 15.31 3.32 20.48l1.89.66L5.21 21C7.6 15.83 9.53 9.66 18.5 8.5l-3.5-1.32z" />
    </svg>
   </div>
   <div class="absolute bottom-40 left-16 opacity-35 animate-[floaty_9s_ease-in-out_infinite_1s]">
    <svg width="110" height="110" viewbox="0 0 24 24" class="text-brand-200" fill="currentColor" aria-hidden="true"><path d="M17 8C8 10 5.9 16.17 3.82 21.34l1.89.66L5.71 22C8.1 16.83 10.03 10.66 19 9l-2-1zm-2-.82C7.5 8.81 5.4 15.31 3.32 20.48l1.89.66L5.21 21C7.6 15.83 9.53 9.66 18.5 8.5l-3.5-1.32z" />
    </svg>
   </div>
   <div class="absolute top-2/3 right-1/3 opacity-30 animate-[floaty_10s_ease-in-out_infinite_2s]">
    <svg width="90" height="90" viewbox="0 0 24 24" class="text-teal-200" fill="currentColor" aria-hidden="true"><path d="M17 8C8 10 5.9 16.17 3.82 21.34l1.89.66L5.71 22C8.1 16.83 10.03 10.66 19 9l-2-1zm-2-.82C7.5 8.81 5.4 15.31 3.32 20.48l1.89.66L5.21 21C7.6 15.83 9.53 9.66 18.5 8.5l-3.5-1.32z" />
    </svg>
   </div><!-- Subtle overlay -->
   <div class="absolute inset-0 bg-gradient-to-b from-black/20 via-transparent to-black/30"></div>
  </div><!-- Header -->
  <header class="fixed top-0 inset-x-0 z-50">
   <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
    <div class="mt-4 rounded-2xl bg-emerald-800/50 backdrop-blur border border-emerald-600/30 shadow-soft">
     <div class="flex items-center justify-between px-5 py-4"><!-- Logo -->
      <div class="flex items-center">
       <div>
        <div id="headerSiteName" class="text-white font-extrabold text-xl tracking-wide">
         جذور
        </div>
        <div id="headerTagline" class="text-emerald-200 text-xs">
         تعلم ينمو معك
        </div>
       </div>
      </div><!-- Desktop Nav -->
      <nav class="hidden md:flex items-center gap-1"><a href="#home" data-route="home" data-translate="home" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الرئيسية</a> <a href="#lessons" data-route="lessons" data-translate="lessons" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدروس</a> <a href="#club" data-route="club" data-translate="club" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">نادي جذور</a> <a href="#about" data-route="about" data-translate="about" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">من نحن</a> <a href="#glossary" data-route="glossary" data-translate="glossary" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">مصطلحات</a> <a href="#support" data-route="support" data-translate="support" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدعم</a> <a href="#contact" data-route="contact" data-translate="contact" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">تواصل معنا</a>
      </nav><!-- CTA -->
      <div class="hidden md:flex items-center gap-3"><button id="joinClubTop" data-translate="joinClub" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-semibold shadow-lg hover:shadow-xl hover:brightness-110 transition"> طلب عضوية </button>
      </div><!-- Mobile menu button --> <button id="menuBtn" class="md:hidden inline-flex items-center justify-center w-10 h-10 rounded-xl bg-emerald-700/60 text-white hover:bg-emerald-600/60 transition" aria-label="القائمة">
       <svg viewbox="0 0 24 24" class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2"><path stroke-linecap="round" d="M4 7h16M4 12h16M4 17h16" />
       </svg></button>
     </div><!-- Mobile Nav -->
     <div id="mobileMenu" class="hidden md:hidden border-t border-emerald-600/30 px-4 pb-4">
      <nav class="flex flex-col gap-2 pt-3"><a href="#home" data-route="home" data-translate="home" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الرئيسية</a> <a href="#lessons" data-route="lessons" data-translate="lessons" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدروس</a> <a href="#club" data-route="club" data-translate="club" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">نادي جذور</a> <a href="#about" data-route="about" data-translate="about" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">من نحن</a> <a href="#glossary" data-route="glossary" data-translate="glossary" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">مصطلحات</a> <a href="#support" data-route="support" data-translate="support" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدعم</a> <a href="#contact" data-route="contact" data-translate="contact" class="nav-link block px-4 py-3 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">تواصل معنا</a> <button id="joinClubTopMobile" data-translate="joinClub" class="mt-2 w-full px-4 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-semibold shadow-lg hover:shadow-xl hover:brightness-110 transition"> طلب عضوية </button>
      </nav>
     </div>
    </div>
   </div>
  </header><!-- Main Content -->
  <main class="relative z-10 pt-32 pb-16">
   <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8"><!-- Home -->
    <section id="home" class="view"><!-- Hero -->
     <div class="rounded-3xl p-8 md:p-12 bg-[#6a5237]/40 border border-[#6a5237]/30 shadow-soft overflow-hidden relative">
      <div class="max-w-3xl">
       <h1 class="text-3xl md:text-5xl font-extrabold text-white leading-tight"><span data-translate="heroTitle">تعلّم عن النباتات بطريقة ممتعة مع</span> <span class="text-transparent bg-clip-text bg-gradient-to-r from-emerald-300 to-teal-300" data-translate="heroHighlight">جذور</span></h1>
       <p data-translate="heroDesc" class="mt-4 text-emerald-100/90 text-lg">دروس قصيرة، مكتبة نباتات، ونشاطات نادي جذور لتبني علاقة متينة مع الطبيعة وتنمّي مهاراتك في العناية بالنباتات.</p>
       <div class="mt-6 flex flex-wrap gap-3"><a href="#lessons" data-route="lessons" class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-white/90 text-emerald-900 font-semibold shadow hover:shadow-lg hover:brightness-105 transition"> <span data-translate="exploreLessons">استكشف الدروس</span>
         <svg viewbox="0 0 24 24" class="w-5 h-5" fill="currentColor">
          <path d="M8 5v14l11-7z" />
         </svg></a> <button data-go="club" class="go-btn inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-gradient-to-r from-emerald-400 to-teal-500 text-emerald-900 font-semibold shadow hover:shadow-lg hover:brightness-110 transition" data-translate="joinClub"> طلب عضوية 
         <svg viewbox="0 0 24 24" class="w-5 h-5" fill="currentColor">
          <path d="M12 5v14m-7-7h14" />
         </svg></button>
       </div>
       <blockquote class="mt-6 rounded-2xl p-5 bg-white/10 border border-white/15 text-emerald-50">
        <div class="flex items-start gap-3">
         <div class="text-[#a18b72] text-3xl leading-none">
          "
         </div>
         <div>
          <p data-translate="hadith" class="leading-relaxed">قال رسول الله ﷺ "مامن مسلم يغرس غرسا او يزرع زرعا فياكل منه طير او انسان او بهيمه الا كان له به صدقة".</p>
         </div>
        </div>
       </blockquote>
      </div><!-- Decorative plant cluster -->
      <div class="hidden md:block absolute -bottom-10 left-6">
       <div class="flex items-end gap-3 opacity-70">
        <div class="h-24 w-10 bg-emerald-500 rounded-t-full shadow-lg"></div>
        <div class="h-16 w-8 bg-teal-400 rounded-t-full shadow-lg"></div>
        <div class="h-32 w-12 bg-emerald-400 rounded-t-full shadow-lg"></div>
       </div>
      </div>
     </div><!-- Quick stats -->
     <div class="mt-6 grid grid-cols-2 md:grid-cols-4 gap-4">
      <div class="rounded-2xl p-5 bg-emerald-800/40 border border-emerald-600/30 text-center text-emerald-100">
       <div data-translate="stat1" class="text-2xl font-extrabold text-white">
        +30
       </div>
       <div data-translate="stat1Label" class="text-sm opacity-90">
        نصيحة للعناية
       </div>
      </div>
      <div class="rounded-2xl p-5 bg-emerald-800/40 border border-emerald-600/30 text-center text-emerald-100">
       <div data-translate="stat2" class="text-2xl font-extrabold text-white">
        +12
       </div>
       <div data-translate="stat2Label" class="text-sm opacity-90">
        درس مصغّر
       </div>
      </div>
      <div class="rounded-2xl p-5 bg-emerald-800/40 border border-emerald-600/30 text-center text-emerald-100">
       <div data-translate="stat3" class="text-2xl font-extrabold text-white">
        +6
       </div>
       <div data-translate="stat3Label" class="text-sm opacity-90">
        فعاليات شهرية
       </div>
      </div>
      <div class="rounded-2xl p-5 bg-emerald-800/40 border border-emerald-600/30 text-center text-emerald-100">
       <div data-translate="stat4" class="text-2xl font-extrabold text-white">
        100%
       </div>
       <div data-translate="stat4Label" class="text-sm opacity-90">
        محتوى بالعربية
       </div>
      </div>
     </div><!-- Plant Library -->
     <div class="mt-12">
      <div class="flex items-center justify-between flex-wrap gap-3">
       <h2 data-translate="plantLibrary" class="text-2xl md:text-3xl font-extrabold text-white">مكتبة النباتات</h2>
       <div data-translate="searchFilter" class="text-emerald-100/90">
        ابحث وفلتر بحسب النوع
       </div>
      </div>
      <div class="mt-4 grid md:grid-cols-3 gap-4 items-end">
       <div class="md:col-span-2"><label data-translate="searchPlant" class="block text-emerald-100/90 mb-2" for="plantSearch">ابحث عن نبتة</label>
        <div class="relative"><input id="plantSearch" type="text" data-translate-placeholder="searchPlaceholder" placeholder="اكتب اسم النبتة مثل: ريحان..." class="w-full rounded-2xl bg-white/90 border border-emerald-200/70 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30">
         <svg viewbox="0 0 24 24" class="w-5 h-5 absolute left-4 top-1/2 -translate-y-1/2 text-emerald-700" fill="currentColor"><path d="M15.5 14h-.79l-.28-.27a6.5 6.5 0 10-.7.7l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z" />
         </svg>
        </div>
       </div>
       <div class="">
        <div data-translate="category" class="text-emerald-100/90 mb-2">
         التصنيف
        </div>
        <div class="flex flex-wrap gap-2"><button class="chip active px-3 py-2 rounded-xl bg-emerald-600 text-white text-sm font-semibold hover:brightness-110 transition" data-category="all" data-translate="all">الكل</button> <button class="chip px-3 py-2 rounded-xl bg-emerald-100/80 text-emerald-900 text-sm font-semibold hover:bg-emerald-200 transition" data-category="indoor" data-translate="indoor">داخلية</button> <button class="chip px-3 py-2 rounded-xl bg-emerald-100/80 text-emerald-900 text-sm font-semibold hover:bg-emerald-200 transition" data-category="outdoor" data-translate="outdoor">خارجية</button> <button class="chip px-3 py-2 rounded-xl bg-emerald-100/80 text-emerald-900 text-sm font-semibold hover:bg-emerald-200 transition" data-category="herbs" data-translate="herbs">أعشاب</button>
        </div>
       </div>
      </div>
      <div id="plantsGrid" class="mt-5 grid sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      <div id="emptyState" class="hidden mt-6 rounded-2xl p-6 text-center bg-emerald-800/40 border border-emerald-600/30 text-emerald-100" data-translate="noResults">
       لا توجد نتائج مطابقة. جرّب كلمة أخرى أو تصنيفًا مختلفًا.
      </div>
     </div>
    </section><!-- Lessons -->
    <section id="lessons" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <div class="flex items-center justify-between flex-wrap gap-3">
       <h2 data-translate="lessonsTitle" class="text-3xl md:text-4xl font-extrabold text-white">دروس قصيرة</h2>
       <div data-translate="lessonsSubtitle" class="text-emerald-100/90">
        تعلم خطوة بخطوة
       </div>
      </div>
      <p data-translate="lessonsDesc" class="mt-3 text-emerald-100/90 max-w-3xl">دروس مبسطة وعملية لتعلم أساسيات العناية بالنباتات. كل درس يركز على مهارة واحدة يمكنك تطبيقها مباشرة.</p>
     </div>
     <div class="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-5"><!-- Lesson Card 1 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M12 2a7 7 0 00-7 7v7l7 4 7-4V9a7 7 0 00-7-7z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">ريّ النباتات دون إفراط</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">كيف توازن بين كمية الماء واحتياجات التربة والضوء.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        راقب جفاف سطح التربة 2-3 سم قبل الري. استخدم أصيصًا به ثقوب تصريف، وتجنّب الماء الراكد في الصحن.
       </div>
      </article><!-- Lesson Card 2 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M12 7c-2.76 0-5 2.24-5 5s2.24 5 5 5 5-2.24 5-5-2.24-5-5-5zM2 13h2c.55 0 1-.45 1-1s-.45-1-1-1H2c-.55 0-1 .45-1 1s.45 1 1 1zm18 0h2c.55 0 1-.45 1-1s-.45-1-1-1h-2c-.55 0-1 .45-1 1s.45 1 1 1zM11 2v2c0 .55.45 1 1 1s1-.45 1-1V2c0-.55-.45-1-1-1s-1 .45-1 1zm0 18v2c0 .55.45 1 1 1s1-.45 1-1v-2c0-.55-.45-1-1-1s-1 .45-1 1z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">الضوء المناسب لكل نبتة</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">اعرف الفرق بين الضوء المباشر وغير المباشر.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        النباتات الورقية تفضّل الضوء الساطع غير المباشر قرب النوافذ. نباتات العصاريات تتحمّل نورًا أقوى.
       </div>
      </article><!-- Lesson Card 3 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M12 2a10 10 0 00-10 10h4a6 6 0 1112 0h4A10 10 0 0012 2z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">التربة وخلطات الزراعة</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">اختَر خليطًا مناسبًا للتصريف والتهوية.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        استخدم خليطًا من البيتموس والبيرلايت والكومبوست بنسب متوازنة. تأكد من وجود تصريف جيد لتجنب تعفن الجذور.
       </div>
      </article><!-- Lesson Card 4 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M19 3H5c-1.1 0-2 .9-2 2v14c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2V5c0-1.1-.9-2-2-2zm-5 14H7v-2h7v2zm3-4H7v-2h10v2zm0-4H7V7h10v2z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">التسميد الصحيح</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">متى وكيف تضيف السماد لنباتاتك.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        سمّد نباتاتك خلال موسم النمو (الربيع والصيف) كل 2-4 أسابيع. استخدم سمادًا متوازنًا وخفف التركيز إلى النصف.
       </div>
      </article><!-- Lesson Card 5 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M9 13.75c-2.34 0-7 1.17-7 3.5V19h14v-1.75c0-2.33-4.66-3.5-7-3.5zM4.34 17c.84-.58 2.87-1.25 4.66-1.25s3.82.67 4.66 1.25H4.34zM9 12c1.93 0 3.5-1.57 3.5-3.5S10.93 5 9 5 5.5 6.57 5.5 8.5 7.07 12 9 12zm0-5c.83 0 1.5.67 1.5 1.5S9.83 10 9 10s-1.5-.67-1.5-1.5S8.17 7 9 7zm7.04 6.81c1.16.84 1.96 1.96 1.96 3.44V19h4v-1.75c0-2.02-3.5-3.17-5.96-3.44zM15 12c1.93 0 3.5-1.57 3.5-3.5S16.93 5 15 5c-.54 0-1.04.13-1.5.35.63.89 1 1.98 1 3.15s-.37 2.26-1 3.15c.46.22.96.35 1.5.35z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">التكاثر بالعقل</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">أكثر نباتاتك بطريقة سهلة وفعالة.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        اقطع ساقًا بطول 10-15 سم تحت عقدة، أزل الأوراق السفلية، وضعها في ماء أو تربة رطبة. الجذور تظهر خلال 2-4 أسابيع.
       </div>
      </article><!-- Lesson Card 6 -->
      <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition">
       <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-emerald-200 grid place-items-center text-emerald-800">
         <svg viewbox="0 0 24 24" class="w-6 h-6" fill="currentColor">
          <path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
         </svg>
        </div>
        <h3 class="font-bold text-emerald-900">التعرف على الآفات</h3>
       </div>
       <p class="mt-3 text-emerald-800/90">كيف تكتشف وتعالج المشاكل الشائعة.</p><button class="toggle-lesson mt-4 inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-[#6a5237] text-white font-semibold hover:brightness-110 transition" data-translate="readLesson"> اقرأ الدرس 
        <svg viewbox="0 0 24 24" class="w-5 h-5 transition-transform" fill="currentColor">
         <path d="M12 16l-6-6h12z" />
        </svg></button>
       <div class="lesson-content hidden mt-4 p-4 rounded-xl bg-white/80 border border-emerald-200 text-emerald-900">
        افحص أوراق نباتاتك أسبوعيًا. البقع البنية قد تعني فطريات، والأوراق الصفراء قد تشير لري زائد أو نقص تغذية.
       </div>
      </article>
     </div>
    </section><!-- Club -->
    <section id="club" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <div class="flex items-start justify-between gap-6 flex-wrap">
       <div class="max-w-3xl">
        <h2 data-translate="clubTitle" class="text-3xl md:text-4xl font-extrabold text-white">نادي جذور</h2>
        <p data-translate="clubDesc" class="mt-3 text-emerald-100/90">مساحة لعشّاق النباتات نتبادل فيها الخبرات، نزرع معًا، ونتعلم عبر لقاءات وورش عمل شهرية.</p>
        <div class="mt-5 flex flex-wrap gap-3"><button id="joinClubMain" data-translate="registerNow" class="px-5 py-3 rounded-xl bg-gradient-to-r from-[#a18b72] to-[#6a5237] text-white font-bold shadow-lg hover:shadow-xl hover:brightness-110 transition"> سجل الآن </button> <a href="#contact" data-route="contact" data-translate="contactInquiry" class="px-5 py-3 rounded-xl bg-white/90 text-emerald-900 font-bold shadow hover:shadow-lg hover:brightness-105 transition"> تواصل للاستفسار </a>
        </div>
       </div>
       <div class="grid grid-cols-2 gap-3 min-w-[280px]">
        <div class="rounded-2xl p-5 bg-emerald-50/90">
         <div data-translate="monthlyWorkshops" class="text-emerald-800 font-bold">
          ورش شهرية
         </div>
         <div data-translate="monthlyWorkshopsDesc" class="text-emerald-800/80 text-sm mt-1">
          تعلم تطبيقي مباشر
         </div>
        </div>
        <div class="rounded-2xl p-5 bg-emerald-50/90">
         <div data-translate="activeCommunity" class="text-emerald-800 font-bold">
          مجتمع نشط
         </div>
         <div data-translate="activeCommunityDesc" class="text-emerald-800/80 text-sm mt-1">
          تبادل الخبرات
         </div>
        </div>
        <div class="rounded-2xl p-5 bg-emerald-50/90">
         <div data-translate="fieldTrips" class="text-emerald-800 font-bold">
          جولات ميدانية
         </div>
         <div data-translate="fieldTripsDesc" class="text-emerald-800/80 text-sm mt-1">
          زيارات للمشاتل
         </div>
        </div>
        <div class="rounded-2xl p-5 bg-emerald-50/90">
         <div data-translate="exclusiveResources" class="text-emerald-800 font-bold">
          موارد حصرية
         </div>
         <div data-translate="exclusiveResourcesDesc" class="text-emerald-800/80 text-sm mt-1">
          أدلة ومراجع
         </div>
        </div>
       </div>
      </div>
     </div><!-- Membership Request Form -->
     <div class="mt-8 rounded-3xl p-6 md:p-8 bg-white/90 shadow-soft max-w-3xl mx-auto">
      <h3 data-translate="membershipRequest" class="text-xl font-extrabold text-emerald-900">طلب عضوية</h3>
      <p data-translate="membershipRequestDesc" class="mt-1 text-emerald-800/80 text-sm">املأ البيانات لتقديم طلب الانضمام إلى نادي جذور</p>
      <form id="clubForm" class="mt-4 space-y-4">
       <div class="grid sm:grid-cols-2 gap-4">
        <div><label for="memberName" data-translate="fullName" class="block text-emerald-900 font-semibold mb-1 text-sm">الاسم الكامل</label> <input id="memberName" type="text" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500">
        </div>
        <div><label for="memberEmail" data-translate="email" class="block text-emerald-900 font-semibold mb-1 text-sm">البريد الإلكتروني</label> <input id="memberEmail" type="email" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500">
        </div>
       </div>
       <div><label for="memberPhone" data-translate="phone" class="block text-emerald-900 font-semibold mb-1 text-sm">رقم الهاتف</label> <input id="memberPhone" type="tel" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500">
       </div>
       <div><label for="memberInterest" data-translate="interest" class="block text-emerald-900 font-semibold mb-1 text-sm">ما الذي يهمك في النباتات؟</label> <textarea id="memberInterest" rows="2" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500"></textarea>
       </div>
       <div class="flex items-center justify-between gap-3 pt-2 flex-wrap">
        <div data-translate="demoNote" class="text-xs text-emerald-700">
         طلباتك تُرسل كمحاكاة داخلية للعرض.
        </div><button type="submit" data-translate="submitRequest" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-emerald-900 font-bold text-sm shadow-lg hover:shadow-xl hover:brightness-110 transition"> إرسال الطلب </button>
       </div>
      </form>
      <div id="clubSuccess" class="hidden mt-4 space-y-4">
       <div class="rounded-xl p-4 bg-emerald-100 border-2 border-emerald-500 text-emerald-900">
        <div class="flex items-center gap-3">
         <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
         </svg>
         <div>
          <div data-translate="requestSuccess" class="font-bold text-sm">
           تم إرسال طلبك بنجاح!
          </div>
          <div data-translate="requestSuccessMsg" class="text-xs">
           سنتواصل معك قريبًا عبر البريد الإلكتروني.
          </div>
         </div>
        </div>
       </div><!-- Membership Card -->
       <div class="rounded-2xl overflow-hidden shadow-xl border-2 border-emerald-500 bg-gradient-to-br from-emerald-600 via-emerald-700 to-teal-800 p-6 relative"><!-- Decorative elements -->
        <div class="absolute top-0 right-0 w-32 h-32 bg-white/10 rounded-full -translate-y-16 translate-x-16"></div>
        <div class="absolute bottom-0 left-0 w-24 h-24 bg-white/10 rounded-full translate-y-12 -translate-x-12"></div>
        <div class="relative z-10">
         <div class="flex items-start justify-between mb-6">
          <div>
           <div class="text-white/90 text-xs font-semibold mb-1">
            بطاقة عضوية
           </div>
           <div class="text-white font-extrabold text-2xl">
            نادي جذور
           </div>
          </div>
          <div class="w-12 h-12 rounded-xl bg-white/20 backdrop-blur grid place-items-center text-2xl">
           🌱
          </div>
         </div>
         <div class="space-y-3 mb-6">
          <div>
           <div class="text-white/70 text-xs mb-1">
            اسم العضو
           </div>
           <div id="memberCardName" class="text-white font-bold text-lg">
            ---
           </div>
          </div>
          <div class="grid grid-cols-2 gap-4">
           <div>
            <div class="text-white/70 text-xs mb-1">
             رقم العضوية
            </div>
            <div id="memberCardId" class="text-white font-bold">
             JD-2024-001
            </div>
           </div>
           <div>
            <div class="text-white/70 text-xs mb-1">
             تاريخ الانضمام
            </div>
            <div id="memberCardDate" class="text-white font-bold">
             ---
            </div>
           </div>
          </div>
         </div>
         <div class="flex items-center justify-between pt-4 border-t border-white/20">
          <div class="text-white/80 text-xs">
           عضو نشط
          </div><button id="downloadCard" class="px-4 py-2 rounded-lg bg-white/20 hover:bg-white/30 backdrop-blur text-white text-xs font-semibold transition flex items-center gap-2">
           <svg viewbox="0 0 24 24" class="w-4 h-4" fill="currentColor"><path d="M19 12v7H5v-7H3v7c0 1.1.9 2 2 2h14c1.1 0 2-.9 2-2v-7h-2zm-6 .67l2.59-2.58L17 11.5l-5 5-5-5 1.41-1.41L11 12.67V3h2z" />
           </svg> حفظ البطاقة </button>
         </div>
        </div>
       </div>
      </div>
     </div><!-- Upcoming Events -->
     <div class="mt-8 rounded-3xl p-8 md:p-10 bg-emerald-800/40 border border-emerald-600/30">
      <h3 data-translate="upcomingEvents" class="text-2xl font-extrabold text-white">الفعاليات القادمة</h3>
      <div class="mt-5 space-y-4">
       <div class="rounded-2xl p-5 bg-white/90 flex items-start gap-4">
        <div class="w-16 h-16 rounded-xl bg-emerald-600 text-white flex flex-col items-center justify-center flex-shrink-0">
         <div class="text-2xl font-bold">
          15
         </div>
         <div class="text-xs">
          مارس
         </div>
        </div>
        <div class="flex-1">
         <h4 class="font-bold text-emerald-900">ورشة زراعة الأعشاب المنزلية</h4>
         <p class="text-emerald-800/80 text-sm mt-1">تعلم كيفية زراعة الريحان والنعناع والبقدونس في المنزل</p>
         <div class="mt-2 text-emerald-700 text-sm font-semibold">
          📍 مقر النادي | ⏰ 4:00 مساءً
         </div>
        </div>
       </div>
       <div class="rounded-2xl p-5 bg-white/90 flex items-start gap-4">
        <div class="w-16 h-16 rounded-xl bg-teal-600 text-white flex flex-col items-center justify-center flex-shrink-0">
         <div class="text-2xl font-bold">
          22
         </div>
         <div class="text-xs">
          مارس
         </div>
        </div>
        <div class="flex-1">
         <h4 class="font-bold text-emerald-900">جولة في المشتل البلدي</h4>
         <p class="text-emerald-800/80 text-sm mt-1">زيارة ميدانية للتعرف على أنواع النباتات المحلية</p>
         <div class="mt-2 text-emerald-700 text-sm font-semibold">
          📍 المشتل البلدي | ⏰ 9:00 صباحًا
         </div>
        </div>
       </div>
       <div class="rounded-2xl p-5 bg-white/90 flex items-start gap-4">
        <div class="w-16 h-16 rounded-xl bg-emerald-500 text-white flex flex-col items-center justify-center flex-shrink-0">
         <div class="text-2xl font-bold">
          29
         </div>
         <div class="text-xs">
          مارس
         </div>
        </div>
        <div class="flex-1">
         <h4 class="font-bold text-emerald-900">لقاء تبادل الشتلات</h4>
         <p class="text-emerald-800/80 text-sm mt-1">احضر شتلاتك وتبادلها مع أعضاء النادي</p>
         <div class="mt-2 text-emerald-700 text-sm font-semibold">
          📍 حديقة الحي | ⏰ 5:00 مساءً
         </div>
        </div>
       </div>
      </div>
     </div>
    </section><!-- About -->
    <section id="about" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <h2 data-translate="aboutTitle" class="text-3xl md:text-4xl font-extrabold text-white">من نحن</h2>
      <p data-translate="aboutDesc" class="mt-3 text-emerald-100/90 max-w-3xl leading-relaxed">"جذور" منصة تعليمية عربية متخصصة في عالم النباتات والزراعة المنزلية. نؤمن أن المعرفة تنمو بالفضول والممارسة، ونسعى لتبسيط عالم النباتات لكل الأعمار عبر محتوى عربي موثوق، تجارب عملية، ومجتمع داعم.</p>
     </div><!-- Our Story -->
     <div class="mt-8 rounded-3xl p-8 md:p-10 bg-emerald-50/95 border border-emerald-200/70">
      <h3 data-translate="ourStory" class="text-2xl md:text-3xl font-extrabold text-emerald-900">قصتنا</h3>
      <div class="mt-4 space-y-4 text-emerald-800/90 leading-relaxed">
       <p>بدأت "جذور" من شغف بسيط بالنباتات ورغبة في مشاركة هذا الشغف مع الآخرين. لاحظنا أن معظم المحتوى التعليمي عن النباتات متوفر بلغات أجنبية، وأن المحتوى العربي غالبًا ما يكون مبعثرًا أو غير منظم.</p>
       <p>قررنا إنشاء مساحة عربية شاملة تجمع المعرفة العملية، الدروس المبسطة، والمجتمع الداعم في مكان واحد. هدفنا أن نجعل تجربة زراعة النباتات والعناية بها ممتعة وسهلة للجميع.</p>
      </div>
     </div><!-- Our Values -->
     <div class="mt-8 rounded-3xl p-8 md:p-10 bg-emerald-800/40 border border-emerald-600/30">
      <h3 data-translate="ourValues" class="text-2xl md:text-3xl font-extrabold text-white">قيمنا</h3>
      <div class="mt-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M12 3L1 9l11 6 9-4.91V17h2V9L12 3z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">التعليم الممتع</h4>
        <p class="text-emerald-800/90 text-sm mt-2">نقدم دروسًا قصيرة وأنشطة تفاعلية تجعل التعلم ممتعًا وسهلًا.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M16 11c1.66 0 2.99-1.34 2.99-3S17.66 5 16 5c-1.66 0-3 1.34-3 3s1.34 3 3 3zm-8 0c1.66 0 2.99-1.34 2.99-3S9.66 5 8 5C6.34 5 5 6.34 5 8s1.34 3 3 3zm0 2c-2.33 0-7 1.17-7 3.5V19h14v-2.5c0-2.33-4.67-3.5-7-3.5zm8 0c-.29 0-.62.02-.97.05 1.16.84 1.97 1.97 1.97 3.45V19h6v-2.5c0-2.33-4.67-3.5-7-3.5z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">المجتمع الداعم</h4>
        <p class="text-emerald-800/90 text-sm mt-2">نبني مجتمعًا حيًا يشارك الخبرات ويشجع الاستمرارية.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">المصداقية</h4>
        <p class="text-emerald-800/90 text-sm mt-2">نقدم معلومات موثوقة ومجربة من خبراء ومحبي النباتات.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">السهولة والوضوح</h4>
        <p class="text-emerald-800/90 text-sm mt-2">محتوى مبسط بالعربية، سهل الوصول ومناسب للجميع.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M17 8C8 10 5.9 16.17 3.82 21.34l1.89.66L5.71 22C8.1 16.83 10.03 10.66 19 9l-2-1z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">الاستدامة</h4>
        <p class="text-emerald-800/90 text-sm mt-2">نشجع الممارسات الصديقة للبيئة والزراعة المستدامة.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90">
        <div class="w-12 h-12 rounded-xl bg-emerald-100 grid place-items-center mb-4">
         <svg viewbox="0 0 24 24" class="w-7 h-7 text-emerald-700" fill="currentColor"><path d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z" />
         </svg>
        </div>
        <h4 class="font-bold text-emerald-900 text-lg">التميز</h4>
        <p class="text-emerald-800/90 text-sm mt-2">نسعى دائمًا لتقديم أفضل تجربة تعليمية ممكنة.</p>
       </div>
      </div>
     </div><!-- Why Choose Us -->
     <div class="mt-8 rounded-3xl p-8 md:p-10 bg-white/90 border border-emerald-200/70">
      <h3 data-translate="whyUs" class="text-2xl md:text-3xl font-extrabold text-emerald-900">لماذا جذور؟</h3>
      <div class="mt-6 grid sm:grid-cols-2 gap-5">
       <div class="flex items-start gap-4">
        <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white grid place-items-center flex-shrink-0 mt-1"><span class="font-bold">✓</span>
        </div>
        <div>
         <h4 class="font-bold text-emerald-900">محتوى عربي أصيل</h4>
         <p class="text-emerald-800/90 text-sm mt-1">مصمم بالعربية أولًا وبأسلوب بصري واضح يناسب ثقافتنا.</p>
        </div>
       </div>
       <div class="flex items-start gap-4">
        <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white grid place-items-center flex-shrink-0 mt-1"><span class="font-bold">✓</span>
        </div>
        <div>
         <h4 class="font-bold text-emerald-900">نصائح عملية مجربة</h4>
         <p class="text-emerald-800/90 text-sm mt-1">نماذج عملية ونصائح مجرّبة للعناية بالنباتات في بيئتنا.</p>
        </div>
       </div>
       <div class="flex items-start gap-4">
        <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white grid place-items-center flex-shrink-0 mt-1"><span class="font-bold">✓</span>
        </div>
        <div>
         <h4 class="font-bold text-emerald-900">مجتمع نشط</h4>
         <p class="text-emerald-800/90 text-sm mt-1">مجتمع يشارك الخبرات ويشجع الاستمرارية والتطور.</p>
        </div>
       </div>
       <div class="flex items-start gap-4">
        <div class="w-8 h-8 rounded-lg bg-emerald-600 text-white grid place-items-center flex-shrink-0 mt-1"><span class="font-bold">✓</span>
        </div>
        <div>
         <h4 class="font-bold text-emerald-900">سهل الوصول</h4>
         <p class="text-emerald-800/90 text-sm mt-1">محتوى خفيف يناسب الجوال وسهل الوصول في أي وقت.</p>
        </div>
       </div>
      </div>
     </div><!-- Team -->
     <div class="mt-8 rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30">
      <h3 data-translate="ourTeam" class="text-2xl md:text-3xl font-extrabold text-white">فريقنا</h3>
      <p class="mt-3 text-emerald-100/90">فريق "جذور" مكون من محبي النباتات، مزارعين هواة ومحترفين، ومصممين يعملون معًا لتقديم أفضل تجربة تعليمية.</p>
      <div class="mt-6 grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
       <div class="rounded-2xl p-6 bg-white/90 text-center">
        <div class="w-20 h-20 rounded-full bg-emerald-200 mx-auto grid place-items-center text-4xl">
         🌱
        </div>
        <h4 class="mt-4 font-bold text-emerald-900">فريق المحتوى</h4>
        <p class="text-emerald-800/90 text-sm mt-2">يعملون على إنشاء دروس ومقالات مفيدة وممتعة.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90 text-center">
        <div class="w-20 h-20 rounded-full bg-emerald-200 mx-auto grid place-items-center text-4xl">
         🎨
        </div>
        <h4 class="mt-4 font-bold text-emerald-900">فريق التصميم</h4>
        <p class="text-emerald-800/90 text-sm mt-2">يصممون تجربة بصرية جميلة وسهلة الاستخدام.</p>
       </div>
       <div class="rounded-2xl p-6 bg-white/90 text-center">
        <div class="w-20 h-20 rounded-full bg-emerald-200 mx-auto grid place-items-center text-4xl">
         👥
        </div>
        <h4 class="mt-4 font-bold text-emerald-900">فريق المجتمع</h4>
        <p class="text-emerald-800/90 text-sm mt-2">يديرون نادي جذور والفعاليات والورش الشهرية.</p>
       </div>
      </div>
     </div>
    </section><!-- Support -->
    <section id="support" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <h2 data-translate="supportTitle" class="text-3xl md:text-4xl font-extrabold text-white">الدعم والمساعدة</h2>
      <p data-translate="supportDesc" class="mt-3 text-emerald-100/90 max-w-3xl">نحن هنا لمساعدتك! إذا كان لديك أي استفسار أو مشكلة، يمكنك تصفح الأسئلة الشائعة أو إرسال شكوى وسنرد عليك في أقرب وقت.</p>
     </div><!-- FAQ Section -->
     <div class="mt-8 rounded-3xl p-6 md:p-8 bg-emerald-50/95 border border-emerald-200/70 max-w-3xl mx-auto">
      <h3 data-translate="faqTitle" class="text-xl font-extrabold text-emerald-900">الأسئلة الشائعة</h3>
      <p data-translate="faqSubtitle" class="mt-1 text-emerald-800/90 text-sm">إجابات سريعة على أكثر الأسئلة شيوعًا</p>
      <div class="mt-4 space-y-3"><!-- FAQ Item 1 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">كيف أبدأ في زراعة النباتات المنزلية؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         ابدأ بنباتات سهلة العناية مثل البوتس أو الصبار. اختر مكانًا مناسبًا بإضاءة جيدة، واستخدم تربة ذات تصريف جيد، وتعلم احتياجات الري لكل نبتة. يمكنك الاطلاع على قسم الدروس للمزيد من التفاصيل.
        </div>
       </div><!-- FAQ Item 2 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">كم مرة يجب أن أروي نباتاتي؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         يعتمد ذلك على نوع النبات والموسم. بشكل عام، افحص التربة قبل الري - إذا كانت جافة على عمق 2-3 سم، فقد حان وقت الري. النباتات العصارية تحتاج ريًا أقل من النباتات الورقية.
        </div>
       </div><!-- FAQ Item 3 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">ما هي أفضل النباتات للمبتدئين؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         أفضل النباتات للمبتدئين: البوتس (سهل جدًا)، السانسيفيريا (يتحمل الإهمال)، الصبار (يحتاج ري قليل)، العنكبوت (ينمو بسرعة)، والنعناع (عشب سهل ومفيد).
        </div>
       </div><!-- FAQ Item 4 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">كيف أعرف إذا كانت نبتتي مريضة؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         علامات المرض تشمل: اصفرار الأوراق (قد يعني ري زائد أو نقص تغذية)، بقع بنية (فطريات محتملة)، ذبول (نقص ماء أو تعفن جذور)، أو وجود حشرات صغيرة. راجع درس "التعرف على الآفات" للمزيد.
        </div>
       </div><!-- FAQ Item 5 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">هل يمكنني الانضمام لنادي جذور مجانًا؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         نعم! الانضمام لنادي جذور مجاني تمامًا. ستحصل على دعوات للورش الشهرية، الجولات الميدانية، وإمكانية التواصل مع مجتمع محبي النباتات. املأ نموذج التسجيل في صفحة النادي.
        </div>
       </div><!-- FAQ Item 6 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">ما الفرق بين الضوء المباشر وغير المباشر؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         الضوء المباشر: أشعة الشمس تصل للنبات مباشرة (مثل النافذة الجنوبية). الضوء غير المباشر: ضوء ساطع لكن مفلتر (مثل قرب النافذة أو خلف ستارة شفافة). معظم النباتات الداخلية تفضل الضوء غير المباشر.
        </div>
       </div><!-- FAQ Item 7 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">متى يجب أن أنقل نبتتي لأصيص أكبر؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         انقل النبتة عندما تلاحظ جذورًا تخرج من فتحات التصريف، أو عندما يتباطأ النمو رغم العناية الجيدة، أو كل 1-2 سنة للنباتات سريعة النمو. أفضل وقت للنقل هو الربيع.
        </div>
       </div><!-- FAQ Item 8 -->
       <div class="faq-item rounded-xl bg-white border border-emerald-200 overflow-hidden"><button class="faq-question w-full px-4 py-3 flex items-center justify-between text-right hover:bg-emerald-50 transition"> <span class="font-semibold text-emerald-900 text-sm">كيف أتواصل مع فريق جذور؟</span>
         <svg class="faq-icon w-5 h-5 text-emerald-600 transition-transform flex-shrink-0" viewbox="0 0 24 24" fill="currentColor"><path d="M12 16l-6-6h12z" />
         </svg></button>
        <div class="faq-answer hidden px-4 pb-3 text-emerald-800/90 text-sm">
         يمكنك التواصل معنا عبر نموذج الشكاوى أدناه، أو عبر صفحة "تواصل معنا"، أو عبر البريد الإلكتروني: Jdoor1@gmail.com. نرد عادة خلال 24 ساعة.
        </div>
       </div>
      </div>
     </div><!-- Complaint Form -->
     <div class="mt-8 rounded-3xl p-6 md:p-8 bg-white/90 border border-emerald-200/70 shadow-soft max-w-3xl mx-auto">
      <h3 data-translate="complaintFormTitle" class="text-xl font-extrabold text-emerald-900">نموذج الشكاوى والاقتراحات</h3>
      <p data-translate="complaintFormDesc" class="mt-1 text-emerald-800/90 text-sm">نقدّر ملاحظاتك! إذا واجهت أي مشكلة أو لديك اقتراح لتحسين الموقع، يرجى ملء النموذج أدناه.</p>
      <form id="complaintForm" class="mt-4 space-y-4">
       <div class="grid sm:grid-cols-2 gap-5">
        <div><label for="complaintName" data-translate="fullName" class="block text-emerald-900 font-semibold mb-2">الاسم الكامل</label> <input id="complaintName" type="text" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="مثال: أحمد محمد">
        </div>
        <div><label for="complaintEmail" data-translate="email" class="block text-emerald-900 font-semibold mb-2">البريد الإلكتروني</label> <input id="complaintEmail" type="email" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="you@example.com">
        </div>
       </div>
       <div><label for="complaintType" data-translate="messageType" class="block text-emerald-900 font-semibold mb-2">نوع الرسالة</label> <select id="complaintType" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500"> <option value="" data-translate="selectType">اختر نوع الرسالة</option> <option value="complaint" data-translate="complaint">شكوى</option> <option value="suggestion" data-translate="suggestion">اقتراح</option> <option value="technical" data-translate="technical">مشكلة تقنية</option> <option value="content" data-translate="contentInquiry">استفسار عن المحتوى</option> <option value="other" data-translate="other">أخرى</option> </select>
       </div>
       <div><label for="complaintSubject" data-translate="subject" class="block text-emerald-900 font-semibold mb-2">الموضوع</label> <input id="complaintSubject" type="text" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="عنوان مختصر للموضوع">
       </div>
       <div><label for="complaintMessage" data-translate="details" class="block text-emerald-900 font-semibold mb-2">التفاصيل</label> <textarea id="complaintMessage" rows="5" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="اشرح المشكلة أو الاقتراح بالتفصيل..."></textarea>
       </div>
       <div><label for="complaintPriority" data-translate="priority" class="block text-emerald-900 font-semibold mb-2">الأولوية</label>
        <div class="flex flex-wrap gap-3"><label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border-2 border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="radio" name="priority" value="low" checked class="accent-emerald-600"> <span data-translate="low" class="text-sm font-semibold text-emerald-900">منخفضة</span> </label> <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border-2 border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="radio" name="priority" value="medium" class="accent-emerald-600"> <span data-translate="medium" class="text-sm font-semibold text-emerald-900">متوسطة</span> </label> <label class="inline-flex items-center gap-2 px-4 py-2 rounded-xl bg-white border-2 border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="radio" name="priority" value="high" class="accent-emerald-600"> <span data-translate="high" class="text-sm font-semibold text-emerald-900">عالية</span> </label>
        </div>
       </div>
       <div class="flex items-center justify-between gap-3 pt-2 flex-wrap">
        <div data-translate="responseTime" class="text-sm text-emerald-700">
         سنرد على رسالتك في أقرب وقت ممكن.
        </div><button type="submit" data-translate="sendMessage" class="px-6 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-emerald-900 font-bold shadow-lg hover:shadow-xl hover:brightness-110 transition"> إرسال الرسالة </button>
       </div>
      </form>
      <div id="complaintSuccess" class="hidden mt-4 rounded-xl p-4 bg-emerald-100 border-2 border-emerald-500 text-emerald-900">
       <div class="flex items-center gap-3">
        <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
        </svg>
        <div>
         <div data-translate="messageSent" class="font-bold text-sm">
          تم إرسال رسالتك بنجاح!
         </div>
         <div data-translate="messageSentDesc" class="text-xs">
          شكرًا لتواصلك معنا. سنرد عليك عبر البريد الإلكتروني قريبًا.
         </div>
        </div>
       </div>
      </div>
     </div>
    </section><!-- Glossary -->
    <section id="glossary" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <div class="flex items-center justify-between flex-wrap gap-3">
       <h2 data-translate="glossaryTitle" class="text-3xl md:text-4xl font-extrabold text-white">مكتبة المصطلحات</h2>
       <div data-translate="glossarySubtitle" class="text-emerald-100/90">
        ابحث عن معنى سريع
       </div>
      </div>
      <div class="mt-4 grid md:grid-cols-3 gap-4 items-end">
       <div class="md:col-span-2"><label data-translate="searchTerm" class="block text-emerald-100/90 mb-2" for="glossarySearch">ابحث عن مصطلح</label> <input id="glossarySearch" type="text" data-translate-placeholder="searchTermPlaceholder" placeholder="مثل: تصريف، تحمّل الجفاف..." class="w-full rounded-2xl bg-white/90 border border-emerald-200/70 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30">
       </div>
       <div><button id="resetGlossary" data-translate="reset" class="w-full px-4 py-3 rounded-xl bg-white/90 text-emerald-900 font-semibold shadow hover:shadow-lg hover:brightness-105 transition">إعادة تعيين</button>
       </div>
      </div>
      <div id="glossaryList" class="mt-5 grid sm:grid-cols-2 lg:grid-cols-3 gap-5"></div>
      <div id="glossaryEmpty" class="hidden mt-6 rounded-2xl p-6 text-center bg-emerald-800/40 border border-emerald-600/30 text-emerald-100" data-translate="noTerms">
       لا توجد مصطلحات مطابقة. جرّب كلمة أخرى.
      </div>
     </div>
    </section><!-- Contact -->
    <section id="contact" class="view hidden">
     <div class="rounded-3xl p-8 md:p-10 bg-[#6a5237]/35 border border-[#6a5237]/30 shadow-soft">
      <h2 data-translate="contactTitle" class="text-3xl md:text-4xl font-extrabold text-white">تواصل معنا</h2>
      <p data-translate="contactDesc" class="mt-3 text-emerald-100/90 max-w-3xl">راسلنا في أي وقت، نحب سماع أفكارك واقتراحاتك.</p>
     </div><!-- Contact Form -->
     <div class="mt-8 rounded-3xl p-6 md:p-8 bg-white/90 border border-emerald-200/70 shadow-soft max-w-3xl mx-auto">
      <h3 data-translate="contactFormTitle" class="text-xl font-extrabold text-emerald-900">نموذج التواصل</h3>
      <p data-translate="contactFormDesc" class="mt-1 text-emerald-800/80 text-sm">املأ البيانات وسنرد عليك في أقرب وقت</p>
      <form id="contactForm" class="mt-4 space-y-4">
       <div class="grid sm:grid-cols-2 gap-4">
        <div><label data-translate="name" class="block text-emerald-900 font-semibold mb-1 text-sm" for="contactName">الاسم</label> <input id="contactName" name="contactName" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="اسمك الكامل">
        </div>
        <div><label data-translate="email" class="block text-emerald-900 font-semibold mb-1 text-sm" for="contactEmail">البريد الإلكتروني</label> <input id="contactEmail" name="contactEmail" type="email" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="you@example.com">
        </div>
       </div>
       <div><label data-translate="yourMessage" class="block text-emerald-900 font-semibold mb-1 text-sm" for="contactMessage">رسالتك</label> <textarea id="contactMessage" name="contactMessage" rows="5" required class="w-full rounded-xl bg-white border-2 border-emerald-200 px-3 py-2 text-sm focus:outline-none focus:ring-4 focus:ring-emerald-400/30 focus:border-emerald-500" placeholder="أخبرنا بما يدور في بالك..."></textarea>
       </div>
       <div class="flex items-center justify-between gap-3 pt-2 flex-wrap">
        <div class="flex items-center gap-2 text-emerald-700 text-xs">
         <svg viewbox="0 0 24 24" class="w-4 h-4" fill="currentColor">
          <path d="M2 12l5 5L22 4" />
         </svg><span data-translate="responseNote">نرد عادة خلال 24 ساعة</span>
        </div><button type="submit" data-translate="sendMessage" class="px-4 py-2 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-emerald-900 font-bold text-sm shadow-lg hover:shadow-xl hover:brightness-110 transition"> إرسال الرسالة </button>
       </div>
      </form>
      <div id="contactSuccess" class="hidden mt-4 rounded-xl p-4 bg-emerald-100 border-2 border-emerald-500 text-emerald-900">
       <div class="flex items-center gap-3">
        <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z" />
        </svg>
        <div>
         <div data-translate="contactSuccessTitle" class="font-bold text-sm">
          تم استلام رسالتك!
         </div>
         <div data-translate="contactSuccessMsg" class="text-xs">
          سنعود إليك قريبًا عبر البريد الإلكتروني.
         </div>
        </div>
       </div>
      </div>
     </div><!-- Contact Info -->
     <div class="mt-8 rounded-3xl p-5 md:p-6 bg-emerald-800/40 border border-emerald-600/30 max-w-3xl mx-auto">
      <h3 data-translate="otherContact" class="text-lg font-extrabold text-white">طرق التواصل الأخرى</h3>
      <div class="mt-4 grid sm:grid-cols-2 gap-4">
       <div class="rounded-xl p-4 bg-white/90 flex items-start gap-3">
        <div class="w-10 h-10 rounded-lg bg-emerald-100 grid place-items-center flex-shrink-0">
         <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-700" fill="currentColor"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z" />
         </svg>
        </div>
        <div>
         <h4 data-translate="emailLabel" class="font-bold text-emerald-900 text-sm">البريد الإلكتروني</h4>
         <p class="text-emerald-800/90 text-xs mt-1 break-all">Jdoor1@gmail.com</p><button id="copyEmail" data-translate="copyEmail" class="mt-2 text-emerald-700 hover:text-emerald-900 underline decoration-emerald-300/60 decoration-2 underline-offset-4 text-xs">نسخ البريد</button>
        </div>
       </div>
       <div class="rounded-xl p-4 bg-white/90 flex items-start gap-3">
        <div class="w-10 h-10 rounded-lg bg-emerald-100 grid place-items-center flex-shrink-0">
         <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-700" fill="currentColor"><path d="M7.8 2h8.4C19.4 2 22 4.6 22 7.8v8.4a5.8 5.8 0 0 1-5.8 5.8H7.8C4.6 22 2 19.4 2 16.2V7.8A5.8 5.8 0 0 1 7.8 2m-.2 2A3.6 3.6 0 0 0 4 7.6v8.8C4 18.39 5.61 20 7.6 20h8.8a3.6 3.6 0 0 0 3.6-3.6V7.6C20 5.61 18.39 4 16.4 4H7.6m9.65 1.5a1.25 1.25 0 0 1 1.25 1.25A1.25 1.25 0 0 1 17.25 8 1.25 1.25 0 0 1 16 6.75a1.25 1.25 0 0 1 1.25-1.25M12 7a5 5 0 0 1 5 5 5 5 0 0 1-5 5 5 5 0 0 1-5-5 5 5 0 0 1 5-5m0 2a3 3 0 0 0-3 3 3 3 0 0 0 3 3 3 3 0 0 0 3-3 3 3 0 0 0-3-3z" />
         </svg>
        </div>
        <div>
         <h4 data-translate="instagram" class="font-bold text-emerald-900 text-sm">إنستغرام</h4><a href="https://instagram.com/jd____ui" target="_blank" rel="noopener noreferrer" class="text-emerald-700 hover:text-emerald-900 text-xs mt-1 inline-block underline decoration-emerald-300/60 decoration-2 underline-offset-4">@jd____ui</a>
         <p data-translate="followUs" class="text-emerald-700 text-xs mt-2">تابعنا للتحديثات اليومية</p>
        </div>
       </div>
      </div>
     </div>
    </section>
   </div>
  </main><!-- Toast -->
  <div id="toast" class="fixed bottom-5 right-5 z-[60] hidden">
   <div class="rounded-xl bg-emerald-900 text-emerald-100 px-4 py-3 shadow-xl border border-emerald-700"><span id="toastMsg">تم النسخ!</span>
   </div>
  </div><!-- Footer -->
  <footer class="relative z-10">
   <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 pb-10">
    <div class="mt-10 rounded-3xl bg-[#6a5237]/35 border border-[#6a5237]/30 p-6 md:p-8">
     <div class="flex flex-col md:flex-row items-start md:items-center justify-between gap-6">
      <div>
       <div id="footerSiteName" class="text-white font-extrabold text-xl">
        جذور
       </div>
       <div id="footerTagline" class="text-emerald-100/90 text-sm mt-1">
        تعلم ينمو معك
       </div>
      </div>
      <nav class="flex flex-wrap gap-3"><a href="#home" data-route="home" data-translate="home" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الرئيسية</a> <a href="#lessons" data-route="lessons" data-translate="lessons" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدروس</a> <a href="#club" data-route="club" data-translate="club" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">نادي جذور</a> <a href="#about" data-route="about" data-translate="about" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">من نحن</a> <a href="#glossary" data-route="glossary" data-translate="glossary" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">مصطلحات</a> <a href="#support" data-route="support" data-translate="support" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">الدعم</a> <a href="#contact" data-route="contact" data-translate="contact" class="nav-link px-4 py-2 rounded-xl text-emerald-100 hover:text-white hover:bg-emerald-600/30 transition">تواصل معنا</a>
      </nav>
      <div class="text-emerald-100/80 text-sm">
       © <span id="year"></span> <span id="footerCopyright" data-translate="siteName">جذور</span>. <span data-translate="copyright">جميع الحقوق محفوظة</span>.
      </div>
     </div>
    </div>
   </div>
  </footer><!-- Plant Details Modal -->
  <div id="plantModal" class="hidden fixed inset-0 z-50">
   <div class="absolute inset-0 bg-emerald-950/70 backdrop-blur-sm"></div>
   <div class="relative mx-auto max-w-2xl mt-16 px-4 max-h-[90%] overflow-y-auto">
    <div class="rounded-3xl bg-emerald-50 shadow-2xl border border-emerald-200 overflow-hidden">
     <div class="p-6 md:p-8">
      <div class="flex items-start justify-between gap-4">
       <div class="flex items-center gap-4">
        <div id="plantModalIcon" class="text-5xl"></div>
        <div>
         <h3 id="plantModalName" class="text-2xl font-extrabold text-emerald-900"></h3>
         <p id="plantModalCategory" class="mt-1 text-emerald-800/80 text-sm"></p>
        </div>
       </div><button id="closePlantModal" data-translate="close" class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-800 hover:bg-emerald-200 transition flex items-center justify-center text-xl flex-shrink-0" aria-label="إغلاق"> ✕ </button>
      </div>
      <div class="mt-6 space-y-4">
       <div class="rounded-2xl bg-white p-5">
        <h4 data-translate="description" class="font-bold text-emerald-900 mb-2">الوصف</h4>
        <p id="plantModalDescription" class="text-emerald-800/90"></p>
       </div>
       <div class="grid sm:grid-cols-2 gap-4">
        <div class="rounded-2xl bg-white p-5">
         <div class="flex items-center gap-2 mb-2">
          <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M12 7c-2.76 0-5 2.24-5 5s2.24 5 5 5 5-2.24 5-5-2.24-5-5-5zM2 13h2c.55 0 1-.45 1-1s-.45-1-1-1H2c-.55 0-1 .45-1 1s.45 1 1 1zm18 0h2c.55 0 1-.45 1-1s-.45-1-1-1h-2c-.55 0-1 .45-1 1s.45 1 1 1zM11 2v2c0 .55.45 1 1 1s1-.45 1-1V2c0-.55-.45-1-1-1s-1 .45-1 1zm0 18v2c0 .55.45 1 1 1s1-.45 1-1v-2c0-.55-.45-1-1-1s-1 .45-1 1z" />
          </svg>
          <h4 data-translate="lighting" class="font-bold text-emerald-900">الإضاءة</h4>
         </div>
         <p id="plantModalLight" class="text-emerald-800/90 text-sm"></p>
        </div>
        <div class="rounded-2xl bg-white p-5">
         <div class="flex items-center gap-2 mb-2">
          <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M12 2a7 7 0 00-7 7v7l7 4 7-4V9a7 7 0 00-7-7z" />
          </svg>
          <h4 data-translate="watering" class="font-bold text-emerald-900">الري</h4>
         </div>
         <p id="plantModalWater" class="text-emerald-800/90 text-sm"></p>
        </div>
        <div class="rounded-2xl bg-white p-5">
         <div class="flex items-center gap-2 mb-2">
          <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M15 13V5c0-1.66-1.34-3-3-3S9 3.34 9 5v8c-1.21.91-2 2.37-2 4 0 2.76 2.24 5 5 5s5-2.24 5-5c0-1.63-.79-3.09-2-4zm-4-8c0-.55.45-1 1-1s1 .45 1 1h-1v1h1v2h-1v1h1v2h-2V5z" />
          </svg>
          <h4 data-translate="temperature" class="font-bold text-emerald-900">الحرارة</h4>
         </div>
         <p id="plantModalTemp" class="text-emerald-800/90 text-sm"></p>
        </div>
        <div class="rounded-2xl bg-white p-5">
         <div class="flex items-center gap-2 mb-2">
          <svg viewbox="0 0 24 24" class="w-5 h-5 text-emerald-600" fill="currentColor"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z" />
          </svg>
          <h4 data-translate="tip" class="font-bold text-emerald-900">نصيحة</h4>
         </div>
         <p id="plantModalTips" class="text-emerald-800/90 text-sm"></p>
        </div>
       </div>
      </div>
     </div>
    </div>
   </div>
  </div><!-- Join Club Modal -->
  <div id="joinModal" class="hidden fixed inset-0 z-50">
   <div class="absolute inset-0 bg-emerald-950/70 backdrop-blur-sm"></div>
   <div class="relative mx-auto max-w-xl mt-24 px-4">
    <div class="rounded-3xl bg-emerald-50 shadow-2xl border border-emerald-200 overflow-hidden">
     <div class="p-6 md:p-8">
      <div class="flex items-start justify-between gap-4">
       <div>
        <h3 data-translate="joinModalTitle" class="text-2xl font-extrabold text-emerald-900">الانضمام إلى نادي جذور</h3>
        <p id="selectedEvent" class="mt-1 text-emerald-800/80 text-sm hidden"></p>
       </div><button id="closeModal" data-translate="close" class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-800 hover:bg-emerald-200 transition flex items-center justify-center text-xl" aria-label="إغلاق"> ✕ </button>
      </div>
      <form id="joinForm" class="mt-5 space-y-4">
       <div class="grid sm:grid-cols-2 gap-4">
        <div><label data-translate="fullName" class="block text-emerald-900 mb-2" for="fullName">الاسم الكامل</label> <input id="fullName" required class="w-full rounded-xl bg-white border border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30" placeholder="مثال: سارة خالد">
        </div>
        <div><label data-translate="email" class="block text-emerald-900 mb-2" for="joinEmail">البريد الإلكتروني</label> <input id="joinEmail" type="email" required class="w-full rounded-xl bg-white border border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30" placeholder="you@example.com">
        </div>
       </div>
       <div>
        <div data-translate="yourInterests" class="text-emerald-900 mb-2">
         اهتماماتك
        </div>
        <div class="flex flex-wrap gap-2"><label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="نباتات داخلية" class="accent-emerald-600"> <span class="text-sm">نباتات داخلية</span> </label> <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="نباتات خارجية" class="accent-emerald-600"> <span class="text-sm">نباتات خارجية</span> </label> <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="أعشاب طبية" class="accent-emerald-600"> <span class="text-sm">أعشاب طبية</span> </label> <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="زراعة عضوية" class="accent-emerald-600"> <span class="text-sm">زراعة عضوية</span> </label> <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="حدائق خارجية" class="accent-emerald-600"> <span class="text-sm">حدائق خارجية</span> </label> <label class="inline-flex items-center gap-2 px-3 py-2 rounded-xl bg-white border border-emerald-200 cursor-pointer hover:bg-emerald-50 transition"> <input type="checkbox" value="أعشاب مطبخ" class="accent-emerald-600"> <span class="text-sm">أعشاب مطبخ</span> </label>
        </div>
       </div>
       <div><label data-translate="whyJoin" class="block text-emerald-900 mb-2" for="joinMessage">لماذا تريد الانضمام؟</label> <textarea id="joinMessage" rows="3" data-translate-placeholder="whyJoinPlaceholder" class="w-full rounded-xl bg-white border border-emerald-200 px-4 py-3 focus:outline-none focus:ring-4 focus:ring-emerald-400/30" placeholder="أخبرنا عن اهتمامك بالنباتات..."></textarea>
       </div>
       <div class="flex items-center justify-between gap-3 pt-2">
        <div data-translate="demoNote" class="text-sm text-emerald-700">
         طلباتك تُرسل كمحاكاة داخلية للعرض.
        </div><button type="submit" data-translate="confirmJoin" class="px-5 py-3 rounded-xl bg-gradient-to-r from-emerald-500 to-teal-500 text-emerald-900 font-bold shadow-lg hover:shadow-xl hover:brightness-110 transition"> تأكيد الانضمام </button>
       </div>
      </form>
      <div id="joinSuccess" class="hidden mt-4 rounded-xl bg-emerald-100 text-emerald-900 px-4 py-3 border border-emerald-300" data-translate="joinSuccess">
       تم طلب انضمامك بنجاح! سنرسل لك التفاصيل عبر البريد.
      </div>
     </div>
    </div>
   </div>
  </div>
  <script>
    function showToast(message) {
      const toast = document.getElementById('toast');
      const toastMsg = document.getElementById('toastMsg');
      toastMsg.textContent = message;
      toast.classList.remove('hidden');
      setTimeout(() => {
        toast.classList.add('hidden');
      }, 2500);
    }
    
    // Mobile menu toggle
    const menuBtn = document.getElementById('menuBtn');
    const mobileMenu = document.getElementById('mobileMenu');
    
    if (menuBtn && mobileMenu) {
      menuBtn.addEventListener('click', () => {
        mobileMenu.classList.toggle('hidden');
      });
    }

    // Toggle lesson content
    document.querySelectorAll('.toggle-lesson').forEach(button => {
      button.addEventListener('click', function() {
        const article = this.closest('article');
        const content = article.querySelector('.lesson-content');
        const icon = this.querySelector('svg');
        
        if (content.classList.contains('hidden')) {
          content.classList.remove('hidden');
          icon.style.transform = 'rotate(180deg)';
          this.innerHTML = 'إخفاء الدرس';
          this.appendChild(icon);
        } else {
          content.classList.add('hidden');
          icon.style.transform = 'rotate(0deg)';
          this.innerHTML = 'اقرأ الدرس';
          this.appendChild(icon);
        }
      });
    });

    // Plant library data
    const plants = [
      // أعشاب
      { 
        name: 'ريحان', 
        category: 'herbs', 
        care: 'ضوء ساطع، ري منتظم', 
        icon: '🌿',
        description: 'عشب عطري يستخدم في الطبخ والشاي',
        light: 'ضوء ساطع غير مباشر 6-8 ساعات',
        water: 'ري منتظم عندما تجف التربة السطحية',
        temp: '18-25 درجة مئوية',
        tips: 'قص الأطراف بانتظام لتحفيز النمو الكثيف'
      },
      { 
        name: 'نعناع', 
        category: 'herbs', 
        care: 'ضوء متوسط، تربة رطبة', 
        icon: '🌱',
        description: 'نبات عطري سريع النمو ومنعش',
        light: 'ضوء متوسط إلى ساطع',
        water: 'تربة رطبة دائمًا، ري متكرر',
        temp: '15-25 درجة مئوية',
        tips: 'ينمو بسرعة ويحتاج تقليم منتظم'
      },
      { 
        name: 'بقدونس', 
        category: 'herbs', 
        care: 'ضوء ساطع، ري معتدل', 
        icon: '🌿',
        description: 'عشب غني بالفيتامينات ومفيد للطبخ',
        light: 'ضوء ساطع 6-8 ساعات يوميًا',
        water: 'ري معتدل، تجنب الإفراط',
        temp: '15-22 درجة مئوية',
        tips: 'احصد الأوراق الخارجية أولًا'
      },
      { 
        name: 'زعتر', 
        category: 'herbs', 
        care: 'ضوء مباشر، ري قليل', 
        icon: '🌿',
        description: 'عشب طبي عطري يتحمل الجفاف',
        light: 'ضوء مباشر كامل',
        water: 'ري قليل، يفضل التربة الجافة',
        temp: '15-28 درجة مئوية',
        tips: 'يحب التربة جيدة التصريف والجافة'
      },
      { 
        name: 'إكليل الجبل', 
        category: 'herbs', 
        care: 'ضوء ساطع، ري معتدل', 
        icon: '🌿',
        description: 'نبات عطري دائم الخضرة',
        light: 'ضوء ساطع 6-8 ساعات',
        water: 'ري معتدل، تجنب الرطوبة الزائدة',
        temp: '15-25 درجة مئوية',
        tips: 'قلم بانتظام للحفاظ على الشكل'
      },
      { 
        name: 'كزبرة', 
        category: 'herbs', 
        care: 'ضوء ساطع، ري منتظم', 
        icon: '🌱',
        description: 'عشب طبخ شهير بنكهة مميزة',
        light: 'ضوء ساطع غير مباشر',
        water: 'ري منتظم، تربة رطبة',
        temp: '15-25 درجة مئوية',
        tips: 'ازرع بذور جديدة كل 3 أسابيع'
      },
      { 
        name: 'شبت', 
        category: 'herbs', 
        care: 'ضوء ساطع، ري معتدل', 
        icon: '🌿',
        description: 'عشب عطري يستخدم في المخللات',
        light: 'ضوء ساطع 5-6 ساعات',
        water: 'ري معتدل ومنتظم',
        temp: '15-25 درجة مئوية',
        tips: 'احصد قبل الإزهار للنكهة الأفضل'
      },
      
      // نباتات داخلية
      { 
        name: 'بوتس', 
        category: 'indoor', 
        care: 'ضوء منخفض، ري معتدل', 
        icon: '🌿',
        description: 'نبات متسلق سهل العناية ومثالي للمبتدئين',
        light: 'ضوء منخفض إلى متوسط',
        water: 'ري معتدل عندما تجف التربة',
        temp: '18-29 درجة مئوية',
        tips: 'ينمو بسرعة ويمكن تكاثره بالعقل'
      },
      { 
        name: 'سانسيفيريا', 
        category: 'indoor', 
        care: 'ضوء منخفض، ري قليل', 
        icon: '🌵',
        description: 'نبات قوي يتحمل الإهمال وينقي الهواء',
        light: 'ضوء منخفض إلى ساطع',
        water: 'ري قليل جدًا، كل 2-3 أسابيع',
        temp: '15-30 درجة مئوية',
        tips: 'يتحمل الجفاف ولا يحب الري الزائد'
      },
      { 
        name: 'مونستيرا', 
        category: 'indoor', 
        care: 'ضوء غير مباشر، ري معتدل', 
        icon: '🌿',
        description: 'نبات استوائي بأوراق مشقوقة جميلة',
        light: 'ضوء ساطع غير مباشر',
        water: 'ري معتدل، تربة رطبة',
        temp: '18-27 درجة مئوية',
        tips: 'امسح الأوراق بانتظام لإزالة الغبار'
      },
      { 
        name: 'فيكس', 
        category: 'indoor', 
        care: 'ضوء ساطع، ري منتظم', 
        icon: '🌳',
        description: 'شجرة داخلية أنيقة بأوراق لامعة',
        light: 'ضوء ساطع غير مباشر',
        water: 'ري منتظم، تجنب الجفاف',
        temp: '16-24 درجة مئوية',
        tips: 'لا يحب تغيير المكان المفاجئ'
      },
      { 
        name: 'زاميا', 
        category: 'indoor', 
        care: 'ضوء منخفض، ري قليل', 
        icon: '🌿',
        description: 'نبات قوي بأوراق لامعة وسميكة',
        light: 'ضوء منخفض إلى متوسط',
        water: 'ري قليل، كل 2-3 أسابيع',
        temp: '15-25 درجة مئوية',
        tips: 'نبات سام، احفظه بعيدًا عن الأطفال والحيوانات'
      },
      { 
        name: 'عنكبوت', 
        category: 'indoor', 
        care: 'ضوء متوسط، ري معتدل', 
        icon: '🌿',
        description: 'نبات معلق سريع النمو وسهل التكاثر',
        light: 'ضوء متوسط إلى ساطع',
        water: 'ري معتدل ومنتظم',
        temp: '15-25 درجة مئوية',
        tips: 'ينتج نباتات صغيرة يمكن زراعتها'
      },
      
      // نباتات خارجية
      { 
        name: 'ورد جوري', 
        category: 'outdoor', 
        care: 'ضوء مباشر، ري منتظم', 
        icon: '🌹',
        description: 'زهرة كلاسيكية عطرة وجميلة',
        light: 'ضوء مباشر 6-8 ساعات',
        water: 'ري منتظم، تربة رطبة',
        temp: '15-25 درجة مئوية',
        tips: 'قلم الأزهار الذابلة لتحفيز الإزهار'
      },
      { 
        name: 'ياسمين', 
        category: 'outdoor', 
        care: 'ضوء ساطع، ري منتظم', 
        icon: '🌸',
        description: 'نبات متسلق برائحة عطرة قوية',
        light: 'ضوء ساطع إلى مباشر',
        water: 'ري منتظم، تربة رطبة',
        temp: '15-28 درجة مئوية',
        tips: 'يحتاج دعامة للتسلق'
      },
      { 
        name: 'جهنمية', 
        category: 'outdoor', 
        care: 'ضوء مباشر، ري معتدل', 
        icon: '🌺',
        description: 'نبات متسلق بألوان زاهية',
        light: 'ضوء مباشر كامل',
        water: 'ري معتدل، يتحمل الجفاف',
        temp: '18-30 درجة مئوية',
        tips: 'يزهر بكثرة في الضوء الكامل'
      },
      { 
        name: 'لافندر', 
        category: 'outdoor', 
        care: 'ضوء مباشر، ري قليل', 
        icon: '💜',
        description: 'نبات عطري بزهور بنفسجية جميلة',
        light: 'ضوء مباشر كامل',
        water: 'ري قليل، يفضل الجفاف',
        temp: '15-30 درجة مئوية',
        tips: 'يحب التربة جيدة التصريف'
      },
      { 
        name: 'فل', 
        category: 'outdoor', 
        care: 'ضوء ساطع، ري منتظم', 
        icon: '🌼',
        description: 'زهرة بيضاء عطرة ومحبوبة',
        light: 'ضوء ساطع غير مباشر',
        water: 'ري منتظم، تربة رطبة',
        temp: '18-28 درجة مئوية',
        tips: 'يزهر في الصيف برائحة قوية'
      },
      { 
        name: 'صبار', 
        category: 'outdoor', 
        care: 'ضوء مباشر، ري قليل جدًا', 
        icon: '🌵',
        description: 'نبات عصاري يتحمل الجفاف الشديد',
        light: 'ضوء مباشر كامل',
        water: 'ري قليل جدًا، كل 3-4 أسابيع',
        temp: '15-35 درجة مئوية',
        tips: 'يحتاج تربة رملية جيدة التصريف'
      }
    ];

    // Glossary terms
    const glossaryTerms = [
      { term: 'تصريف', definition: 'قدرة التربة على تمرير الماء الزائد وعدم احتباسه حول الجذور.' },
      { term: 'تحمّل الجفاف', definition: 'قدرة النبات على البقاء بدون ري لفترات طويلة.' },
      { term: 'ضوء غير مباشر', definition: 'ضوء ساطع لكن لا تصل أشعة الشمس مباشرة للنبات.' },
      { term: 'ضوء مباشر', definition: 'أشعة الشمس تصل للنبات مباشرة بدون حواجز.' },
      { term: 'تربة رطبة', definition: 'تربة تحتفظ بالرطوبة دون أن تكون مبللة أو جافة.' },
      { term: 'عقلة', definition: 'جزء من ساق النبات يُقطع ويُزرع لإنتاج نبات جديد.' },
      { term: 'تسميد', definition: 'إضافة مواد غذائية للتربة لتحسين نمو النبات.' },
      { term: 'تقليم', definition: 'قص أجزاء من النبات لتحسين شكله أو تحفيز النمو.' },
      { term: 'نبات عصاري', definition: 'نبات يخزن الماء في أوراقه أو سيقانه مثل الصبار.' },
      { term: 'نبات متسلق', definition: 'نبات ينمو عموديًا ويحتاج دعامة للتسلق عليها.' },
      { term: 'بيتموس', definition: 'مادة عضوية تُستخدم في خلطات التربة لتحسين الاحتفاظ بالماء.' },
      { term: 'بيرلايت', definition: 'حبيبات بيضاء خفيفة تُضاف للتربة لتحسين التهوية والتصريف.' },
      { term: 'كومبوست', definition: 'سماد عضوي ناتج عن تحلل المواد النباتية.' },
      { term: 'تعفن الجذور', definition: 'مرض يصيب الجذور بسبب الري الزائد ونقص التصريف.' },
      { term: 'آفات', definition: 'حشرات أو كائنات تضر بالنباتات مثل المن والبق الدقيقي.' },
      { term: 'نقل النبات', definition: 'نقل النبات من أصيص صغير إلى أصيص أكبر.' },
      { term: 'موسم النمو', definition: 'الفترة التي ينمو فيها النبات بنشاط، عادة الربيع والصيف.' },
      { term: 'سكون', definition: 'فترة راحة النبات حيث يتوقف النمو، عادة في الشتاء.' },
      { term: 'رطوبة', definition: 'كمية بخار الماء في الهواء المحيط بالنبات.' },
      { term: 'تهوية', definition: 'حركة الهواء حول النبات وداخل التربة.' }
    ];

    // Render plants
    function renderPlants(filter = 'all', search = '') {
      const grid = document.getElementById('plantsGrid');
      const empty = document.getElementById('emptyState');
      
      let filtered = plants;
      if (filter !== 'all') {
        filtered = plants.filter(p => p.category === filter);
      }
      if (search) {
        filtered = filtered.filter(p => p.name.includes(search) || p.care.includes(search));
      }

      if (filtered.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = filtered.map(plant => `
        <article class="rounded-2xl bg-emerald-50/90 p-5 shadow hover:shadow-lg transition cursor-pointer plant-card" data-plant='${JSON.stringify(plant)}'>
          <div class="text-4xl mb-3">${plant.icon}</div>
          <h3 class="font-bold text-emerald-900 text-lg">${plant.name}</h3>
          <p class="text-emerald-800/80 text-sm mt-2">${plant.care}</p>
          <button class="mt-4 text-emerald-700 hover:text-emerald-900 font-semibold text-sm underline decoration-emerald-300/60 decoration-2 underline-offset-4">
            اعرف المزيد ←
          </button>
        </article>
      `).join('');

      // Add click handlers
      document.querySelectorAll('.plant-card').forEach(card => {
        card.addEventListener('click', function() {
          const plant = JSON.parse(this.dataset.plant);
          showPlantModal(plant);
        });
      });
    }

    // Show plant modal
    function showPlantModal(plant) {
      const modal = document.getElementById('plantModal');
      document.getElementById('plantModalIcon').textContent = plant.icon;
      document.getElementById('plantModalName').textContent = plant.name;
      
      const categoryMap = {
        'indoor': 'نباتات داخلية',
        'outdoor': 'نباتات خارجية',
        'herbs': 'أعشاب'
      };
      document.getElementById('plantModalCategory').textContent = categoryMap[plant.category];
      document.getElementById('plantModalDescription').textContent = plant.description;
      document.getElementById('plantModalLight').textContent = plant.light;
      document.getElementById('plantModalWater').textContent = plant.water;
      document.getElementById('plantModalTemp').textContent = plant.temp;
      document.getElementById('plantModalTips').textContent = plant.tips;
      
      modal.classList.remove('hidden');
    }

    // Close plant modal
    document.getElementById('closePlantModal').addEventListener('click', () => {
      document.getElementById('plantModal').classList.add('hidden');
    });

    // Close modal on backdrop click
    document.getElementById('plantModal').addEventListener('click', (e) => {
      if (e.target.id === 'plantModal') {
        document.getElementById('plantModal').classList.add('hidden');
      }
    });

    // Plant search
    document.getElementById('plantSearch').addEventListener('input', (e) => {
      const search = e.target.value;
      const activeChip = document.querySelector('.chip.active');
      const category = activeChip ? activeChip.dataset.category : 'all';
      renderPlants(category, search);
    });

    // Category filter
    document.querySelectorAll('.chip').forEach(chip => {
      chip.addEventListener('click', function() {
        document.querySelectorAll('.chip').forEach(c => {
          c.classList.remove('active', 'bg-emerald-600', 'text-white');
          c.classList.add('bg-emerald-100/80', 'text-emerald-900');
        });
        this.classList.add('active', 'bg-emerald-600', 'text-white');
        this.classList.remove('bg-emerald-100/80', 'text-emerald-900');
        
        const category = this.dataset.category;
        const search = document.getElementById('plantSearch').value;
        renderPlants(category, search);
      });
    });

    // Render glossary
    function renderGlossary(search = '') {
      const list = document.getElementById('glossaryList');
      const empty = document.getElementById('glossaryEmpty');
      
      let filtered = glossaryTerms;
      if (search) {
        filtered = glossaryTerms.filter(t => 
          t.term.includes(search) || t.definition.includes(search)
        );
      }

      if (filtered.length === 0) {
        list.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      list.innerHTML = filtered.map(item => `
        <div class="rounded-2xl bg-white p-5 border border-emerald-200">
          <h4 class="font-bold text-emerald-900 text-lg">${item.term}</h4>
          <p class="text-emerald-800/90 text-sm mt-2">${item.definition}</p>
        </div>
      `).join('');
    }

    // Glossary search
    const glossarySearch = document.getElementById('glossarySearch');
    if (glossarySearch) {
      glossarySearch.addEventListener('input', (e) => {
        renderGlossary(e.target.value);
      });
    }

    // Reset glossary
    const resetGlossary = document.getElementById('resetGlossary');
    if (resetGlossary) {
      resetGlossary.addEventListener('click', () => {
        glossarySearch.value = '';
        renderGlossary();
      });
    }

    // FAQ toggle
    document.querySelectorAll('.faq-question').forEach(button => {
      button.addEventListener('click', function() {
        const item = this.closest('.faq-item');
        const answer = item.querySelector('.faq-answer');
        const icon = this.querySelector('.faq-icon');
        
        // Close all other FAQs
        document.querySelectorAll('.faq-item').forEach(otherItem => {
          if (otherItem !== item) {
            otherItem.querySelector('.faq-answer').classList.add('hidden');
            otherItem.querySelector('.faq-icon').style.transform = 'rotate(0deg)';
          }
        });
        
        // Toggle current FAQ
        if (answer.classList.contains('hidden')) {
          answer.classList.remove('hidden');
          icon.style.transform = 'rotate(180deg)';
        } else {
          answer.classList.add('hidden');
          icon.style.transform = 'rotate(0deg)';
        }
      });
    });

    // Navigation
    function navigate(sectionId) {
      document.querySelectorAll('.view').forEach(view => {
        view.classList.add('hidden');
      });
      const target = document.getElementById(sectionId);
      if (target) {
        target.classList.remove('hidden');
        window.scrollTo({ top: 0, behavior: 'smooth' });
      }
      
      // Update active nav link
      document.querySelectorAll('.nav-link').forEach(link => {
        link.classList.remove('bg-emerald-600/30', 'text-white');
        link.classList.add('text-emerald-100');
      });
      document.querySelectorAll(`[data-route="${sectionId}"]`).forEach(link => {
        link.classList.add('bg-emerald-600/30', 'text-white');
        link.classList.remove('text-emerald-100');
      });
      
      // Close mobile menu
      if (mobileMenu) {
        mobileMenu.classList.add('hidden');
      }
    }

    // Nav links
    document.querySelectorAll('[data-route]').forEach(link => {
      link.addEventListener('click', (e) => {
        e.preventDefault();
        const route = link.dataset.route;
        navigate(route);
      });
    });

    // Join club buttons
    document.querySelectorAll('#joinClubTop, #joinClubTopMobile, #joinClubMain').forEach(btn => {
      btn.addEventListener('click', () => {
        navigate('club');
        // Scroll to form after navigation
        setTimeout(() => {
          const clubForm = document.getElementById('clubForm');
          if (clubForm) {
            clubForm.scrollIntoView({ behavior: 'smooth', block: 'center' });
          }
        }, 300);
      });
    });

    // Go to club buttons (from hero section)
    document.querySelectorAll('.go-btn[data-go="club"]').forEach(btn => {
      btn.addEventListener('click', () => {
        navigate('club');
        setTimeout(() => {
          const clubForm = document.getElementById('clubForm');
          if (clubForm) {
            clubForm.scrollIntoView({ behavior: 'smooth', block: 'center' });
          }
        }, 300);
      });
    });

    // Contact form
    const contactForm = document.getElementById('contactForm');
    if (contactForm) {
      contactForm.addEventListener('submit', (e) => {
        e.preventDefault();
        document.getElementById('contactSuccess').classList.remove('hidden');
        contactForm.reset();
        setTimeout(() => {
          document.getElementById('contactSuccess').classList.add('hidden');
        }, 5000);
      });
    }



    // Club form
    const clubForm = document.getElementById('clubForm');
    if (clubForm) {
      clubForm.addEventListener('submit', (e) => {
        e.preventDefault();
        
        // Get form data
        const memberName = document.getElementById('memberName').value;
        
        // Generate membership ID
        const randomNum = Math.floor(Math.random() * 9000) + 1000;
        const memberId = `JD-2024-${randomNum}`;
        
        // Get current date
        const today = new Date();
        const dateStr = today.toLocaleDateString('ar-SA', { year: 'numeric', month: 'long', day: 'numeric' });
        
        // Update card
        document.getElementById('memberCardName').textContent = memberName;
        document.getElementById('memberCardId').textContent = memberId;
        document.getElementById('memberCardDate').textContent = dateStr;
        
        // Show success message and card
        document.getElementById('clubSuccess').classList.remove('hidden');
        clubForm.reset();
        
        // Scroll to success message
        setTimeout(() => {
          document.getElementById('clubSuccess').scrollIntoView({ behavior: 'smooth', block: 'center' });
        }, 300);
      });
    }

    // Download membership card
    const downloadCard = document.getElementById('downloadCard');
    if (downloadCard) {
      downloadCard.addEventListener('click', () => {
        showToast('تم حفظ بطاقة العضوية! 🎉');
      });
    }

    // Complaint form
    const complaintForm = document.getElementById('complaintForm');
    if (complaintForm) {
      complaintForm.addEventListener('submit', (e) => {
        e.preventDefault();
        document.getElementById('complaintSuccess').classList.remove('hidden');
        complaintForm.reset();
        setTimeout(() => {
          document.getElementById('complaintSuccess').classList.add('hidden');
        }, 5000);
      });
    }

    // Copy email
    const copyEmail = document.getElementById('copyEmail');
    if (copyEmail) {
      copyEmail.addEventListener('click', () => {
        navigator.clipboard.writeText('Jdoor1@gmail.com');
        showToast('تم نسخ البريد الإلكتروني!');
      });
    }

    // Set year
    document.getElementById('year').textContent = new Date().getFullYear();



    // Initialize
    renderPlants();
    renderGlossary();
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'99d158cf7287eda7',t:'MTc2MjkwMTQwOS4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
