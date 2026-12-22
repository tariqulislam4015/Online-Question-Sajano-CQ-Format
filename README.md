# TIS Smart Box Converter

GitHub Pages: https://tariqulislam4015.github.io/Online-Question-Sajano-CQ-Format/

একটি পেজে দুটি টুল (সবকিছু ব্রাউজারেই চলে, কোনো ফাইল আপলোড হয় না):

## ১. Online Question সাজানোর Format
BV + EV Solve Word ফাইল দিলে Online Box (CQ) Word ফাইল তৈরি হয় (আগের মতোই)।

## ২. Physical File সাজানোর Format
- বাংলা (BV) ও English (EV) Solve `.docx` **আলাদা আলাদা** import করা হয়।
- উত্তর ও নম্বর-বণ্টন বাদ দিয়ে শুধু প্রশ্নপত্র রাখা হয়; **হেডার টেবিল, লোগো ও ফুটার মূল ফাইলের হুবহু থাকে**।
- Exam Code / Set Code পেজেই বদলানো যায় (যেমন `000` → `375`)।
- Output:
  - **Word (.docx)** – সম্পূর্ণ Editable, মূল ফাইলের ফরম্যাট ও ফুটারসহ
  - **PDF ডাউনলোড** – সরাসরি A4 PDF (ছবি-ভিত্তিক)
  - **প্রিন্ট / Save as PDF** – টেক্সট-সিলেক্টযোগ্য PDF

### ফাইল
- `index.html` – পুরো অ্যাপ (JSZip + সব কোড ইনলাইন, অফলাইনেও চলে)
- `.nojekyll`

### Deploy
ফাইলগুলো রিপোজিটরির root-এ রেখে Settings → Pages → `main` / root।

### সীমাবদ্ধতা
PDF প্রিভিউ ব্রাউজারে আঁকা হয়, তাই ফন্ট ডিভাইসভেদে সামান্য আলাদা হতে পারে; পিক্সেল-নিখুঁত ফাইল Word-টিই। অচেনা EMF ছবি PDF-এ জায়গা-চিহ্ন হিসেবে দেখায় (Word ফাইলে ঠিক থাকে)।
