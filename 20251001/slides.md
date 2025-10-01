---
# Change the global transition to 'fade' for a smoother effect
theme: default
background: linear-gradient(135deg, #f0fdf4 0%, #dcfce7 50%, #bbf7d0 100%)
title: Suansinphut Weekly Update
info: |
  ## Weekly Update - October 2, 2025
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
  วันที่ 2 ตุลาคม 2568
</div>

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-6 py-3 rounded-lg cursor-pointer text-white font-semibold shadow-xl" 
    style="background: linear-gradient(135deg, #10b981 0%, #059669 100%);"
    hover="opacity-90 transform scale-105">
    เริ่มการนำเสนอ →
  </span>
</div>

<style>
.text-gradient {
  background: linear-gradient(135deg, #059669 0%, #10b981 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 800;
  font-size: 3.5rem;
}
</style>

---
# Add a 'slide-up' transition for this section
transition: slide-up
layout: center
class: text-center
---

# 📋 Overview

<div class="grid grid-cols-2 gap-8 mt-12">

<!-- Add motion to each overview item -->
<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="p-6 rounded-lg bg-gradient-to-br from-emerald-500 to-emerald-600 text-white shadow-lg">
  <div class="text-4xl mb-4">🔐</div>
  <div class="text-xl font-bold">Security Update</div>
  <div class="text-sm mt-2">Github & Vulnerability</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200 } }"
  class="p-6 rounded-lg bg-gradient-to-br from-teal-500 to-teal-600 text-white shadow-lg">
  <div class="text-4xl mb-4">🎯</div>
  <div class="text-xl font-bold">SSO Process</div>
  <div class="text-sm mt-2">Implementation Status</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }"
  class="p-6 rounded-lg bg-gradient-to-br from-green-500 to-green-600 text-white shadow-lg">
  <div class="text-4xl mb-4">🎫</div>
  <div class="text-xl font-bold">Helpo UAT</div>
  <div class="text-sm mt-2">New Features Release</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 400 } }"
  class="p-6 rounded-lg bg-gradient-to-br from-lime-500 to-lime-600 text-white shadow-lg">
  <div class="text-4xl mb-4">🚀</div>
  <div class="text-xl font-bold">AUCT Projects</div>
  <div class="text-sm mt-2">Infrastructure Updates</div>
</div>

</div>

---
transition: slide-up
layout: center
class: text-center
---

<h1 v-motion-slide-top>🔐 Security Update</h1>

<div v-motion-fade-in class="text-lg text-emerald-600 font-semibold mt-2 mb-6">
  Github Security Enhancement on AUCTLiveXErp
</div>

<div v-motion-fade-in class="relative w-full flex justify-center items-start mt-4">
  <img src="/github-security.png" class="w-[90%] max-w-[1000px] h-auto rounded-lg shadow-2xl object-cover object-top" style="max-height: 480px;" />
</div>

<style>
img {
  object-position: center top;
}
</style>

---
transition: slide-up
layout: center
---

<h1 v-motion-slide-top>🎯 SSO Process Implementation</h1>

<div v-motion-fade-in class="text-center text-xl mt-4 mb-8 opacity-70">
  สถานะการดำเนินงานปัจจุบัน
</div>

<div v-motion-fade-in class="overflow-auto">

| No. | Service | Implement Plan | SSO | Turnstile | Proxy CF |
|:---:|---------|:--------------:|:---:|:---------:|:--------:|
| 1 | Helpo | <span class="text-green-500">✓ เสร็จสิ้น</span> | <span class="text-green-500">✓</span> | <span class="text-green-500">✓</span> | <span class="text-green-500">✓</span> |
| 2 | CMS | <span class="text-green-500">✓ เสร็จสิ้น</span> | <span class="text-green-500">✓</span> | <span class="text-green-500">✓</span> | <span class="text-green-500">✓</span> |
| 3 | **Projects** | <span class="text-yellow-500 font-bold">อยู่ระหว่างดำเนินการ</span> | <span class="text-yellow-500">อยู่ระหว่างดำเนินการ</span> | <span class="text-yellow-500">อยู่ระหว่างดำเนินการ</span> | <span class="text-green-500">✓</span> |
| 4 | Service | <span class="text-blue-500">8 ต.ค. 25</span> | <span class="text-gray-400">-</span> | <span class="text-green-500">✓</span> | <span class="text-gray-400">-</span> |
| 5 | SIS | <span class="text-blue-500">15 ต.ค. 25</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> |
| 6 | Toolsupport | <span class="text-blue-500">22 ต.ค. 25</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> | <span class="text-gray-400">-</span> |

</div>

<div class="mt-8 text-sm text-gray-600 text-center">
  หมายเหตุ: Projects อยู่ระหว่างดำเนินการ
</div>

<style>
table {
  @apply text-sm;
}
th {
  @apply bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-3;
}
td {
  @apply py-3 border-b border-gray-200;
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

<h1 v-motion-slide-top>🔧 Projects - Cron Job Setup</h1>

<div v-motion-fade-in class="text-lg font-bold text-emerald-600 mt-2 mb-6">
  Automated Task Scheduling
</div>

<div class="grid grid-cols-2 gap-6 mt-8 px-8">
  <div v-motion-card-hover class="flex flex-col items-center">
    <img src="/cronjob.png" class="w-full rounded-lg shadow-xl" />
    <div class="text-sm text-gray-600 mt-3 font-semibold">Windows Task Scheduler</div>
  </div>
  <div v-motion-card-hover class="flex flex-col items-center">
    <img src="/cronjob-inerval.png" class="w-full rounded-lg shadow-xl" />
    <div class="text-sm text-gray-600 mt-3 font-semibold">Cron Job Configuration</div>
  </div>
</div>

---
transition: slide-up
layout: center
class: text-center
---

<h1 v-motion-slide-top>🔌 Plugin Development Plan</h1>

<div v-motion-fade-in class="text-lg text-emerald-700 font-semibold mt-2 mb-6">
  Custom Plugins for Enhanced Functionality
</div>

<div class="text-center text-xl mt-8 mb-8">
  พัฒนา Plugins 2 ตัว
</div>

<div class="grid grid-cols-2 gap-8 mt-12 max-w-4xl mx-auto">

<div class="p-8 bg-gradient-to-br from-blue-50 to-blue-100 rounded-xl border-2 border-blue-200 shadow-lg">
  <div class="text-6xl mb-6">🔐</div>
  <div class="text-2xl font-bold text-blue-700 mb-3">SSO Microsoft</div>
  <div class="text-lg text-blue-600">Plugin สำหรับ Microsoft SSO</div>
</div>

<div class="p-8 bg-gradient-to-br from-green-50 to-green-100 rounded-xl border-2 border-green-200 shadow-lg">
  <div class="text-6xl mb-6">🛡️</div>
  <div class="text-2xl font-bold text-green-700 mb-3">Turnstiles</div>
  <div class="text-lg text-green-600">Plugin สำหรับ Turnstiles Protection</div>
</div>

</div>

---

<h1 v-motion-slide-top>🎫 Helpo - Anonymous Features</h1>

<div class="mt-8">
  <img v-motion-fade-in src="/helpo-anno-settings.png" class="mx-auto rounded-lg shadow-xl max-h-[500px]" />
</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>🎫 Helpo - Assignment Reforms</h1>

<div class="mt-4">
  <img v-motion-fade-in src="/helpo-assin.png" class="mx-auto rounded-lg shadow-xl max-h-[380px]" />
</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>🎫 Helpo - Multi-Department</h1>

<div class="mt-8">
  <img v-motion-fade-in src="/helpo-multi-dep.png" class="mx-auto rounded-lg shadow-xl max-h-[500px]" />
</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>🎫 Helpo - Additional Features</h1>

<div class="grid grid-cols-2 gap-6 mt-8 px-8">
  <div v-motion-card-hover class="flex flex-col items-center">
    <img src="/helpo-agent-dep.png" class="w-full rounded-lg shadow-xl" />
    <div class="text-sm text-gray-600 mt-3 font-semibold">Agent Department Management</div>
  </div>
  <div v-motion-card-hover class="flex flex-col items-center">
    <img src="/helpo-agent-fil.png" class="w-full rounded-lg shadow-xl" />
    <div class="text-sm text-gray-600 mt-3 font-semibold">Agent Filter System</div>
  </div>
</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>🎫 Helpo Next Step</h1>

<div v-motion-fade-in class="text-center text-xl mt-4 mb-8 opacity-70">
  Additional Requirements for Enhanced Functionality
</div>

<div v-motion-fade-in class="overflow-auto">

| No. | Feature | Description | Status |
|:---:|---------|:-----------:|:------:|
| 1 | **Projects Development & Maintenance** | additional requirement | <span class="text-yellow-500">รอ requirement</span> |
| 2 | **Rating System** | Customer review menu, Review by tickets | <span class="text-blue-500">รอพัฒนา</span> |
| 3 | **Report System** | By Rating, By Department, By Service | <span class="text-blue-500">รอพัฒนา</span> |
| 4 | **Database Table (IT Only)** | รอสอบถามการจัดการ inventory ในระบบ ticket | <span class="text-yellow-500">รอสอบถาม</span> |
| 5 | **Custom Field** | Selector วันที่, Checkbox/Multi-Choice, Flow, Migration | <span class="text-blue-500">รอพัฒนา</span> |
| 6 | **Approval Plan** | ระบบอนุมัติขั้นตอนการทำงาน | <span class="text-blue-500">รอพัฒนา</span> |

</div>

<div class="mt-8 text-sm text-gray-600 text-center">
  <span class="text-yellow-600 font-semibold">🎯 เน้นการพัฒนา Projects Development & Maintenance ก่อน</span>
</div>

<style>
table {
  @apply text-sm;
}
th {
  @apply bg-gradient-to-r from-emerald-500 to-teal-500 text-white py-3;
}
td {
  @apply py-3 border-b border-gray-200;
}
tr:hover {
  @apply bg-emerald-50;
}
</style>

---
transition: slide-up
---

<h1 v-motion-slide-top>🚀 AUCT Projects Update</h1>

<div class="grid grid-cols-2 gap-8 mt-12 max-w-4xl mx-auto">

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="p-8 bg-blue-50 rounded-xl border-2 border-blue-200">
  <div class="text-4xl mb-4">🔒</div>
  <div class="text-xl font-bold text-blue-700 mb-2">PostgreSQL SSL</div>
  <div class="text-sm text-gray-700">AUCTLabs Security</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200 } }"
  class="p-8 bg-purple-50 rounded-xl border-2 border-purple-200">
  <div class="text-4xl mb-4">🎯</div>
  <div class="text-xl font-bold text-purple-700 mb-2">AUCTBid</div>
  <div class="text-sm text-gray-700">Auction Bidding System</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }"
  class="p-8 bg-orange-50 rounded-xl border-2 border-orange-200 col-span-2">
  <div class="text-4xl mb-4">☁️</div>
  <div class="text-xl font-bold text-orange-700 mb-2">AUCT Content - R2 worker api</div>
  <div class="text-sm text-gray-700">Cloudflare R2 Storage Integration</div>
</div>

</div>

---
layout: two-cols
layoutClass: gap-12
---

<h1 v-motion-slide-top>🔒 PostgreSQL SSL</h1>

<div v-motion-fade-in class="text-lg text-blue-600 font-semibold mt-2 mb-6">
  Database Security Enhancement
</div>

<!-- Use v-clicks to reveal list items one by one -->
<v-clicks>

**AUCTVin & AUCTBid Database**
- ✅ SSL Self-Signed Certificate deployed
- ❌ Removed `?sslmode=disable` parameter
- 🔧 Self-signed cert provides basic security
- 📝 Non-SSL connections still allowed

</v-clicks>

::right::

<div v-motion-fade-in class="mt-20 p-6 bg-blue-50 rounded-lg">

**🎯 Status**

All certificates deployed successfully

**🔐 Security Level**

Self-signed SSL with flexible enforcement

</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>🎯 AUCTBid Development</h1>

<div v-motion-fade-in class="text-lg text-purple-600 font-semibold mt-2 mb-8">
  Auction Bidding System
</div>

<div class="grid grid-cols-2 gap-8 mt-12 max-w-5xl mx-auto">
  
  <div class="flex flex-col justify-center">
    <div v-motion-card-hover class="p-8 bg-gradient-to-br from-purple-50 to-purple-100 rounded-xl border-2 border-purple-200 shadow-lg">
      <div class="text-4xl mb-4">🎯</div>
      <div class="text-2xl font-bold text-purple-700 mb-4">AUCTBid</div>
      <div class="text-gray-700 space-y-2">
        <p class="text-lg font-medium">Auction Bidding System</p>
        <div class="flex items-center text-sm text-purple-600">
          <span class="w-2 h-2 bg-purple-500 rounded-full mr-2"></span>
          Waiting for Sneat team response
        </div>
        <div class="flex items-center text-sm text-gray-600">
          <span class="w-2 h-2 bg-gray-400 rounded-full mr-2"></span>
          Following up on GitHub issue
        </div>
      </div>
    </div>
  </div>

  <div class="flex items-center justify-center">
    <img v-motion-fade-in src="/sneat.png" class="w-full rounded-lg shadow-xl" />
  </div>

</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top>☁️ AUCT Content - R2 Worker API</h1>

<div v-motion-fade-in class="text-lg text-orange-600 font-semibold mt-2 mb-8">
  Cloudflare R2 Storage Integration
</div>

<div class="mt-8">
  <img v-motion-fade-in src="/auct-content.png" class="mx-auto rounded-lg shadow-xl max-h-[400px] w-auto object-contain" />
</div>

---
layout: center
class: text-center
---

<h1 v-motion-slide-top class="pt-8">☁️ AUCT Content - OpenAPI</h1>

<div v-motion-fade-in class="text-lg text-orange-600 font-semibold mt-2 mb-4">
  R2 Worker API Documentation
</div>

<div class="mt-2">
  <img v-motion-fade-in src="/auct-content-open.png" class="mx-auto rounded-lg shadow-xl max-h-[380px] w-auto object-contain" />
</div>

---
layout: center
class: text-center
style: padding-top: 8rem; padding-bottom: 3rem;
---

<div class="mt-16 pt-8">
  <h1 v-motion-slide-top class="text-4xl font-bold text-center mb-8">🎯 Key Achievements</h1>
</div>

<div class="grid grid-cols-2 gap-6 mt-8 max-w-5xl mx-auto">

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 100 } }"
  class="p-6 bg-emerald-50 rounded-lg border-2 border-emerald-200">
  <div class="text-6xl mb-4">🔐</div>
  <div class="text-2xl font-bold text-emerald-700">Security</div>
  <div class="text-sm mt-2 text-emerald-600">Github & PostgreSQL SSL</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 200 } }"
  class="p-6 bg-teal-50 rounded-lg border-2 border-teal-200">
  <div class="text-6xl mb-4">🎫</div>
  <div class="text-2xl font-bold text-teal-700">Helpo UAT</div>
  <div class="text-sm mt-2 text-teal-600">4 New Features Released</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 300 } }"
  class="p-6 bg-purple-50 rounded-lg border-2 border-purple-200">
  <div class="text-6xl mb-4">⚙️</div>
  <div class="text-2xl font-bold text-purple-700">Infrastructure</div>
  <div class="text-sm mt-2 text-purple-600">Cron Jobs & SSL Setup</div>
</div>

<div v-motion
  :initial="{ opacity: 0, y: 50 }"
  :enter="{ opacity: 1, y: 0, transition: { delay: 400 } }"
  class="p-6 bg-orange-50 rounded-lg border-2 border-orange-200">
  <div class="text-6xl mb-4">☁️</div>
  <div class="text-2xl font-bold text-orange-700">AUCT Content</div>
  <div class="text-sm mt-2 text-orange-600">R2 Worker API Development</div>
</div>

</div>

<div v-motion-fade-in class="mt-16">
  <div class="text-2xl font-bold bg-gradient-to-r from-emerald-600 to-teal-600 bg-clip-text text-transparent">
    🚀 มุ่งสู่ความสำเร็จในสัปดาห์หน้า!
  </div>
</div>

---
layout: center
class: text-center
---

# Thank You!

<div class="mt-16 text-2xl text-gray-600">
  ขอบคุณสำหรับการรับฟัง
</div>

<div class="mt-20 grid grid-cols-3 gap-8 max-w-3xl mx-auto">

<div v-motion
  :initial="{ opacity: 0, scale: 0.5 }"
  :enter="{ opacity: 1, scale: 1, transition: { delay: 100 } }"
  class="p-6">
  <div class="text-5xl mb-4">💬</div>
  <div class="font-semibold text-lg">Questions?</div>
</div>

<div v-motion
  :initial="{ opacity: 0, scale: 0.5 }"
  :enter="{ opacity: 1, scale: 1, transition: { delay: 200 } }"
  class="p-6">
  <div class="text-5xl mb-4">💡</div>
  <div class="font-semibold text-lg">Feedback</div>
</div>

<div v-motion
  :initial="{ opacity: 0, scale: 0.5 }"
  :enter="{ opacity: 1, scale: 1, transition: { delay: 300 } }"
  class="p-6">
  <div class="text-5xl mb-4">🎯</div>
  <div class="font-semibold text-lg">Next Steps</div>
</div>

</div>

<div class="absolute bottom-10 left-0 right-0">
  <div class="text-sm text-gray-500">
    Suansinphut • October 2, 2025
  </div>
</div>

<style>
h1 {
  font-size: 3.5rem;
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  margin-top: 3rem;
  margin-bottom: 2rem;
  line-height: 1.2;
  padding-top: 2rem;
}

h1::after {
  content: " 🙏";
  -webkit-text-fill-color: initial;
  background: none;
  font-size: 0.8em;
  vertical-align: top;
}

/* Key Achievements specific styling */
.slidev-page[data-page="14"] h1 {
  margin-top: 8rem !important;
  padding-top: 6rem !important;
  font-size: 2.5rem !important;
  line-height: 1.0 !important;
  position: relative !important;
  top: 2rem !important;
}

.slidev-page[data-page="14"] .slidev-layout {
  padding-top: 12rem !important;
  min-height: 100vh !important;
}

.slidev-page[data-page="14"] .slidev-layout > div {
  padding-top: 8rem !important;
}
</style>

