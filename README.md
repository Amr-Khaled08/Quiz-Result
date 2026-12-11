# نتائج الكويزات

موقع يعرض نتائج وترتيب الكويزات. شغال كموقع وكتطبيق على الموبايل (PWA).

## النشر على GitHub Pages
1. ارفع كل محتويات الفولدر ده في الـ root بتاع الريبو (مش الفولدر نفسه).
2. من الريبو: Settings ← Pages ← Source: `Deploy from a branch` ← Branch: `main` / `(root)` ← Save.
3. استنى دقيقة والرابط هيبقى: `https://USERNAME.github.io/REPO/`

## تنزيله كتطبيق
- أندرويد (Chrome): ⋮ ← Install app / Add to Home screen.
- آيفون (Safari): Share ← Add to Home Screen.

## تحديث الموقع
غيّر `index.html` وارفعه، ولو عايز التطبيق يتحدث عند الكل غيّر رقم `CACHE` في `sw.js` (مثلاً `quiz-results-v2`).
