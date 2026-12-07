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
│   ├── arab_countries_cross_section.csv
│   ├── arab_panel_annual.csv
│   └── brent_daily.csv
├── docs/
│   ├── index.html                 فهرس المرجع: سبعة أقسام مرقّمة
│   ├── 05-applied-guide/
│   │   └── index.html             القسم 5: الدليل التطبيقي، ستة برامج وثماني خطوات
│   ├── data-sources.md            من أين جاءت البيانات وكيف تضيف مصدرًا
│   └── notebook-guide.md          قواعد كتابة الدفتر
└── notebooks/
    ├── README.md
    ├── ch01_introduction/
    ├── ch02_statistical_inference/
    ├── ch03_simple_regression/
    ├── ch04_multiple_regression/
    ├── ch05_dummies_interactions/
    ├── ch06_heteroskedasticity/
    ├── ch07_autocorrelation/
    ├── ch08_cointegration/
    ├── ch09_panel_data/
    ├── ch10_panel_gmm/
    ├── ch11_garch/
    ├── ch12_iv_2sls/
    ├── ch13_causal_design/
    ├── ch14_limited_dependent/
    ├── ch15_clustering_bootstrap/
    ├── ch16_ml_econometrics/
    ├── ch17_regularisation_selection/
    ├── ch18_trees_boosting/
    ├── ch19_out_of_sample_evaluation/
    ├── ch20_interpretation_causality/
    ├── ch21_ml_time_series/
    ├── ch22_language_models/
    └── solved/                    تمارين الطلبة المحلولة
```

## الفصول

| # | الفصل | الدفتر | الحالة |
|---|-------|--------|--------|
| 1 | مقدمة: البيانات في الاقتصاد القياسي | [`notebooks/ch01_introduction/01_exploring_egypt_macro.ipynb`](notebooks/ch01_introduction/01_exploring_egypt_macro.ipynb) | جاهز |
| 2 | الاستدلال الإحصائي والتوزيعات | [`notebooks/ch02_statistical_inference/02_sampling_inference_egypt.ipynb`](notebooks/ch02_statistical_inference/02_sampling_inference_egypt.ipynb) | جاهز |
| 3 | الانحدار الخطي البسيط | [`notebooks/ch03_simple_regression/03_okun_law_egypt.ipynb`](notebooks/ch03_simple_regression/03_okun_law_egypt.ipynb) | جاهز |
| 4 | الانحدار المتعدد | [`notebooks/ch04_multiple_regression/04_multiple_regression_egypt_arab.ipynb`](notebooks/ch04_multiple_regression/04_multiple_regression_egypt_arab.ipynb) | جاهز |
| 5 | المتغيرات الوهمية والتفاعلات | [`notebooks/ch05_dummies_interactions/05_dummies_interactions_arab_egypt.ipynb`](notebooks/ch05_dummies_interactions/05_dummies_interactions_arab_egypt.ipynb) | جاهز |
| 6 | التغاير غير المتجانس والأخطاء المعيارية | [`notebooks/ch06_heteroskedasticity/06_heteroskedasticity_robust_se.ipynb`](notebooks/ch06_heteroskedasticity/06_heteroskedasticity_robust_se.ipynb) | جاهز |
| 7 | الارتباط الذاتي والسلاسل الزمنية | [`notebooks/ch07_autocorrelation/07_autocorrelation_egypt.ipynb`](notebooks/ch07_autocorrelation/07_autocorrelation_egypt.ipynb) | جاهز |
| 8 | التكامل المشترك ونموذج ARDL | [`notebooks/ch08_cointegration/08_ardl_fdi_unemployment.ipynb`](notebooks/ch08_cointegration/08_ardl_fdi_unemployment.ipynb) | جاهز |
| 9 | البيانات اللوحية: FE وRE وHausman | [`notebooks/ch09_panel_data/09_panel_fe_re_arab.ipynb`](notebooks/ch09_panel_data/09_panel_fe_re_arab.ipynb) | جاهز |
| 10 | GMM الديناميكي: Arellano–Bond وBlundell–Bond | [`notebooks/ch10_panel_gmm/10_gmm_dynamic_panel.ipynb`](notebooks/ch10_panel_gmm/10_gmm_dynamic_panel.ipynb) | جاهز |
| 11 | الاقتصاد القياسي المالي: GARCH والتقلب | [`notebooks/ch11_garch/11_garch_volatility_brent.ipynb`](notebooks/ch11_garch/11_garch_volatility_brent.ipynb) | جاهز |
| 12 | المتغيرات الآلية و2SLS | [`notebooks/ch12_iv_2sls/12_iv_2sls_arab_data.ipynb`](notebooks/ch12_iv_2sls/12_iv_2sls_arab_data.ipynb) | جاهز |
| 13 | الاستدلال السببي: DiD و RDD والتحكم الصناعي | [`notebooks/ch13_causal_design/13_did_rdd_scm_arab_data.ipynb`](notebooks/ch13_causal_design/13_did_rdd_scm_arab_data.ipynb) | جاهز |
| 14 | النماذج المحدودة: Logit و Tobit | [`notebooks/ch14_limited_dependent/14_logit_tobit_arab_data.ipynb`](notebooks/ch14_limited_dependent/14_logit_tobit_arab_data.ipynb) | جاهز |
| 15 | التجميع والبوتبسترب: clustering و bootstrap | [`notebooks/ch15_clustering_bootstrap/15_clustering_bootstrap_arab_panel.ipynb`](notebooks/ch15_clustering_bootstrap/15_clustering_bootstrap_arab_panel.ipynb) | جاهز |
| 16 | التعلم الآلي للاقتصاد القياسي | [`notebooks/ch16_ml_econometrics/16_ml_for_econometrics_arab_panel.ipynb`](notebooks/ch16_ml_econometrics/16_ml_for_econometrics_arab_panel.ipynb) | جاهز |
| 17 | التنظيم واختيار المتغيرات | [`notebooks/ch17_regularisation_selection/17_regularisation_selection_arab_panel.ipynb`](notebooks/ch17_regularisation_selection/17_regularisation_selection_arab_panel.ipynb) | جاهز |
| 18 | الأشجار والتعزيز | [`notebooks/ch18_trees_boosting/18_trees_boosting_arab_panel.ipynb`](notebooks/ch18_trees_boosting/18_trees_boosting_arab_panel.ipynb) | جاهز |
| 19 | التقييم خارج العينة | [`notebooks/ch19_out_of_sample_evaluation/19_out_of_sample_evaluation_arab_panel.ipynb`](notebooks/ch19_out_of_sample_evaluation/19_out_of_sample_evaluation_arab_panel.ipynb) | جاهز |
| 20 | التفسير والسببية في التعلم الآلي | [`notebooks/ch20_interpretation_causality/20_interpretation_causality_arab_panel.ipynb`](notebooks/ch20_interpretation_causality/20_interpretation_causality_arab_panel.ipynb) | جاهز |
| 21 | السلاسل الزمنية بالتعلم الآلي | [`notebooks/ch21_ml_time_series/21_ml_time_series_brent.ipynb`](notebooks/ch21_ml_time_series/21_ml_time_series_brent.ipynb) | جاهز |
| 22 | النماذج اللغوية في البحث الاقتصادي | [`notebooks/ch22_language_models/22_language_models_econ_research.ipynb`](notebooks/ch22_language_models/22_language_models_econ_research.ipynb) | جاهز |
| 23 | تحليل النصوص والبيانات غير المهيكلة | [`notebooks/ch23_text_analysis/23_text_unstructured_arabic.ipynb`](notebooks/ch23_text_analysis/23_text_unstructured_arabic.ipynb) | جاهز |
| 24 | تصميم المسوح والأوزان | [`notebooks/ch24_survey_weights/24_survey_design_weights_arab_panel.ipynb`](notebooks/ch24_survey_weights/24_survey_design_weights_arab_panel.ipynb) | جاهز |
| 25 | إعادة الإنتاج والشفافية وأخلاقيات الاستخدام | [`notebooks/ch25_reproducibility/25_reproducibility_transparency_ethics.ipynb`](notebooks/ch25_reproducibility/25_reproducibility_transparency_ethics.ipynb) | جاهز |

## البيانات

| الملف | التغطية | عدد الصفوف |
|-------|---------|------------|
| `datasets/egypt_macro_annual.csv` | مصر، سلاسل سنوية 1990–2025 | 36 |
| `datasets/arab_countries_cross_section.csv` | 22 دولة عربية، أحدث سنة متاحة لكل مؤشر (2021–2024) | 22 |
| `datasets/arab_panel_annual.csv` | لوحة: 22 دولة عربية، سنوي 2000–2024، خمسة مؤشرات | 550 |
| `datasets/brent_daily.csv` | سعر Brent الفوري، يومي 1987-05-20 إلى 2026-12-01 | 9142 |

المصدر: البنك الدولي، مؤشرات التنمية العالمية، بسحب بتاريخ 7 ديسمبر 2026، بموجب رخصة CC BY 4.0، وسلسلة سعر النفط من إدارة معلومات الطاقة الأمريكية عبر FRED، في الملكية العامة. المتغيرات ومصادرها بالتفصيل في [`datasets/README.md`](datasets/README.md) و[`docs/data-sources.md`](docs/data-sources.md).

## المرجع

المستودع مرجع مرقّم، لا مجموعة دفاتر متفرقة. الفهرس الكامل في [`docs/index.html`](docs/index.html)، وعلى GitHub Pages: <https://ahmed814.github.io/econometrics-and-data-analysis/docs/>

| # | القسم | الحالة |
|---|-------|--------|
| — | الدليل التطبيقي (قسم مستقل): EViews وStata وSPSS وR وPython وGretl في مسار من ثماني خطوات، مع طباعة PDF | [متاح](docs/05-applied-guide/index.html) |
| 1 | الجزء الأول — الأساسيات: فصول 1–6 | الفصول 1 إلى 6 جاهزة |
| 2 | الجزء الثاني — الزمني واللوحي: فصول 7–11 | الفصول 7 و8 و9 و10 و11 جاهزة |
| 3 | الجزء الثالث — السببية: فصول 12–15 | الفصول 12 إلى 15 جاهزة |
| 4 | الجزء الرابع — الذكاء الاصطناعي في تحليل البيانات: فصول 16–23 | الجزء الرابع مكتمل |
| 5 | الجزء الخامس — الممارسة: فصول 24–25 | الجزء الخامس مكتمل |

الأجزاء والفصول غير المكتوبة تظهر في الفهرس بعناوينها ومواضعها فقط، دون روابط إلى صفحات غير موجودة.

## خريطة الفصول

خمسة وعشرون فصلًا في خمسة أجزاء، والفصول الخمسة والعشرون كلها جاهزة كدفاتر. لمساهمات الطلبة في التمارين المحلولة مرحّب بها. كل فصل له مجلد باسمه.

| الجزء | الفصول | الحالة |
|-------|--------|--------|
| الأول · الأساسيات | 1 البيانات في الاقتصاد القياسي · 2 الاستدلال الإحصائي والتوزيعات · 3 الانحدار الخطي البسيط · 4 الانحدار المتعدد · 5 المتغيرات الوهمية والتفاعلات · 6 التغاير غير المتجانس والأخطاء المعيارية | الفصول 1 إلى 6 جاهزة |
| الثاني · الزمني واللوحي | 7 الارتباط الذاتي والسلاسل الزمنية · 8 التكامل المشترك ونموذج ARDL · 9 البيانات اللوحية FE/RE/Hausman · 10 GMM الديناميكي · 11 الاقتصاد القياسي المالي GARCH | 7 و8 و9 و10 و11 جاهزة |
| الثالث · السببية | 12 المتغيرات الآلية و2SLS · 13 DiD و RDD والتحكم الصناعي ودراسة الأحداث · 14 Logit و Tobit · 15 clustering و bootstrap | الفصول 12 إلى 15 جاهزة |
| الرابع · الذكاء الاصطناعي | 16 مقدمة في التعلم الآلي وتقييمه · 17 التنظيم واختيار المتغيرات · 18 الأشجار والغابات والتعزيز · 19 التقييم خارج العينة والتنبؤ · 20 التفسير والسببية · 21 السلاسل الزمنية بالتعلم الآلي · 22 النماذج اللغوية · 23 تحليل النصوص | الجزء الرابع مكتمل |
| الخامس · الممارسة | 24 تصميم المسوح والأوزان · 25 إعادة الإنتاج والشفافية وأخلاقيات الاستخدام | الجزء الخامس مكتمل |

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

**Chapters.** See the table above: chapter 1 (data and exploration), chapter 2 (statistical inference and distributions), chapter 3 (simple linear regression, Okun's law for Egypt), chapter 4 (multiple regression: partial effects, omitted variable bias, multicollinearity), chapter 5 (dummy variables and interactions: group comparison and structural break), chapter 6 (heteroskedasticity and robust standard errors: tests, HC0–HC3, WLS), chapter 7 (autocorrelation and time series: Durbin-Watson, Breusch-Godfrey, Newey-West, spurious regression), chapter 8 (cointegration and ARDL, FDI and unemployment in Egypt), chapter 9 (panel data: pooled OLS, fixed and random effects, Hausman test, clustered standard errors, on a new Arab country-year panel), chapter 10 (dynamic panel data: Arellano-Bond difference GMM and Blundell-Bond system GMM, AR(1)/AR(2) tests, Sargan and Hansen tests, instrument proliferation). Chapter 11 (financial econometrics: volatility on a daily Brent crude series from 1987 to 2026, stylized facts, the ARCH test, GARCH(1,1) by hand-written maximum likelihood, persistence and half-life, Student-t errors, GJR and EGARCH asymmetry, out-of-sample forecast evaluation with QLIKE, and what GARCH cannot do). Chapter 12 (instrumental variables and 2SLS: the three sources of endogeneity, the relevance and exclusion conditions, 2SLS written by hand and checked against `statsmodels`, first-stage strength with classical versus country-clustered F, the Sargan/Hansen J test, the Hausman-Wu endogeneity test, a Monte Carlo on the direction of bias, LATE, and why a valid instrument is hard to find in macro data). Chapter 13 (causal inference designs: difference-in-differences with country and year fixed effects on the 2011 shock in Egypt and Tunisia, an event study with leads and lags and a joint pre-trend test, a hand-written synthetic control with in-space placebo inference, a clearly labelled RDD simulation with bandwidth sensitivity and a density test, the staggered-treatment caveat, and a closing section on what each design cannot tell you). Chapter 14 (limited dependent variables: a binary collapse outcome constructed from the Arab panel, why OLS fails, the linear probability model against logit and probit, odds ratios against average and at-the-mean marginal effects, predicted probabilities across internet levels, classification with its accuracy-sensitivity trap, perfect separation, Tobit for censored data written by hand and checked against artificial censoring, and the incidental-parameters bias in fixed-effects logit shown by simulation). Chapter 15 (inference with dependent observations: the chapter 9 panel regression recomputed with country-clustered and two-way clustered standard errors, the sandwich written by hand, why two-way clustering is not the sum of the two directions, the few-clusters problem with 17 clusters and a wild cluster bootstrap p-value, the noise cost of clustering when there is no dependence, cluster versus row bootstrap, percentile/basic/BCa intervals and their coverage, the moving-block bootstrap for autocorrelated series, and what the bootstrap cannot fix). Chapter 16 (machine learning for econometrics: prediction against inference and the different loss function, the bias-variance trade-off measured on a known function, ridge, lasso and elastic net written by hand, cross-validation designs and why random k-fold answers a different question from leave-country-out or forward chaining, high-dimensional controls with post-double-selection, double machine learning with cross-fitting against the naive plug-in, regression trees, random forests and boosting and their refusal to extrapolate, and where machine learning damages a causal estimate). Chapter 17 (regularisation and variable selection: the classical criteria AIC, BIC and EBIC computed by hand, the exhaustive search over all 32,768 subsets of fifteen candidates, the full lasso path and what a published coefficient means without its lambda, stability selection over 200 country-level resamples, the adaptive lasso and the elastic net, the winner's curse with a post-selection coverage collapse from 95% to 0.5% and the split-sample repair, and the same treatment coefficient under six selection rules). Chapter 18 (trees and boosting: recursive partitioning with the splitting criterion written out and the greedy growth that follows from it, cost-complexity pruning and what alpha costs, the instability of a single tree measured across 100 country resamples, bagging and random forests with mtry and out-of-bag error against blocked validation, gradient boosting with shrinkage and early stopping on a validation set, impurity versus permutation importance and a labelled simulation where continuous noise outranks a genuine binary variable, partial dependence and SHAP read as descriptions of the model, and a forward-chaining comparison of a linear model, a tree, a forest and a boosted model on the Arab panel growth rate). Chapter 19 (out-of-sample evaluation: the train/validation/test discipline, RMSE against MAE and why MAPE explodes near zero while out-of-sample R-squared can be negative, the Diebold-Mariano test written by hand with a Newey-West long-run variance and the Harvey-Leybourne-Newbold small-sample correction, Mincer-Zarnowitz efficiency and unbiasedness, forecast encompassing, multiple comparisons with the deflated-Sharpe idea and the model confidence set, a labelled simulation showing the uncorrected test rejects 7.6% of the time with ten test years, and the 2020 break that flips the verdict between the forest and the linear benchmark). Chapter 20 (interpretation and causality: permutation importance, partial dependence, accumulated local effects and SHAP read as descriptions of the fitted surface, the confounding gap where a variable matters only as a proxy, the selection bias specific to causal work with post-double-selection as the repair, Neyman orthogonality with the moment written out and cross-fitting as the sample-splitting answer, causal forests with local centering and honest splitting, the four conditions including the one nobody wants to give up, and an honest-splitting heterogeneity exercise on the Arab panel by oil-exporter status with a plain statement that unconfoundedness is not credible with 17 countries). Chapter 21 (machine learning for time series: why random cross-validation flatters a time series while forward chaining does not, a look-ahead rolling mean that buys an 8% improvement it cannot have, lag-feature engineering, HAR against a hand-written forest and a 25-feature ridge on daily Brent volatility from 1987, direct against recursive multi-step forecasts over five horizons, and the honest findings that the forest loses to HAR and that the recursive path did not drift because the model mean-reverts). Chapter 22 (language models in economic research: what an economist can and cannot delegate, confidentiality and data governance with the documents that should not be pasted into a hosted model by default and what a local or contracted deployment does and does not change, a fabricated reference that passes a format check and dies at the Crossref record with the retrieval recorded in the notebook, reproducibility demands for model-written code with a draft number caught by recomputation, measurement with a language model validated by Cohen's kappa and an error audit that shows every failure is Egyptian-Arabic negation, and a short disclosure template). Chapter 23 (text analysis and unstructured data: tokenising and normalising Arabic prose while declaring what each choice destroys, TF-IDF written by hand and document retrieval from a text query, a multinomial naive Bayes that first collapses to a single class until its score is averaged per token, Heap's law shown as a declared Zipf simulation against the repository's own corpus, and leave-one-out evaluation on twenty-three documents published with its list of errors). Chapter 24 (survey design and weights: a six-step operational pipeline on the repository's own panel with the decision at each step, the pipeline checked against a known answer by reproducing chapter 9's fixed-effects slope to four decimals, then a declared cluster-sampling simulation showing the bias that weights remove, the design effect against Kish's formula with the finite-population gap explained, and hand-written raking on two margins that cuts a nonresponse bias). Chapter 25 (reproducibility, transparency and research ethics: an automated audit of the repository's own twenty-four earlier notebooks for error outputs, stderr, absolute paths, network calls and missing seeds, the global random state against a local seeded generator, a labelled simulation showing that twenty tests carry a false positive in about two thirds of attempts, eight defensible specifications of one coefficient that span both signs, the licensing and unit-of-analysis limits, a disclosure checklist, and a programmatically verified reading guide to the twenty-five chapters). All twenty-five chapters now have notebooks.

**Data.** `datasets/egypt_macro_annual.csv` (Egypt, annual, 1990–2025), `datasets/arab_countries_cross_section.csv` (22 Arab countries, latest available year per indicator) and `datasets/arab_panel_annual.csv` (22 Arab countries, annual 2000–2024, five indicators). Source: World Bank World Development Indicators, retrieved 7 December 2026, CC BY 4.0. Variable definitions and indicator codes: `datasets/README.md`.

**Reference.** The repository is organised as a reference under `docs/`, indexed at `docs/index.html` (Pages: <https://ahmed814.github.io/econometrics-and-data-analysis/docs/>). It has five parts and 25 chapters, plus one standalone section: the applied guide, which is live - six programs (EViews, Stata, SPSS, R, Python, Gretl) along one eight-step path, with commands, menu paths, how to read each step's output, diagnostics and corrections, an academic write-up, and print-to-PDF for the whole guide or a single step. All twenty-five chapters have notebooks.

**Contributing.** Fork, add your notebook under `notebooks/solved/chNN_slug/` named `exNN-M_topic_username.ipynb`, check it runs top to bottom, open a pull request. Full rules in `CONTRIBUTING.md` (Arabic).

**License.** MIT for code and notebooks. World Bank data stays under CC BY 4.0.
