---
theme: default
background: linear-gradient(135deg, #ecfdf5 0%, #d1fae5 50%, #a7f3d0 100%)
title: Suansinphut Weekly Update
info: |
  ## Weekly Update - October 9, 2025
  Suansinphut Progress Report
class: text-center
drawings:
  persist: false
transition: fade
mdc: true
colorSchema: light
themeConfig:
  primary: '#10b981'
fonts:
  sans: Prompt
  serif: Prompt
  mono: Fira Code
---

# Suansinphut Weekly Update {.text-gradient}

<div v-motion-fade-in class="text-2xl mt-8 font-semibold text-gray-800">
  รายงานความก้าวหน้าประจำสัปดาห์
</div>

<div v-motion-fade-in class="text-xl mt-4 font-medium text-gray-700">
  วันที่ 9 ตุลาคม 2568
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-6 py-3 rounded-lg cursor-pointer text-white font-semibold shadow-xl"
    style="background: linear-gradient(135deg, #059669 0%, #10b981 100%);"
    hover="opacity-90 transform scale-105">
    เริ่มการนำเสนอ →
  </span>
</div>

<style>
.text-gradient {
  background: linear-gradient(135deg, #047857 0%, #10b981 50%, #34d399 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 800;
  font-size: 3.5rem;
}
</style>

---
transition: slide-up
layout: center
class: text-center
---

# 📋 Overview

<div class="grid grid-cols-2 gap-6 mt-8 px-8">

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="p-6 rounded-2xl bg-gradient-to-br from-emerald-400 via-emerald-500 to-emerald-600 text-white shadow-2xl transform hover:scale-105 transition-transform cursor-pointer">
  <div class="text-4xl mb-3">🔐</div>
  <div class="text-xl font-bold mb-1">Security Update</div>
  <div class="text-xs opacity-90">Pending Updates & CVE</div>
  <div class="mt-3 text-xs bg-white/20 rounded-full px-3 py-1 inline-block">
    ⬇️ -14 vulnerabilities
  </div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200 } }"
  class="p-6 rounded-2xl bg-gradient-to-br from-teal-400 via-teal-500 to-teal-600 text-white shadow-2xl transform hover:scale-105 transition-transform cursor-pointer">
  <div class="text-4xl mb-3">🎯</div>
  <div class="text-xl font-bold mb-1">SSO & Turnstiles</div>
  <div class="text-xs opacity-90">Implementation Status</div>
  <div class="mt-3 text-xs bg-white/20 rounded-full px-3 py-1 inline-block">
    ✅ Progress Update
  </div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }"
  class="p-6 rounded-2xl bg-gradient-to-br from-green-400 via-green-500 to-green-600 text-white shadow-2xl transform hover:scale-105 transition-transform cursor-pointer">
  <div class="text-4xl mb-3">🎫</div>
  <div class="text-xl font-bold mb-1">Helpo UAT</div>
  <div class="text-xs opacity-90">Laravel 10 Upgrade</div>
  <div class="mt-3 text-xs bg-white/20 rounded-full px-3 py-1 inline-block">
    🚀 New Packages
  </div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 400 } }"
  class="p-6 rounded-2xl bg-gradient-to-br from-lime-400 via-lime-500 to-lime-600 text-white shadow-2xl transform hover:scale-105 transition-transform cursor-pointer">
  <div class="text-4xl mb-3">🚀</div>
  <div class="text-xl font-bold mb-1">AUCT Projects</div>
  <div class="text-xs opacity-90">Infrastructure Updates</div>
  <div class="mt-3 text-xs bg-white/20 rounded-full px-3 py-1 inline-block">
    ☁️ Cloudflare R2
  </div>
</div>

</div>

---
transition: slide-up
layout: center
class: text-center
---

<div v-motion :initial="{ opacity: 0, scale: 0.5 }" :enter="{ opacity: 1, scale: 1, transition: { duration: 500 } }">

<div class="text-9xl mb-8">🔐</div>

<h1 class="text-6xl font-bold mb-6" style="background: linear-gradient(135deg, #059669 0%, #10b981 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">
Security Update
</h1>

<div class="text-2xl text-gray-600 mb-4">
Pending Updates & CVE Management
</div>

<div class="flex items-center justify-center gap-3 mt-8">
<div class="px-4 py-2 bg-red-100 text-red-700 rounded-full text-sm font-semibold">
1 Critical CVE
</div>
<div class="px-4 py-2 bg-emerald-100 text-emerald-700 rounded-full text-sm font-semibold">
-52% Vulnerabilities
</div>
</div>

</div>

---
transition: slide-left
---

# 🔐 Security - Update Completed

<div class="grid grid-cols-1 gap-4 mt-6 px-8">

<div v-motion
  :initial="{ opacity: 0, x: -50 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 100 } }">

<div class="text-xl font-bold text-gray-800 mb-3 flex items-center gap-2">
  <span>🎫</span>
  <span>Helpo</span>
</div>

<div class="bg-orange-50 border-l-4 border-orange-500 p-3 rounded-r-lg">
  <div class="flex items-center gap-2">
    <span class="text-orange-600 font-bold text-base">CVE-2025-27515</span>
    <span class="text-xs bg-yellow-600 text-white px-2 py-1 rounded-full">MEDIUM</span>
  </div>
  <div class="text-xs text-orange-700 mt-1">✅ แก้ไขเรียบร้อย - รอ Deploy Production</div>
</div>

</div>

<div v-motion
  :initial="{ opacity: 0, x: -50 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 200 } }">

<div class="text-xl font-bold text-gray-800 mb-3 flex items-center gap-2">
  <span>🌐</span>
  <span>Service.auct.co.th</span>
</div>

<div class="grid grid-cols-2 gap-3">

<div class="bg-gradient-to-br from-orange-100 to-red-100 p-4 rounded-xl border-2 border-orange-300">
  <div class="text-orange-700 font-bold text-xs mb-2">ก่อนอัพเดท</div>
  <div class="text-2xl font-bold text-orange-900 mb-3">27</div>
  <div class="space-y-0.5 text-xs">
    <div class="flex justify-between"><span>🟢 Low:</span><strong>8</strong></div>
    <div class="flex justify-between"><span>🟡 Moderate:</span><strong>5</strong></div>
    <div class="flex justify-between"><span>🟠 High:</span><strong>10</strong></div>
    <div class="flex justify-between"><span>🔴 Critical:</span><strong>4</strong></div>
  </div>
</div>

<div class="bg-gradient-to-br from-emerald-100 to-green-100 p-4 rounded-xl border-2 border-emerald-400">
  <div class="text-emerald-700 font-bold text-xs mb-2">หลังอัพเดท ✨</div>
  <div class="text-2xl font-bold text-emerald-900 mb-3">0</div>
  <div class="space-y-0.5 text-xs">
    <div class="flex justify-between"><span>🟢 Low:</span><strong>0</strong></div>
    <div class="flex justify-between"><span>🟡 Moderate:</span><strong>0</strong></div>
    <div class="flex justify-between"><span>🟠 High:</span><strong>0</strong></div>
    <div class="flex justify-between"><span>🔴 Critical:</span><strong>0</strong></div>
  </div>
</div>

</div>

<div class="mt-3 bg-emerald-50 border-l-4 border-emerald-500 p-3 rounded-r-lg">
  <div class="text-emerald-800 font-semibold text-sm">✅ อัพเดท Dependencies และแก้ไข npm warnings ทั้งหมดเรียบร้อย</div>
</div>

</div>

</div>

---
transition: slide-left
---

# 🔐 Security - Plan Next

<div class="mt-8 px-12">

<div v-motion
  :initial="{ opacity: 0, scale: 0.8 }"
  :enter="{ opacity: 1, scale: 1, transition: { delay: 100 } }"
  class="bg-gradient-to-r from-emerald-500 to-teal-600 text-white p-6 rounded-2xl shadow-2xl">

<div class="text-xl font-bold mb-4 flex items-center gap-3">
  <span>🎯</span>
  <span>แผนการดำเนินการต่อไป</span>
</div>

<div class="text-base bg-white/20 rounded-xl p-5">
  <div class="flex items-start gap-3">
    <span class="text-2xl">🔧</span>
    <div>
      <div class="font-semibold text-lg mb-1">แก้ไข Vulnerabilities พร้อมกับ Project Development</div>
      <div class="text-sm opacity-90">
        ดำเนินการตรวจสอบและแก้ไข security vulnerabilities ไปพร้อมกับการพัฒนา projects ใหม่
        เช่น SIS, Toolsupport และ projects อื่นๆ ที่จะทำต่อไป
      </div>
    </div>
  </div>
</div>

</div>

</div>

---
transition: slide-up
layout: center
class: text-center
---

<div v-motion :initial="{ opacity: 0, y: 50 }" :enter="{ opacity: 1, y: 0, transition: { duration: 600 } }">

<div class="text-9xl mb-8">🎯</div>

<h1 class="text-6xl font-bold mb-6" style="background: linear-gradient(135deg, #0891b2 0%, #14b8a6 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">
SSO & Turnstiles
</h1>

<div class="text-2xl text-gray-600 mb-4">
Implementation Progress & Status
</div>

<div class="flex items-center justify-center gap-3 mt-8">
<div class="px-4 py-2 bg-green-100 text-green-700 rounded-full text-sm font-semibold">
3 Services Completed
</div>
<div class="px-4 py-2 bg-yellow-100 text-yellow-700 rounded-full text-sm font-semibold">
1 In Progress
</div>
<div class="px-4 py-2 bg-blue-100 text-blue-700 rounded-full text-sm font-semibold">
2 Scheduled
</div>
</div>

</div>

---
transition: slide-left
layout: center
---

# 🎯 Projects Completed

<div class="mt-4 px-12">

<div v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="bg-emerald-50 border-2 border-emerald-300 rounded-xl p-6 max-w-4xl mx-auto">

<div class="text-emerald-800 font-bold text-xl mb-4 text-center">✅ เสร็จสมบูรณ์</div>

<div class="space-y-3">

<div class="bg-white rounded-xl p-4 shadow-md border-l-4 border-emerald-500">
  <div class="font-bold text-gray-800 mb-1 text-base flex items-center gap-2">
    <span>🔐</span>
    <span>Login Interface</span>
  </div>
  <div class="text-xs text-gray-600">
    หน้า login ที่มีการติดตั้ง SSO และ Turnstiles เรียบร้อย พร้อมใช้งาน Production
  </div>
</div>

<div class="bg-white rounded-xl p-4 shadow-md border-l-4 border-blue-500">
  <div class="font-bold text-gray-800 mb-1 text-base flex items-center gap-2">
    <span>🤖</span>
    <span>Turnstiles Settings</span>
  </div>
  <div class="text-xs text-gray-600">
    Plugin configuration สำหรับ Cloudflare Turnstiles - ป้องกัน Bot และ Spam
  </div>
</div>

<div class="bg-white rounded-xl p-4 shadow-md border-l-4 border-purple-500">
  <div class="font-bold text-gray-800 mb-1 text-base flex items-center gap-2">
    <span>🏢</span>
    <span>Microsoft SSO Settings</span>
  </div>
  <div class="text-xs text-gray-600">
    Plugin configuration สำหรับ Microsoft SSO - Single Sign-On Authentication
  </div>
</div>

</div>

</div>

</div>

---
transition: slide-left
layout: two-cols
---

# 🎯 Projects - Preview

<div class="mt-4">

<div v-motion
  :initial="{ opacity: 0, x: -30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 100 } }">

<div class="text-sm text-gray-700 mb-2 font-semibold flex items-center gap-2">
  <span>🔐</span>
  <span>Login Interface</span>
</div>

<div class="bg-white rounded-xl p-2 shadow-lg border-2 border-emerald-300">
  <img src="/project-login.png" alt="Login Screen" class="w-full max-h-[400px] rounded-lg shadow-md object-contain" />
</div>

</div>

</div>

::right::

<div class="mt-4 pl-6">

<div v-motion
  :initial="{ opacity: 0, x: 30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 200 } }">

<div class="text-sm text-gray-700 mb-2 font-semibold flex items-center gap-2">
  <span>🔌</span>
  <span>Plugins Configuration</span>
</div>

<div class="space-y-2">

<div class="bg-white rounded-xl p-2 shadow-lg border-2 border-blue-300">
  <img src="/project-plugins.png" alt="Plugins List" class="w-full h-auto rounded-lg shadow-md object-contain" />
</div>

<div class="bg-white rounded-xl p-2 shadow-lg border-2 border-orange-300">
  <img src="/project-cft-settings.png" alt="Cloudflare Turnstiles Settings" class="w-full h-auto rounded-lg shadow-md object-contain" />
</div>

</div>

</div>

</div>

---
transition: slide-up
---

# 🎯 Service.auct.co.th Progress

<div class="mt-8 px-12">

<div v-motion
  :initial="{ opacity: 0, scale: 0.9 }"
  :enter="{ opacity: 1, scale: 1, transition: { delay: 100 } }"
  class="bg-gradient-to-r from-emerald-500 to-teal-600 text-white p-6 rounded-2xl shadow-2xl">

<div class="text-xl font-bold mb-4 flex items-center gap-3">
  <span>🧪</span>
  <span>Implementation Complete - Testing Phase</span>
</div>

<div class="grid grid-cols-3 gap-3">

<div class="bg-white/20 rounded-xl p-3 backdrop-blur-sm">
  <div class="text-xs opacity-90 mb-1">Phase</div>
  <div class="text-xl font-bold">Testing</div>
</div>

<div class="bg-white/20 rounded-xl p-3 backdrop-blur-sm">
  <div class="text-xs opacity-90 mb-1">Port</div>
  <div class="text-xl font-bold">2333</div>
</div>

<div class="bg-white/20 rounded-xl p-3 backdrop-blur-sm">
  <div class="text-xs opacity-90 mb-1">Progress</div>
  <div class="text-xl font-bold">90%</div>
</div>

</div>

<div class="mt-4 bg-white/10 rounded-lg p-3">
  <div class="text-xs font-semibold mb-2">Status:</div>
  <ul class="text-xs space-y-0.5 opacity-90">
    <li>✓ SSO Implementation</li>
    <li>✓ Turnstiles Integration</li>
    <li>→ Testing & Bug Fixing</li>
  </ul>
</div>

</div>

</div>

---
transition: slide-left
layout: two-cols
---

# 🎯 Service - Preview

<div class="mt-4">

<div v-motion
  :initial="{ opacity: 0, x: -30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 100 } }">

<div class="text-sm text-gray-700 mb-2 font-semibold flex items-center gap-2">
  <span>🔐</span>
  <span>Login Interface</span>
</div>

<div class="bg-white rounded-xl p-2 shadow-lg border-2 border-emerald-300">
  <img src="/service-login.png" alt="Service Login Screen" class="w-full max-h-[400px] rounded-lg shadow-md object-contain" />
</div>

</div>

</div>

::right::

<div class="mt-4 pl-6">

<div v-motion
  :initial="{ opacity: 0, x: 30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 200 } }">

<div class="text-sm text-gray-700 mb-2 font-semibold flex items-center gap-2">
  <span>⚙️</span>
  <span>SSO Settings</span>
</div>

<div class="bg-white rounded-xl p-2 shadow-lg border-2 border-blue-300">
  <img src="/service-settings.png" alt="Service Settings" class="w-full max-h-[400px] rounded-lg shadow-md object-contain" />
</div>

</div>

</div>

---
transition: slide-up
---

# 🎯 SSO & Turnstiles Progress

<div class="mt-4 px-6">

<div class="text-lg font-bold text-gray-800 mb-3 text-center">สถานะการดำเนินงานปัจจุบัน</div>

<div class="overflow-auto text-xs">

| No. | Service | Implement Plan | SSO | Turnstile | Proxy CF |
|:---:|---------|:--------------:|:---:|:---------:|:--------:|
| 1 | Helpo | <span class="text-green-600">✓ เสร็จสิ้น</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> |
| 2 | CMS | <span class="text-green-600">✓ เสร็จสิ้น</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> |
| 3 | Projects | <span class="text-green-600">✓ เสร็จสิ้น</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> | <span class="text-green-600">✓</span> |
| 4 | **Service** | <span class="text-yellow-600 font-bold">อยู่ระหว่างดำเนินการ</span> | <span class="text-yellow-600">อยู่ระหว่างดำเนินการ</span> | <span class="text-green-600">✓</span> | <span class="text-red-600">✗</span> |
| 5 | SIS | <span class="text-blue-600">15 ต.ค. 25</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> |
| 6 | Toolsupport | <span class="text-blue-600">22 ต.ค. 25</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> |

</div>

</div>

<style>
table {
  @apply text-xs mx-auto;
}
th {
  @apply bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-2 px-2;
}
td {
  @apply py-2 px-2 border-b border-gray-200;
}
tr:hover {
  @apply bg-emerald-50;
}
</style>

---
transition: slide-up
layout: center
class: text-center
---

<div v-motion :initial="{ opacity: 0, rotate: -10 }" :enter="{ opacity: 1, rotate: 0, transition: { duration: 700 } }">

<div class="text-9xl mb-8">🎫</div>

<h1 class="text-6xl font-bold mb-6" style="background: linear-gradient(135deg, #7c3aed 0%, #a855f7 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">
Helpo UAT
</h1>

<div class="text-2xl text-gray-600 mb-4">
Laravel 12 Upgrade & New Features
</div>

<div class="flex items-center justify-center gap-3 mt-8">
<div class="px-4 py-2 bg-indigo-100 text-indigo-700 rounded-full text-sm font-semibold">
Laravel 8 → 12
</div>
<div class="px-4 py-2 bg-emerald-100 text-emerald-700 rounded-full text-sm font-semibold">
+2 New Packages
</div>
<div class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold">
🚀 Ready to Deploy
</div>
</div>

</div>

---
transition: slide-left
---

# 🎫 Helpo UAT

<div class="mt-6 px-8 grid grid-cols-2 gap-4">

<div class="bg-gradient-to-br from-indigo-50 to-purple-50 border-2 border-indigo-300 rounded-xl p-4">
<div class="text-indigo-800 font-bold text-base mb-3 flex items-center gap-2">
<span>⬆️</span>
<span>Laravel 12 Upgrade</span>
</div>

<div class="space-y-2">
<div class="flex items-center gap-2">
<div class="w-8 h-8 bg-gray-500 text-white rounded-full flex items-center justify-center font-bold text-sm">8</div>
<div class="text-xs">
<div class="font-semibold text-gray-800">Laravel 8</div>
<div class="text-xs text-gray-600">Previous Version</div>
</div>
</div>

<div class="flex items-center justify-center">
<div class="text-2xl text-indigo-500">↓</div>
</div>

<div class="flex items-center gap-2">
<div class="w-8 h-8 bg-emerald-500 text-white rounded-full flex items-center justify-center font-bold text-sm">12</div>
<div class="text-xs">
<div class="font-semibold text-gray-800">Laravel 12</div>
<div class="text-xs text-emerald-600">✨ Current Version</div>
</div>
</div>
</div>
</div>

<div class="bg-gradient-to-br from-amber-50 to-orange-50 border-2 border-amber-300 rounded-xl p-4">
<div class="text-amber-800 font-bold text-base mb-3 flex items-center gap-2">
<span>📦</span>
<span>Package Updates</span>
</div>

<div class="space-y-3">
<div class="bg-red-100 border-l-4 border-red-500 rounded-r p-2">
<div class="text-xs text-red-600 font-semibold mb-0.5">Removed (Abandoned)</div>
<div class="text-xs font-mono text-red-800">2 packages</div>
</div>

<div class="flex items-center justify-center">
<div class="text-xl">→</div>
</div>

<div class="bg-emerald-100 border-l-4 border-emerald-500 rounded-r p-2">
<div class="text-xs text-emerald-600 font-semibold mb-0.5">Added (New)</div>
<div class="text-xs font-mono text-emerald-800">2 packages</div>
</div>
</div>
</div>

</div>

---
transition: slide-up
---

# 🎫 Helpo - Next Step

<div class="mt-4 px-6">

<div class="text-base font-bold text-gray-800 mb-3 text-center">Additional Requirements for Enhanced Functionality</div>

<div class="overflow-auto text-xs">

| No. | Feature | Description | Status |
|:---:|---------|:-----------:|:------:|
| 0 | **Time Issue Fix** | แก้ไขปัญหาเวลาบันทึกข้อมูลไม่ตรงกับเวลาจริง | <span class="text-green-600">✅ ทำไปแล้ว</span> |
| 1 | **HR - แก้ไขหัว Forms** | แก้ไขหัวข้อฟอร์มเรื่องร้องเรียน | <span class="text-blue-600">รอพัฒนา</span> |
| 2 | **เปลี่ยนข้อความ** | เปลี่ยน "ลูกค้า (Customer)" เป็น "ผู้แจ้ง (Requester)" | <span class="text-blue-600">รอพัฒนา</span> |
| 3 | **Projects Development & Maintenance** | additional requirement | <span class="text-yellow-600">รอ requirement</span> |
| 4 | **Rating System** | Customer review menu, Review by tickets | <span class="text-blue-600">รอพัฒนา</span> |
| 5 | **Report System** | By Rating, By Department, By Service | <span class="text-blue-600">รอพัฒนา</span> |
| 6 | **Database Table (IT Only)** | รอสอบถามการจัดการ inventory ในระบบ ticket | <span class="text-yellow-600">รอสอบถาม</span> |
| 7 | **Custom Field** | Selector วันที่, Checkbox/Multi-Choice, Flow, Migration | <span class="text-blue-600">รอพัฒนา</span> |
| 8 | **Approval Plan** | ระบบอนุมัติขั้นตอนการทำงาน | <span class="text-blue-600">รอพัฒนา</span> |

</div>

<div class="mt-4 text-xs text-center">
<span class="text-yellow-700 font-semibold">🎯 รอการตัดสินใจ</span>
</div>

</div>

<style>
table {
  @apply text-xs mx-auto;
}
th {
  @apply bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-2 px-2;
}
td {
  @apply py-2 px-2 border-b border-gray-200;
}
tr:hover {
  @apply bg-emerald-50;
}
</style>

---
transition: slide-up
layout: center
class: text-center
---

<div v-motion :initial="{ opacity: 0, x: -100 }" :enter="{ opacity: 1, x: 0, transition: { duration: 800, type: 'spring' } }">

<div class="text-9xl mb-8">🚀</div>

<h1 class="text-6xl font-bold mb-6" style="background: linear-gradient(135deg, #ea580c 0%, #f97316 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">
AUCT Projects
</h1>

<div class="text-2xl text-gray-600 mb-4">
Infrastructure & API Updates
</div>

<div class="flex items-center justify-center gap-3 mt-8">
<div class="px-4 py-2 bg-orange-100 text-orange-700 rounded-full text-sm font-semibold">
☁️ Cloudflare R2
</div>
<div class="px-4 py-2 bg-cyan-100 text-cyan-700 rounded-full text-sm font-semibold">
⚡ Hyperdrive
</div>
<div class="px-4 py-2 bg-rose-100 text-rose-700 rounded-full text-sm font-semibold">
🔥 Hono Framework
</div>
</div>

</div>

---
transition: slide-up
---

# 🚀 AUCT Projects

<div class="text-center mt-2 mb-8">
  <span class="text-lg font-semibold text-gray-700">Infrastructure & API Updates</span>
</div>

<div class="grid grid-cols-2 gap-8">

<div v-motion
  :initial="{ opacity: 0, x: -30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 100 } }"
  class="space-y-4">

<div class="text-2xl font-bold text-gray-800 flex items-center gap-2">
  <span>☁️</span>
  <span>AUCT-Content</span>
</div>

<div class="bg-gradient-to-br from-orange-50 to-amber-50 border-2 border-orange-300 rounded-xl p-6">

<div class="flex items-center gap-3 mb-4">
  <div class="text-4xl">☁️</div>
  <div>
    <div class="font-bold text-orange-800 text-lg">Cloudflare R2</div>
    <div class="text-sm text-orange-600">Object Storage</div>
  </div>
</div>

<div class="space-y-3">
  <div class="bg-white rounded-lg p-4 shadow-sm">
    <div class="text-sm font-semibold text-gray-700 mb-2">📡 API Integration</div>
    <div class="text-xs text-gray-600">Postman UI Testing Complete</div>
  </div>

  <div class="bg-white rounded-lg p-4 shadow-sm">
    <div class="text-sm font-semibold text-gray-700 mb-2">📁 File Management</div>
    <div class="text-xs text-emerald-600 font-semibold">✅ เรียบร้อยแล้ว</div>
  </div>
</div>

</div>

</div>

<div v-motion
  :initial="{ opacity: 0, x: 30 }"
  :enter="{ opacity: 1, x: 0, transition: { delay: 200 } }"
  class="space-y-4">

<div class="text-2xl font-bold text-gray-800 flex items-center gap-2">
  <span>🎯</span>
  <span>AUCTBid</span>
</div>

<div class="bg-gradient-to-br from-cyan-50 to-blue-50 border-2 border-cyan-300 rounded-xl p-6">

<div class="space-y-4">

<div class="bg-white rounded-lg p-4 shadow-sm">
  <div class="flex items-center gap-3 mb-2">
    <span class="text-2xl">⚡</span>
    <div class="font-bold text-cyan-800 text-lg">Hyperdrive</div>
  </div>
  <div class="text-xs text-gray-600">
    Database acceleration for faster queries
  </div>
</div>

<div class="bg-white rounded-lg p-4 shadow-sm">
  <div class="flex items-center gap-3 mb-2">
    <span class="text-2xl">🔥</span>
    <div class="font-bold text-cyan-800 text-lg">Hono Framework</div>
  </div>
  <div class="text-xs text-gray-600">
    Revamp API with ultrafast web framework
  </div>
</div>

</div>

</div>

</div>

</div>

---
transition: slide-up
---

# 🎨 AUCT-Content - Open API Documentation

<div class="flex items-center justify-center py-4 px-6">
<div v-motion :initial="{ opacity: 0, y: 30 }" :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }" class="bg-white rounded-2xl p-3 shadow-2xl border-2 border-blue-300 w-full max-w-5xl">
<img src="/content-docs.png" alt="Open API Documentation" class="w-full max-h-[380px] rounded-lg object-cover object-top" />
</div>
</div>

<div class="text-center mt-2">
<div class="inline-flex items-center gap-2 bg-blue-100 px-4 py-2 rounded-full">
<span class="text-blue-700 font-semibold text-sm">📚 R2 Bucket API Documentation</span>
</div>
</div>

---
transition: slide-up
---

# 🎨 AUCT-Content - Postman Testing

<div class="flex items-center justify-center py-4 px-6">
<div v-motion :initial="{ opacity: 0, y: 30 }" :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }" class="bg-white rounded-2xl p-3 shadow-2xl border-2 border-orange-300 w-full max-w-5xl">
<img src="/content-postman.png" alt="Postman Testing Interface" class="w-full max-h-[380px] rounded-lg object-cover object-top" />
</div>
</div>

<div class="text-center mt-2">
<div class="inline-flex items-center gap-2 bg-orange-100 px-4 py-2 rounded-full">
<span class="text-orange-700 font-semibold text-sm">📮 API Testing & Development</span>
</div>
</div>

---
transition: slide-up
---

# 🎨 AUCT-Content - Worker Bindings

<div class="flex items-center justify-center py-4 px-6">
<div v-motion :initial="{ opacity: 0, y: 30 }" :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }" class="bg-white rounded-2xl p-3 shadow-2xl border-2 border-purple-300 w-full max-w-5xl">
<img src="/content-worker.png" alt="Cloudflare Worker Bindings" class="w-full max-h-[380px] rounded-lg object-cover object-top" />
</div>
</div>

<div class="text-center mt-2">
<div class="inline-flex items-center gap-2 bg-purple-100 px-4 py-2 rounded-full">
<span class="text-purple-700 font-semibold text-sm">⚡ Worker Bindings Configuration</span>
</div>
</div>

---
layout: center
class: text-center
---

# 🎉 Summary

<div class="py-4">

<div class="grid grid-cols-2 gap-3 px-8">

<div v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="bg-gradient-to-br from-emerald-400 to-emerald-600 text-white p-4 rounded-2xl shadow-2xl">
  <div class="text-3xl mb-2">📈</div>
  <div class="text-lg font-bold mb-1">Security</div>
  <div class="text-sm opacity-90">-100% Vulnerabilities</div>
  <div class="text-xs mt-2 bg-white/20 rounded-full px-3 py-1">27 → 0</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200 } }"
  class="bg-gradient-to-br from-teal-400 to-teal-600 text-white p-4 rounded-2xl shadow-2xl">
  <div class="text-3xl mb-2">🎯</div>
  <div class="text-lg font-bold mb-1">SSO Progress</div>
  <div class="text-sm opacity-90">3 Completed</div>
  <div class="text-xs mt-2 bg-white/20 rounded-full px-3 py-1">1 Testing (90%)</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }"
  class="bg-gradient-to-br from-purple-400 to-purple-600 text-white p-4 rounded-2xl shadow-2xl">
  <div class="text-3xl mb-2">⬆️</div>
  <div class="text-lg font-bold mb-1">Helpo</div>
  <div class="text-sm opacity-90">Laravel 8 → 12</div>
  <div class="text-xs mt-2 bg-white/20 rounded-full px-3 py-1">+2 New Packages</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 30 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 400 } }"
  class="bg-gradient-to-br from-orange-400 to-orange-600 text-white p-4 rounded-2xl shadow-2xl">
  <div class="text-3xl mb-2">🚀</div>
  <div class="text-lg font-bold mb-1">AUCT</div>
  <div class="text-sm opacity-90">R2 + Hono</div>
  <div class="text-xs mt-2 bg-white/20 rounded-full px-3 py-1">Content API ✨</div>
</div>

</div>

<div class="mt-4 text-gray-600">
  <div class="inline-flex items-center gap-2 bg-emerald-100 px-5 py-2 rounded-full">
    <div class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></div>
    <span class="font-semibold text-emerald-800 text-sm">ความคืบหน้าเป็นไปตามแผน 📊</span>
  </div>
</div>

</div>

---
layout: end
class: text-center
---

# Thank You! 🙏

<div class="mt-8 text-xl text-gray-700">
  ขอบคุณที่รับฟัง
</div>

<style>
@keyframes gradient {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

.slidev-layout {
  background: linear-gradient(-45deg, #ecfdf5, #d1fae5, #a7f3d0, #6ee7b7);
  background-size: 400% 400%;
  animation: gradient 15s ease infinite;
}
</style>
