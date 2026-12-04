<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#101010">
<title>MY TURN | GOLDEN CUT</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:#fff;font-family:Arial,sans-serif;text-align:center}
header{padding:28px 15px;border-bottom:1px solid #493b22}
.logo{font-size:42px;font-weight:900;color:#d8b15c}
.sub{color:#aaa;font-size:13px}
main{max-width:480px;margin:25px auto;padding:15px}
.card{background:#1b1b1b;border:1px solid #514329;border-radius:18px;padding:24px;margin-bottom:18px}
h2{color:#d8b15c;margin-top:0}
.number{font-size:65px;font-weight:bold;color:#d8b15c}
input{width:100%;padding:15px;margin:8px 0;border:1px solid #51452f;border-radius:10px;background:#292929;color:white;font-size:16px}
button{width:100%;padding:15px;margin-top:10px;border:0;border-radius:10px;background:#d8b15c;color:#111;font-size:16px;font-weight:bold;cursor:pointer}
button:disabled{opacity:.5}
.secondary{background:#333;color:#fff}
.note{color:#aaa;font-size:13px;line-height:1.8}
.hidden{display:none!important}
footer{padding:25px;color:#777}
</style>
</head>
<body>
<header>
 <div class="logo">MY TURN</div>
 <p class="sub">YOUR TURN, YOUR STYLE</p>
 <p class="sub">GOLDEN CUT BARBERSHOP</p>
</header>
<main>
 <section class="card">
  <h2>الدور الحالي</h2>
  <div class="number" id="current">--</div>
  <p id="currentName">في انتظار بدء اليوم</p>
 </section>

 <section class="card">
  <h2>احجز دورك</h2>
  <input id="name" placeholder="اسم العميل" maxlength="60">
  <input id="phone" type="tel" placeholder="رقم الموبايل">
  <div id="recaptcha-container"></div>
  <button id="sendCode">إرسال رمز التحقق</button>
  <div id="verifyArea" class="hidden">
   <input id="code" inputmode="numeric" placeholder="رمز التحقق">
   <button id="confirmCode">تأكيد الرمز</button>
  </div>
  <p class="note" id="message">يجب تأكيد رقم الموبايل قبل حجز الدور.</p>
 </section>

 <section class="card hidden" id="result">
  <h2>رقم دورك</h2>
  <div class="number" id="myNumber">--</div>
  <p>احتفظ برقم دورك</p>
 </section>

 <section class="card">
  <h2>دخول الإدارة</h2>
  <input id="adminEmail" type="email" placeholder="البريد الإلكتروني">
  <input id="adminPassword" type="password" placeholder="كلمة المرور">
  <button id="adminLogin">تسجيل دخول الأدمن</button>
  <p class="note" id="adminMessage"></p>
 </section>

 <section class="card hidden" id="adminPanel">
  <h2>لوحة الإدارة</h2>
  <p>إجمالي الحجوزات: <strong id="total">0</strong></p>
  <p>الدور الحالي: <strong id="adminCurrent">--</strong></p>
  <button id="nextButton">التالي</button>
  <button id="endButton" class="secondary">إنهاء اليوم</button>
  <button id="logoutButton" class="secondary">تسجيل الخروج</button>
  <div id="adminBookings"></div>
  <p class="note">إدارة الأدوار ستُفعّل بعد إعداد خدمة الإدارة الآمنة.</p>
 </section>
</main>
<footer>MY TURN © 2026</footer>

<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
 getAuth,
 signInWithEmailAndPassword,
 signOut,
 onAuthStateChanged,
 RecaptchaVerifier,
 signInWithPhoneNumber
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

import {
 getFirestore,
 doc,
 getDoc
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";

const firebaseConfig = {
 apiKey: "AIzaSyAeYh8Dcjj0VN2Y-BBGhuh42xgG_t7Kg6U",
 authDomain: "golden-cut-6d357.firebaseapp.com",
 projectId: "golden-cut-6d357",
 storageBucket: "golden-cut-6d357.firebasestorage.app",
 messagingSenderId: "398825648176",
 appId: "1:398825648176:web:7f0c9a8f1a56fb11d27df5",
 measurementId: "G-784GRM1PS5"
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

const $ = id => document.getElementById(id);
let confirmationResult = null;
let recaptchaVerifier = null;

$("sendCode").onclick = async () => {
 const phone = $("phone").value.trim();
 const name = $("name").value.trim();

 if(!name || !phone){
  $("message").textContent = "اكتب الاسم ورقم الموبايل أولاً.";
  return;
 }

 if(!/^\+?[0-9]{10,15}$/.test(phone)){
  $("message").textContent = "اكتب رقم الموبايل بصيغة صحيحة.";
  return;
 }

 $("sendCode").disabled = true;

 try {
  if(!recaptchaVerifier){
   recaptchaVerifier = new RecaptchaVerifier(
    auth,
    "recaptcha-container",
    {size:"normal"}
   );
  }

  confirmationResult =
   await signInWithPhoneNumber(auth,phone,recaptchaVerifier);

  $("verifyArea").classList.remove("hidden");
  $("message").textContent = "تم إرسال رمز التحقق إلى هاتفك.";
 } catch(error) {
  $("message").textContent = "تعذر إرسال الرمز: " + error.message;
  if(recaptchaVerifier){
   try{await recaptchaVerifier.clear()}catch(e){}
   recaptchaVerifier = null;
  }
 } finally {
  $("sendCode").disabled = false;
 }
};

$("confirmCode").onclick = async () => {
 const code = $("code").value.trim();

 if(!confirmationResult || !code){
  $("message").textContent = "اكتب رمز التحقق أولاً.";
  return;
 }

 try {
  await confirmationResult.confirm(code);
  $("message").textContent =
   "تم التحقق من رقم الهاتف بنجاح. الحجز لم يُسجل بعد.";
 } catch(error) {
  $("message").textContent = "تعذر تأكيد الرمز: " + error.message;
 }
};

$("adminLogin").onclick = async () => {
 const email = $("adminEmail").value.trim();
 const password = $("adminPassword").value;

 if(!email || !password){
  $("adminMessage").textContent = "اكتب البريد وكلمة المرور.";
  return;
 }

 try {
  await signInWithEmailAndPassword(auth,email,password);
 } catch(error) {
  $("adminMessage").textContent = "تعذر تسجيل الدخول: " + error.message;
 }
};

onAuthStateChanged(auth,async user => {
 $("adminPanel").classList.add("hidden");
 if(!user) return;

 try {
  const adminRef = doc(db,"admins",user.uid);
  const adminSnap = await getDoc(adminRef);

  if(!adminSnap.exists() ||
     adminSnap.data().email?.toLowerCase() !== user.email?.toLowerCase()){
   $("adminMessage").textContent = "هذا الحساب ليس حساب أدمن.";
   await signOut(auth);
   return;
  }

  $("adminPanel").classList.remove("hidden");
  $("adminMessage").textContent = "تم تسجيل دخول الأدمن بنجاح.";
 } catch(error) {
  $("adminMessage").textContent = "تعذر التحقق من صلاحيات الأدمن: " + error.message;
  await signOut(auth);
 }
});

$("logoutButton").onclick = () => signOut(auth);

$("nextButton").onclick = () => {
 alert("إدارة الدور غير مفعّلة حتى إعداد الخدمة الخلفية الآمنة.");
};

$("endButton").onclick = () => {
 alert("إنهاء اليوم غير مفعّل حتى إعداد حفظ السجلات.");
};
</script>
</body>
</html>
