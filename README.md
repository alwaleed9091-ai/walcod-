<!DOCTYPE html>
<html lang="ar" dir="rtl" class="dark-mode">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Walcod - الذكاء الاصطناعي في خدمتك</title>
<meta name="description" content="Walcod - حل الواجبات، تحليل الطعام، استشارة الملابس باستخدام الذكاء الاصطناعي المتقدم">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
:root {
--primary: #000000;
--secondary: #FFD700;
--accent: #333333;
--gold-light: #FFF9C4;
--gold-dark: #B8860B;
--dark-bg: #0A0A0A;
--dark-card: #1A1A1A;
--dark-text: #FFFFFF;
--dark-border: #333333;
--gradient: linear-gradient(135deg, #000000, #333333);
--gold-gradient: linear-gradient(135deg, #FFD700, #B8860B);
--shadow: 0 10px 30px rgba(255, 215, 0, 0.1);
--radius: 20px;
}

* {
margin: 0;
padding: 0;
box-sizing: border-box;
font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
background: var(--dark-bg);
color: var(--dark-text);
min-height: 100vh;
line-height: 1.6;
}

.container {
max-width: 1400px;
margin: 0 auto;
padding: 20px;
}

/* شريط التنقل */
.navbar {
background: var(--primary);
padding: 1rem 2rem;
display: flex;
justify-content: space-between;
align-items: center;
border-bottom: 2px solid var(--secondary);
}

.logo {
display: flex;
align-items: center;
gap: 15px;
}

.logo-icon {
font-size: 2.5rem;
color: var(--secondary);
}

.logo-text {
font-size: 2rem;
font-weight: bold;
background: var(--gold-gradient);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
}

.nav-links {
display: flex;
gap: 2rem;
align-items: center;
}

.nav-link {
color: var(--dark-text);
text-decoration: none;
transition: color 0.3s ease;
}

.nav-link:hover {
color: var(--secondary);
}

/* صفحة تسجيل الدخول */
.login-page {
background: linear-gradient(135deg, #0A0A0A 0%, #1A1A1A 100%);
min-height: 100vh;
display: flex;
align-items: center;
justify-content: center;
padding: 20px;
}

.login-card {
background: var(--dark-card);
border: 2px solid var(--secondary);
border-radius: var(--radius);
padding: 3rem;
box-shadow: var(--shadow);
text-align: center;
width: 100%;
max-width: 450px;
}

.login-logo {
font-size: 4rem;
color: var(--secondary);
margin-bottom: 1rem;
}

.language-switcher {
position: absolute;
top: 20px;
left: 20px;
}

.lang-btn {
background: var(--dark-card);
color: var(--secondary);
border: 1px solid var(--secondary);
padding: 8px 15px;
border-radius: 20px;
cursor: pointer;
transition: all 0.3s ease;
}

.lang-btn:hover {
background: var(--secondary);
color: var(--primary);
}

/* تنسيقات التطبيق الرئيسي */
.dashboard {
background: var(--dark-bg);
min-height: 100vh;
}

.hero-section {
background: var(--gradient);
padding: 4rem 2rem;
text-align: center;
border-bottom: 3px solid var(--secondary);
}

.hero-title {
font-size: 3.5rem;
margin-bottom: 1rem;
background: var(--gold-gradient);
-webkit-background-clip: text;
-webkit-text-fill-color: transparent;
}

.user-bar {
display: flex;
justify-content: space-between;
align-items: center;
padding: 1rem 2rem;
background: var(--dark-card);
border-bottom: 1px solid var(--dark-border);
}

.user-info {
display: flex;
align-items: center;
gap: 15px;
}

.premium-badge {
background: var(--gold-gradient);
color: var(--primary);
padding: 5px 15px;
border-radius: 15px;
font-weight: bold;
font-size: 0.8rem;
}

/* البطاقات الرئيسية */
.features-grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
gap: 2rem;
padding: 3rem 2rem;
}

.feature-card {
background: var(--dark-card);
border: 2px solid var(--dark-border);
border-radius: var(--radius);
padding: 2.5rem;
text-align: center;
transition: all 0.3s ease;
cursor: pointer;
}

.feature-card:hover {
border-color: var(--secondary);
transform: translateY(-10px);
box-shadow: 0 20px 40px rgba(255, 215, 0, 0.2);
}

.feature-icon {
font-size: 4rem;
color: var(--secondary);
margin-bottom: 1.5rem;
}

.feature-title {
font-size: 1.8rem;
margin-bottom: 1rem;
color: var(--secondary);
}

/* نظام الاشتراكات */
.pricing-section {
padding: 4rem 2rem;
background: var(--dark-card);
}

.pricing-grid {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
gap: 2rem;
max-width: 1000px;
margin: 0 auto;
}

.pricing-card {
background: var(--dark-bg);
border: 2px solid var(--dark-border);
border-radius: var(--radius);
padding: 2.5rem;
text-align: center;
transition: all 0.3s ease;
}

.pricing-card.premium {
border-color: var(--secondary);
transform: scale(1.05);
}

.price {
font-size: 3rem;
color: var(--secondary);
margin: 1rem 0;
}

.subscribe-btn {
background: var(--gold-gradient);
color: var(--primary);
border: none;
padding: 15px 30px;
border-radius: var(--radius);
font-size: 1.1rem;
font-weight: bold;
cursor: pointer;
transition: all 0.3s ease;
width: 100%;
}

.subscribe-btn:hover {
transform: translateY(-2px);
box-shadow: 0 10px 20px rgba(255, 215, 0, 0.3);
}

/* الإعلانات */
.ad-container {
background: var(--dark-card);
border: 1px solid var(--dark-border);
border-radius: var(--radius);
padding: 1rem;
margin: 2rem auto;
max-width: 800px;
text-align: center;
}

/* المودال */
.modal {
display: none;
position: fixed;
top: 0;
left: 0;
width: 100%;
height: 100%;
background: rgba(0, 0, 0, 0.9);
z-index: 1000;
justify-content: center;
align-items: center;
}

.modal-content {
background: var(--dark-card);
border: 2px solid var(--secondary);
border-radius: var(--radius);
width: 95%;
max-width: 800px;
max-height: 90vh;
overflow-y: auto;
}

/* التكيف مع الشاشات الصغيرة */
@media (max-width: 768px) {
.navbar {
flex-direction: column;
gap: 1rem;
}

.hero-title {
font-size: 2.5rem;
}

.features-grid {
grid-template-columns: 1fr;
}

.pricing-grid {
grid-template-columns: 1fr;
}

.pricing-card.premium {
transform: none;
}
}
</style>
</head>
<body>
<!-- صفحة تسجيل الدخول -->
<div class="login-page" id="loginPage">
<div class="language-switcher">
<button class="lang-btn" onclick="switchLanguage('ar')">العربية</button>
<button class="lang-btn" onclick="switchLanguage('en')">English</button>
</div>

<div class="login-card">
<div class="login-logo">
<i class="fas fa-crown"></i>
</div>
<h1 style="color: var(--secondary); margin-bottom: 0.5rem;">Walcod</h1>
<p style="color: #ccc; margin-bottom: 2rem;">الذكاء الاصطناعي في خدمتك</p>

<form id="loginForm">
<div style="margin-bottom: 1.5rem; text-align: right;">
<label style="display: block; margin-bottom: 0.5rem; color: var(--secondary);">البريد الإلكتروني</label>
<input type="email" id="email" placeholder="example@email.com" required
style="width: 100%; padding: 15px; border: 1px solid #333; border-radius: 10px; background: #1A1A1A; color: white;">
</div>

<div style="margin-bottom: 1.5rem; text-align: right;">
<label style="display: block; margin-bottom: 0.5rem; color: var(--secondary);">كلمة المرور</label>
<input type="password" id="password" placeholder="أدخل كلمة المرور" required
style="width: 100%; padding: 15px; border: 1px solid #333; border-radius: 10px; background: #1A1A1A; color: white;">
</div>

<button type="submit" class="subscribe-btn" style="margin-top: 1rem;">
<i class="fas fa-sign-in-alt"></i> تسجيل الدخول
</button>
</form>

<div style="margin-top: 2rem; color: #666; font-size: 0.9rem;">
<p>ليس لديك حساب؟ <a href="#" style="color: var(--secondary);">اشترك الآن</a></p>
</div>
</div>
</div>

<!-- التطبيق الرئيسي -->
<div class="dashboard" id="mainApp" style="display: none;">
<!-- شريط التنقل -->
<nav class="navbar">
<div class="logo">
<i class="fas fa-crown logo-icon"></i>
<span class="logo-text">Walcod</span>
</div>
<div class="nav-links">
<a href="#" class="nav-link">الرئيسية</a>
<a href="#" class="nav-link">المميزات</a>
<a href="#" class="nav-link">الأسعار</a>
<a href="#" class="nav-link">الدعم</a>
</div>
</nav>

<!-- قسم البطل -->
<section class="hero-section">
<h1 class="hero-title">الذكاء الاصطناعي في خدمتك</h1>
<p style="font-size: 1.2rem; color: #ccc; max-width: 600px; margin: 0 auto;">
حل الواجبات، تحليل الطعام، استشارة الملابس - كل شيء في مكان واحد
</p>
</section>

<!-- شريط المستخدم -->
<div class="user-bar">
<div class="user-info">
<span id="userEmail">user@example.com</span>
<span class="premium-badge" id="premiumStatus">مجاني</span>
</div>
<div>
<button class="lang-btn" onclick="logout()">
<i class="fas fa-sign-out-alt"></i> تسجيل الخروج
</button>
</div>
</div>

<!-- البطاقات الرئيسية -->
<div class="features-grid">
<div class="feature-card" onclick="openFeature('homework')">
<i class="fas fa-graduation-cap feature-icon"></i>
<h3 class="feature-title">الواجبات الدراسية</h3>
<p style="color: #ccc;">رياضيات، علوم، لغات - حلول ذكية بشرح مفصل</p>
</div>

<div class="feature-card" onclick="openFeature('food')">
<i class="fas fa-utensils feature-icon"></i>
<h3 class="feature-title">تحليل الطعام</h3>
<p style="color: #ccc;">سعرات حرارية، قيم غذائية، توصيات صحية</p>
</div>

<div class="feature-card" onclick="openFeature('clothing')">
<i class="fas fa-tshirt feature-icon"></i>
<h3 class="feature-title">استشارة الملابس</h3>
<p style="color: #ccc;">تنسيق، شراء، نصائح أسلوب</p>
</div>
</div>

<!-- قسم الاشتراكات -->
<section class="pricing-section">
<h2 style="text-align: center; color: var(--secondary); margin-bottom: 3rem; font-size: 2.5rem;">اختر خطتك</h2>
<div class="pricing-grid">
<div class="pricing-card">
<h3 style="color: var(--secondary);">المجاني</h3>
<div class="price">مجاني</div>
<ul style="text-align: right; margin: 2rem 0; color: #ccc;">
<li>٣ تحليلات يومياً</li>
<li>دعم أساسي</li>
<li>إعلانات محدودة</li>
</ul>
<button class="subscribe-btn" style="background: #333; color: #ccc;">مستخدم حالياً</button>
</div>

<div class="pricing-card premium">
<h3 style="color: var(--secondary);">البريميوم</h3>
<div class="price">٣٠ ر.س/شهر</div>
<ul style="text-align: right; margin: 2rem 0; color: #ccc;">
<li>تحليلات غير محدودة</li>
<li>دعم فوري ٢٤/٧</li>
<li>بدون إعلانات</li>
<li>ميزات متقدمة</li>
</ul>
<button class="subscribe-btn" onclick="subscribePremium()">اشترك الآن</button>
</div>
</div>
</section>

<!-- الإعلانات -->
<div class="ad-container">
<p style="color: #ccc;">إعلان: جرب ميزاتنا المتقدمة مع الاشتراك البريميوم!</p>
</div>
</div>

<script>
// نظام متعدد اللغات
const translations = {
ar: {
title: "Walcod - الذكاء الاصطناعي في خدمتك",
login: "تسجيل الدخول",
email: "البريد الإلكتروني",
password: "كلمة المرور",
// ... المزيد من الترجمات
},
en: {
title: "Walcod - AI at Your Service",
login: "Login",
email: "Email Address",
password: "Password",
// ... المزيد من الترجمات
}
};

let currentLanguage = 'ar';

function switchLanguage(lang) {
currentLanguage = lang;
document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
document.title = translations[lang].title;
// تحديث كل النصوص في الصفحة
}

// نظام المستخدمين المتقدم
class UserManager {
constructor() {
this.users = new Map();
this.loadUsers();
}

async loadUsers() {
// محاكاة تحميل المستخدمين من قاعدة بيانات
this.users.set('user@example.com', {
password: 'password123',
subscription: 'free',
points: 0,
usage: { daily: 0, monthly: 0 }
});
}

async login(email, password) {
const user = this.users.get(email);
if (user && user.password === password) {
return { success: true, user };
}
return { success: false, error: 'بيانات الدخول غير صحيحة' };
}

async upgradeToPremium(email) {
const user = this.users.get(email);
if (user) {
user.subscription = 'premium';
return { success: true };
}
return { success: false };
}
}

// نظام الذكاء الاصطناعي المتقدم
class AdvancedAI {
constructor() {
this.models = {
homework: new HomeworkSolver(),
food: new FoodAnalyzer(),
clothing: new FashionAdvisor()
};
}

async analyze(feature, imageData) {
const model = this.models[feature];
if (!model) throw new Error('نموذج غير مدعوم');

return await model.process(imageData);
}
}

class HomeworkSolver {
async process(imageData) {
// محاكاة تحليل متقدم للصورة
const subject = await this.detectSubject(imageData);
const solution = await this.generateSolution(subject);

return {
type: 'homework',
subject: subject,
solution: solution,
steps: this.generateSteps(solution),
explanation: this.generateExplanation(subject),
confidence: Math.random() * 0.3 + 0.7 // ثقة بين 70-100%
};
}

async detectSubject(imageData) {
// محاكاة اكتشاف المادة من الصورة باستخدام رؤية حاسوبية
const subjects = ['math', 'science', 'language'];
const weights = {
math: 0.4, // رياضيات أكثر شيوعاً
science: 0.35,
language: 0.25
};

return this.weightedRandom(subjects, weights);
}

weightedRandom(items, weights) {
const total = Object.values(weights).reduce((a, b) => a + b, 0);
let random = Math.random() * total;

for (let i = 0; i < items.length; i++) {
random -= weights[items[i]];
if (random <= 0) return items[i];
}

return items[items.length - 1];
}

async generateSolution(subject) {
const solutions = {
math: this.generateMathSolution(),
science: this.generateScienceSolution(),
language: this.generateLanguageSolution()
};

return solutions[subject];
}

generateMathSolution() {
const types = ['جبر', 'هندسة', 'تفاضل وتكامل'];
const type = types[Math.floor(Math.random() * types.length)];

return {
type: type,
answer: "س = ٥، ص = ٣",
steps: [
"كتابة المعادلة: ٢س + ص = ١٣",
"عزل المتغير: ص = ١٣ - ٢س",
"التعويض في المعادلة الثانية",
"حل المعادلة الناتجة",
"التحقق من الحل"
],
verification: "تم التحقق بالتعويض في المعادلة الأصلية"
};
}

generateScienceSolution() {
return {
type: "تفاعل كيميائي",
answer: "NaCl + H₂O",
explanation: "تفاعل تعادل بين حمض وقاعدة",
steps: [
"كتابة المعادلة الكيميائية",
"موازنة المعادلة",
"تحديد النواتج",
"كتابة الحالة الفيزيائية"
]
};
}

generateLanguageSolution() {
return {
type: "تحليل نحوي",
answer: "جملة اسمية",
analysis: {
المبتدأ: "الطالب",
الخبر: "مجتهد",
الإعراب: "مرفوع وعلامة رفعه الضمة"
}
};
}

generateSteps(solution) {
return solution.steps || [];
}

generateExplanation(subject) {
const explanations = {
math: "تم حل المسألة باستخدام الطرق الجبرية القياسية مع التحقق من النتائج.",
science: "التحليل مبني على القوانين العلمية المعتمدة والمبادئ الأساسية.",
language: "التحليل النحوي يعتمد على قواعد اللغة العربية الفصحى."
};

return explanations[subject];
}
}

// إدارة التطبيق
const userManager = new UserManager();
const aiSystem = new AdvancedAI();

// تسجيل الدخول
document.getElementById('loginForm').addEventListener('submit', async function(e) {
e.preventDefault();

const email = document.getElementById('email').value;
const password = document.getElementById('password').value;

const result = await userManager.login(email, password);

if (result.success) {
document.getElementById('loginPage').style.display = 'none';
document.getElementById('mainApp').style.display = 'block';
document.getElementById('userEmail').textContent = email;
document.getElementById('premiumStatus').textContent =
result.user.subscription === 'premium' ? 'بريميوم' : 'مجاني';
} else {
alert(result.error);
}
});

function openFeature(feature) {
// هنا سيتم فتح المودال المناسب
alert(`سيتم فتح ميزة ${feature} - هذه واجهة تجريبية`);
}

function subscribePremium() {
const email = document.getElementById('userEmail').textContent;
userManager.upgradeToPremium(email).then(result => {
if (result.success) {
document.getElementById('premiumStatus').textContent = 'بريميوم';
alert('تم ترقية حسابك إلى البريميوم بنجاح!');
}
});
}

function logout() {
document.getElementById('mainApp').style.display = 'none';
document.getElementById('loginPage').style.display = 'flex';
}

// طلب الإذن للإشعارات
if ('Notification' in window) {
Notification.requestPermission();
}
</script>
</body>
</html>
