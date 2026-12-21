
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#101010">
<link rel="manifest" href="./manifest.json">
<title>MY TURN | GOLDEN CUT</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101010;color:white;font-family:Arial;text-align:center}
header{padding:28px 15px;border-bottom:1px solid #493b22}
.logo{font-size:42px;font-weight:900;color:#d8b15c}
.sub,.note{color:#aaa;font-size:13px}
main{max-width:480px;margin:25px auto;padding:15px}
.card{background:#1b1b1b;border:1px solid #514329;border-radius:18px;padding:24px;margin-bottom:18px}
h2{color:#d8b15c;margin-top:0}
.number{font-size:55px;font-weight:bold;color:#d8b15c}
input{width:100%;padding:15px;margin:8px 0;border:1px solid #51452f;border-radius:10px;background:#292929;color:white;font-size:16px}
button{width:100%;padding:15px;margin-top:10px;border:0;border-radius:10px;background:#d8b15c;color:#111;font-size:16px;font-weight:bold;cursor:pointer}
button:disabled{opacity:.5}
.secondary{background:#333;color:white}
.hidden{display:none!important}
.booking{background:#292929;padding:13px;margin:10px 0;border-radius:10px;text-align:right;line-height:1.9}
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
 <p id="currentName">تابع دورك مع الإدارة</p>
</section>

<section class="card">
 <h2>احجز دورك</h2>
 <input id="name" placeholder="اسم العميل" maxlength="60">
 <input id="phone" type="tel" inputmode="numeric" maxlength="11" placeholder="رقم الموبايل المصري">
 <button id="bookButton">احجز دورك</button>
 <p class="note" id="message">اكتب اسمك ورقم موبايلك المكون من 11 رقمًا.</p>
</section>

<section class="card hidden" id="result">
 <h2>تم تسجيل طلبك</h2>
 <div class="number" id="myNumber">انتظار</div>
 <p>احتفظ ببيانات حجزك.</p>
</section>

<section class="card">
 <h2>دخول الإدارة</h2>
 <input id="adminEmail" type="email" placeholder="البريد الإلكتروني">
 <input id="adminPassword" type="password" placeholder="كلمة المرور">
 <button id="adminLogin">تسجيل دخول الأدمن</button>
 <p id="adminMessage" class="note"></p>
</section>

<section class="card hidden" id="adminPanel">
 <h2>لوحة الإدارة</h2>
 <p>إجمالي الحجوزات: <strong id="total">0</strong></p>
 <p>الدور الجاري: <strong id="adminCurrent">لا يوجد</strong></p>
 <button id="nextButton">التالي</button>
 <button id="endButton" class="secondary">إنهاء اليوم</button>
 <button id="logoutButton" class="secondary">تسجيل الخروج</button>
 <div id="adminBookings"></div>
</section>
</main>

<footer>MY TURN © 2026</footer>

<script type="module">
import {initializeApp} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
 getAuth,signInWithEmailAndPassword,signOut,onAuthStateChanged
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

import {
 getFirestore,collection,addDoc,doc,getDoc,
 query,orderBy,onSnapshot,serverTimestamp,updateDoc,getDocs
} from "https://www.gstatic.com/firebasejs/12.6.0/firebase-firestore.js";

const firebaseConfig = {
 apiKey:"AIzaSyAeYh8Dcjj0VN2Y-BBGhuh42xgG_t7Kg6U",
 authDomain:"golden-cut-6d357.firebaseapp.com",
 projectId:"golden-cut-6d357",
 storageBucket:"golden-cut-6d357.firebasestorage.app",
 messagingSenderId:"398825648176",
 appId:"1:398825648176:web:7f0c9a8f1a56fb11d27df5",
 measurementId:"G-784GRM1PS5"
};

const app=initializeApp(firebaseConfig);
const auth=getAuth(app);
const db=getFirestore(app);
const $=id=>document.getElementById(id);

let bookings=[];
let unsubscribe=null;
let isAdmin=false;

function localDate(){
 const d=new Date();
 return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0");
}

$("phone").addEventListener("input",()=>{
 $("phone").value=$("phone").value.replace(/\D/g,"").slice(0,11);
});

$("bookButton").onclick=async()=>{
 const name=$("name").value.trim();
 const phone=$("phone").value.trim();

 if(!name){
  $("message").textContent="اكتب اسمك أولاً.";
  return;
 }

 if(!/^(010|011|012|015)[0-9]{8}$/.test(phone)){
  $("message").textContent="رقم الموبايل غير صحيح. اكتب 11 رقمًا يبدأ بـ 010 أو 011 أو 012 أو 015.";
  return;
 }

 $("bookButton").disabled=true;

 try{
  await addDoc(collection(db,"bookings"),{
   name,
   phone,
   date:localDate(),
   status:"waiting",
   queueNumber:0,
   createdAt:serverTimestamp()
  });

  $("message").textContent="تم إرسال طلب الحجز بنجاح. انتظر تحديد رقم دورك من الإدارة.";
  $("result").classList.remove("hidden");
  $("myNumber").textContent="انتظار";
  $("name").value="";
  $("phone").value="";
 }catch(error){
  $("message").textContent="تعذر تسجيل الحجز: "+error.message;
 }finally{
  $("bookButton").disabled=false;
 }
};

$("adminLogin").onclick=async()=>{
 const email=$("adminEmail").value.trim();
 const password=$("adminPassword").value;

 if(!email||!password){
  $("adminMessage").textContent="اكتب البريد وكلمة المرور.";
  return;
 }

 try{
  await signInWithEmailAndPassword(auth,email,password);
 }catch(error){
  $("adminMessage").textContent="تعذر تسجيل الدخول: "+error.message;
 }
};

onAuthStateChanged(auth,async user=>{
 $("adminPanel").classList.add("hidden");
 isAdmin=false;
 if(unsubscribe){unsubscribe();unsubscribe=null;}
 if(!user)return;

 try{
  const adminRef=doc(db,"admins",user.email);
  const adminSnap=await getDoc(adminRef);

  if(!adminSnap.exists()||adminSnap.data().uid!==user.uid){
   $("adminMessage").textContent="هذا الحساب ليس حساب أدمن.";
   await signOut(auth);
   return;
  }

  isAdmin=true;
  $("adminPanel").classList.remove("hidden");
  $("adminMessage").textContent="تم تسجيل دخول الأدمن.";

  const q=query(collection(db,"bookings"),orderBy("createdAt","desc"));

  unsubscribe=onSnapshot(q,snapshot=>{
   bookings=snapshot.docs.map(d=>({id:d.id,...d.data()}));
   renderBookings();
  },error=>{
   $("adminMessage").textContent="خطأ في تحميل الحجوزات: "+error.message;
  });

 }catch(error){
  $("adminMessage").textContent="تعذر التحقق من الأدمن: "+error.message;
  await signOut(auth);
 }
});

function renderBookings(){
 const today=bookings.filter(b=>b.date===localDate());
 $("total").textContent=today.length;

 const current=today.find(b=>b.status==="current");
 $("adminCurrent").textContent=current?current.queueNumber+" - "+current.name:"لا يوجد";

 $("adminBookings").innerHTML="";

 today.forEach(b=>{
  const div=document.createElement("div");
  div.className="booking";

  const title=document.createElement("strong");
  title.textContent=b.name;

  const details=document.createElement("div");
  details.textContent="الموبايل: "+b.phone+" | الدور: "+(b.queueNumber||"لم يحدد")+" | الحالة: "+b.status;

  div.append(title,details);
  $("adminBookings").appendChild(div);
 });
}

$("nextButton").onclick=async()=>{
 if(!isAdmin)return;

 const today=bookings.filter(b=>b.date===localDate());
 const current=today.find(b=>b.status==="current");
 const waiting=today.filter(b=>b.status==="waiting").sort((a,b)=>{
  const ta=a.createdAt?.seconds||0;
  const tb=b.createdAt?.seconds||0;
  return ta-tb;
 });

 if(!waiting.length){
  alert("لا توجد حجوزات انتظار.");
  return;
 }

 if(!confirm("تأكيد الانتقال للعميل التالي؟"))return;

 try{
  if(current){
   await updateDoc(doc(db,"bookings",current.id),{status:"completed"});
  }

  const next=waiting[0];
  const number=Math.max(0,...today.map(b=>Number(b.queueNumber)||0))+1;

  await updateDoc(doc(db,"bookings",next.id),{
   status:"current",
   queueNumber:number
  });
 }catch(error){
  alert("تعذر تحديث الدور: "+error.message);
 }
};

$("endButton").onclick=async()=>{
 if(!isAdmin)return;
 if(!confirm("هل تريد إنهاء اليوم؟"))return;
 if(!confirm("تأكيد نهائي لإنهاء اليوم؟"))return;

 try{
  const today=bookings.filter(b=>b.date===localDate());
  for(const b of today){
   if(b.status==="waiting"||b.status==="current"){
    await updateDoc(doc(db,"bookings",b.id),{status:"ended"});
   }
  }
  alert("تم إنهاء حجوزات اليوم.");
 }catch(error){
  alert("تعذر إنهاء اليوم: "+error.message);
 }
};

$("logoutButton").onclick=()=>signOut(auth);
</script>
</body>
</html>
