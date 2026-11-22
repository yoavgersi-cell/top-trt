# Deep-article queue (Mon/Thu automation)

The scheduled task "Deep TRT article (Mon/Thu)" writes ONE new pillar article
per run, taking the next topic marked `todo` below, then flips it to `done`.

## Content standard (every article must hit all of these)

Model each article on the existing deep pillars (e.g. `trt-and-estrogen`,
`how-to-choose-an-online-trt-clinic`). Non-negotiable:

1. **Depth & value:** ~4,000-6,000+ words. Genuinely more useful than what
   competitors publish - a real edge in clarity and honesty.
2. **Answer-first + question-headed sections:** most section `heading`s are
   natural-language questions (end in "?"), each `body` opening with a bold
   answer-first sentence. Need **>= 25 sections**, with **>= 15 question
   headings** so the FAQPage schema is rich (it auto-builds from "?" headings).
3. **Numbers & tables:** include **2-3 HTML `<table>`s** with accurate,
   attributed figures (ranges, costs, comparisons). Tables are mobile-scrollable
   already via globals.css - just use plain `<table><thead>...`.
4. **Reliable sources:** cite real, authoritative sources by name with a link
   (NEJM, JAMA, Endocrine Society, FDA, AUA, peer-reviewed trials). **Attribute
   and hedge** - never state a figure as fact without its source. This is a YMYL
   health site.
5. **Integrity (YMYL):** NO fabricated statistics, prices, studies or quotes.
   Prescription/clinician-directed framing. Educational, not medical advice.
   End with a short "this is general education, not medical advice" note.
6. **Internal links:** link to 4-8 relevant existing articles (use real slugs
   from `src/lib/seeds/trt-articles.ts`) and, where natural, the homepage.
7. **Image:** add the slug's scene + alt to `scripts/article-image-specs.mjs`,
   then generate with `node scripts/gen-article-images.mjs --slug <slug> --wire`.
8. **Wiring:** insert the ArticleData object into `src/lib/seeds/trt-articles.ts`
   (before the final `];`), add a CTR-optimized entry to `ARTICLE_SEO_OVERRIDES`
   in `src/components/pages/article-page.tsx` (title <= 60, meta desc <= 160,
   measured with HTML entities decoded), and add the article to `public/llms.txt`
   and, when it fits, the footer Guides column and `popular-guides.tsx`.
9. **Verify before commit:** `npm run build`, then curl the page for HTTP 200,
   confirm the FAQ question count and that tables + hero image render.
10. **Fields:** set category "Guides", a realistic `readTime`, today's
    `publishedAt`/`updatedAt`, a `heroColor`, `keyTakeaways` (3-4), and
    `author: "Top TRT Editorial Team"`. Keep `slug` unique (grep first).

## Topic queue (work top-down; keyword-backed gaps from research)

| status | slug | working title | edge / angle | target keywords |
|---|---|---|---|---|
| todo | does-insurance-cover-trt | Does Insurance Cover TRT? (2026) | The real coverage criteria insurers use (documented low T on 2 morning tests, ICD codes), cash vs insurance math, why many go cash | does insurance cover trt, what insurance covers trt, how much is trt with insurance |
| todo | are-online-trt-clinics-legit | Are Online TRT Clinics Legit & Safe? | How to separate legitimate telehealth from sketchy "mills" - licensing, labs, real clinicians, red flags; is it even legal | are trt clinics legit, are trt clinics safe, online trt clinic legit |
| todo | does-trt-help-you-lose-weight | Does TRT Help You Lose Weight? | What the evidence actually shows on fat loss vs lean mass, realistic numbers, and how it interacts with GLP-1 drugs | can trt help you lose weight, does trt help with weight loss, trt and weight loss |
| todo | trt-and-joint-pain | TRT and Joint Pain: Does It Help or Hurt? | The estradiol link (low E2 from over-blocking causes joint pain), what T does for joints, when pain means a protocol problem | can trt help with joint pain, trt joint pain |
| todo | does-trt-raise-blood-pressure | Does TRT Raise Your Blood Pressure? | The 2025 FDA class-labeling on BP, the hematocrit mechanism, how to monitor and manage it | can trt cause high blood pressure, does trt raise blood pressure |
| todo | trt-and-depression-mood | TRT and Mood: Can It Help Depression? | What trials show on mood/depression in hypogonadal men, where it helps and where it doesn't, the low-E2 mood trap | can trt cause depression, does trt help depression, trt and mood |
| todo | trt-and-prostate-cancer | TRT and Prostate Cancer: What the Evidence Really Says | Dispels the old "T feeds cancer" myth with the saturation model and modern data; monitoring protocol | testosterone replacement therapy and prostate cancer, trt prostate |
| todo | is-trt-bad-for-your-heart | Is TRT Bad for Your Heart? | The TRAVERSE trial findings in plain English, who's at risk, hematocrit and clotting, how to stay safe | trt and heart disease, trt cardiovascular risk, is trt bad for your heart |
| todo | trt-vs-steroids | TRT vs Steroids: What's the Actual Difference? | Dose, intent, supervision and health effects - why physiologic TRT is not a steroid cycle | are trt steroids, trt vs steroids, is trt a steroid |
| todo | trt-dosage-guide | TRT Dosage: How Much Testosterone Is Right? | Typical starting doses, frequency and why smaller/more frequent wins; titrating to the man, not a number | average dose for testosterone replacement therapy, trt dosage, trt dose |
| todo | trt-and-sleep-apnea | TRT and Sleep Apnea: What's the Risk? | What the evidence shows, the hematocrit/fluid mechanisms, screening and management | testosterone replacement therapy and sleep apnea, trt sleep apnea |
| todo | free-vs-total-testosterone | Free vs Total Testosterone: Which Number Matters? | Why free (bioavailable) T and SHBG often matter more than total; how to read your labs | free vs total testosterone, free testosterone, what is free testosterone |

When all are `done`, the task reports that the queue is empty so new topics can
be added here (ideally from fresh Search Console / keyword-gap data).
