<!DOCTYPE html>
<html dir="rtl" lang="ar">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>وَسَط - منصة وسيطة جزائرية</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700&display=swap">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Tajawal', 'sans-serif']
          }
        }
      }
    }
  </script>
  <style>
    @keyframes float {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    .floating { animation: float 3s ease-in-out infinite; }
    .line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
  </style>
</head>
<body class="bg-gray-50 font-sans">
  <div id="app" class="min-h-screen">
    <!-- سيتم ملء المحتوى ديناميكيًا بالـ JavaScript -->
  </div>

  <script>
    // === البيانات ===
    const merchants = [
      {
        id: 1,
        title: "عرض خاص على منتجات التجميل الطبيعية",
        description: "منتجات عضوية 100%، توزيع في جميع ولايات الجزائر، هامش ربح جذاب للمسوقين",
        category: "تجميل",
        contact: "+213 555 123 456",
        location: "الجزائر العاصمة",
        price: "500 دج",
        imageUrl: "https://placehold.co/400x250/8B5CF6/FFFFFF?text=تجميل"
      },
      {
        id: 2,
        title: "وكالة تسويق إلكتروني تبحث عن شركاء",
        description: "نساعدك في تسويق منتجاتك عبر منصات التواصل الاجتماعي، خبرة 5 سنوات في السوق الجزائري",
        category: "تسويق",
        contact: "+213 666 789 012",
        location: "وهران",
        price: "1500 دج",
        imageUrl: "https://placehold.co/400x250/10B981/FFFFFF?text=تسويق"
      }
    ];

    const marketers = [
      {
        id: 3,
        title: "مسوق محترف - خبرة في مجال الإلكترونيات",
        description: "لدي شبكة علاقات قوية في الجامعات والمدارس، أحقق مبيعات عالية في المنتجات التقنية",
        category: "إلكترونيات",
        contact: "+213 777 321 654",
        location: "قسنطينة",
        price: "400 دج لكل عملية بيع",
        imageUrl: "https://placehold.co/400x250/EF4444/FFFFFF?text=إلكترونيات"
      },
      {
        id: 4,
        title: "فريق تسويق نسائي - تخصص منتجات الأسرة",
        description: "فريق متكامل من 10 مسوقات، متواجدات في 5 ولايات، جاهزات للتعاون الفوري",
        category: "أسرة",
        contact: "+213 555 987 654",
        location: "سطيف",
        price: "300 دج",
        imageUrl: "https://placehold.co/400x250/F59E0B/FFFFFF?text=أسرة"
      }
    ];

    // === الحالة ===
    let state = {
      currentView: 'home', // 'home', 'merchants', 'marketers', 'ad-detail', 'payment'
      selectedAd: null,
      paymentStep: 'init', // 'init', 'paid', 'receipt-uploaded', 'confirmed'
      receiptFile: null
    };

    // === الدوال المساعدة ===
    const render = () => {
      const app = document.getElementById('app');
      app.innerHTML = getView();
    };

    const navigate = (view, data = null) => {
      state.currentView = view;
      if (data) state.selectedAd = data;
      render();
    };

    const handleAdClick = (ad) => {
      navigate('ad-detail', ad);
    };

    const simulateBaridiMobPayment = () => {
      alert("سيتم فتح تطبيق BaridiMob تلقائيًا في البيئة الحقيقية.\nالمبلغ: 200 دج\nلتأكيد الدفع: 1234 5678 9012 3456");
      state.paymentStep = 'paid';
      render();
    };

    const handleReceiptUpload = (e) => {
      const file = e.target.files[0];
      if (file) {
        state.receiptFile = file;
        state.paymentStep = 'receipt-uploaded';
        render();
      }
    };

    const confirmPaymentManually = () => {
      state.paymentStep = 'confirmed';
      render();
    };

    const resetFlow = () => {
      state = {
        currentView: 'home',
        selectedAd: null,
        paymentStep: 'init',
        receiptFile: null
      };
      render();
    };

    // === مكونات العرض ===
    const HomePage = () => `
      <div class="min-h-screen bg-gradient-to-br from-gray-50 to-blue-50 p-4">
        <header class="max-w-6xl mx-auto py-6">
          <div class="flex items-center justify-between">
            <div class="flex items-center space-x-3 space-x-reverse">
              <div class="bg-blue-600 p-2 rounded-lg">
                <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="white" stroke-width="2"><path d="M3 3v18h18"></path><path d="M18 12H7"></path><path d="M13 7H7"></path><path d="M13 17H7"></path></svg>
              </div>
              <div>
                <h1 class="text-2xl font-bold text-gray-800">وَسَط</h1>
                <p class="text-gray-600">وسيط موثوق بين التجار والمسوقين في الجزائر</p>
              </div>
            </div>
            <button class="flex items-center space-x-2 space-x-reverse bg-white px-4 py-2 rounded-lg shadow-md">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="5"></circle><path d="M12 1v4"></path><path d="M12 20v4"></path><path d="m10 22 2-2-2-2"></path><path d="m14 2 2 2-2 2"></path><path d="M20 12h4"></path><path d="M1 12h4"></path><path d="m3 10-2-2 2-2"></path><path d="m21 14 2 2-2 2"></path></svg>
              <span>تسجيل الدخول</span>
            </button>
          </div>
        </header>

        <main class="max-w-6xl mx-auto py-8">
          <div class="text-center mb-12">
            <h2 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
              اربط بين <span class="text-blue-600">التجار</span> و<span class="text-green-600">المسوقين</span>
            </h2>
            <p class="text-gray-600 max-w-2xl mx-auto">
              منصة إلكترونية جزائرية تتيح للتجار نشر عروضهم، وللمسوقين اختيار ما يناسب مهاراتهم، مع ضمان الدفع الآمن عبر بريدي موب
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
            <div class="bg-white rounded-3xl shadow-xl overflow-hidden cursor-pointer hover:shadow-2xl transition-shadow"
                 onclick="navigate('merchants')">
              <div class="bg-gradient-to-r from-blue-500 to-indigo-600 p-8 text-white text-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 3h20"></path><path d="M2 9 12 5l10 4"></path><path d="M2 15l10 4 10-4"></path><path d="M2 21l10-4 10 4"></path></svg>
                <h3 class="text-2xl font-bold mb-2">إعلانات التجار</h3>
                <p>انشر عروضك وابحث عن مسوقين أكفاء</p>
              </div>
              <div class="p-6">
                <p class="text-gray-600 mb-4">
                  هل لديك منتج أو خدمة وتبحث عن مسوقين محترفين؟ سجل في منصتنا وانشر إعلانك بسهولة.
                </p>
                <button class="w-full bg-blue-600 text-white py-3 rounded-lg font-medium flex items-center justify-center">
                  عرض الإعلانات
                  <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mr-2"><polyline points="9 18 15 12 9 6"></polyline></svg>
                </button>
              </div>
            </div>

            <div class="bg-white rounded-3xl shadow-xl overflow-hidden cursor-pointer hover:shadow-2xl transition-shadow"
                 onclick="navigate('marketers')">
              <div class="bg-gradient-to-r from-green-500 to-emerald-600 p-8 text-white text-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m19 21-7-4-7 4V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16z"></path></svg>
                <h3 class="text-2xl font-bold mb-2">إعلانات المسوقين</h3>
                <p>اعرض مهاراتك وابحث عن شركاء تجاريين</p>
              </div>
              <div class="p-6">
                <p class="text-gray-600 mb-4">
                  هل أنت مسوق محترف؟ سجّل في المنصة واعرض خدماتك للتجار، وابدأ في تحقيق الدخل.
                </p>
                <button class="w-full bg-green-600 text-white py-3 rounded-lg font-medium flex items-center justify-center">
                  عرض الإعلانات
                  <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mr-2"><polyline points="9 18 15 12 9 6"></polyline></svg>
                </button>
              </div>
            </div>
          </div>

          <div class="mt-16 max-w-4xl mx-auto">
            <h3 class="text-2xl font-bold text-center text-gray-800 mb-8">لماذا تختار وَسَط؟</h3>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
              <div class="bg-white p-6 rounded-xl shadow-md text-center">
                <div class="inline-block p-3 bg-blue-100 text-blue-600 rounded-lg mb-4">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect width="20" height="12" x="2" y="6" rx="2"></rect><circle cx="12" cy="12" r="2"></circle><path d="M6 12h.01"></path><path d="M10 12h.01"></path><path d="M14 12h.01"></path><path d="M18 12h.01"></path></svg>
                </div>
                <h4 class="font-bold text-lg text-gray-800 mb-2">دفع آمن</h4>
                <p class="text-gray-600">تكامل مع بريدي موب لضمان أمان المعاملات المالية</p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow-md text-center">
                <div class="inline-block p-3 bg-blue-100 text-blue-600 rounded-lg mb-4">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
                </div>
                <h4 class="font-bold text-lg text-gray-800 mb-2">شبكة واسعة</h4>
                <p class="text-gray-600">وصول إلى آلاف التجار والمسوقين في جميع ولايات الجزائر</p>
              </div>
              <div class="bg-white p-6 rounded-xl shadow-md text-center">
                <div class="inline-block p-3 bg-blue-100 text-blue-600 rounded-lg mb-4">
                  <svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 12 18 12"></path><path d="m14 8 4 4-4 4"></path><path d="M4 12h7"></path></svg>
                </div>
                <h4 class="font-bold text-lg text-gray-800 mb-2">تأكيد يدوي</h4>
                <p class="text-gray-600">فريق مراقبة يدوي يضمن جودة الإعلانات وصحة الدفع</p>
              </div>
            </div>
          </div>
        </main>

        <footer class="max-w-6xl mx-auto py-8 text-center text-gray-500 text-sm mt-12 border-t">
          © ${new Date().getFullYear()} وَسَط - منصة وسيطة جزائرية. جميع الحقوق محفوظة.
        </footer>
      </div>
    `;

    const AdsPage = (ads, title, icon, backTo) => `
      <div class="min-h-screen bg-gray-50 p-4">
        <div class="max-w-6xl mx-auto">
          <button onclick="navigate('${backTo}')" 
                  class="flex items-center text-blue-600 mb-6 hover:text-blue-800">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-1 rotate-180"><polyline points="9 18 15 12 9 6"></polyline></svg>
            العودة إلى الصفحة الرئيسية
          </button>
          
          <div class="flex items-center space-x-3 space-x-reverse mb-8">
            <div class="bg-blue-100 p-3 rounded-lg text-blue-600">
              ${icon}
            </div>
            <h2 class="text-2xl font-bold text-gray-800">${title}</h2>
          </div>

          ${ads.length === 0 ? `
            <div class="text-center py-12">
              <div class="bg-gray-200 border-2 border-dashed rounded-xl w-16 h-16 mx-auto mb-4"></div>
              <p class="text-gray-500">لا توجد إعلانات حالياً</p>
            </div>
          ` : `
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
              ${ads.map(ad => `
                <div class="bg-white rounded-2xl shadow-lg overflow-hidden cursor-pointer transition-all duration-300 hover:shadow-xl"
                     onclick="handleAdClick(${JSON.stringify(ad).replace(/"/g, '&quot;')})">
                  <div class="h-48 overflow-hidden">
                    <img src="${ad.imageUrl}" alt="${ad.title}" class="w-full h-full object-cover">
                  </div>
                  <div class="p-5">
                    <div class="flex items-center justify-between mb-2">
                      <span class="px-3 py-1 bg-blue-100 text-blue-700 rounded-full text-sm font-medium">${ad.category}</span>
                      <span class="text-lg font-bold text-green-600">${ad.price}</span>
                    </div>
                    <h3 class="text-xl font-bold text-gray-800 mb-2">${ad.title}</h3>
                    <p class="text-gray-600 mb-4 line-clamp-2">${ad.description}</p>
                    <div class="flex items-center text-gray-500 text-sm mb-3">
                      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-1"><path d="M20 10c0-6-8-6-8-12s-8 6-8 12c0 5.2 5.5 11.8 7.6 14.2 1.2 1.4 3.2 1.4 4.4 0C18.5 21.8 24 15.2 24 10z"></path></svg>
                      ${ad.location}
                    </div>
                    <button class="w-full bg-gradient-to-r from-blue-600 to-indigo-700 text-white py-2 rounded-lg font-medium flex items-center justify-center">
                      عرض التفاصيل
                      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mr-1"><polyline points="9 18 15 12 9 6"></polyline></svg>
                    </button>
                  </div>
                </div>
              `).join('')}
            </div>
          `}
        </div>
      </div>
    `;

    const AdDetailPage = () => `
      <div class="min-h-screen bg-gray-50 p-4">
        <div class="max-w-4xl mx-auto">
          <button onclick="navigate('${state.selectedAd.id <= 2 ? 'merchants' : 'marketers'}')" 
                  class="flex items-center text-blue-600 mb-6 hover:text-blue-800">
            <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-1 rotate-180"><polyline points="9 18 15 12 9 6"></polyline></svg>
            العودة إلى القائمة
          </button>

          <div class="bg-white rounded-2xl shadow-xl overflow-hidden">
            <div class="h-64 md:h-80 overflow-hidden">
              <img src="${state.selectedAd.imageUrl}" alt="${state.selectedAd.title}" class="w-full h-full object-cover">
            </div>
            
            <div class="p-6 md:p-8">
              <div class="flex flex-wrap items-center justify-between mb-4">
                <span class="px-4 py-1 bg-blue-100 text-blue-700 rounded-full text-sm font-medium">${state.selectedAd.category}</span>
                <span class="text-2xl font-bold text-green-600">${state.selectedAd.price}</span>
              </div>

              <h1 class="text-2xl md:text-3xl font-bold text-gray-800 mb-4">
                ${state.selectedAd.title}
              </h1>

              <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                <div>
                  <h3 class="font-bold text-gray-700 mb-2">الموقع</h3>
                  <div class="flex items-center text-gray-600">
                    <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2 text-gray-500"><path d="M20 10c0-6-8-6-8-12s-8 6-8 12c0 5.2 5.5 11.8 7.6 14.2 1.2 1.4 3.2 1.4 4.4 0C18.5 21.8 24 15.2 24 10z"></path></svg>
                    ${state.selectedAd.location}
                  </div>
                </div>
                <div>
                  <h3 class="font-bold text-gray-700 mb-2">معلومات الاتصال (بعد الدفع)</h3>
                  <div class="space-y-2">
                    <div class="flex items-center text-gray-500">
                      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
                      <span class="text-gray-400">سيتم الكشف بعد الدفع</span>
                    </div>
                    <div class="flex items-center text-gray-500">
                      <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
                      <span class="text-gray-400">سيتم الكشف بعد الدفع</span>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mb-8">
                <h3 class="font-bold text-gray-700 mb-3">وصف الإعلان</h3>
                <p class="text-gray-600 leading-relaxed">
                  ${state.selectedAd.description}
                </p>
              </div>

              <div class="border-t pt-6">
                <button onclick="navigate('payment')"
                        class="w-full bg-gradient-to-r from-blue-600 to-indigo-700 text-white py-4 rounded-xl font-bold text-lg flex items-center justify-center">
                  <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2"><rect width="20" height="12" x="2" y="6" rx="2"></rect><circle cx="12" cy="12" r="2"></circle><path d="M6 12h.01"></path><path d="M10 12h.01"></path><path d="M14 12h.01"></path><path d="M18 12h.01"></path></svg>
                  تواصل مع المُعلن (دفع 200 دج)
                </button>
                <p class="text-center text-gray-500 mt-3 text-sm">
                  سيتم تفعيل معلومات الاتصال بعد إتمام الدفع وتأكيد الإيصال
                </p>
              </div>
            </div>
          </div>
        </div>
      </div>
    `;

    const PaymentPage = () => {
      let content = '';
      
      if (state.paymentStep === 'init') {
        content = `
          <div class="text-center py-8">
            <div class="bg-blue-50 border border-blue-200 rounded-xl p-6 mb-6">
              <h3 class="text-xl font-bold text-gray-800 mb-2">تفاصيل الدفع</h3>
              <p class="text-gray-600 mb-1">المُعلن: <span class="font-medium">${state.selectedAd.title}</span></p>
              <p class="text-gray-600">المبلغ: <span class="font-bold text-green-600">200 دج</span></p>
            </div>
            
            <button onclick="simulateBaridiMobPayment()"
                    class="w-full bg-gradient-to-r from-green-500 to-emerald-600 text-white py-4 rounded-xl font-bold text-lg flex items-center justify-center">
              <img src="https://placehold.co/32x32/FFFFFF/000000?text=Baridi" alt="BaridiMob" class="ml-2 rounded">
              ادفع عبر بريدي موب الآن
            </button>
            
            <p class="text-gray-500 mt-4 text-sm">
              سيتم فتح تطبيق بريدي موب تلقائيًا. بعد إتمام الدفع، عد إلى هذه الصفحة لرفع قسيمة الدفع.
            </p>
          </div>
        `;
      } else if (state.paymentStep === 'paid') {
        content = `
          <div class="text-center py-8">
            <div class="bg-green-50 border border-green-200 rounded-xl p-6 mb-6">
              <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mx-auto text-green-500 mb-4"><polyline points="20 6 9 17 4 12"></polyline></svg>
              <h3 class="text-xl font-bold text-gray-800 mb-2">تم الدفع بنجاح!</h3>
              <p class="text-gray-600">يرجى رفع قسيمة الدفع لتأكيد العملية</p>
            </div>
            
            <div class="border-2 border-dashed border-gray-300 rounded-xl p-8 mb-6">
              <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mx-auto text-gray-400 mb-4"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line></svg>
              <input type="file" accept="image/*,.pdf" onchange="handleReceiptUpload(event)" class="hidden" id="receipt-upload">
              <label for="receipt-upload" class="cursor-pointer bg-blue-600 text-white px-6 py-3 rounded-lg font-medium inline-block hover:bg-blue-700">
                رفع قسيمة الدفع
              </label>
              <p class="text-gray-500 mt-2 text-sm">
                (صورة أو PDF من قسيمة الدفع من بريدي موب)
              </p>
            </div>
            
            ${state.receiptFile ? `
              <div class="bg-gray-50 p-4 rounded-lg text-center">
                <p class="text-green-600 font-medium">
                  ✅ تم رفع الملف: ${state.receiptFile.name}
                </p>
                <button onclick="state.paymentStep='receipt-uploaded'; render();"
                        class="mt-3 bg-green-600 text-white px-4 py-2 rounded-lg font-medium">
                  تأكيد الرفع
                </button>
              </div>
            ` : ''}
          </div>
        `;
      } else if (state.paymentStep === 'receipt-uploaded') {
        content = `
          <div class="text-center py-8">
            <div class="bg-yellow-50 border border-yellow-200 rounded-xl p-6 mb-6">
              <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mx-auto text-yellow-500 mb-4"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
              <h3 class="text-xl font-bold text-gray-800 mb-2">قيد الانتظار</h3>
              <p class="text-gray-600">
                تم رفع قسيمة الدفع. يقوم فريق الإدارة بالتحقق من الدفع يدويًا.
              </p>
              <p class="text-gray-500 mt-2 text-sm">
                مدة التأكيد: 24-48 ساعة عمل
              </p>
            </div>
            
            <button onclick="confirmPaymentManually()"
                    class="mt-4 bg-blue-600 text-white px-6 py-3 rounded-lg font-medium hover:bg-blue-700">
              (تجربة) تأكيد الدفع يدويًا الآن
            </button>
          </div>
        `;
      } else if (state.paymentStep === 'confirmed') {
        content = `
          <div class="text-center py-8">
            <div class="bg-green-50 border border-green-200 rounded-xl p-6 mb-6">
              <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mx-auto text-green-500 mb-4"><polyline points="20 6 9 17 4 12"></polyline></svg>
              <h3 class="text-xl font-bold text-gray-800 mb-2">تم التأكيد!</h3>
              <p class="text-gray-600">
                تم التحقق من الدفع بنجاح. يمكنك الآن التواصل مع المُعلن.
              </p>
            </div>

            <div class="bg-white border border-gray-200 rounded-xl p-6 mb-6">
              <h4 class="font-bold text-lg text-gray-800 mb-4">معلومات الاتصال</h4>
              <div class="space-y-3 text-right">
                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                  <span class="text-gray-600">اسم المُعلن:</span>
                  <span class="font-medium">${state.selectedAd.title.split(' ')[0]}</span>
                </div>
                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                  <span class="text-gray-600">الهاتف:</span>
                  <span class="font-medium font-mono">${state.selectedAd.contact}</span>
                </div>
                <div class="flex items-center justify-between p-3 bg-gray-50 rounded-lg">
                  <span class="text-gray-600">الموقع:</span>
                  <span class="font-medium">${state.selectedAd.location}</span>
                </div>
              </div>
            </div>

            <div class="flex flex-col sm:flex-row gap-3">
              <a href="tel:${state.selectedAd.contact.replace(/\s/g, '')}"
                 class="flex-1 bg-green-600 text-white py-3 rounded-lg font-medium flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
                اتصل الآن
              </a>
              <a href="mailto:contact@example.com?subject=طلب تعاون - ${encodeURIComponent(state.selectedAd.title)}&body=السلام عليكم، أود التواصل بخصوص إعلانكم: ${encodeURIComponent(state.selectedAd.title)}"
                 class="flex-1 bg-blue-600 text-white py-3 rounded-lg font-medium flex items-center justify-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-2"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path><polyline points="22,6 12,13 2,6"></polyline></svg>
                أرسل بريدًا
              </a>
            </div>

            <button onclick="resetFlow()"
                    class="mt-4 text-blue-600 hover:text-blue-800 font-medium">
              العودة إلى الصفحة الرئيسية
            </button>
          </div>
        `;
      }

      return `
        <div class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-50 p-4">
          <div class="max-w-2xl mx-auto">
            <button onclick="resetFlow()" 
                    class="flex items-center text-gray-600 mb-6 hover:text-gray-800">
              <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="ml-1 rotate-180"><polyline points="9 18 15 12 9 6"></polyline></svg>
              إلغاء العملية
            </button>

            <div class="bg-white rounded-2xl shadow-xl overflow-hidden">
              <div class="bg-gradient-to-r from-blue-600 to-indigo-700 p-6 text-white text-center">
                <svg xmlns="http://www.w3.org/2000/svg" width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" class="mx-auto mb-2"><rect width="20" height="12" x="2" y="6" rx="2"></rect><circle cx="12" cy="12" r="2"></circle><path d="M6 12h.01"></path><path d="M10 12h.01"></path><path d="M14 12h.01"></path><path d="M18 12h.01"></path></svg>
                <h2 class="text-2xl font-bold">دفع عبر بريدي موب</h2>
                <p class="opacity-90">الدفع الآمن لتفعيل التواصل مع المُعلن</p>
              </div>

              <div class="p-6">
                <div class="flex justify-between mb-8 relative">
                  ${['init', 'paid', 'confirmed'].map((step, i) => {
                    const isActive = state.paymentStep === step;
                    const isCompleted = 
                      (state.paymentStep === 'paid' && i < 1) || 
                      (state.paymentStep === 'receipt-uploaded' && i < 2) ||
                      (state.paymentStep === 'confirmed' && i < 3);
                    const labels = ['الدفع', 'الإيصال', 'التأكيد'];
                    const icons = [
                      '<rect width="20" height="12" x="2" y="6" rx="2"></rect><circle cx="12" cy="12" r="2"></circle>',
                      '<path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="17 8 12 3 7 8"></polyline><line x1="12" y1="3" x2="12" y2="15"></line>',
                      '<polyline points="20 6 9 17 4 12"></polyline>'
                    ];
                    
                    return `
                      <div class="flex flex-col items-center">
                        <div class="w-10 h-10 rounded-full flex items-center justify-center mb-2 ${
                          isActive ? 'bg-blue-600 text-white' : 
                          isCompleted ? 'bg-green-500 text-white' : 
                          'bg-gray-200 text-gray-500'
                        }">
                          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
                            ${icons[i]}
                          </svg>
                        </div>
                        <span class="${
                          isActive ? 'text-blue-600 font-medium' : 
                          isCompleted ? 'text-green-600' : 
                          'text-gray-500'
                        } text-sm">${labels[i]}</span>
                        ${i < 2 ? `<div class="absolute top-5 w-1/2 h-1 ${
                          isCompleted ? 'bg-green-500' : 'bg-gray-200'
                        }" style="left: ${(i * 33) + 12}%"></div>` : ''}
                      </div>
                    `;
                  }).join('')}
                </div>

                ${content}
              </div>
            </div>
          </div>
        </div>
      `;
    };

    const getView = () => {
      switch (state.currentView) {
        case 'home': return HomePage();
        case 'merchants': 
          return AdsPage(
            merchants, 
            'إعلانات التجار', 
            '<svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M2 3h20"></path><path d="M2 9 12 5l10 4"></path><path d="M2 15l10 4 10-4"></path><path d="M2 21l10-4 10 4"></path></svg>',
            'home'
          );
        case 'marketers':
          return AdsPage(
            marketers,
            'إعلانات المسوقين',
            '<svg xmlns="http://www.w3.org/2000/svg" width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m19 21-7-4-7 4V5a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v16z"></path></svg>',
            'home'
          );
        case 'ad-detail': return AdDetailPage();
        case 'payment': return PaymentPage();
        default: return HomePage();
      }
    };

    // === تشغيل أولي ===
    document.addEventListener('DOMContentLoaded', () => {
      render();
    });
  </script>
</body>
</html>

