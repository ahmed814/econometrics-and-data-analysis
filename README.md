# الاقتصاد القياسي وتحليل البيانات

مستودع تعليمي مفتوح لمادة الاقتصاد القياسي: دفاتر Jupyter بالعربية، على بيانات حقيقية لمصر والدول العربية، مع تمارين محلولة يضيفها الطلبة والباحثون عبر pull requests.

الهدف بسيط: أن يجد طالب الاقتصاد في الجامعات العربية مادة عملية بالعربية يفتحها ويشغّلها في دقائق، بدل أن يبدأ من الصفر مع كل محاضرة.

## ما يجده المستخدم هنا

- **دفاتر جاهزة للتشغيل** بالعربية، وكودها معلَّق بالإنجليزية، على بيانات محفوظة داخل المستودع: لا حاجة لتحميل شيء من الإنترنت أثناء العمل.
- **بيانات صغيرة وحقيقية** لمصر (1990–2025) وللدول العربية (مقطع عرضي)، مع توثيق المصدر والترخيص.
- **تمارين محلولة** يضيفها الطلبة: كل تمرين في دفتر مستقل باسم صاحبه، بعد مراجعة.
- **هيكل مجلدات** يتسع لكل فصول المقرر، فلا يضيع أحد مكان ملفه.

## لمن هذا المستودع

- طلبة الاقتصاد والمالية في المرحلة الجامعية والدراسات العليا، وخاصة من يدرسون بالعربية.
- أساتذة يريدون دفاتر جاهزة يشرحون بها، أو نموذجًا يبنون عليه مقررهم.
- باحثون يريدون مثالًا عمليًا على الانحدار والتكامل المشترك ونماذج ARDL على بيانات عربية.

لا يشترط المستودع معرفة سابقة بـ Python: أول دفتر يشرح كل سطر.

## التثبيت والتشغيل

تحتاج Python 3.10 أو أحدث.

```bash
git clone https://github.com/ahmed814/econometrics-and-data-analysis.git
cd econometrics-and-data-analysis
python -m venv .venv
source .venv/bin/activate        # على Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

ثم افتح أي دفتر من مجلد `notebooks/` وشغّله خلية بخلية (Shift + Enter).

بدون تثبيت: افتح الدفتر على Google Colab من مستودع GitHub مباشرة، بعد أن يصبح المستودع عامًّا.

## هيكل المستودع

```
.
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── requirements.txt
├── index.html                     صفحة GitHub Pages
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── submit-exercise.md
│   │   └── config.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── datasets/
│   ├── README.md                  قاموس المتغيرات ومصادرها
│   ├── egypt_macro_annual.csv
│   └── arab_countries_cross_section.csv
├── docs/
│   ├── data-sources.md            من أين جاءت البيانات وكيف تضيف مصدرًا
│   └── notebook-guide.md          قواعد كتابة الدفتر
└── notebooks/
    ├── README.md
    ├── ch01_introduction/
    ├── ch03_simple_regression/
    ├── ch08_cointegration/
    └── solved/                    تمارين الطلبة المحلولة
```

## الفصول

| # | الفصل | الدفتر | الحالة |
|---|-------|--------|--------|
| 1 | مقدمة: البيانات في الاقتصاد القياسي | [`notebooks/ch01_introduction/01_exploring_egypt_macro.ipynb`](notebooks/ch01_introduction/01_exploring_egypt_macro.ipynb) | جاهز |
| 3 | الانحدار الخطي البسيط | [`notebooks/ch03_simple_regression/03_okun_law_egypt.ipynb`](notebooks/ch03_simple_regression/03_okun_law_egypt.ipynb) | جاهز |
| 8 | التكامل المشترك ونموذج ARDL | [`notebooks/ch08_cointegration/08_ardl_fdi_unemployment.ipynb`](notebooks/ch08_cointegration/08_ardl_fdi_unemployment.ipynb) | جاهز |

## البيانات

| الملف | التغطية | عدد الصفوف |
|-------|---------|------------|
| `datasets/egypt_macro_annual.csv` | مصر، سلاسل سنوية 1990–2025 | 36 |
| `datasets/arab_countries_cross_section.csv` | 22 دولة عربية، أحدث سنة متاحة لكل مؤشر (2021–2024) | 22 |

المصدر: البنك الدولي، مؤشرات التنمية العالمية، بسحب بتاريخ 7 ديسمبر 2026، بموجب رخصة CC BY 4.0. المتغيرات ومصادرها بالتفصيل في [`datasets/README.md`](datasets/README.md) و[`docs/data-sources.md`](docs/data-sources.md).

## خريطة الطريق

هذه الفصول قيد الإعداد، ومساهمات الطلبة فيها مرحّب بها. كل فصل له مجلد باسمه.

| # | الفصل | المجلد |
|---|-------|--------|
| 2 | الإحصاء الوصفي واستكشاف البيانات | `notebooks/ch02_descriptive/` |
| 4 | الانحدار الخطي المتعدد | `notebooks/ch04_multiple_regression/` |
| 5 | اختبارات التشخيص وفروض النموذج | `notebooks/ch05_diagnostics/` |
| 6 | المتغيرات الصورية والتفاعلات | `notebooks/ch06_dummy_variables/` |
| 7 | السلاسل الزمنية: السكون والانحدار الزائف | `notebooks/ch07_stationarity/` |
| 9 | نماذج VAR والمعادلات الآنية | `notebooks/ch09_var/` |
| 10 | بيانات البانل | `notebooks/ch10_panel_data/` |
| 11 | النماذج ذات المتغير التابع الثنائي | `notebooks/ch11_binary_choice/` |
| 12 | تطبيقات على الاقتصاد المصري | `notebooks/ch12_egypt_applications/` |

## كيف تساهم

1. اعمل fork للمستودع.
2. أضف دفترك في `notebooks/solved/chNN_اسم_الفصل/` باسم `exNN-M_الموضوع_اسم_المستخدم.ipynb`.
3. تأكد أن الدفتر يعمل من أوله إلى آخره دون خطأ.
4. افتح pull request واملأ النموذج.

التفاصيل الكاملة، وشروط القبول والرفض، في [`CONTRIBUTING.md`](CONTRIBUTING.md). قبل أي مشاركة، اقرأ [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md).

## الترخيص

الكود والدفاتر تحت رخصة MIT، انظر [`LICENSE`](LICENSE). البيانات من البنك الدولي تحت CC BY 4.0، وتبقى حقوقها لأصحابها.

---

# Econometrics and Data Analysis

An open, Arabic-first teaching repository for econometrics: Jupyter notebooks in Arabic with English code comments, built on real Egyptian and Arab data, plus solved student exercises contributed through pull requests.

**What it is.** Ready-to-run notebooks for the main topics of an econometrics course, each tied to a chapter folder. Every notebook runs offline against the CSVs in `datasets/`.

**Who it is for.** Economics students in Arabic-speaking universities, lecturers who want a ready teaching base, and researchers who want a working example of OLS, unit-root testing, cointegration and ARDL on regional data.

**Install and run.**

```bash
git clone https://github.com/ahmed814/econometrics-and-data-analysis.git
cd econometrics-and-data-analysis
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Python 3.10 or newer. The notebooks have no network dependency.

**Chapters.** See the table above: chapter 1 (data and exploration), chapter 3 (simple linear regression, Okun's law for Egypt), chapter 8 (cointegration and ARDL, FDI and unemployment in Egypt). Chapters 2, 4–7 and 9–12 are on the roadmap and open for contributions.

**Data.** `datasets/egypt_macro_annual.csv` (Egypt, annual, 1990–2025) and `datasets/arab_countries_cross_section.csv` (22 Arab countries, latest available year per indicator). Source: World Bank World Development Indicators, retrieved 7 December 2026, CC BY 4.0. Variable definitions and indicator codes: `datasets/README.md`.

**Contributing.** Fork, add your notebook under `notebooks/solved/chNN_slug/` named `exNN-M_topic_username.ipynb`, check it runs top to bottom, open a pull request. Full rules in `CONTRIBUTING.md` (Arabic).

**License.** MIT for code and notebooks. World Bank data stays under CC BY 4.0.
