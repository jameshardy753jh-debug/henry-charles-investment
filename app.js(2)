// Supabase project settings. Publishable/anon key is safe for browser use; never put a service-role key here.
const SUPABASE_URL = "https://mkhaccactnvgzquaipw.supabase.co";
const SUPABASE_ANON_KEY = "sb_publishable_rMozeuUNCDg_gLtru1gc2w_qbP7e0Xs";
const configured = SUPABASE_ANON_KEY.startsWith("sb_publishable_") || SUPABASE_ANON_KEY.startsWith("eyJ");
const client = configured ? window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY) : null;
const $ = id => document.getElementById(id);
let pendingEmail = "";

$("year").textContent = new Date().getFullYear();
function status(message, ok=false){$("status").textContent=message;$("status").style.color=ok?"#247044":"#9a4b2c";}
function showAuth(){ $("auth").classList.remove("hidden"); }
function closeAuth(){ $("auth").classList.add("hidden"); }
$("openAuth").onclick=showAuth;$("heroSignup").onclick=()=>{showAuth();setTab("signup")};$("closeAuth").onclick=closeAuth;
function setTab(which){$("signupForm").classList.toggle("hidden",which!=="signup");$("loginForm").classList.toggle("hidden",which!=="login");$("otpForm").classList.add("hidden");document.querySelectorAll(".tab").forEach(t=>t.classList.toggle("active",t.dataset.tab===which));status("");}
document.querySelectorAll(".tab").forEach(t=>t.onclick=()=>setTab(t.dataset.tab));
function showDashboard(user){$("authForms").classList.add("hidden");$("dashboard").classList.remove("hidden");$("welcome").textContent=`Signed in as ${user.email}`;}
async function checkConfig(){if(!client){status("Add your Supabase publishable key in app.js, then deploy the site.");return false;}return true;}
$("signupForm").onsubmit=async e=>{e.preventDefault();if(!await checkConfig())return;const email=$("signupEmail").value.trim();pendingEmail=email;
const {data,error}=await client.auth.signUp({email,password:$("signupPassword").value,options:{data:{full_name:$("fullName").value.trim()},emailRedirectTo:location.origin}});
if(error){status(error.message);return;}
if(data.session){showDashboard(data.user);status("Account created and signed in.",true);return;}
$("signupForm").classList.add("hidden");$("loginForm").classList.add("hidden");$("otpForm").classList.remove("hidden");status("A confirmation code has been sent. Check your inbox and spam folder.",true);
};
$("otpForm").onsubmit=async e=>{e.preventDefault();if(!await checkConfig())return;const token=$("otpCode").value.trim();const {data,error}=await client.auth.verifyOtp({email:pendingEmail,token,type:"signup"});if(error){status(error.message);return;}status("Email verified successfully.",true);showDashboard(data.user);};
$("resend").onclick=async()=>{if(!await checkConfig())return;const {error}=await client.auth.resend({type:"signup",email:pendingEmail});status(error?error.message:"A new confirmation code has been sent.",!error);};
$("loginForm").onsubmit=async e=>{e.preventDefault();if(!await checkConfig())return;const {data,error}=await client.auth.signInWithPassword({email:$("loginEmail").value.trim(),password:$("loginPassword").value});if(error){status(error.message);return;}showDashboard(data.user);};
$("forgot").onclick=async()=>{if(!await checkConfig())return;const email=$("loginEmail").value.trim();if(!email){status("Enter your email address first.");return;}const {error}=await client.auth.resetPasswordForEmail(email,{redirectTo:location.origin});status(error?error.message:"Password reset instructions sent to your email.",!error);};
$("logout").onclick=async()=>{await client.auth.signOut();$("dashboard").classList.add("hidden");$("authForms").classList.remove("hidden");setTab("login");};
if(client){client.auth.getSession().then(({data})=>{if(data.session){showDashboard(data.session.user);showAuth();}});client.auth.onAuthStateChange((event,session)=>{if(event==="SIGNED_IN"&&session)showDashboard(session.user);});}
